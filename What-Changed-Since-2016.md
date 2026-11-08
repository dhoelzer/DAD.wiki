The recipe pages on this wiki were written in 2015–2016, when DAD was alpha
software that let you type Ruby into the web UI. Several of the things those pages
depend on **no longer exist**, and a few claims in the old Home page were later
found to be wrong. This page maps the old material onto the current code so the
recipes stay readable without being mistaken for working instructions.

## Removed: arbitrary Ruby in Jobs

Old design: `Job#script` held Ruby, and `scheduler.rb` ran `eval(job.script)` as
whatever user the scheduler ran as (root under the old `provision.sh`). Creating a
Job was therefore remote code execution by construction.

Current design: `Job#script` is a **name** looked up in `JobHandler::HANDLERS`, a
closed registry of six operations. `Job` validation rejects an unregistered name,
and `JobHandler.perform` raises `UnknownHandler` rather than falling back to
`eval`. See [[Jobs]].

Migration `20261014000001_retire_legacy_job_scripts` cleared `script` and
`next_run` on every pre-existing Job row, because that Ruby cannot be translated
into a handler name and the scheduler would otherwise raise a Critical alert on
every cycle forever.

**To carry a recipe forward**, implement it as a handler in `JobHandler::HANDLERS`
and deploy. That is deliberate: adding capability is a code change and a review,
not something an operator can do from a browser.

## Removed: `parse_event` Ruby in display filters

Old design ([[Displays]] as it stood in 2015): a Display's script defined a Ruby
`parse_event(event_text)` method, and `Event#parsed` `eval`'d it in the web
process.

Current design: a Display's `display_script` is a small declarative spec
(`fields`, `regex`, `label`, `join`) that `DisplayRule` **parses and never
evaluates**. See [[Displays]].

The old scripts cannot be translated one-for-one — the spec selects and labels
fields, it does not build arbitrary strings. The regex-heavy examples in the old
page are the ones that port best, via the `regex` directive.

## Removed: `Math` monkey patching

The old [[Statistical Alerting]] page opens by leaning on mean/variance/standard
deviation "monkey patched onto the Math class". That reopened Ruby's core `Math`
module process-wide, shared with every gem that touches it, and it carried a real
bug. The helpers now live in `Stats` (`app/models/stats.rb`), with the hourly
reductions in `BucketStats`. Empty input returns `0.0` rather than `NaN`, because
`NaN` used to reach the dashboard charts and render gauges with `NaN` axes.

## Corrected: the single-quote mangling note

The 2016 Home page warned that event text had single quotes doubled because the
inserts were not bound queries. That is gone. All SQL is parameterized
(`exec_query(sql, name, binds)`, routed through `SqlPlaceholders.query` so the
same `?` placeholders work on SQLite and Postgres). Event text is stored at full
fidelity.

## Corrected: what `secret_key_base` actually protects

An older review claimed that recovering the committed 2015 production
`secret_key_base` allowed impersonating any user. It does not. Login state is
`cookies[:sessionID]`, a `SecureRandom.hex(32)` token looked up in the `sessions`
table and written as a **plain** cookie value; nothing in the app uses
`cookies.signed`/`cookies.encrypted`/`MessageVerifier`/`MessageEncryptor`. The key
signs the Rails `cookie_store` session, which carries only the CSRF token and
flash. So leaking it defeats CSRF protection but does not impersonate anyone, and
rotating it logs nobody out. See [[Access Control]].

## Still true

- Word-position tracking was dropped in 2016 and is still not back: search is a
  word-prefix index, not a substring or phrase index. See [[Search]].
- Events are stored at full fidelity, so display filters and alert logic must
  tolerate mixed case and punctuation.
- The dashboard, alerts, and statistics model described in the recipe pages is
  recognisably the same one, with the API surface (`Event.search`,
  `Alert.genericAlert`, `Alert.hostUnreachable`, `System#hourly_stats`,
  `Event.diskUtilization`) still present.
- `Event.diskUtilization` is present but its **semantics changed**: it now measures
  the partition holding the archives rather than `/`, and returns `nil` rather than
  `0` when the filesystem cannot be measured. Recipe code that compares it with `>`
  will raise on `nil`. See [[DAD Disk Space Warnings]].

## One caveat about `Alert.hostUnreachable`

The [[Hosts Up]] recipe calls `Alert.hostUnreachable` from a Job. The method still
exists and works, but **nothing in the current application calls it** — the
dashboard reachability check that used to fire it is not wired up, and
`System#monitor` is a form field with no consumer. So "is this host still
reporting" is currently something you have to implement, not something DAD does
for you. `System.with_events_within_hours` is the primitive to build on.
