Search is a **word-prefix index**, not a substring or full-text index. Knowing
that is the difference between "the search is broken" and "the search is doing
exactly what the index can do".

## How a query is executed

`Event.search(search_string, time_range, offset, limit)`:

1. Split `search_string` on whitespace and downcase it. Each token is a term.
2. For each term, find every `words.text` that **starts with** the term
   (`text like 'term%' escape '\'`). `%` and `_` in your term are escaped to
   literals, so `foo_bar` cannot match `fooXbar`.
3. Relationally divide: keep only events whose `events_words` rows cover **every**
   term. Counting distinct matching `word_id`s instead of distinct terms would
   break whenever one term is a prefix of another word on the same event — "test"
   also matches "testservice" — which silently hides events.
4. Page the result with `offset`/`limit`, ordered oldest-first.

An empty or whitespace-only query returns `[]`. A non-`Range` time argument raises
`ArgumentError` rather than binding as the string `'0'` and matching everything,
which is what it used to do.

## What this means in practice

| You search for | You get | You do not get |
|---|---|---|
| `sshd` | any word starting with `sshd` — `sshd:`, `sshd2` | a line containing `xsshd` |
| `fail` | `fail`, `failed` | `unfail`, `failure` if it is a separate word… it does match `failure` |
| `"connection refused"` (quoted) | events containing both `connection` and `refused`, in any order, as word prefixes | an exact phrase — there is no phrase matching |

Terms are ANDed. There is no OR, no NOT, and no proximity. To exclude, use
[[Displays|display filters]] for presentation or run two searches.

Word text is truncated at 255 characters on ingest (the column is a fixed-width
string), so very long tokens collide on the truncated form and are searched as one
word.

## Performance notes

- The time window is not optional. A search over all history is not something this
  index answers cheaply; `events_words` is partitioned by `generated` on Postgres,
  so a bounded window also prunes partitions.
- Each term's word set is resolved exactly once. It used to be resolved twice —
  once to restrict `events_words` and again inside `HAVING` — which made the
  planner scan `words` 2n times. Measured on 280k words / 6M `events_words` rows
  with a term matching 60k words: 534ms → 394ms for one term, 1386ms → 1067ms for
  three.
- The term → `word_id` lookup stays a subquery rather than joining `words` into
  the scan: joining forces `events_words` through the `generated` index and then
  re-filtering, a full scan of every join row in the window. Restricting on
  `word_id` lets Postgres use `index_events_words_on_word_id_and_generated_and_event_id`
  as a covering index.
- Prefix search was silently returning **nothing** on Postgres under an
  `en_US.UTF-8` collation, because `LIKE 'term%'` with a case-insensitive
  collation does not use the index the way the SQLite path did. Fixed, and the
  SQLite path now uses a bytewise comparison. This is exactly the class of bug a
  SQLite-only test suite cannot see, which is why CI has a Postgres job.

## Stored searches

A `Search` row is a saved search string plus its time window — a bookmark. The
query is still executed by `Event.search`; nothing is cached.
