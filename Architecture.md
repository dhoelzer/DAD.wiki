DAD is a Rails application plus two long-running Ruby processes and one Perl
collector. The web UI is the least important part: if the importer is down, you
have a search engine over nothing.

## The pipeline

```
                     ┌──────────────────────────────────────────────┐
 syslog/UDP:514 ───► │ syslog.pl          (dad-syslog)              │
                     │   writes Logs/LogStaging/syslog.<epoch>      │
                     │   renames it to Logs/LogsToProcess every 60s │
                     └──────────────────────────────────────────────┘
                                        │
                     ┌──────────────────▼───────────────────────────┐
                     │ import_syslog.rb   (dad-importer)            │
                     │   claims each file (.processing sidecar)     │
                     │  EventIngestor.storeEvent → events + words   │
                     │   moves the file to Logs/ProcessedLogs       │
                     │   purges ProcessedLogs older than 7 days     │
                     └──────────────────┬───────────────────────────┘
                                        │  PostgreSQL
                     ┌──────────────────▼───────────────────────────┐
                     │ Rails app (Passenger/Apache)                 │
                     │   search, alerts, dashboards, users/roles    │
                     │                                              │
                     │ scheduler.rb       (dad-scheduler)           │
                     │   runs due Job rows through a fixed handler  │
                     │   registry — no user-authored code is run    │
                     │   (loop body in JobScheduler, so it is       │
                     │   testable and one bad row cannot stop the   │
                     │   rest)                                      │
                     └──────────────────────────────────────────────┘
```

The `Logs/` directory is the handoff: the collector writes it, the importer
consumes it, and nothing else should touch it.

| unit | runs | loop |
|---|---|---|
| `dad-syslog` | `syslog.pl` | rotates the staging file every 60s |
| `dad-importer` | `import_syslog.rb` | one pass every 60s; purge every 12h |
| `dad-scheduler` | `scheduler.rb` | due `Job` rows every 60s |

All three run as `www-data` under systemd with `Restart=always`; `dad-syslog`
binds port 514 with `CAP_NET_BIND_SERVICE` rather than running as root, and is the
only unit with no `EnvironmentFile` — the collector has no business holding
database credentials. See `systemd/README.md` in the repo.

## The index

Ingest tokenises each line on whitespace. Every distinct token becomes a row in
`words`; `events_words` links `(event_id, word_id)` and carries its own
`generated` column so the join can be partitioned and pruned alongside `events`.
`events.hunks` holds the original, unmodified log line.

Searching is a lookup of `words` by text followed by a scan of `events_words` —
see [[Search]]. There is no full-text index, no phrase matching, and no word
position data.

## Storage

On PostgreSQL, `events` and `events_words` are range-partitioned by month
(`events_pYYYYMM`), which is what makes retention cheap: dropping a month is a
`DROP TABLE` on its partition rather than a `DELETE` that rewrites every index.
Development and test run on SQLite, where there is no partitioning at all.

Raw SQL in this codebase must work on **both** engines. Queries are written with
SQLite `?` placeholders and routed through `SqlPlaceholders.query`, which rewrites
them to `$1, $2, …` on Postgres. `extract()` is Postgres-only, so the dashboard
buckets hours with `substr(cast(<ts> as text),1,13)` instead.

## Ingest guarantees

Ingest is **at-least-once, not exactly-once**. The importer claims each file by
renaming it to `<name>.processing`, and checkpoints a byte offset in a sidecar
only once that batch's rows are committed. A crash mid-file leaves the
`.processing` file; the next pass reclaims it and resumes at the offset, so
committed rows are never re-inserted and no line is lost. A crash with a batch
still in flight re-reads that batch, so up to one batch's events can be
duplicated — and in production a batch starts at 2000 lines and grows with
throughput.

The consequence: anything that counts events — dashboards, alert thresholds,
`Statistic` rates — is approximate across a crash boundary. This is a deliberate
trade-off, and `test/import_syslog_crash_test.rb` pins both halves.

A line that raises `StandardError` is logged at warn, counted as a `Statistic`
series, and skipped. One bad record no longer wedges the pipeline, which it used
to do permanently.

### Batching

A flush writes its batch as multi-row `INSERT`s, chunked to whatever the database
allows in bind parameters per statement (32,766 on SQLite, 65,535 on Postgres),
with all chunks committed in **one** transaction. So a batch is still
all-or-nothing: a failure part-way through leaves no `events_words` row pointing
at an event that was never written.

The chunking is what makes batch size a free parameter. `events_words` is the
binding table — three columns, and roughly sixteen index rows per event — so a
2000-event batch needs on the order of 96,000 parameters, past both limits.
Before chunking, a production-sized batch failed the flush outright with
`too many SQL variables`. Batch size is now bounded by memory and by how much
duplication you will tolerate across a crash, not by the database.

### The word cache

`EventIngestor` caches token → word id in memory to keep ingest off the `words`
table. It is pruned by TTL, not by size: once more than 100,000 words are cached,
the next flush drops entries not used within `cache_lifetime` seconds and nudges
that lifetime up or down to keep the cache near 100,000. The lifetime starts at
320 seconds. The `prune_words` job calls the same routine by hand. See [[Jobs]].

## Statistics

`Statistic` rows are append-only samples written by the ingestion pipeline and
charted on the dashboard. `type_id` selects the series and the numbers are baked
into existing rows, so a series can be added but never renumbered:

- `0` — lines processed per importer pass
- `1` — events/sec per flush
- `2` — log lines skipped as unprocessable, per importer pass
