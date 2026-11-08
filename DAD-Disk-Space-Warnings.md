> **[Historical, 2015](What-Changed-Since-2016).** This recipe was written when a
> Job held arbitrary Ruby that the scheduler evaluated. DAD no longer accepts
> user-authored code in a Job - the logic now belongs in a `JobHandler::HANDLERS`
> entry. The model APIs it calls are still current, but read
> [[What Changed Since 2016]] and [[Jobs]] before trying to use it.

DAD exposes a function to check on the status of the drive that DAD itself is stored
on. Using this we can very easily generate an alert. Since a disk space alert isn't
based on any actual events, there's no need to populate the Events array in the
genericAlert API:

    used = Event.diskUtilization
    if used > 98 then
      Alert.genericAlert(criticality: 5, description: "The log server is running out of disk space!  Utilization is currently #{used}%", short_description: "Disk space warning")
    end

## What changed since this was written

`Event.diskUtilization` still exists, but two things in that snippet are now wrong.

**It measures the archive partition, not "the drive DAD is stored on".** The old
version grepped `df -m` for `/`, which reported the wrong filesystem whenever
`DAD_OFFLINE_STORAGE_DIR` sits on its own mount — the exact partition retention can
fill. It now takes an optional path and defaults to the archive directory:

```ruby
Event.diskUtilization(dir = EventPartitionBackup.storage_dir)  # => Integer percent, or nil
```

**It returns `nil`, not `0`, when the filesystem cannot be measured.** The old
`split(...)[4].to_i` turned a missed `df` grep into "0% used", which read as an
*empty* disk to an operator — the opposite of the truth, and dangerous if anything
ever acted on it. So `used > 98` above now raises `NoMethodError` on `nil` rather
than quietly reporting an empty disk. Handle the missing reading:

```ruby
used = Event.diskUtilization
if used.nil?
  Alert.genericAlert(criticality: 5,
    description: "Cannot measure the archive partition: #{EventPartitionBackup.storage_dir}",
    short_description: "Disk utilization unknown")
elsif used > 98
  Alert.genericAlert(criticality: 5,
    description: "The archive partition is running out of space! Utilization is currently #{used}% of #{EventPartitionBackup.storage_dir}",
    short_description: "Disk space warning")
end
```

A missing reading must never be reported as `0%`.

## You probably do not need this recipe

DAD ships the equivalent check built in. The `disk_utilization` handler in
`JobHandler::HANDLERS` reports usage of the partition holding the archives, names
the directory it measured, and prints `disk utilization unknown` when it cannot
measure it. Create the Job from the Jobs form — no code required. See [[Jobs]].

Note where its output lands: `scheduler.rb` logs the handler's return value

```ruby
Rails.logger.info "job #{job.name} -> #{JobHandler.perform(job.script)}"
```

so the reading goes to the scheduler's log (the journal under systemd), **not** to
the Jobs screens. The Jobs show page lists name, operation, owner, last/next run
and frequency — it does not display handler output. Read it with
`journalctl -u dad-scheduler`.

![Jobs](https://raw.githubusercontent.com/wiki/dhoelzer/DAD/images/jobs.png)

The thing that actually prevents running out of space is the archive free-space
floor, `preferences.archiveFreeSpacePercent` (Admin-only, clamped to 0..100, nil or
0 means pruning is off). When the floor is set, `maintain_event_partitions` prunes
the oldest archives to keep the partition above it, and raises a Critical alert once
if the floor cannot be met even with every archive deleted. See
[[Retention and Archives]].

![Preferences: the archive free-space floor](https://raw.githubusercontent.com/wiki/dhoelzer/DAD/images/preferences.png)

## There is no disk gauge on the dashboard

A `draw_diskspace_graph("diskutilization", …)` call exists in
`app/views/events/index.js.erb`, commented out since `bec738c` ("Hiding disk
gauge", 2015-02-28) with the note *"Removed for now. There is a configured alert
for this."* That sentence refers to exactly this recipe. The job output and the
Preferences floor are the live surfaces; see [[Interface]].
