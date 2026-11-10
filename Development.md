## Running the suite

```bash
bin/docker-test                # both suites on PostgreSQL, in Docker — preferred
bundle exec rake test          # unit + controller tests on SQLite, no server needed
bundle exec cucumber           # feature tests on SQLite
bundle exec brakeman -q        # static analysis, must report 0 warnings
bundle exec bundle-audit check # dependency CVEs
```

`bin/docker-test` needs only Docker. It builds the image, runs minitest and
cucumber against the Compose `db` service, and then repeats the two assertions the
CI `postgres` job makes: that `events` and `events_words` really are partitioned,
and that no index was left `INVALID` by a failed `CONCURRENTLY` build. Extra
arguments **replace** the container command rather than appending to it, so
`bin/docker-test bundle exec rails test test/models/event_test.rb` runs one file
and `bin/docker-test bash` opens a shell inside it.

Prefer it over a bare `rake test` when the change touches SQL, partitioning, or
indexes. On SQLite 32 tests skip; on Postgres only 3 do, and the 33 Postgres-only
partitioning and index tests that skip on SQLite actually run.

SQLite stays fully supported for a fast local loop — `bundle install && bundle exec
rake db:migrate RAILS_ENV=test && bundle exec rake test` works unchanged.

Use the cucumber **binary**, not `rake cucumber:ok` — the rake task runs cucumber
in-process and minitest's autorun then dies on cucumber's `--profile` flag.

## Running the whole stack in Docker

```bash
docker compose up --build     # migrate, then web + importer + scheduler + syslog
```

Browse to <http://localhost:3000> and sign in as `admin` / `dad_dev_password`
(override with `DAD_ADMIN_PASSWORD=... docker compose up`). Without a seeded
account the stack comes up with zero users: the login form renders fine but can
never succeed, because `db/seeds.rb` raises rather than inventing a well-known
account. The `migrate` service seeds only when the `users` table is empty —
seeding on every start would re-create the maintenance Jobs an operator deleted.

One image, one container per long-lived
process — `db` (Postgres 17), `migrate` (one-shot), `web`, `importer`, `scheduler`,
`syslog` — mirroring the three systemd units rather than supervising all three in
one container, so the container topology is the topology production runs.

```bash
docker compose logs -f importer
docker compose exec db psql -U dad dad_development
docker compose down -v        # discard the database too
```

Four things that will otherwise cost you an afternoon:

- **The image `WORKDIR` is `/var/DAD`, not `/app`.** The collector hardcodes
  `DEFAULT_STAGING="/var/DAD/Logs/LogStaging"`, while `import_syslog.rb` uses paths
  relative to its own working directory (`Dir.chdir('Logs/LogsToProcess')`, then
  `PROCESSED_DIR = '../ProcessedLogs'`). The two agree only because every systemd
  unit sets `WorkingDirectory=/var/DAD`. Nothing validates that they line up: pick
  any other working directory and the collector keeps accepting UDP packets and
  writes into a tree the importer never reads — silently, with no error anywhere.
- **Rotation is traffic-driven.** `ensure_open` is called from the per-message
  path, so with no inbound traffic the open staging file is never moved into
  `LogsToProcess` and the importer sees nothing — a quiet system looks like a broken
  importer. A single probe packet sits in `LogStaging` until a *second* packet
  arrives after the 60s boundary, which is why the `docker` job sends two.
  The collector flushes each record as it writes, so the staging file is readable
  immediately rather than only after rotation.
- **5432 is not published by default.** The app containers reach `db` over the
  Compose network by service name; publishing the port collides with a Postgres
  already running on your machine and `docker compose up` fails with "address
  already in use" before any container starts. For host access use the opt-in
  override, bound to loopback because the credentials are `dad`/`dad`:
  `docker compose -f docker-compose.yml -f docker-compose.db-port.yml up`
- **Code is baked into the image, not bind-mounted.** The image runs as uid 1000;
  mounting a checkout owned by a different uid makes Rails' `log/` and `tmp/`
  writes fail with `EACCES` in a way that reads like an app bug. The gem layer is
  cached, so after an edit `docker compose up --build` only re-runs `COPY . .`.

`web` runs with `RAILS_ENV=development`, not `production`: production sets
`public_file_server.enabled = false` and `assets.compile = false` because Apache
serves assets, and there is no Apache in the stack. A production-mode container
boots fine and 404s every stylesheet and script.

The `migrate` service uses `db:migrate_from_scratch` on an empty database and plain
`db:migrate` afterwards. Plain `db:migrate` on an empty Postgres database loads the
committed SQLite-flavoured `db/schema.rb` and skips `db/migrate` entirely, so the
partitioned shape is never built — and without a schema at all, the importer
crash-loops on `relation "statistics" does not exist`.

**A CI job now builds this image.** It did not used to, which is how a
`Dockerfile.dev` with a bare `gem install bundler` line — not a Dockerfile
instruction, so the image could never build — sat on `master` unnoticed. The
`docker` job in `.github/workflows/ci.yml` builds it, boots the stack, and then
drives it: it asserts the `migrate` service left a partitioned
`events`/`events_words` and at least one user, that the login page actually
renders, that the app signs in and loads `/events`, that an asset path the page
emitted returns 200, and that a UDP packet sent to `syslog`:514 ends up as a row
in `events`. That last one is the only automated end-to-end test of the collector
through the importer — no Ruby-level job would notice it failing to start. The
`collector` job covers its unit and integration tests, which `docker` does not run.

Two details that cost a debugging cycle each:

- The probe line must carry a **syslog timestamp**. `EventIngestor` parses one off
  the front and counts an unparseable line as a failure rather than storing it, so
  a bare probe proves only that UDP is open.
- The wait must **poll**, not sleep a fixed interval. Rotation needs a packet after
  the 60s boundary and the importer scans `LogsToProcess` once a minute, so
  packet-to-row latency is 0–60 s on top of that.

CI steps run `bash -e`, so a bare `code=$(curl ...)` **aborts the step** if curl
fails — the assignment carries its exit status. While Rails is still binding, the
first request can be reset rather than refused, and that killed the boot poll on
the runner against a perfectly healthy stack. Guard polling commands with
`|| fallback`.

## Two databases, and why CI has both

`config/database.yml` uses SQLite for development/test and PostgreSQL for
production. That split hides adapter-specific breakage, because a single-engine run
only ever exercises one of them. It has caused total failures: `Event.insertStatement`
emitted SQLite `?` placeholders through `exec_query`, Postgres rejected them
outright, and production could not insert a single event while every SQLite job
stayed green.

To run against Postgres without Docker, point `DATABASE_URL` at a local cluster:

```bash
createuser dad && createdb -O dad dad_test
export DATABASE_URL=postgres://dad:dad@127.0.0.1:5432/dad_test
bundle exec rake db:migrate_from_scratch
bundle exec rake test
bundle exec cucumber
```

`db:migrate_from_scratch` (not `db:migrate`) is what builds the partitioned shape the
Postgres tests need. Without `DATABASE_URL` everything runs on SQLite, and the
Postgres-only partitioning, backup and index tests skip rather than fail — which is
the trap: a green SQLite run says nothing about the partitioned path.

Cucumber against a remote database needs one extra allowance. DatabaseCleaner treats
any host outside localhost / 127.0.0.1 / `*.local` as remote and refuses to clean it,
so the Compose service name `db` trips the safeguard and every scenario errors before
its first step. `features/support/env.rb` whitelists exactly that URL rather than
clearing `allow_remote_database_url`, so a hand-set `DATABASE_URL` aimed at a real
server still fails loudly. The whitelist must be set **before**
`strategy = :transaction`: assigning a strategy constructs a cleaner, and the cleaner
runs its safeguards in its constructor.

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

`.github/workflows/ci.yml` runs seven jobs on `ubuntu-24.04` (pinned, so a runner
image bump is a deliberate change rather than silent environment drift):

| job | what it does |
|---|---|
| `test` | unit + cucumber on SQLite |
| `postgres` | the same suites on Postgres 17, plus schema-shape and `INVALID`-index assertions |
| `assets` | precompiles **in production** (the only path that minifies), boots with a manifest present, asserts the bundle ships jQuery 3 and was minified, and that every emitted asset path exists |
| `provisioning` | `bash -n provision.sh` and `systemd-analyze verify` on the units |
| `docker` | builds the image, boots the Compose stack, and drives it: migrate+seed, a real login, an asset fetch, and a UDP packet that has to land in `events` |
| `collector` | builds the Rust syslog collector: `cargo fmt --check`, `cargo clippy --all-targets -- -D warnings`, and `cargo test` (26 unit + 13 integration) |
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

## The syslog collector (Rust)

`syslog_collector/` replaced `syslog.pl`. It is a zero-dependency crate — std
only, so there is no supply chain to audit and no dependency lock to maintain.

Build and test it on its own:

```bash
cd syslog_collector && cargo test          # 26 unit + 13 integration
cargo fmt --all -- --check && cargo clippy --all-targets -- -D warnings
```

The integration tests spawn the real binary on high UDP ports and compare bytes on
disk, so they need neither root nor Postgres. The `DAD_SYSLOG_*` variables exist
for exactly that: production uses the defaults, and the tests override the port
(above 1024) and the log directories.

**What is the contract.** The collector appends `<source-ip> <message>\n`.
`EventIngestor` stores that line whole in `events.hunks`, and `Event#event_fields`
splits it on spaces — so the source IP is field 1 and the syslog timestamp follows
it. The read side depends on the write side's formatting. The parsing is
byte-oriented (`&[u8]`, never `String`) because Perl never decoded: a payload with
invalid UTF-8 reaches `hunks` verbatim, and `EventIngestor` does the scrubbing.

**Three deliberate departures from the Perl collector, all because it lost data.**
Measured, not assumed:

- It block-buffered stdio with no signal handler. 40 messages sent, **0 bytes
  durable** after both SIGTERM and SIGKILL. The Rust collector flushes per record;
  measured at 20 000 datagrams, that costs nothing (~400 k msgs/s).
- It left the in-flight file stranded in `LogStaging` on every restart, and nothing
  reads `LogStaging` — so up to 60s of logs were orphaned permanently, including on
  a planned `systemctl restart`. `recover_orphans()` claims them at startup, which
  covers SIGKILL, OOM, and power loss in a way a shutdown handler cannot.
- `recv($buf, 1540)` silently truncated anything larger. The cap is now 65 507, the
  maximum UDP payload; `events.hunks` is a `:text` column, so no schema change.

Everything else is byte-identical, verified by running both collectors on UDP/514
against the same 22-packet corpus: the rotated file the importer reads was the same
2116 bytes with the same SHA-256. **That equivalence check is not automated** — it
needed root, port 514, and a 61s rotation wait, and the Perl collector no longer
exists to compare against. If you change the parse, re-verify the record format by
hand.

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
