---

title: Scaling Leaderboards Without a Bigger Database
published: 2026-08-26
updated: 2026-08-26
description: 'What one ORDER BY really costs, and the ladder that fixes it: covering indexes, materialized views, and Redis sorted sets'
tags: [Database,Scalability,Performance]
image: "../../assets/images/post-covers/scaling-leaderboards-without-a-bigger-database.png"
category: 'Database'
draft: false
---

> Cover image source: [civitai.com](https://civitai.com/images/40995356)

_What one `ORDER BY` really costs, and the ladder that fixes it: covering indexes, materialized views, and Redis sorted sets._

# The page that arrives at 3 AM

The alert always has the same shape. The leaderboard endpoint starts timing out, and when you look at `pg_stat_activity` on the primary, the same query is stacked dozens deep:

`SELECT user_id, score FROM scores ORDER BY score DESC LIMIT 100`

Each copy is reading the whole table to hand back 100 rows, and each one holds a connection while it works. The database that was comfortably handling orders and logins an hour ago is now a sorting service.

This is the standard leaderboard failure, and it is not a Postgres bug. It is a workload mismatch and a ranking query that wants to touch every row, sitting on a database built to touch as few rows as possible. The traffic itself splits into two reads at different volumes. The top of the board, requested on every menu screen, and a player's own position, requested after every match. That split is exactly how [Encore's leaderboard guide](https://encore.dev/articles/gaming-leaderboard-backend) frames the design problem. The fix is not a bigger database either. It is a ladder, and you climb it one rung at a time and make the query cheap inside Postgres first, precompute what you can, then move the hot ranking work to a structure built for it. Every plan and timing quoted below was measured for this article on a local PostgreSQL 19 container (12-core host, all defaults, `work_mem` at its standard 4 MB per the [resource configuration docs](https://www.postgresql.org/docs/current/runtime-config-resource.html)) with 1M and then 10M rows of uniformly random scores.

# What the naive query actually does

The obvious implementation is a table and a sort:

```sql
CREATE TABLE scores (
    user_id    BIGINT PRIMARY KEY,
    score      BIGINT NOT NULL,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

SELECT user_id, score FROM scores ORDER BY score DESC LIMIT 100;
```

The usual guess about why this hurts is "the sort spills to disk." That part is wrong, and it matters, because the real problem is worse. With `LIMIT 100`, Postgres never sorts the table. It scans it, keeps the 100 best rows in a small heap, and throws the rest away. Here is the actual plan at 1M rows:

```text
Limit  (actual time=29.047..31.547 rows=100)
  Buffers: shared hit=6444
  ->  Gather Merge  (Workers Launched: 2)
        ->  Sort  (Sort Key: score DESC)
              Sort Method: top-N heapsort  Memory: 31kB
              ->  Parallel Seq Scan on scores  (rows=333333 loops=3)
                    Buffers: shared hit=6370
Execution Time: 31.570 ms
```

Thirty one kilobytes of sort memory, no disk spill, and the query still took 31.6 ms. The cost is the scan and to find the top 100, Postgres read all 6,444 pages of the table. `EXPLAIN (ANALYZE, BUFFERS)` shows buffer traffic directly, which is why it is the first tool to reach for ([PostgreSQL EXPLAIN docs](https://www.postgresql.org/docs/current/sql-explain.html)).

At 10M rows the same plan reads about 63,700 pages (11,561 from cache, 52,208 from disk) and takes 273 ms. The input grew tenfold and the query time grew tenfold with it, while the answer stayed 100 rows.

That linearity is what turns a slow query into an outage. A leaderboard is read constantly, so every request re-reads a table that barely changed since the last request, and the pages it drags in evict the hot transactional data your other queries actually need. Meanwhile each request parks on a connection for its full duration. The naive query at 10M rows ties up a connection for a quarter second; a few hundred concurrent board viewers will consume connection slots faster than the pool refills, and then ordinary writes are queuing behind board reads.

# One index line fixes the top of the board

Before reaching for another database, fix the query. A covering index:

```sql
CREATE INDEX idx_scores_covering ON scores (score DESC) INCLUDE (user_id);
```

B-tree indexes store entries already ordered by their key columns, so a query asking for `ORDER BY score DESC` can walk the index from one end instead of sorting anything. The [PostgreSQL docs on indexes and ORDER BY](https://www.postgresql.org/docs/current/indexes-ordering.html) call out exactly the case a leaderboard needs: with `ORDER BY` combined with `LIMIT n`, "the first n rows can be retrieved directly, without scanning the remainder at all." Postgres reads 100 entries from the end of the index and stops.

The `INCLUDE (user_id)` clause is the second half of the trick. It stores `user_id` in the index leaves even though it is not a sort key, so the query finds every column it needs inside the index. That upgrades the plan to an index-only scan ([docs, 11.9](https://www.postgresql.org/docs/current/indexes-index-only-scans.html)): no visit to the table at all. Measured on the same 1M-row table:

```text
Limit  (actual time=0.039..0.045 rows=100)
  Buffers: shared hit=1 read=3
  ->  Index Only Scan using idx_scores_covering on scores
        Heap Fetches: 0
        Buffers: shared hit=1 read=3
Execution Time: 0.053 ms
```

0.053 ms and four buffer touches, against 31.6 ms and 6,444. At 10M rows the indexed plan is 0.046 ms on 27 pages. The read stopped scaling with the table, which is the whole difference between a board that degrades as you grow and one that does not. The measured gap at 10M rows is roughly 6,000x.

One honest caveat. Index-only scans depend on the visibility map, which VACUUM maintains; on a table taking constant small updates, `Heap Fetches` creeps up and the plan includes some heap visits again. It stays cheap, just not literally zero.

## The query indexes don't fix: where am I

Top-100 is half a leaderboard. The other half is every player asking for their own position, and in SQL the natural answer counts everyone ahead:

```sql
SELECT score,
       1 + (SELECT count(*) FROM scores o WHERE o.score > s.score) AS rank
FROM scores s
WHERE user_id = $1;
```

A plain index cannot shortcut that count, because a rank is defined by the rows in front of it. The cost grows with the player's depth, and the measurements show the growth directly. Running the count on the 1M-row table: 0.77 ms when about 1% of the board is ahead of the player, and 19 to 20 ms from mid-table down, where the planner abandons the index and seq-scans instead. At 10M rows the mid-board count is 144 ms.

An independent measurement matches the shape. Encore's [leaderboard backend guide](https://encore.dev/articles/gaming-leaderboard-backend) measured 0.17 ms for a top-100 read, 1.7 ms for a rank lookup around position 2,000, and 15 ms for the last-place player on Postgres 17 with 200,000 players, and explains why: the count reads every index entry ahead of the player. Their conclusion is the one to hold onto. At a few hundred thousand players per board it is fine, and "if 'where am I' for millions of players becomes your hottest query, that is the point to add a sorted set as an index next to Postgres, rather than replace it."

# Precompute the board, then pay for refreshes (Materialized views)

When a board tolerates staleness (an hourly snapshot, an internal dashboard, a weekly tournament), precompute it:

```sql
CREATE MATERIALIZED VIEW mv_leaderboard AS
SELECT user_id, score, RANK() OVER (ORDER BY score DESC) AS rank
FROM scores;

CREATE UNIQUE INDEX idx_mv_uid ON mv_leaderboard (user_id);
REFRESH MATERIALIZED VIEW CONCURRENTLY mv_leaderboard;
```

Two traps here, both of which testing surfaced the hard way.

The tempting unique index is on `rank`. It fails the first time two players tie: `ERROR: could not create unique index "idx_mv_rank" - Key (rank)=(45212) is duplicated`. With uniformly random scores at 10M rows, five different players held rank 1 in the same test run. `REFRESH ... CONCURRENTLY` requires a unique index covering all rows, per the [REFRESH MATERIALIZED VIEW docs](https://www.postgresql.org/docs/current/sql-refreshmaterializedview.html), so index something that is actually unique, such as `user_id`. Ties are a design decision, not an edge case: `RANK()` leaves gaps after ties (1, 1, 3), `DENSE_RANK()` does not (1, 1, 2), and if you need a strict total order, break it explicitly on a second column such as `updated_at`.

The second trap is the refresh itself. On the 10M-row test table a plain `REFRESH MATERIALIZED VIEW` took 8.7 seconds; `REFRESH ... CONCURRENTLY` took 2 minutes 8 seconds. CONCURRENTLY trades speed for non-blocking reads, and the docs note only one refresh can run at a time, so schedule accordingly on large tables. The docs also warn that a refresh does not preserve the defining query's `ORDER BY`, so sort at read time: `SELECT ... FROM mv_leaderboard ORDER BY rank LIMIT 100`.

Materialized views fit periodic boards well. For a live global board where rank lookups dominate they are the wrong tool, because constantly refreshing is the very load you were trying to remove.

# Redis sorted sets - rank for anyone in O(log N)

The rung that fixes deep rank lookups is a data structure that stores order as a property instead of computing it each time. Redis sorted sets keep a member-score mapping sorted at all times. They are implemented as "a dual-ported data structure containing both a skip list and a hash table," in the [words of the Redis docs](https://redis.io/docs/latest/develop/data-types/sorted-sets/), so an insert is O(log N), and when you ask for a range "Redis does not have to do any work at all, it's already sorted." A skip list, if you have not met one, is a linked list with express lanes: probabilistic shortcuts that let a search skip over most of the set on the way to a target, which is where the log factor comes from.

The working set of commands is small:

```bash
ZADD leaderboard GT 1500 "user:123"      # only if 1500 beats the old score
ZINCRBY leaderboard 50 "user:123"        # atomic +50
ZRANGE leaderboard 0 99 REV WITHSCORES   # top 100, highest first
ZREVRANK leaderboard "user:123"          # any player's rank
```

`ZADD` with `GT` keeps a best-score board: the option only updates an existing member when the new score is greater, per the [ZADD docs](https://redis.io/docs/latest/commands/zadd/). `ZINCRBY` adjusts a running total in one command, with no read-then-write race. `ZREVRANGE` is deprecated since Redis 6.2; the modern form is `ZRANGE` with `REV`, which replaced it along with the other reverse variants ([ZRANGE docs](https://redis.io/docs/latest/commands/zrange/)).

The command that justifies the whole rung is `ZREVRANK`: O(log N) per the [command docs](https://redis.io/docs/latest/commands/zrevrank/), whether the player is first or nine-hundred-thousandth. Against SQL's count-everyone-ahead, that is the difference between 144 ms and something sub-millisecond, at any depth.

Be honest about durability. Redis offers RDB point-in-time snapshots, an AOF write log, both, or no persistence at all ([persistence docs](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/)), and none of those are Postgres's durability model. The pattern that holds up in practice is to treat the sorted set as a hot index beside the database of record, which is also how Redis's own [leaderboard tutorial](https://redis.io/tutorials/howtos/leaderboard/) frames the use case: millions of score updates per second through one ordered structure.

How the two stores stay in sync is a design decision with three common answers. Cache-aside fills the sorted set lazily and lets a TTL expire it; Encore's guide caches the top 100 for five seconds, a cache-aside shape that survives on a single Redis instance. Write-through updates Redis and Postgres together, buying consistency with write latency. Write-behind updates Redis first and queues the database write, buying speed with a short durability window. Public game boards almost always take the last one.

# A layered board that survives its own popularity

Put the rungs together and the architecture is unglamorous, which is the point. The same layered shape shows up across production write-ups, from [DevOps.dev's scalable leaderboard design](https://blog.devops.dev/leaderboard-system-build-a-scalable-design-for-millions-of-users-810c582cf381) to Encore's guide:

![scalable leaderboard design](../../assets/images/post-content/scaling-leaderboards-without-a-bigger-database/image1.png)

Reads hit the sorted set first. A miss or a cold cache falls back to Postgres, and the fallback is a replica, not the primary; the [replication docs](https://www.postgresql.org/docs/current/high-availability.html) cover the read-only-server pattern, and the hard part of replication is always write propagation, which a leaderboard keeps small and batchable. Writes never touch the primary one row at a time. They land in a queue and a worker applies them as batched upserts with best-score semantics:

```sql
INSERT INTO scores (user_id, score) VALUES ($1, $2)
ON CONFLICT (user_id) DO UPDATE
    SET score = EXCLUDED.score, updated_at = now()
    WHERE scores.score < EXCLUDED.score;
```

The `WHERE` clause is what keeps it a best-score board: a lower score leaves the row alone, exactly like Redis's `ZADD GT`. Encore's guide adds two details worth stealing: accept scores only from trusted services, never the client, and break ties on who got there first by ordering on `reached_at`.

If your stack is already Postgres-only, the queue can be [PGMQ](https://github.com/pgmq/pgmq), a message queue that runs as a Postgres extension. Its read signature is `pgmq.read(queue_name => ..., vt => ..., qty => ...)`, where `vt` is how long messages stay invisible and `qty` is how many to pull:

```sql
SELECT pgmq.send('score_updates', json_build_object('user_id', 123, 'score', 1500));
SELECT pgmq.read(queue_name => 'score_updates', vt => 30, qty => 100);
```

Between the API and Postgres, run a pooler in transaction mode. [PgBouncer](https://www.pgbouncer.org/features.html) hands a client a server connection only for the duration of a transaction, so even a genuine slow-query incident exhausts pool slots slowly instead of instantly.

The diagram hides a few failure modes, so name them. Reindex lag means Redis can be briefly stale. A Redis outage means the board falls back to Postgres, which only works if the fallback path was load-tested. The queue means a crash can lose in-flight updates unless the queue is durable. A circuit breaker on Redis calls, so the API degrades to replica reads instead of erroring, is the difference between a degraded board and a 3 AM page.

# Which rung to stand on

| Approach          | Top-N read         | Any player's rank | Freshness        | Fits                                     |
| ----------------- | ------------------ | ----------------- | ---------------- | ---------------------------------------- |
| Plain SQL         | O(N) scan          | O(N) count        | live             | local dev, tiny boards                   |
| Covering index    | 0.05 ms measured   | grows with rank   | live             | boards to a few hundred thousand players |
| Materialized view | precomputed        | precomputed       | refresh interval | snapshots, internal boards               |
| Redis sorted set  | O(log N + 100)     | O(log N)          | sync lag         | rank-heavy boards at millions of players |
| Full hybrid       | indexed and cached | O(log N)          | write-behind lag | production global boards                 |

Start at the bottom rung and climb only when a measured number tells you to. An indexed top-100 with a five-second cache handles more traffic than most boards ever see; Encore's measured 0.17 ms per top-100 read on [plain Postgres](https://encore.dev/articles/gaming-leaderboard-backend) is the number to keep in mind before adding infrastructure. The sorted set earns its place when "where am I" at arbitrary depth becomes hot, not because a leaderboard sounds like it should scale.

One thing the table leaves out: most products ship several boards at once, not one. A season is its own partition or key rather than a WHERE clause on a shared table. Encore's schema keeps season in the primary key, so a rollover is just a new empty board; on the Redis side, `leaderboard:season-42` is its own key, and expiry or deletion cleans it up. Friend and regional boards multiply the same pattern. The per-board cost model does not change, and that is the point: what hurts at scale is one shared table sorted for every purpose, not many small boards each served the cheap way.

# Before you ship

- Run `EXPLAIN (ANALYZE, BUFFERS)` on the real top-N and rank queries, and look for seq scans on board tables.
- Check `pg_stat_user_indexes` to confirm the board index is actually being scanned, not just present.
- Put a pooler in transaction mode in front of the primary.
- Route board reads to a replica.
- Load-test at ten times your expected peak, including the Redis-outage path.
- Circuit-break Redis calls so a Redis failure degrades to Postgres reads instead of a 500.

The principle underneath all of it: never let an unbounded ranking query hit your primary unprotected, and never add a second datastore to solve a problem one index already solved. Every rung is old, well-documented technology, which is what you want holding up a feature that gets refreshed all day.

# References and further reading

- [PostgreSQL: indexes and ORDER BY](https://www.postgresql.org/docs/current/indexes-ordering.html) and [index-only scans and covering indexes](https://www.postgresql.org/docs/current/indexes-index-only-scans.html)
- [PostgreSQL: REFRESH MATERIALIZED VIEW](https://www.postgresql.org/docs/current/sql-refreshmaterializedview.html)
- [PostgreSQL: EXPLAIN](https://www.postgresql.org/docs/current/sql-explain.html) and [resource configuration (work_mem)](https://www.postgresql.org/docs/current/runtime-config-resource.html)
- [PostgreSQL: high availability, load balancing, and replication](https://www.postgresql.org/docs/current/high-availability.html)
- [Redis: sorted sets](https://redis.io/docs/latest/develop/data-types/sorted-sets/) and the [official leaderboard tutorial](https://redis.io/tutorials/howtos/leaderboard/)
- [Redis commands: ZADD](https://redis.io/docs/latest/commands/zadd/), [ZRANGE](https://redis.io/docs/latest/commands/zrange/), [ZREVRANK](https://redis.io/docs/latest/commands/zrevrank/), and [persistence](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/)
- [Encore: how to build a game leaderboard backend](https://encore.dev/articles/gaming-leaderboard-backend)
- [PGMQ](https://github.com/pgmq/pgmq) and [PgBouncer features](https://www.pgbouncer.org/features.html)
- [DevOps.dev: leaderboard system, a scalable design for millions of users](https://blog.devops.dev/leaderboard-system-build-a-scalable-design-for-millions-of-users-810c582cf381)
- Two talks worth the time: [5 secrets for making PostgreSQL run blazing fast](https://www.youtube.com/watch?v=YON9PliOYFk) and [Scaling 7M+ Postgres tables (Kailash Nadh, Zerodha)](https://www.youtube.com/watch?v=4TE1xErXwGc)
