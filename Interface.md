Screenshots of the web UI as it runs today (Rails 8.1.4.1, 2026). They were taken
against a seeded demonstration dataset, so the hosts, users, and event text are
**fabricated** — the layout, controls, and column sets are real.

## Logging in

![Log on](https://raw.githubusercontent.com/wiki/dhoelzer/DAD/images/login.png)

`/users/logon` posts to `/users/do_logon`. A successful logon mints a `Session`
row and sets a plain `sessionID` cookie — sessions are database rows looked up by
token, not signed cookies. See [[Access Control]] for the consequences, the
5-attempt lockout, and how rights are granted.

## The nav bar

The bar is ordered, not alphabetical. It used to be `$_models.sort`, so tab order
was alphabetical by class name and each label was the class name itself — which put
Event fourth and Search ninth, and rendered `ActiveDirectoryConnection` and
`WindowsTarget` in full at 120px each.

Order and labels now live in `ApplicationHelper::NAV_PRIMARY` and `NAV_LABELS`:

| position | tab | controller |
|---|---|---|
| 1 | `Event` | `/events` — also the app root, so the default landing view |
| 2 | `Search` | `/searches` |
| 3 | `System` | `/systems` |
| 4 | `Service` | `/services` |
| 5 | `Windows` | dropdown, not a link |

Everything the user can see that is not one of those four, and not in the dropdown,
follows in `$_models` order. Which models appear at all is still each model's
`hidden?` decision — see [[Access Control]].

### The Windows dropdown

`ActiveDirectoryConnection` and `WindowsTarget` are grouped under a `Windows` tab
because they are setup screens — configure the directory, review the polled hosts —
rather than views anyone lives in. Their labels are shortened to `AD` and
`Windows`.

The group is a `<details>`/`<summary>` pair, not a JavaScript handler. The nav bar
has never needed JavaScript, and `test/system/` runs rack-test, which executes none;
a script-driven menu would be untestable here and would break outright where JS is
unavailable. The group `<summary>` is not a link — it opens the panel and navigates
nowhere.

Because the panel is closed by default, its links are in the DOM but hidden. Tests
that assert them must pass `visible: :all`, and must read the label from
`node.native.text`: `Capybara::RackTest::Node#text` returns `""` for a node it
considers invisible. `SystemTest#nav_links` does both, so the generic
"every nav tab links to a page that renders" test covers the dropdown entries too.

The group's own `<li>` carries `group-active` / `group-inactive` rather than
`active`. The bar guarantees exactly one `li.active` per page; marking both the
group and its open child active would render two and make the highlight ambiguous.

### Highlighting the current tab

`is_active` compares `params[:controller]` against `model.tableize`. The old layout
used `model.pluralize.downcase`, which yields `windowstargets` and
`activedirectoryconnections` where the real controller paths are `windows_targets`
and `active_directory_connections` — so those two tabs never received
`class="active"`, and the highlight silently lied on every Windows screen.

## The dashboard

`/` is the live feed plus the throughput charts. The feed is refreshed by
`GET /events.js` (`app/views/events/index.js.erb`), which re-renders the feed and
re-schedules its own next poll; the feed size is self-tuned by `Event.recent_events`
and that path **must not write** — a page being looked at used to issue an `UPDATE`
per poll per viewer. (`EventsController#recent` still exists but no route reaches
it: `config/routes.rb` declares `events` as `index` plus `collection { get :search }`,
and there is no `recent.js.erb`.)

![Dashboard](https://raw.githubusercontent.com/wiki/dhoelzer/DAD/images/dashboard.png)

Seven charts render, drawn by `app/views/events/index.js.erb` and refreshed every
60 seconds:

| chart | kind | shows |
|---|---|---|
| `7_days_chart`, `1_day_chart`, `1_hour_chart` | gauge | total events over that window, against a mean and standard-deviation band derived from the hourly series |
| `systems_chart`, `services_chart` | pie | events in the last 24 hours grouped by system and by service |
| `logging_rate` | longitudinal | events per hour over 7 days |
| `insert_rate` | longitudinal | inserts per second over 24 hours |

Both pies are solid (no hole), so neither has a centre label. If one ever shows the
word `undefined` in the middle, the gauge plugin is drawing on it — see
[[Development]].

`draw_graph` — which is what renders `systems_chart` and `services_chart` — draws a
**pie**, not a bar. The name predates the Chart.js rewrite and is kept because the
`.js.erb` templates call these five `draw_*` helpers positionally; see
[[Development]].

**There is no disk utilization chart.** An eighth `draw_diskspace_graph` call sits
commented out in that same file — `bec738c` ("Hiding disk gauge", 2015-02-28),
with the note *"Removed for now. There is a configured alert for this."* Disk usage
is reported by the `disk_utilization` job and controlled by the archive floor under
Preferences; see [[Retention and Archives]]. The job's reading goes to the
scheduler log — `journalctl -u dad-scheduler` — not to the Jobs screens.

### How the dashboard stays live

The refresh is a client-side poll: `app/assets/javascripts/events.js` fires the
first `GET /events.js`, and the bottom of `app/views/events/index.js.erb` schedules
the next one 60 seconds later. So the charts, the feed and the "Monitoring N
systems…" line are all written by that script — with JavaScript disabled, the
dashboard is its empty shell of `div`s.

The poll used to carry `complete: $.ajax()`, which **calls** `$.ajax()` with no
options while the options object is being built. jQuery then used
`ajaxSettings.url` — the current page — so every poll fired a *second* request that
re-rendered `/events` as HTML, and the `complete:` handler never ran at all, because
jQuery drops any callback that is not a function. That is fixed; see
[[What Changed Since 2016]].

### On a phone

The layout declares `width=device-width`, and below 768px the nav bar lets its tabs
wrap into three columns and the alert queue stops being a fixed-width table. Before
this the bar was one unbreakable row of 120px tabs inside `overflow: hidden`, so on a
phone most admin tabs were clipped and unreachable. There is deliberately no
hamburger menu: that would need JavaScript the app does not have.

The Windows panel drops out of absolute positioning at that breakpoint and returns
to normal flow under its group, because the bar now wraps and an absolutely
positioned panel would land under the wrong row. See [[Development]].

## Search

![Search results](https://raw.githubusercontent.com/wiki/dhoelzer/DAD/images/search-results.png)

The search bar, timeframe, and result limit sit above the feed; results replace
the feed in place. Search is a **word-prefix index**, so `failure` finds
`failures` but never `fail`. Read [[Search]] before concluding a search missed
something.

Leaving **Timeframe Search** unticked searches the relative window from the
*Timeframe* dropdown. Ticking it searches the absolute start/end range instead. If
those date fields cannot be read, the result line says so rather than quietly
answering a different question.

> This toggle was broken until recently: the checkbox always submitted
> `timesearch_enabled[enabled]=0` when unticked and the controller branched on the
> *presence* of that key, so every search from the form took the absolute-date
> branch with a now→now window and reported `0 events match`. Fixed in
> `7e0f435` (RECOMMENDATIONS §2.3). The screenshot above predates the fix and was
> taken by ticking the box.

## Jobs

![Jobs](https://raw.githubusercontent.com/wiki/dhoelzer/DAD/images/jobs.png)

![New job](https://raw.githubusercontent.com/wiki/dhoelzer/DAD/images/job-new.png)

Creating a job means picking one of the registered `JobHandler::HANDLERS` names
from a dropdown — the form stores no code. See [[Jobs]].

## Paginated lists

Most management index screens are paginated at **25 rows per page**
(`PaginationHelper::PAGE_SIZE`); `?page=N` selects one, and the line under the
table reads `Page 2 of 3 (64 total)`. Not every screen: `systems` lists the hosts
seen in the last 24 hours with no paging, `services` lists all of them, `words`
shows a fixed 20, and `alerts`, `events` and `polling_priorities` are unpaged too.

![Sessions, page 1 of 2](https://raw.githubusercontent.com/wiki/dhoelzer/DAD/images/sessions-paginated.png)

![Statistics, page 1 of 6](https://raw.githubusercontent.com/wiki/dhoelzer/DAD/images/statistics-paginated.png)

These screens used to assign a bare `Model.all` and render the whole table. Two of
them grow without bound — `sessions` through ordinary logins, and `statistics`, an
append-only series written by the ingestion pipeline — so they eventually stopped
rendering at all. `ApplicationController#paginate` plus the `pagination_nav`
helper replaced it on twelve at once -- users, sessions, jobs, roles, rights,
preferences, comments, exclusions, searches, displays, hunks, statistics -- and
the two newer screens inherited it: Windows targets with the WinRM polling work,
Active Directory connections with the host import. `systems` is the management
screen that was deliberately left unpaged.

`?page` is clamped at both ends: a non-numeric or non-positive value falls back to
page 1, and a page past the last one is pulled back to it rather than rendering an
empty table. Pagination is hand-rolled rather than a gem — the app pins sprockets
3 and jquery-rails for asset-pipeline reasons, and a dependency is not worth
adding to page a table.

## Users, roles, and rights

Rights are granted to roles, and roles to users. There is no per-user right.

![Users](https://raw.githubusercontent.com/wiki/dhoelzer/DAD/images/users.png)

![Roles](https://raw.githubusercontent.com/wiki/dhoelzer/DAD/images/roles.png)

![Rights held by a role](https://raw.githubusercontent.com/wiki/dhoelzer/DAD/images/role-rights.png)

![Roles held by a user](https://raw.githubusercontent.com/wiki/dhoelzer/DAD/images/user-roles.png)

![The right catalogue](https://raw.githubusercontent.com/wiki/dhoelzer/DAD/images/rights.png)

![Active sessions](https://raw.githubusercontent.com/wiki/dhoelzer/DAD/images/sessions.png)

`Admin` unlocks everything, including these screens. A controller absent from
`ApplicationController::CONTROLLER_RIGHTS` is unreachable to everyone. Details in
[[Access Control]].

## Preferences, including the disk floor

![Preferences](https://raw.githubusercontent.com/wiki/dhoelzer/DAD/images/preferences.png)

`archiveFreeSpacePercent` is the floor that lets DAD prune event archives when the
archive partition fills. It is **off unless an admin sets it** (nil or 0 means
off), it is clamped to 0..100 on write, and pruning is unrecoverable — an archive
is usually the only copy of a month the database already dropped. See
[[Retention and Archives]].

## Alerts

![Alerts](https://raw.githubusercontent.com/wiki/dhoelzer/DAD/images/alerts.png)

Alerts carry a criticality, an optional system and service, and the events that
triggered them. Acknowledging is per-alert or all-at-once. See
[[Statistical Alerting]].

## Displays, exclusions, and stored searches

![Displays](https://raw.githubusercontent.com/wiki/dhoelzer/DAD/images/displays.png)

A Display reformats matching lines using a small directive language that is
parsed, never evaluated. See [[Displays]].

![Exclusions](https://raw.githubusercontent.com/wiki/dhoelzer/DAD/images/exclusions.png)

Exclusions only affect the live dashboard feed, not search. See [[Exclusions]].

![Stored searches](https://raw.githubusercontent.com/wiki/dhoelzer/DAD/images/saved-searches.png)

A stored search is a bookmark — a search string plus a time window. Nothing is
cached. See [[Search]].

## Systems

![Systems](https://raw.githubusercontent.com/wiki/dhoelzer/DAD/images/systems.png)

Systems are associated to incoming lines by `System` association rules, and drive
the per-host statistics behind the alerting recipes.

## Windows targets

A `WindowsTarget` is a host DAD polls for Windows Event Log records over WinRM. The
index shows the host, its priority band, the channels it reads, whether polling is
enabled, when it is next due, and the status of its last poll — which is where a
credential or channel-permission problem becomes visible. See [[Windows Events]].

The row is deliberately not a `System`. A `System` is derived from an incoming
line and describes a source of events; a `WindowsTarget` is outbound configuration
holding a credential and naming a host this server connects to. They are different
kinds of record with different rights attached.

The show page is where the adaptive scheduling becomes legible: the band's floor
and ceiling, the interval currently in force, the next interval, the smoothed
events/second driving it, and the last poll's event count. That is what makes it
possible to answer "why was this host not polled for 20 minutes" without reading
code.

Two things the forms do that are easy to miss:

- The **password field is always blank on edit**, and submitting it blank leaves
  the stored credential alone. The credential is encrypted at rest and is never
  rendered back to a browser, so there is nothing to pre-fill.
- **Polling on demand** ("poll now") runs a poll inline rather than queueing one,
  so the result comes back in the page. It is the fast way to check that
  credentials and channel selection work without waiting for a scheduled cycle.

`PollingPriority` bands are listed from the Windows targets screen. A Viewer can
read both; only an Admin can change either. See [[Access Control]].

## Active Directory connections and imports

Admin-only, including reading them. See [[Access Control]].

An `ActiveDirectoryConnection` is a directory DAD can query for the Windows hosts
it should poll: host, port, bind DN and password, search base, and the priority
band, channels and WinRM credential applied to whatever it finds. The index lists
each connection with its `host:port`, whether a polling credential is stored, and
the last query status. The show page spells the port out — `dc01…:636 (LDAPS)`
versus `(StartTLS on port 389)` — rather than leaving the number to be interpreted,
and warns in place when no polling credential is stored, because a connection
without one imports hosts that can never poll.

The import screen is deliberately two pages. The first picks a directory and
whether to look at workstations, servers, or both. The second is the review page:
one row per machine the directory returned that is not already a target, with its
operating system, its class, and a **domain controller** marker. Ordinary hosts
arrive pre-checked; hosts whose operating system DAD cannot recognise as Windows
arrive **unchecked**, so importing one is something you opt into rather than
something that happens because you clicked a submit button.

Already-present hosts are listed for context but never rendered as a checkbox, so
the form cannot offer to add a machine twice.

Two things the screens do that are easy to miss:

- Both password fields are **always blank on edit**, and submitting them blank
  leaves the stored credential alone — same convention as the Windows target form.
- After an import, the Windows targets screen reports what was added, what was
  skipped, and how many addresses were **ignored because the query never returned
  them**. That is the visible half of a boundary enforced server-side; see
  [[Active Directory Import]].

Import history hangs off the connection's show page rather than having a nav tab of
its own. See [[Access Control]] for why.
