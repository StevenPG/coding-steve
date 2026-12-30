---
author: StevenPG
pubDatetime: 2026-12-30T12:00:00.000Z
title: "Do You Really Need Kafka? Postgres as a Job Queue in Spring Boot"
slug: postgres-job-queue-spring-boot
featured: false
draft: false
ogImage: /assets/default-og-image.png
tags:
  - software
  - java
  - spring boot
  - postgres
  - kafka
  - database
  - performance
description: "A job queue in one Postgres table with SKIP LOCKED and Spring Boot: retries, dead letters, crash recovery and transactional enqueue. Benchmarked against pgmq, db-scheduler and Kafka, including the open transaction that makes a Postgres queue fall over."
---

# Do You Really Need Kafka? Postgres as a Job Queue in Spring Boot

## Table of Contents

[[toc]]

## Brief

My goal is to make posts like this the SIMPLEST place on the internet to learn how to do things that caused me trouble. Today's trouble: an order comes in, and something has to send the confirmation email later, in the background, without losing it. Someone says "we need a queue", and now there's a Kafka cluster in the architecture diagram.

This is the same question as [Do You Really Need Elasticsearch?](/posts/postgres-full-text-search-vs-elasticsearch), and the answer starts in the same place: the database you already run. This post builds a job queue in **one Postgres table with Spring Boot 4.2**, with retries, dead letters and crash recovery. Then it measures that queue against pgmq, db-scheduler and Kafka on one machine.

There are plenty of "Postgres as a queue" posts, and some good benchmarks for [Node](https://fabwaseem.com/blog/postgres-job-queue-pg-boss-vs-bullmq) and for [libraries in other languages](https://github.com/hardbyte/postgresql-job-queue-benchmarking). I couldn't find one that compares these options with Kafka from Spring Boot, so I ran it.

**The short version:**

- **Below about a thousand jobs a second, throughput isn't the reason to pick Kafka.** The simplest version of this queue finished 6,900 jobs/s with 16 workers on 4 shared CPUs. Claiming 50 at a time, it finished 59,000.
- **The queue commits with your business data.** If the order rolls back, so does the job. A plain Kafka send doesn't do that, and the test below shows it.
- **An open transaction somewhere else in the database can take the queue down.** At 1,000 jobs/s, one idle transaction left open for 75 seconds pushed the typical wait from 10 ms to 31 s when jobs were claimed one at a time. Claiming 50 at a time, the queue kept up. This is the thing to design for.
- **Kafka is a different tool.** It's a log that many consumers can read and re-read. If you need that, no amount of SQL replaces it.

Everything here ran on Postgres 18.7, Kafka 4.4.0, Spring Boot 4.2.1 and Java 21, with a shorter check on Postgres 19.0. The code, scripts and raw results are at [DemosAndArticleContent/blog/postgres-job-queue-spring-boot](https://github.com/StevenPG/DemosAndArticleContent/tree/main/blog/postgres-job-queue-spring-boot).

## The Contenders

| Queue                                                              | What it is                                  | New infrastructure | Commits with your data |
| ------------------------------------------------------------------ | ------------------------------------------- | ------------------ | ---------------------- |
| Hand-written                                                       | A table, an index, about 200 lines of Java  | none               | ✅                     |
| [pgmq](https://github.com/pgmq/pgmq) 1.13.2                        | Postgres extension, queues as SQL functions | an extension       | ✅                     |
| [db-scheduler](https://github.com/kagkarlsson/db-scheduler) 17.3.0 | Java library with its own table             | a dependency       | ✅                     |
| Kafka 4.4.0, consumer group                                        | Partitioned log                             | a cluster          | ❌ (see below)         |
| Kafka 4.4.0, share group                                           | Queue-style consumption of the same log     | a cluster          | ❌ (see below)         |

Share groups are Kafka's own answer to "I want a queue". They hand out records one by one instead of assigning whole partitions, and Kafka calls them production-ready [since 4.2](https://kafka.apache.org/blog/2026/02/17/apache-kafka-4.2.0-release-announcement/). They belong in any 2026 comparison.

## The Schema

This is the whole queue:

```sql
CREATE TABLE job (
    id           bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    payload      jsonb       NOT NULL,
    -- Visible to workers from this moment. Also the lease: claiming a job moves it into the future.
    run_at       timestamptz NOT NULL DEFAULT now(),
    attempts     int         NOT NULL DEFAULT 0,
    max_attempts int         NOT NULL DEFAULT 5,
    last_error   text,
    created_at   timestamptz NOT NULL DEFAULT now()
);

CREATE INDEX job_run_at ON job (run_at, id);
```

There's a second table, `job_dead`, for jobs that ran out of attempts.

There's no `status` column, and that's deliberate. `run_at` answers the only question a worker has: may I take this job now?

- **A new job** has `run_at = now()`, so it's available at once.
- **A delayed job** has `run_at` in the future.
- **A job someone is working on** also has `run_at` in the future. That's its lease.
- **A failed job** has `run_at` set to the time of its next attempt.
- **A job whose worker died** has a `run_at` that passes, and then it's available again.

One query and one index cover all five. Nothing has to look for stuck jobs.

## The Claim Query

```sql
WITH next AS MATERIALIZED (
    SELECT id
    FROM job
    WHERE run_at <= now() AND attempts < max_attempts
    ORDER BY run_at, id
    LIMIT 1
    FOR UPDATE SKIP LOCKED
)
UPDATE job
SET run_at = now() + ? * interval '1 millisecond', attempts = job.attempts + 1
FROM next
WHERE job.id = next.id
RETURNING job.id, job.payload::text, job.attempts, job.max_attempts
```

`FOR UPDATE` locks the row, and `SKIP LOCKED` makes other workers step over it instead of waiting in line. The [Postgres docs](https://www.postgresql.org/docs/current/sql-select.html) name this exact use: "to avoid lock contention with multiple consumers accessing a queue-like table".

Three details matter:

- **The lock lasts for one statement, not for the whole job.** Many examples keep the transaction open while the job runs. That ties up a connection per worker, and a slow job becomes a long transaction, which is the worst thing for this table, as you'll see. Here the claim commits right away and the lease protects the job.
- **`attempts` goes up when the job is claimed,** not when it fails. A job that kills its worker every time still uses up its attempts.
- **The `1` in `LIMIT 1` is part of the SQL.** With `LIMIT ?`, Postgres planned the statement again on every claim instead of reusing its cached plan. **Tested:** at 16 workers that cost 29% of the throughput, 4,906 jobs/s instead of 6,912.

## The Spring Boot Side

`JdbcTemplate` is enough. As with the search post, the SQL is the feature.

```java
@Repository
public class JobRepository {

    /** Joins the caller's transaction, if there is one. */
    public long enqueue(String payload) {
        return jdbc.queryForObject("INSERT INTO job (payload) VALUES (?::jsonb) RETURNING id", Long.class, payload);
    }

    public List<Job> claim(int batch, Duration lease) {
        return jdbc.query(CLAIM.formatted(batch),
                (rs, i) -> new Job(rs.getLong(1), rs.getString(2), rs.getInt(3), rs.getInt(4)),
                lease.toMillis());
    }

    /** False means the lease ran out and another worker has claimed the job since. */
    public boolean complete(Job job) {
        return jdbc.update("DELETE FROM job WHERE id = ? AND attempts = ?", job.id(), job.attempts()) == 1;
    }
}
```

A worker is a thread with a loop: claim, run the handler, complete. When there's nothing to claim, it sleeps for about 100 ms. The full version is [`JobWorkers`](https://github.com/StevenPG/DemosAndArticleContent/blob/main/blog/postgres-job-queue-spring-boot/src/main/java/com/example/queue/jobs/JobWorkers.java), about a hundred lines.

**Randomize that sleep.** Without jitter, idle workers drift into polling at the same moment, and then a new job waits for all of them at once. I sleep between 50 and 150 ms.

### Retries and dead letters

When the handler throws, the job either gets a later `run_at` or moves to `job_dead`:

```java
public void fail(Job job, String error, Duration retryIn) {
    if (job.attempts() >= job.maxAttempts()) {
        jdbc.update("""
                WITH dead AS (
                    DELETE FROM job WHERE id = ? AND attempts = ? RETURNING *
                )
                INSERT INTO job_dead (id, payload, attempts, last_error, created_at)
                SELECT id, payload, attempts, ?, created_at FROM dead
                """, job.id(), job.attempts(), error);
    } else {
        jdbc.update("""
                UPDATE job SET run_at = now() + ? * interval '1 millisecond', last_error = ?
                WHERE id = ? AND attempts = ?
                """, retryIn.toMillis(), error, job.id(), job.attempts());
    }
}
```

The delete and the insert are one statement, so a job can't vanish between the two tables. The delay doubles with each attempt, plus up to 50% jitter.

Retrying a dead job is an `INSERT INTO job … SELECT … FROM job_dead`. Finding out why it died is a `SELECT`. I like that a lot more than reading a dead-letter topic.

### What happens when a worker crashes

Nothing, for a while. Then the lease runs out, and the next claim picks the job up.

The dangerous case is a worker that didn't die. It paused, lost its lease, and comes back to finish a job that someone else now has. That's what `AND attempts = ?` is for. The second claim raised `attempts` to 2, so the first worker's delete matches nothing.

**Tested.** The first worker claims with a 200 ms lease and stalls:

```java
Job second = jobs.claim(1, LEASE).getFirst();
assertThat(second.attempts()).isEqualTo(2);

// The first worker wakes up. It must not delete, extend or reschedule the job it no longer owns.
assertThat(jobs.complete(stalled)).isFalse();
```

This protects the queue, not your side effects. The email may have gone out twice. **Every queue in this post delivers at least once, so handlers have to be safe to repeat.** Pick a lease well above your slowest job, or extend it while the job runs.

One leftover: a job that kills its worker on the _last_ attempt never reaches `fail()`. A small scheduled query, `buryAbandoned()`, moves those to `job_dead`.

I also killed real processes. A worker takes a job, gets `kill -9`, and a second process that's already running waits for it:

| Queue                | Setting                 | From `kill -9` to the next worker (5 runs) |
| -------------------- | ----------------------- | -----------------------------------------: |
| Hand-written         | 10 s lease              |                          6.9 s (6.3–7.1 s) |
| pgmq                 | 10 s visibility timeout |                          7.0 s (6.9–7.1 s) |
| Kafka share group    | defaults, 1 partition   |                          0.1 s (0.1–0.1 s) |
| Kafka share group    | defaults, 16 partitions |                        44.3 s (0.1–44.3 s) |
| Kafka consumer group | defaults, 16 partitions |                       44.7 s (44.6–44.9 s) |

The wait is just a setting in every case: the lease for the Postgres queues, the session timeout (45 s by default) for a consumer group. The Postgres queues took about 7 s rather than 10 because about 3 s of the lease had already passed.

The share group surprised me. When both workers read the same partition, the job moved over in 0.1 s. With 16 partitions split between them, it usually took 44 s. My reading is that the job sat in a partition assigned to the dead worker, and nobody else could have it until that worker's session timed out. I didn't confirm that in the broker's code.

## The Real Advantage: One Transaction

Here's the bug a separate queue gives you for free:

```java
@Transactional
public long place(String customer) {
    long orderId = insertOrder(customer);
    kafka.send("confirmations", confirmationFor(orderId));
    return orderId; // and then the commit fails
}
```

The order doesn't exist, and the customer gets a confirmation for it. Swap the lines around and you get the opposite: an order nobody hears about.

With the queue in Postgres, the job is one more row in the same transaction:

```java
@Transactional
public long place(String customer) {
    long orderId = jdbc.queryForObject(
            "INSERT INTO orders (customer) VALUES (?) RETURNING id", Long.class, customer);
    jobs.enqueue("{\"type\": \"send-confirmation\", \"orderId\": " + orderId + "}");
    return orderId;
}
```

**Tested.** `RollbackTest` writes an order, enqueues a job, and throws before the commit. Here's what each queue still has afterwards:

```text
after rollback: hand-written  orders=0 jobs=0
after rollback: pgmq          orders=0 jobs=0
after rollback: db-scheduler  orders=0 jobs=0
after rollback: Kafka         orders=0 jobs=1
after rollback: Kafka tx      orders=0 jobs=0
```

pgmq and db-scheduler behave like the hand-written table, because they are tables too. Plain Kafka keeps the job.

The `Kafka tx` line is Kafka with a transactional producer. Spring ties it to the database transaction, and a rollback aborts both. That fixes this test but not the whole problem. The [Spring docs](https://docs.spring.io/spring-kafka/reference/kafka/transactions.html) say "the database transaction will commit followed by the Kafka transaction", so a crash between those two commits leaves an order without a job.

The complete fix with Kafka is the outbox pattern: write the message to a Postgres table in the same transaction, and have something forward it to Kafka. Look at what that is. **It's a job queue in Postgres.** If you need an outbox anyway, first ask whether the second hop buys you anything.

## The Library Options

**[pgmq](https://github.com/pgmq/pgmq)** gives you the same design as SQL functions, with a visibility timeout instead of my lease:

```java
jdbc.queryForObject("SELECT pgmq.send(?, ?::jsonb)", Long.class, "jobs", payload);

jdbc.query("SELECT msg_id, read_ct, message::text FROM pgmq.read(?, ?, ?)", mapper, "jobs", 60, 1);

jdbc.query("SELECT pgmq.delete(?, ?::bigint)", rs -> {}, "jobs", id);
```

It works from any language and has nice extras like archiving. Retry limits and dead letters are still yours to write, using `read_ct`. It needs an extension your provider has to offer, and it supports Postgres 15 to 18, so not 19 yet.

**[db-scheduler](https://github.com/kagkarlsson/db-scheduler)** is a plain dependency with a Spring Boot 4 starter. You get retries, recurring tasks and failure handlers without writing SQL, and its `SchedulerClient` joins Spring's transactions. Two settings matter for queue use. It polls every 10 seconds by default, so lower that. And turn on `pollUsingLockAndFetch`, which uses `SKIP LOCKED`.

If I didn't want to own those 200 lines of Java, I'd use db-scheduler.

## How I Measured

- **Hardware:** a shared cloud VM with 4 vCPUs (Intel Xeon, 2.1 GHz) and 15.7 GB of RAM. The Java client, Postgres and Kafka all share those 4 CPUs. The hypervisor took away only 0.16% of the CPU time during the main run, so noisy neighbors aren't a factor.
- **Payload:** about 200 bytes of JSON.
- **Durability:** Postgres at its defaults, with every commit flushed to disk. Kafka with `acks=all` on a single broker. That's not equal, and I'll come back to it.
- **Repeats:** three per number, contenders taking turns. Tables show the median, and the lowest and highest in parentheses.
- **Checks:** every drain verifies that each job arrived exactly once and that the table ended up empty.

Two warnings before you compare this with your setup. **This disk is fast.** It flushes in about 50 µs, and many network disks need a millisecond or more, so I added a "slow disk" row where Postgres waits 1 ms before each flush. It's a simulation. And **the pgmq image isn't stock Postgres**: it ships with some settings changed, such as autovacuum starting at 10% dead rows instead of 20%. So I repeated the main Postgres runs on the plain `postgres:18` and `postgres:19` images. With 16 workers the hand-written queue did 6,054 and 6,604 jobs/s, against 6,912 in the table below, and the open transaction hurt it just as badly.

## Enqueue Rate

Jobs per second, waiting for each call to be stored:

| Queue                                  |              1 thread |             16 threads | 4 threads, 100 jobs per call |
| -------------------------------------- | --------------------: | ---------------------: | ---------------------------: |
| Hand-written                           |   5,760 (5,253–5,833) | 21,132 (20,658–22,960) |    264,594 (237,545–271,755) |
| Hand-written, `synchronous_commit=off` | 10,574 (9,452–11,029) | 39,500 (37,553–41,068) |    307,654 (267,515–313,530) |
| Hand-written, slow disk                |         626 (597–645) |    9,592 (9,380–9,619) |    148,937 (148,297–154,016) |
| pgmq                                   |   3,802 (3,653–4,329) | 14,296 (13,711–14,313) |    228,336 (226,954–231,235) |
| db-scheduler                           |   3,704 (3,604–3,777) | 14,388 (14,118–15,631) |    125,237 (113,715–136,498) |
| Kafka, default 5 ms linger             |         176 (175–177) |    2,841 (2,813–2,848) |    322,792 (306,534–331,635) |
| Kafka, `linger.ms=0`                   |   6,422 (6,160–6,482) | 33,372 (31,624–33,611) |    293,733 (292,174–334,311) |
| Kafka, flush every write               |         165 (160–169) |    2,506 (2,493–2,601) |       26,519 (23,839–26,979) |

**Kafka's first row looks broken, and it's not.** Since Kafka 4.0 the producer waits 5 ms for more records before it sends (`linger.ms=5`). If every thread sends one record and waits for it, that's all you measure. Web requests that send one message each look exactly like that. With `linger.ms=0` it's as fast as you'd expect.

**The durability isn't equal.** Postgres flushes every commit to disk. Kafka doesn't flush per message, because it relies on replicas on other machines, which I don't have here. Two rows make it fairer. `synchronous_commit=off` lets Postgres skip the wait like Kafka does, and it came out ahead of Kafka on one-job calls. Forcing Kafka to flush every write made its batches about 12 times slower, but [Kafka's docs](https://kafka.apache.org/44/configuration/topic-configs/) recommend against running it that way. A real cluster with three brokers would also add network round trips that aren't in these numbers.

**Batching matters more than the product.** 100 jobs per call brings everything over 100,000 per second, except Kafka with forced flushes.

## Drain Rate

First with a handler that does nothing, to see the cost of the queue itself:

| Queue                      |                    1 worker |                       4 workers |                      16 workers |
| -------------------------- | --------------------------: | ------------------------------: | ------------------------------: |
| Hand-written               |         2,241 (1,976–2,750) |             4,821 (4,626–5,356) |             6,912 (6,625–6,942) |
| pgmq                       |           1,090 (947–1,148) |             3,092 (2,482–3,236) |             4,025 (3,536–4,363) |
| db-scheduler               |         5,659 (4,348–5,682) |           10,343 (9,569–11,252) |          15,972 (14,600–16,043) |
| Kafka, commit every record |         5,490 (5,337–5,841) |          15,150 (14,921–15,513) |          27,202 (26,848–28,858) |
| Hand-written, slow disk    |               315 (300–322) |             1,270 (1,174–1,273) |             4,729 (4,138–4,751) |
| Hand-written, 50 per claim |      32,397 (26,785–37,524) |          59,332 (49,068–60,811) |          58,723 (44,325–61,034) |
| pgmq, 50 per read          |      25,999 (19,831–29,839) |          45,944 (43,671–49,506) |          39,809 (36,639–46,313) |
| Kafka share group          |   201,670 (192,219–222,487) |       142,249 (142,002–145,018) |       157,165 (153,946–161,135) |
| Kafka, commit every poll   | 726,566 (632,764–1,012,288) | 2,058,666 (2,046,332–2,243,318) | 2,795,714 (2,701,996–2,815,343) |

Kafka wins this by a mile, and it should. A consumer reads a chunk of the log and stores one number, its offset. A Postgres queue updates and deletes a row for every job.

But look at the rows in between:

- **Batching is worth about 8.5x for the hand-written queue.** 50 jobs per claim went from 6,912 to 58,723 jobs/s at 16 workers. The price is that a crash repeats up to 50 jobs, and the lease has to cover the whole batch.
- **db-scheduler beat my hand-written queue** when both handle jobs one by one, because it fetches in batches behind the scenes.
- **Kafka slows down too when you commit after every record.** 27,202 jobs/s is what careful per-message handling costs there.
- **On a slower disk, workers matter more.** One worker does 315 jobs/s when a flush takes 1 ms longer. Sixteen do 4,729, because their commits share flushes.

**Take the share group row as a rough range.** It got slower with more workers, and it's erratic: in a rerun, one 4-worker run reached 738,000 jobs/s while the other two stayed near 140,000. I don't know why.

Now with a job that takes 10 ms, like a quick HTTP call:

| Queue                |   1 worker |     4 workers |          16 workers |          64 workers |
| -------------------- | ---------: | ------------: | ------------------: | ------------------: |
| Hand-written         | 86 (85–87) | 337 (336–349) | 1,354 (1,352–1,361) | 5,063 (5,008–5,220) |
| pgmq                 | 83 (83–84) | 331 (330–332) | 1,303 (1,285–1,328) | 3,376 (3,037–3,483) |
| db-scheduler         | 91 (89–91) | 365 (347–366) | 1,429 (1,354–1,434) | 5,601 (5,283–5,709) |
| Kafka consumer group | 98 (98–98) | 394 (393–394) | 1,572 (1,570–1,575) | 1,575 (1,573–1,579) |
| Kafka share group    | 99 (98–99) | 394 (222–395) | 1,014 (1,010–1,080) | 4,691 (4,488–4,907) |

**This is the table that looks like your application, and the differences are mostly gone.** With a perfect queue, 16 workers would do 1,600 per second.

The interesting column is 64 workers. The Kafka consumer group stops at 16, because the topic has 16 partitions and each partition goes to one consumer. More workers sit idle. The Postgres queues don't have partitions, so they just keep going. Share groups remove that limit too. With 16 workers mine only reached two thirds of the ideal rate, and I didn't look into why.

## Latency

Milliseconds from when a job was due until a handler got it, with 8 workers that are mostly idle:

| Queue                   |      p50 at 10/s |         p99 at 10/s |   p50 at 1,000/s |      p99 at 1,000/s |
| ----------------------- | ---------------: | ------------------: | ---------------: | ------------------: |
| Hand-written            | 11.7 (10.7–11.8) |    44.0 (42.9–49.5) |   9.7 (9.7–10.5) |    48.9 (48.7–50.5) |
| Hand-written + `NOTIFY` |    3.3 (3.3–3.5) |      6.0 (4.6–33.1) |    1.5 (1.4–1.9) |    12.4 (11.5–15.1) |
| pgmq                    |  10.3 (9.9–12.4) |    40.9 (37.7–43.7) |    4.3 (4.0–9.8) |    36.9 (34.2–47.5) |
| db-scheduler            | 55.1 (50.9–62.2) | 103.0 (102.2–104.5) | 63.1 (59.5–64.2) | 110.2 (107.1–112.4) |
| Kafka consumer group    |    6.9 (6.9–6.9) |       7.6 (7.3–7.8) |    3.8 (3.8–3.9) |       6.5 (6.4–6.7) |
| Kafka share group       |    6.9 (6.8–7.0) |      8.1 (7.3–10.3) |    3.7 (3.6–3.8) |       6.5 (6.4–6.7) |

The Postgres numbers are the polling interval. Eight workers that each look every 50 to 150 ms find a job after about 10 ms. db-scheduler has one poller at 100 ms, so it takes half of that on average. Kafka's are mostly the 5 ms linger.

`LISTEN`/`NOTIFY` gets the hand-written queue below 4 ms. You add `pg_notify('job', '')` to the insert, and a thread with its own connection wakes the workers. Postgres delivers the notification when the transaction commits, so a worker never wakes up too early. Keep the polling anyway: it's what finds retries, expired leases and missed notifications.

For sending emails, 10 ms is already fine. I'd start without it.

## Bloat: The Part That Can Hurt You

Every job is an insert, an update and a delete, so every finished job leaves dead rows behind. Vacuum has to keep up. I ran 1,000 jobs/s for three minutes, 180,000 jobs in total:

| Queue                          | Worst backlog, jobs | p50 at 105 s, ms | Largest table, MB | Largest indexes, MB |
| ------------------------------ | ------------------: | ---------------: | ----------------: | ------------------: |
| Hand-written                   |          31 (29–43) |       10 (10–10) |           4 (4–4) |             2 (0–5) |
| Hand-written, eager autovacuum |          40 (38–47) |         9 (7–10) |           4 (4–6) |             3 (2–4) |
| pgmq                           |          37 (16–46) |          5 (5–5) |           4 (4–5) |             7 (5–7) |
| db-scheduler                   |       108 (102–111) |       65 (59–74) |        11 (11–12) |          16 (16–17) |
| Kafka (log size)               |             0 (0–0) |          4 (3–4) |        36 (36–37) |             0 (0–0) |

**On a healthy database this is boring.** The hand-written table peaked at about 4 MB, because vacuum frees the dead rows and new jobs reuse the space. Nobody fell behind. Kafka's log grew to 36 MB and keeps growing until retention deletes it, but that's not bloat. It's the history you're paying for.

### One open transaction

Then I ran it again, and after 30 seconds another session opened a transaction, read an unrelated table, and did nothing for 75 seconds. A slow report does that. So does a forgotten `BEGIN` in someone's SQL client, or `pg_dump`.

It never touched the queue table. This is the hand-written queue, one job per claim:

| Second                 | Jobs finished per second | p50 wait | Backlog | Table |
| ---------------------- | -----------------------: | -------: | ------: | ----: |
| 30 (transaction opens) |                      997 |    10 ms |      13 |  2 MB |
| 45                     |                      976 |    37 ms |     134 |  8 MB |
| 60                     |                      617 |    3.1 s |   4,075 | 15 MB |
| 75                     |                      491 |    9.8 s |  11,093 | 22 MB |
| 90                     |                      400 |   18.3 s |  19,833 | 27 MB |
| 105 (transaction ends) |                      354 |   27.7 s |  29,257 | 33 MB |
| 120                    |                    2,388 |    6.1 s |   2,579 | 37 MB |
| 135                    |                    1,006 |     5 ms |       5 | 38 MB |

**From 10 ms to 28 seconds, because of a transaction that did nothing.** The workers dropped to a third of the load. In all three runs the queue caught up within 20 seconds of the transaction ending, but in production nobody ends it for you.

**Why it happens.** Vacuum can only remove rows that no open snapshot could still see. While that transaction is open, no dead row goes away. Finished jobs have the oldest `run_at`, so their dead entries pile up at the front of the index, exactly where every claim starts looking. **Tested,** the cost of finding one waiting job:

```text
== one waiting job, clean table
->  Index Scan using job_run_at on job (actual time=0.014..0.015 rows=1.00 loops=1)
  Buffers: shared hit=2
== 50,000 finished jobs later, vacuumed, snapshot still held
->  Index Scan using job_run_at on job (actual time=7.619..7.619 rows=1.00 loops=1)
  Buffers: shared hit=611
== snapshot released, vacuumed again
->  Index Scan using job_run_at on job (actual time=0.030..0.030 rows=1.00 loops=1)
  Buffers: shared hit=2
```

Each claim gets slower with every job you finish. At some point the workers fall behind, and now there's a backlog as well. PlanetScale [describes the same failure](https://planetscale.com/blog/keeping-a-postgres-queue-healthy) and calls it a death spiral.

### How to avoid it

Four setups with the same 75-second transaction:

| Queue                      |    Worst backlog, jobs |       p50 at 105 s, ms | Largest table, MB | Largest indexes, MB |
| -------------------------- | ---------------------: | ---------------------: | ----------------: | ------------------: |
| Hand-written, 1 per claim  | 32,321 (29,257–32,855) | 30,568 (27,705–31,457) |        37 (35–40) |          11 (10–12) |
| pgmq, 1 per read           | 40,198 (38,510–40,838) | 38,305 (36,633–38,996) |        38 (31–41) |           11 (9–13) |
| Hand-written, 50 per claim |             26 (22–79) |             14 (12–41) |        43 (41–44) |          13 (11–14) |
| db-scheduler               |          137 (129–146) |             92 (91–94) |        50 (46–54) |          26 (19–29) |

- **Claim in batches.** With 50 per claim, workers walk past the dead entries far less often. That's also how db-scheduler gets through this. It buys time rather than immunity: in one run the median wait still climbed to 86 ms before the transaction ended, and a longer one would keep pushing it up. I'd make it the default anyway.
- **Limit how long a transaction may stay open.** `idle_in_transaction_session_timeout` ends sessions that sit in an open transaction, and `transaction_timeout` (Postgres 17 and later) ends any that take too long. [Both are off by default](https://www.postgresql.org/docs/current/runtime-config-client.html). I didn't measure these, but they remove the cause:

```sql
ALTER ROLE app_user SET idle_in_transaction_session_timeout = '30s';
ALTER ROLE reporting SET transaction_timeout = '5min';
```

- **Alert on the oldest transaction.** `SELECT max(now() - xact_start) FROM pg_stat_activity` is the number to watch, together with the age of the oldest job that's due.
- **Send long reports somewhere else.** A replica helps, but only with `hot_standby_feedback` off, because that setting passes the replica's snapshots on to the primary.
- **Tuning autovacuum doesn't help here.** Vacuum isn't too slow, it's not allowed to clean up. On the healthy run, a much more eager autovacuum made no visible difference either.

If you get here with a table that's already bloated, [`REPACK (CONCURRENTLY)`](/posts/postgres-19-repack-concurrently) gives the space back.

## Where the Comparison Stops Making Sense

I've treated Kafka as a queue, which undersells it. A queue holds work until someone has done it, and then forgets it. Kafka is a log. Records stay after they've been read, and that's the point:

- **Many independent readers.** Billing, search and analytics each read every event at their own pace. In a job table, a job is gone when the first worker finishes it.
- **Replay.** Fix a bug, reset the offset, process last week again. My queue deleted last week.
- **Order per key at high volume.** All events for one aircraft arrive in order, while other keys run in parallel. `SKIP LOCKED` gives you no such promise.
- **Survives losing a machine by design.** Replication is part of the product, not something you add.

I didn't benchmark any of these, because the Postgres queue doesn't have them.

It goes the other way too. Delays and per-message retries are one column in Postgres. In a consumer group, one slow record holds up everything behind it in the partition.

## So When Do You Actually Need Kafka?

1. **Several systems need the same events.** This is the big one. If you're about to add a `consumer_name` column to your job table, stop.
2. **You need replay or history,** for example to rebuild a read model.
3. **You need order per key and lots of parallelism** at the same time.
4. **You're past what one database can take.** Batched claims gave me about 59,000 no-op jobs/s here, on a machine that did nothing else. Your database has a day job. If the queue would be most of its write load, move it out.
5. **You can't keep long transactions out of the database.** If analysts run hour-long queries on the primary and you can't stop them, put the queue somewhere else. A second small Postgres works too, but you lose the shared transaction.
6. **You already run Kafka well.** Then the operating cost is already paid. Use an outbox for the transactional part. My [schema registry guide](/posts/ultimate-guide-schema-registry-spring-boot) covers the Spring Boot side.

What's _not_ on the list: "we send 50 emails a second and Kafka is what grown-ups use."

You also don't have to decide forever. Keep `enqueue()` behind an interface. If you move later, this table becomes the outbox, and nothing that calls it changes.

## What I Didn't Test

- **A Kafka cluster.** One broker, no replication. A real cluster survives more, and its numbers will differ.
- **Redis, JobRunr and [PgQue](https://www.postgresql.org/about/news/pgque-v01-postgres-3284/).** PgQue is worth a look if bloat is your main worry, because avoiding it is what it's built for.
- **db-scheduler's crash recovery.** Its docs describe heartbeats every 5 minutes, and a job counts as dead after 6 missed ones. That's slow for a queue, so check those settings.
- **Hours of load, big payloads, or a database that's busy with other work.**
- **A really slow disk.** That row is a simulated delay.

## Summary

Start with a table. `SKIP LOCKED` for the claim, a lease for crashes, `attempts` as the guard, and a dead-letter table you can query. The job commits with your data, which no separate broker can give you without an outbox.

Then protect it: claim in batches, and don't let transactions stay open. Move to Kafka when you need a log, not when you need a queue.

## Run It Yourself

```bash
git clone https://github.com/StevenPG/DemosAndArticleContent
cd DemosAndArticleContent/blog/postgres-job-queue-spring-boot
docker compose up -d --wait
./gradlew test
./gradlew bootJar
scripts/run_all.sh 3 my-results   # about two and a half hours
```

The README explains how to run a single benchmark, and `results/` has every number from this post.
