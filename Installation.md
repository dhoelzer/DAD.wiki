## Requirements

- Ruby **3.3.8** (`.ruby-version`)
- Rails **8.1** (installed via Bundler; Bundler 2.6.7 per `Gemfile.lock`)
- **PostgreSQL** for production. Development and test can use SQLite, in which
  case the test suite needs no database server.
- Apache + Phusion Passenger for the web UI (what `provision.sh` configures).
- **Rust** (`rustc` + `cargo`) to build the syslog collector. It is a
  zero-dependency crate, so the distro packages are enough; `provision.sh`
  installs them and builds the collector into `/usr/local/bin`. The Docker image
  needs nothing from you — it builds the collector in its own stage.
- **Docker + Compose**, if you want the whole stack or the test suite against
  PostgreSQL without installing any of the above. See [[Development]].

## The quick way (Vagrant)

```bash
vagrant up
```

`provision.sh` installs the packages, generates secrets, configures Apache +
Passenger, migrates, seeds, installs the three systemd units, and starts
everything. It is safe to re-run. The box is then reachable at `192.168.155.15`
(self-signed certificate), with the admin username and password printed at the end
of provisioning and stored in `/etc/DAD/environment`.

## The Docker way

For development and testing — the app in its own containers, PostgreSQL in a
separate one:

```bash
docker compose up --build
```

Browse to <http://localhost:3000> and sign in as `admin` / `dad_dev_password`.
A one-shot `migrate` service builds the PostgreSQL schema from `db/migrate` on an
empty database and seeds the roles, rights and admin user; on later starts it runs
plain `db:migrate` and leaves your data alone.

```bash
docker compose logs -f importer    # the ingest daemon
docker compose exec db psql -U dad dad_development
docker compose down -v             # discard the database too
```

This is the **development and test path**. Production still deploys through
`provision.sh` + systemd + Apache/Passenger, described below, because that is what
serves the app over TLS with the three units under `systemd/`. The container split
mirrors those units one-for-one — `db`, `migrate`, `web`, `importer`, `scheduler`,
`syslog` — so the topology is the same one production runs.

Gotchas and the reasoning behind each choice are on [[Development]].

## The manual way

```bash
bundle install

# development / test use SQLite and need no configuration
bundle exec rake db:migrate
bundle exec rake test

# production
export SECRET_KEY_BASE=$(openssl rand -hex 64)
export DAD_DB_USER=... DAD_DB_PASSWORD=... DAD_DB_NAME=events_prod DAD_DB_HOST=127.0.0.1
export DAD_ADMIN_PASSWORD=$(openssl rand -hex 12)
bundle exec rake db:migrate RAILS_ENV=production
bundle exec rake db:seed RAILS_ENV=production
bundle exec rake assets:precompile RAILS_ENV=production
```

`db:seed` is idempotent — it creates the five rights, the two roles, and the admin
user, and re-running it changes nothing. It deliberately does **not** reset an
admin password that has been changed since. It also seeds the two maintenance jobs
described on [[Jobs]].

## Environment variables

Set **either** `DATABASE_URL` **or** the individual `DAD_DB_*` variables. If
`DATABASE_URL` is set, Rails uses it and the `DAD_DB_*` variables are ignored for
the connection.

| variable | required | used by | notes |
|---|---|---|---|
| `SECRET_KEY_BASE` | **yes** (production) | Rails | Signs the Rails `cookie_store` session, which carries only the CSRF token and flash — **not** login state, which is a `sessions` table row. Without it Rails refuses to boot. See [[Access Control]]. |
| `DATABASE_URL` | one of these two | Rails / `config/database.yml` | e.g. `postgres://rails:pw@127.0.0.1/events_prod`. Takes precedence when set. |
| `DAD_DB_USER` / `DAD_DB_PASSWORD` / `DAD_DB_NAME` / `DAD_DB_HOST` | ↑ | `config/database.yml` | Used only when `DATABASE_URL` is unset. `DAD_DB_NAME` defaults to `events_prod`, `DAD_DB_HOST` to `127.0.0.1`. |
| `DAD_ADMIN_USER` | no | `db/seeds.rb` | Defaults to `admin`. |
| `DAD_ADMIN_PASSWORD` | **yes** to seed | `db/seeds.rb` | Seeding raises rather than creating a well-known default account. |
| `DAD_EVENT_RETENTION_DAYS` | no | `EventPartitioning` | Postgres only. Days of event history retention keeps. **Default 365.** `0` or negative keeps every partition. A floor, not an exact age. |
| `DAD_OFFLINE_STORAGE_DIR` | no | `EventPartitionBackup` | Where a month's CSV archive is written before its partition is dropped. Default `offline_storage` under the app root; `provision.sh` sets `/var/DAD/offline_storage`. |
| `DAD_SYSLOG_DEBUG` | no | `syslog_collector` | Echoes every received message to the journal. Set in a drop-in when you need to confirm the collector is receiving anything. |
| `DAD_SYSLOG_PORT` | no | `syslog_collector` | UDP port to bind. Default **514**, which is privileged and needs `CAP_NET_BIND_SERVICE` (the unit grants it). Raising it is how the test suite runs the collector without root. |
| `DAD_SYSLOG_STAGING` / `DAD_SYSLOG_PROCESSING` | no | `syslog_collector` | Where it writes and where it rotates into. Defaults are the production paths, `/var/DAD/Logs/LogStaging` and `/var/DAD/Logs/LogsToProcess`. **Only override these in a test environment**: `import_syslog.rb` reads `Logs/LogsToProcess` relative to its own working directory, so pointing the collector elsewhere silently disconnects the pipeline. |
| `DAD_SYSLOG_ROTATE_SECS` | no | `syslog_collector` | Rotation interval. Default **60**. Shortened only by the integration tests; there is no reason to change it in production. |

## Where the secrets live

`provision.sh` generates the passwords and signing key once and writes them to two
root-owned files, mode `0600`, never committed:

- `/etc/DAD/environment` — shell form (`export KEY=value`)
- `/etc/DAD/environment.d/dad.conf` — systemd form (`KEY=value`), read by the
  three units' `EnvironmentFile`

They are separate because **systemd has no shell**. Pointing `EnvironmentFile` at
the `export`-style file makes systemd parse the literal string
`export SECRET_KEY_BASE` as a variable name, so every value arrives empty and
Rails boots with a nil `secret_key_base`. If you add a variable, add it to both.

Re-running `provision.sh` reuses existing values, so re-provisioning does not
invalidate sessions or rotate the database password out from under the app.

## Rotating the signing key

`provision.sh` only generates secrets on first run, so use the separate script on
a host that is already provisioned:

```bash
sudo bin/rotate_secret_key_base
```

It writes a new key into both env files (keeping every other value), restarts
apache2 and the three `dad-*` services so Passenger stops holding the old value,
and leaves the previous env file at `/etc/DAD/environment.pre-rotation.<UTC>`.

Rotating does **not** log anyone out — sessions are rows in the `sessions` table,
not payloads signed with the key. See [[Access Control]].

## Upgrading from a pre-2026 install

Two things happen on migrate that an operator should know about:

- Migration `20261016000001` converts `events` and `events_words` to
  month-partitioned tables (Postgres only).
- Migration `20261014000001` clears `script` and `next_run` on every Job row,
  because scripts written for the old `eval` design cannot run. Re-create any job
  you still want by choosing a registered handler. See [[Jobs]].

If a `CONCURRENTLY` index build was ever interrupted, Postgres may be left with an
`INVALID` index that `index_exists?` still reports as healthy, which wedges
`db:migrate`. Check with:

```sql
select c.relname from pg_class c join pg_index i on i.indexrelid = c.oid where not i.indisvalid;
```
