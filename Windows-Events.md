DAD can ingest Windows Event Log events. They are collected by
[OpenWEC](https://github.com/cea-sec/openwec), a Windows Event Collector that
subscribes to hosts over WinRM (MS-WSMV) and writes what it receives to files.

This is **optional**. Nothing changes if you do not enable it: the base install is
still three units, and `dad-windows` does nothing until an OpenWEC input file
exists.

## How it fits the existing pipeline

Windows events are **converted into the record format the ingestor already
accepts**, rather than the ingestor being extended to understand Windows events.

```
Windows hosts ──WinRM──► OpenWEC ──► openwec.log ──┐
                                                   │ import_windows_events.rb
                                                   │  (dad-windows, every 10s)
                                                   ▼
syslog/UDP:514 ─► LogStaging ─► LogsToProcess ─► import_syslog.rb ─► PostgreSQL
```

That choice is deliberate. `EventIngestor.stage_event` already parses an RFC 3339
timestamp as a single token, so a converted Windows event is already a valid
staging record and needs **no importer changes at all**. Word indexing, batch
chunking, crash checkpointing and partition-aware id allocation then apply to
Windows events for free. A second, Windows-aware ingest path would have had to
reimplement every one of those and would then drift from the first.

The forwarder **enqueues; it does not import**. `dad-importer` owns claim,
checkpoint and batch. Running a second importer would race the first for the same
files. One queue, one importer.

## Setting it up

Point an OpenWEC subscription at its Files output driver:

```toml
[[subscription]]
name = "Security"

[subscription.output.files]
path = "/var/DAD/Logs/Windows"
file_name = "openwec.log"
format = "Json"
```

Then run the forwarder:

```bash
sudo mkdir -p -m 2775 /var/DAD/Logs/Windows
# writable by whichever user OpenWEC runs as, readable by www-data, which is
# what dad-windows runs under -- hence the group and the setgid bit.
sudo chown openwec:www-data /var/DAD/Logs/Windows
sudo install -m 0644 systemd/dad-windows.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now dad-windows
journalctl -u dad-windows -f
```

Under Docker Compose it sits behind a profile, because it needs an OpenWEC
installation the stack does not provide:

```bash
docker compose --profile windows up -d
```

| variable | default | meaning |
|---|---|---|
| `WINDOWS_INPUT` | `Logs/Windows/openwec.log` | the file OpenWEC writes |
| `WINDOWS_STAGING` | `Logs/WindowsStaging` | where converted lines are buffered |
| `WINDOWS_QUEUE` | `Logs/LogsToProcess` | the queue `dad-importer` polls |
| `WINDOWS_MAX_LINES` | `5000` | lines per queue file |
| `WINDOWS_POLL_INTERVAL` | `10` | seconds between input scans |

`dad-windows` uses `Wants=openwec.service`, not `Requires`: DAD should keep
running and wait if the collector is down, not be dragged down with it.

## Do not point OpenWEC at `Logs/LogStaging`

This is the one setup mistake that corrupts data **silently** instead of erroring.

`LogStaging` belongs to the Rust syslog collector, whose startup recovery moves
**every** file it finds there into `LogsToProcess`, on the stated assumption that
it is the only writer in that directory. If OpenWEC writes there, the collector
renames its in-progress file away mid-append, and the tail of one file ends up in
another.

So OpenWEC gets its own directory (`Logs/Windows`), and the forwarder buffers in a
second one (`Logs/WindowsStaging`). Staging has to be separate from the **queue**
too, for the same class of reason: `LogQueue.pending` globs `*` and excludes only
`.processing` and `.offset` names, so a partially written file sitting in the
queue directory would be claimed and read while still being appended to. The
forwarder writes to staging, `fsync`s, and only then renames into the queue — the
rename is what publishes the file.

## Formats and field mapping

Four OpenWEC output formats are handled, because which one you pick is a
deployment choice, not a code one: `Json`, `Nxlog`, `Raw` (the untouched Windows
XML) and `JsonRaw`. A record is identified by its framing rather than by guessing
the format — JSON records are one per line, a `Raw` record runs from `<Event` to
`</Event>`.

| DAD field | `Json` / `JsonRaw` | `Nxlog` | `Raw` XML |
|---|---|---|---|
| host (`System`) | `System.Computer` | `Host` / `Source` | `System/Computer` |
| timestamp (`generated`) | `System.TimeCreated` | `EventTime` | `System/TimeCreated` |
| service (`Service`) | `System.Provider.Name` | `SourceName` | `System/Provider Name` |
| body (`hunks`) | `EventData` as `key=value` | `Event` as `key=value` | `EventData` as `key=value` |

`EventID`, `Channel`, `Level`, `EventRecordID`, `Keywords`, `Task`, `Opcode` and
the provider name are emitted as explicit fields, and `EventData` values follow as
`data_<name>=<value>`.

Field **keys** are downcased in every format, so the same event arriving as `Json`
versus `Nxlog` does not display under two different spellings. Field **values**
keep their case, because a username is data. Note this affects only `hunks` in the
UI and in exports — the word index downcases regardless, so search behaviour is
the same either way. See [[Search]] for what that index can and cannot do.

Because search is prefix matching, fields are emitted as `eventid=4688` rather
than `eventid:4688`. `=` is replaced by a space when the word index is built, so
both halves stay searchable; with a colon, `4688` could never match inside
`eventid:4688`.

Timestamps are normalised to RFC 3339 with a literal `Z`. Windows emits 7–9
fractional digits and OpenWEC emits a UTC offset; both parse, but only the `Z`
form survives the ingestor's sanitiser intact — a `+` becomes a space, which
would split the timestamp across two tokens and shift the service name off its
position in the line.

## One record is not one line

A rendered Windows event message (`RenderingInfo/Message`) can contain literal
newlines: a service-stopped event embeds the service's dependency list, a
process-creation event can embed a long command line. OpenWEC's Files driver
appends exactly one newline per record, which holds for `Json`, `Nxlog` and
`JsonRaw` but **not** for `Raw`.

So the forwarder cannot assume one line per record. It reads in byte chunks and
splits on record boundaries, tracking a byte offset that advances only past
records it has actually yielded. A record that has not finished arriving is left
in the buffer and resumed on the next pass; a record that never terminates is
dropped at a size ceiling rather than growing the buffer forever. One 4688 event
arrives as one row, not a dozen partial ones — and partial ones would be
indistinguishable from real data once they were in the database.

The resume offset is written **after** the converted lines are flushed, which
makes this path at-least-once, matching the importer's guarantee (see
[[Architecture]] § Ingest guarantees). The reverse ordering would lose events
instead of duplicating them.

## Checking it works

```sql
select s.address, e.generated, e.hunks
from events e join systems s on s.id = e.system_id
where e.hunks like '%eventid=4688%' limit 5;
```

If events are missing, work through the chain in order:

| symptom | cause |
|---|---|
| `journalctl -u dad-windows` shows `no input at ...` | wrong `WINDOWS_INPUT`, or OpenWEC is not writing |
| `skipped N unconvertible record(s)` | the records do not parse in any of the four supported formats — usually a subscription writing a format or framing the driver config does not match |
| a file left in `Logs/WindowsStaging` | the forwarder is not flushing |
| a file left in `Logs/LogsToProcess` | `dad-importer` is not running |

## Limits worth knowing

- **The test fixtures are hand-authored.** They are transcribed from OpenWEC's
  format documentation, not captured from a live Windows Event Collector — OpenWEC
  ships no event fixtures. They are a *format* contract, not a byte-exact upstream
  capture. If OpenWEC changes its output, re-derive them from a real collector.
- **Windows events land in the same `events` table** and inherit the same
  retention and partitioning as syslog (see [[Retention and Archives]]). There is
  no separate retention policy for them.
- **`Service` is populated from the Windows provider name**, which is a different
  vocabulary from the daemon names syslog produces. Anything you filter on
  `Service` needs to account for both.
