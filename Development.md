## Getting the suite green locally

```bash
bundle install
bundle exec rake db:migrate RAILS_ENV=test
bundle exec rake test          # unit + controller tests (SQLite, no server needed)
bundle exec cucumber           # feature tests
bundle exec brakeman -q        # static analysis, must report 0 warnings
bundle exec bundle-audit check # dependency CVEs
```

Use the cucumber **binary**, not `rake cucumber:ok` — the rake task runs cucumber
in-process and minitest's autorun then dies on cucumber's `--profile` flag.

## Two databases, and why CI has both

`config/database.yml` uses SQLite for development/test and PostgreSQL for
production. That split hides adapter-specific breakage, because a single-engine run
only ever exercises one of them. It has caused total failures: `Event.insertStatement`
emitted SQLite `?` placeholders through `exec_query`, Postgres rejected them
outright, and production could not insert a single event while every SQLite job
stayed green.

To run the suite against Postgres locally:

```bash
createuser dad && createdb -O dad dad_test
DATABASE_URL=postgres://dad:dad@127.0.0.1:5432/dad_test bundle exec rake db:migrate_from_scratch
DATABASE_URL=postgres://dad:dad@127.0.0.1:5432/dad_test bundle exec rake test
DATABASE_URL=postgres://dad:dad@127.0.0.1:5432/dad_test bundle exec cucumber
```

`db:migrate_from_scratch` (not `db:migrate`) is what builds the partitioned shape the
Postgres tests need. Without `DATABASE_URL` everything runs on SQLite, and the
partitioning and backup tests skip rather than fail.

**Never run `rake db:seed` against a shared test database.** It leaves an admin user
and seeded Jobs behind, and the seed-idempotency test then fails on the next full
run for reasons that look like a code regression but are leftover state.

## Rules that keep the two engines honest

- Raw SQL uses SQLite `?` placeholders and goes through `SqlPlaceholders.query`,
  which rewrites them to `$1, $2, …` on Postgres. Calling `exec_query` directly
  with `?` is a production bug no SQLite-only run can detect.
- `extract()` is Postgres-only; SQLite rejects it. Dashboard queries bucket hours
  with `substr(cast(<ts> as text),1,13)` instead.
- `db/schema.rb` is checked in as the **SQLite** flavour. Running `db:migrate`
  against Postgres rewrites it with `enable_extension` and `t.bigint`, which breaks
  `db:schema:load` for dev/test (`undefined method 'serial'`). Never commit a
  Postgres-generated `schema.rb`.
- Only a **development**-env `db:migrate` rewrites `schema.rb`:
  `config/environments/test.rb` sets `dump_schema_after_migration = false`. So a
  `db:migrate RAILS_ENV=test` runs the migration and leaves `schema.rb` untouched,
  which looks like a clean diff and is not one. After verifying a migration on
  Postgres, restore the file and regenerate it with a development-env SQLite
  `db:migrate` before committing.
- A failed `CONCURRENTLY` index build leaves an `INVALID` index that keeps its name
  and that `index_exists?` still reports healthy, wedging `db:migrate`. The CI
  Postgres job asserts none exist.
- A `CHECK` constraint can be **created** on SQLite but not added by
  `ALTER TABLE ADD CONSTRAINT`, so `20261108000001_add_integrity_constraints`
  guards its `jobs.frequency` CHECK behind an adapter check. On SQLite the model
  validation is the only enforcement, which means the SQLite suite cannot prove
  that branch — only the Postgres job can. Same shape as the partitioning tests:
  skip on SQLite rather than assert something SQLite cannot express.

## CI

`.github/workflows/ci.yml` runs five jobs on `ubuntu-24.04` (pinned, so a runner
image bump is a deliberate change rather than silent environment drift):

| job | what it does |
|---|---|
| `test` | unit + cucumber on SQLite |
| `postgres` | the same suites on Postgres 17, plus schema-shape and `INVALID`-index assertions |
| `assets` | precompiles **in production** (the only path that minifies), boots with a manifest present, asserts the bundle ships jQuery 3 and was minified, and that every emitted asset path exists |
| `provisioning` | `bash -n provision.sh` and `systemd-analyze verify` on the units |
| `security` | three **blocking** gates: `bundle-audit`, `brakeman`, and `gitleaks` over the working tree |

A green `security` job is a snapshot, not a property: `ruby-advisory-db` moves
under a pinned lock without any code changing, so the gate can go red on its own.
It did — 43 advisories appeared across 11 gems once Rails 8.1.4.1 was published,
cleared by a patch-level `bundle update` with no `Gemfile` constraint changed
(`rails '~> 8.1.0'` already permitted it). Re-run `bundle-audit` rather than
trusting any count written into the docs.

`gitleaks` needs a custom rule: the built-in patterns do not flag this project's
actual failure mode, a long hex literal written as
`config.secret_key_base = ENV["SECRET_KEY_BASE"] || '<hex>'`. `.gitleaks.toml`
matches that shape and allowlists `config/environments/development.rb` and
`test.rb` by path, since those two committed values are not secrets.

## Charting

Charts run on **Chart.js 4.4.7** (MIT), vendored at
`vendor/assets/javascripts/chartjs/chart.umd.js`. It replaced a vendored Highcharts
4.0.4 build that was an unlicensed commercial dependency. Chart.js lacks Highcharts'
`plotBands`/`plotLines` and gauge series, so those live as plugins in
`app/assets/javascripts/dad_charts.js` (`dadBands`, `dadGauge`, `dad_enable_x_zoom`).
Uglifier was replaced by **terser**, because UglifyJS 2.x is ES5-only and aborts on
Chart.js's ES2015 output.

## Before touching the ingest path

Read the comments in `app/models/event_ingestor.rb` and `lib/log_queue.rb`. The
checkpoint and the batch flush are coupled, and getting the ordering wrong either
loses rows or duplicates them. Ingest tests drain the queue (`flush_and_wait`)
between staging steps so exactly one writer is active — that is what makes them
deterministic on SQLite instead of racing `SQLite3::BusyException`.

**All ingest state must be initialised in `resetCaches`.** It is the single place
that class-level state is defined. Two defects came from variables it did not
cover: `@cachelifetime` was never assigned anywhere, so the first `prune_words`
on a long ingest raised `TypeError: can't convert NilClass into an exact number`
and killed the importer mid-file; and the statement-parameter ceiling needed a
home alongside it.

**Some ingest limits are invisible to an in-process test run.**
`DEFAULT_BULK_INSERT_SIZE` is 1 in development and test, so every in-process test
flushes one event at a time and no test can reach a production-sized batch. That
is how a batch exceeding the adapter's bind-parameter ceiling survived: 2000
events is roughly 16 `events_words` rows each, about 96,000 parameters against
ceilings of 32,766 (SQLite) and 65,535 (Postgres), and past the ceiling the
adapter raises `too many SQL variables` instead of degrading. Only subprocess
tests with `RAILS_ENV=development` cross it — see
`test/models/event_ingest_limits_test.rb`. Same shape as the `SqlPlaceholders`
failure above: SQLite-green, production-broken.

**Words are resolved in bulk at flush time, not per token during staging.**
`stage_event` defers any token missing from the word cache into `@staged_tokens`,
and `performPendingInserts` resolves the batch through `Word.resolve_ids` before
building the statements. Three things that shape protects, and that any change
here has to keep:

- `@staged_tokens` carries the **event id and `generated` value per event**, not
  just per batch. Dropping a token makes an event no search can find; attributing
  it to the wrong event makes a wrong search hit. Neither raises.
- Resolution is **all-or-nothing**. Rows are built locally and appended only once
  every token has an id, and `storeEvent`'s rollback unwinds `@staged_tokens`
  along with the other two staging arrays. The importer's per-line `rescue` calls
  `flush_and_wait`, so a partial append followed by a retry would write some index
  rows twice and return the same event twice from search.
- `words.text` has **no unique index**, so one text can already have several rows.
  `Word.resolve_ids` keeps the **lowest** id, which is what the old per-token
  `find_by` returned. A `pluck().to_h` keeps the highest instead, silently
  pointing new index rows at a different word than the existing ones use — and
  searches for that token then stop matching the older events.

Truncation to the 255-character column lives in `Word.truncate_for_column` and is
applied by both `stage_event` and `resolve_ids`. If lookup and storage ever
disagree about the form of a long token, every token over 255 characters misses on
every pass and inserts a fresh row each time. `Word.find_or_add` is the
single-token form of `resolve_ids`; do not reimplement it alongside it.

Throughput regressions here are silent — nothing fails, ingest just gets slower.
`test/models/event_ingest_word_resolution_test.rb` asserts the mechanism rather
than a timing: that the `(event_id, word_id)` rows written match the tokens, that
each token is attributed to its own event, and that a batch whose tokens are all
cached issues **no** statement against `words` at all.

## Toolchain notes worth knowing

- Ruby 3.3.8, Bundler 2.6.7, Rails 8.1.4.1. The upgrade path was 4.2 → 5.2 → 6.1
  → 7.1 → 7.2 → 8.0 → 8.1.4 (tag `rails-8.1.4`), one commit per minor step; the
  lock now sits on the 8.1.4.1 patch release.
- `minitest ~> 5.25` is load-bearing and easy to "clean up" by mistake: minitest 6
  narrowed `Minitest::Test.run`, and railties' TestUnit runner still calls it with
  three arguments.
- `rspec-rails` is required even though there is no `spec/` directory:
  cucumber-rails only mixes `RSpec::Matchers` into `Cucumber::Rails::World` when
  `rspec/rails/matchers` is loadable, and the step definitions call `expect`.
- The app never calls `config.load_defaults`, so no `load_defaults`-gated Rails
  default is ever applied here — every behaviour change must be opted into by hand.
- `Gemfile.lock` and `db/schema.rb` are tracked on purpose; do not re-add them to
  `.gitignore`.

`AGENTS.md` in the repo root carries the full set of upgrade landmines and is the
best starting point for anything version-related.
