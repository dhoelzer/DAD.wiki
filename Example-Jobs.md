**These pages are a recipe archive, not instructions.** They were written in 2015,
when DAD let you type Ruby into the Jobs form and `scheduler.rb` ran it. That
design was removed: a Job now selects an operation from a fixed, code-defined
registry, and no user-authored code is stored or executed anywhere. See [[Jobs]]
for what replaced it and [[What Changed Since 2016]] for the full mapping.

What is still useful about them is the **shape of the analysis** — search a window,
group by user or host, compare a count against a baseline, raise an alert with the
matching events attached. That shape ports directly into a `JobHandler` entry.

## The recurring shape

```ruby
# 1. search a window. Note the Range: the 2015 recipes passed a bare Time,
#    which now raises ArgumentError rather than matching everything.
window = 1.hour.ago..Time.now
relevant = Event.search("qmgr from", window, 0, 1_000_000)

# 2. group by whatever you care about
counts = Hash.new
relevant.each do |event|
  key = event.hunks.split(' ')[19]      # the sender's address
  counts[key] = (counts[key].nil? ? 1 : counts[key] + 1)
end

# 3. threshold, and scale severity with the amount
counts.each do |who, n|
  next unless n > 10
  criticality = (n < 15 ? 1 : n < 20 ? 2 : n < 25 ? 4 : 5)
  matching = Event.search("qmgr from #{who}", window, 0, 1_000_000)
  Alert.genericAlert(system_id: matching.first.system_id,
                     description: "#{who} sent #{n} emails in the last hour.",
                     short_description: "Outbound email: #{who}",
                     criticality: criticality,
                     events: matching)
end
```

Two things changed since these recipes were written:

- **Use `event.hunks`, not `event.inspect.to_s`.** `Event#inspect` is a debug
  format (`host|generated|line`) and its field positions are not a stable
  interface. `hunks` is the original, unmodified log line.
- **Positional `split(' ')[N]` is fragile.** The 2016 change to full-fidelity
  storage means mixed case and extra characters. Prefer a regex with named
  captures, as [[sudo activity]] started to do.

## The API surface these recipes use

| call | status today |
|---|---|
| `Event.search(terms, time_range, offset, limit)` | current; `time_range` must be a `Range` of `Time` or it raises |
| `Alert.genericAlert(system_id:, criticality:, description:, short_description:, events:)` | current |
| `Alert.hostUnreachable(system)` | exists, but nothing in the app calls it — see [[What Changed Since 2016]] |
| `System.where(monitor: true)` | the column exists; no application code reads it |
| `System#events_since`, `#hourly_stats`, `#events_per_hour` | current |
| `Event.diskUtilization` | current, and now reports the **archive partition**, not `/`; returns `nil` when it cannot measure |
| `Math.mean` / `variance` / `standard_deviation` | **removed** — use `Stats.mean` etc. in `app/models/stats.rb` |

## The recipes

[[Hosts Up]] · [[sudo activity]] · [[Statistical Alerting]] ·
[[DAD Disk Space Warnings]] · [[Responding to Custom Events from Remote Systems]] ·
[[Alerting based on User Activity in a Web Application]] ·
[[Alerting based on Email Activity]] ·
[[Alerting based on Possible Outbound Spamming]]
