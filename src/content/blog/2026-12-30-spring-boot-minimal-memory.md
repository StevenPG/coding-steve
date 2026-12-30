---
author: StevenPG
pubDatetime: 2026-12-30T12:00:00.000Z
title: "How Little Memory Can Spring Boot Run In? Every Setting, Measured on Its Own"
slug: spring-boot-minimal-memory
featured: false
draft: false
ogImage: /assets/default-og-image.png
tags:
  - software
  - java
  - spring boot
  - performance
  - docker
description: A Spring Boot 4.2 API with JPA and Postgres under a hard memory limit the kernel enforces. 26 changes measured one at a time, the useful ones combined, and the limit lowered until the app breaks. Includes a copy-and-paste 256 MiB configuration.
---

## Table of Contents

[[toc]]

# Brief

In April I ran [PostgreSQL on less than 150MB of memory](/posts/postgres-on-less-than-150mb-of-memory):
a hard limit, every setting explained, and then load to prove it holds. This is the same exercise for the
thing that usually sits next to that database, a Spring Boot application.

The short version, for a Spring Boot 4.2 REST API with JPA and Postgres:

| Configuration                                                  | Lowest usable limit | Limit I'd set |
| -------------------------------------------------------------- | ------------------: | ------------: |
| Defaults, no flags                                             |             352 MiB |       512 MiB |
| JVM flags and two env vars, no code changes                    |           192 MiB\* |       256 MiB |
| The same flags, `JdbcClient` instead of Hibernate, no Actuator |           104 MiB\* |       128 MiB |

"Usable" means nothing was killed, no request failed, and throughput stayed within 20% of what the same
configuration does with plenty of memory, including 15 minutes of continuous load. There is no swap.

\* The two starred floors need a diagnostic JVM flag that I don't recommend for production. The limits in the last column work without it.

Three things surprised me:

- **Most of the popular flags did nothing measurable.** One flag, `-XX:TieredStopAtLevel=1`, saved more
  than every other flag I tried.
- **Dropping Hibernate saves about as much as that flag. Wiring your beans by hand saves almost nothing.**
- **An app can survive a limit and still be useless.** 16 MiB below the lowest usable limit, it wasn't killed.
  It went from 1,115 requests per second to 40.

Everything is in
[DemosAndArticleContent/blog/spring-boot-minimal-memory](https://github.com/StevenPG/DemosAndArticleContent/tree/main/blog/spring-boot-minimal-memory),
including the raw results.

# Why bother?

RAM stopped being cheap this year. In November
[Raspberry Pi raised the 16GB Pi 5 by $80, to $385](https://www.raspberrypi.com/news/price-rises-for-some-16gb-raspberry-pi-products/).
The 1GB model is
[still $45](https://starryhope.com/minipcs/dram-price-spike-mini-pc-raspberry-pi-2026). On a 1GB board, a small VPS or a
node packed with forty services, whether each one needs 512 MiB or 256 is the whole budget.

There's good writing on this already. Dave Syer's
[Spring Boot Memory Performance](https://spring.io/blog/2015/12/10/spring-boot-memory-performance) from 2015 still has the
best single sentence on the subject: non-heap memory is roughly proportional to the number of classes loaded. More recently,
[Ted Kupolov ran Spring Boot 3.5 on a 256 MiB VPS](https://pvrlabs.xyz/articles/spring-boot-256mb-jdk25.html) and got the
process down to about 86 MiB resident. That number needs its context, which the article gives: 184 MiB of swap was in use, and
the load was 72 requests over an hour. The author also says they didn't measure the changes separately.

So that's the gap I wanted to fill: no swap, sustained load, and one change at a time.

# The setup

The app is a small flight operations API: Spring Boot 4.2.1 on Temurin 25, with webmvc, data-jpa, validation, Actuator and the
Prometheus registry. It has three entities, five endpoints and 50,000 flights in Postgres 18. The load is 16 clients, each sending a
request as soon as the last one returns: 55% read one flight, 20% list twenty, 10% aggregate, 10% insert, 5% update.

The limit is enforced by the kernel through the container's cgroup:

```bash
docker run --memory 256m --memory-swap 256m ...
```

Setting `--memory-swap` to the same value matters. Leave it out and Docker allows as much swap again on a host that has any,
and you end up measuring your disk.

Each single-change row is the median of three runs at a 1 GiB limit, taken in interleaved rounds. Each run has a 30 second warm-up and
20 measured seconds.

**About the hardware:** this is a shared cloud VM with 4 vCPUs (Intel Xeon at 2.1 GHz), 15 GiB of RAM and cgroup v1. The app had two
CPUs, Postgres one, the load generator one. Memory repeated to within a few percent. Throughput didn't: identical runs differed by 20% or more, so
don't read anything into small req/s differences below.

## RSS isn't the number that kills you

Resident memory (RSS) comes in two kinds, and I report them separately:

- **Private memory**: heap, metaspace, compiled code, stacks. Without swap, the kernel can't take it back.
- **File-backed memory**: `libjvm.so`, your jars, the CDS or AOT archive. The kernel can drop these pages and read them
  again later.

When a container nears its limit, the kernel evicts file pages first. It only kills the process when what's left won't fit. So private memory sets
the hard floor, and how many file pages you need to run at a decent speed sets the usable one.

# Where the memory goes

Native Memory Tracking (`-XX:NativeMemoryTracking=summary`, then `jcmd 1 VM.native_memory summary`) splits it up. This is committed memory in
MiB after 30 seconds of warm-up and 30 of load. "Tuned" is the final configuration from further down, without its AOT cache:

|                                            | Defaults |   Tuned |
| ------------------------------------------ | -------: | ------: |
| Class metadata (metaspace + class space)   |     95.3 |    86.4 |
| Java heap                                  |     65.7 |    56.0 |
| Compiled code                              |     48.4 |    23.3 |
| Symbols (names, strings in class files)    |     18.8 |    18.8 |
| Arena chunks (mostly compiler scratch)     |     14.9 |     0.7 |
| Shared class archive                       |     13.6 |    14.3 |
| Thread stacks                              |      4.4 |     3.1 |
| GC structures                              |      0.2 |     0.2 |
| Everything else, including tracking itself |     11.5 |     8.1 |
| **Total**                                  |  **273** | **211** |

For the default app, the heap isn't the problem. After a full GC, the live set is about 37 MiB. **Class metadata is the biggest
line**, because the app loads almost 19,000 classes to serve five endpoints.

Two more lines from the full output explain most of what follows:

```
Thread   (reserved=40080KB, committed=4488KB)   (threads #39)
Compiler (arena=196KB #6) (peak=46159KB #15)
```

39 threads _reserve_ 39 MiB of stack and touch 4 of them. And the C2 compiler, which looks free at 0.6 MiB, briefly needed 45 MiB of
scratch memory while it was compiling.

# One change at a time

Memory in MiB, medians of three runs. The change is in RSS under load, against the baseline. The spread of every row is in
[results.md](https://github.com/StevenPG/DemosAndArticleContent/blob/main/blog/spring-boot-minimal-memory/results/results.md).

| Change                            | RSS idle | RSS load | vs. defaults | Private, load | Start s | req/s | p99 ms |
| --------------------------------- | -------: | -------: | -----------: | ------------: | ------: | ----: | -----: |
| **Defaults**                      |      258 |      339 |              |           313 |     6.3 | 1,115 |     36 |
| `-XX:+UseG1GC`                    |      279 |      349 |          +10 |           322 |     7.6 | 1,000 |     47 |
| JDK 27 (G1, compact headers)      |      299 |      428 |          +89 |           400 |     7.5 | 1,061 |     38 |
| JDK 27 + `-XX:+UseSerialGC`       |      260 |      327 |          −12 |           300 |     7.2 | 1,156 |     35 |
| `-Xmx128m`                        |      262 |      328 |          −11 |           302 |     7.2 | 1,307 |     32 |
| `-Xmx64m`                         |      255 |      331 |           −8 |           305 |     7.7 | 1,110 |     37 |
| `-Xmx48m` (42% in GC)             |      253 |      312 |          −27 |           285 |     8.0 |   574 |    150 |
| `-XX:+UseCompactObjectHeaders`    |      257 |      330 |           −9 |           304 |     6.9 | 1,174 |     34 |
| `-XX:ReservedCodeCacheSize=32m`   |      260 |      321 |          −18 |           295 |     7.1 | 1,174 |     34 |
| `-XX:TieredStopAtLevel=1`         |      222 |      251 |          −88 |           227 |     6.3 | 1,320 |     29 |
| `-Xss256k`                        |      261 |      335 |           −4 |           308 |     7.0 | 1,072 |     37 |
| Tomcat, 10 threads max            |      259 |      330 |           −9 |           304 |     8.2 | 1,158 |     30 |
| Virtual threads                   |      262 |      333 |           −6 |           307 |     8.0 | 1,648 |     23 |
| Hikari, 3 connections             |      256 |      347 |           +8 |           321 |     7.3 | 1,376 |     30 |
| `MALLOC_ARENA_MAX=1`              |      257 |      323 |          −16 |           297 |     6.8 | 1,076 |     36 |
| `-XX:TrimNativeHeapInterval=5000` |      233 |      318 |          −21 |           292 |     7.3 | 1,339 |     32 |
| Alpine (musl)                     |      246 |      318 |          −21 |           294 |     7.2 | 1,177 |     36 |
| AOT cache                         |      270 |      346 |           +7 |           300 |     4.0 | 1,312 |     31 |
| AOT cache at a fixed address      |      270 |      350 |          +11 |           264 |     4.4 | 1,349 |     29 |
| Lazy initialization               |      264 |      327 |          −12 |           301 |     6.7 | 1,244 |     32 |
| Spring AOT on the JVM             |      238 |      348 |           +9 |           322 |     5.6 | 1,413 |     30 |
| No Actuator                       |      244 |      317 |          −22 |           291 |     5.4 | 1,499 |     28 |
| No Actuator, wired by hand        |      236 |      311 |          −28 |           285 |     5.4 | 1,560 |     27 |
| `JdbcClient`, no Hibernate        |      193 |      240 |          −99 |           214 |     4.1 | 2,143 |     18 |
| No Spring                         |      112 |      142 |         −197 |           116 |     1.6 | 2,586 |     19 |
| GraalVM native image              |      192 |      226 |         −113 |           106 |     0.6 | 1,795 |     24 |

The baseline itself ranged from 333 to 341, so I treat anything under about 10 MiB as noise.

## What works

**`-XX:TieredStopAtLevel=1`** (−88 MiB) turns off the C2 optimizing compiler and keeps the fast, simple C1. The code
cache halves, C2's scratch memory never exists, and neither does the profiling data C1 collects for it. The cost is peak throughput, and
this table hides it: in a 50-second run C1 looks slightly _faster_, because C2 hasn't finished paying for itself. In the 15-minute runs further down, the
defaults ended up about 12–15% ahead of the tuned version. That's one run each, but it's the direction you'd expect. This app mostly waits
on a database. **If your service does heavy computation, test this one before you copy it.**

**The AOT cache at a fixed address** (−49 MiB private) is the clever trick of the bunch. I wrote about the
[JDK 25 AOT cache](/posts/docker-jar-packaging-benchmark) as a way to start faster, and it is one: 6.3 seconds down to 4.0. But RSS went
_up_ slightly. By default the JVM maps the archive at a random address, then has to patch the pointers inside it, and every page it patches turns from
shareable file memory into private memory. This keeps the pages clean:

```bash
-XX:+UnlockDiagnosticVMOptions -XX:ArchiveRelocationMode=0
```

RSS barely moves, so you'd miss it if RSS was all you looked at. Private memory drops from 313 to 264 MiB. The catch: it's a
diagnostic flag, so it isn't a supported production setting, and the archive loses its address randomization, which is a
security hardening measure. I'd only use it to get to the very bottom, and the configuration I recommend below leaves it out.

**Trimming malloc** (−16 to −21 MiB). `MALLOC_ARENA_MAX=1` stops glibc from keeping a memory pool per thread.
`-XX:TrimNativeHeapInterval=5000` makes the JVM hand freed native memory back every five seconds. Alpine, with musl instead of glibc, saves about the same.

**Limiting the code cache** (−18 MiB) works, but C1-only already does it better.

## The heap has a cliff

`-Xmx64m` was fine. `-Xmx48m` spent **42% of its time in GC**, with half the throughput and four times the p99. It didn't fail,
and at a glance memory looked great.

The size of your live set decides where that cliff is, and this is where
[compact object headers](/posts/should-i-use-java-25-compact-object-headers) come in. On their own they save 9 MiB of RSS, which is close to nothing.
But the same 48 MiB heap with compact headers is healthy:

| Heap                        | req/s | p99 ms | Time in GC |
| --------------------------- | ----: | -----: | ---------: |
| `-Xmx48m`                   |   592 |    147 |      42.4% |
| `-Xmx48m` + compact headers | 1,261 |     33 |       2.2% |

The live set was 31 MiB in the tuned app against 37 in the default one, about 15% less, which matches the 14.5% I saw in the
[Java 27 post](/posts/java-27-new-defaults-benchmark). Compact headers don't shrink the process. They let you set a smaller heap,
and then _that_ shrinks the process.

## What doesn't do anything here

- **`-XX:+UseSerialGC`**: on JDK 25 you already have it. The JVM picks Serial below 2 CPUs or 1792 MB. On
  JDK 27 you get G1, and pinning Serial there saved 101 MiB. Set it explicitly so an upgrade can't change it.
- **`-Xss256k`**: stacks are reserved, not used. The most repeated tip on the list saved 4 MiB, within the noise.
- **A smaller Hikari pool**: no saving in the app. It does save memory in Postgres, where every connection is a process.
- **Virtual threads**: no memory saving at 16 clients, though that row did have clearly better throughput than the baseline.
- **Lazy initialization**: slightly lower under load at best. It postpones the work until the first request.
- **Fewer Tomcat threads**: nothing at 16 clients. Keep reading, though.

## The thread cap matters when it gets busy

16 clients never need more than 16 threads. So I ran the tuned configuration at 256 MiB again with **200 clients**, with Tomcat's default maximum
of 200 threads and with a cap of 10:

| 256 MiB, 200 clients        | req/s | p99 ms | Time in GC |
| --------------------------- | ----: | -----: | ---------: |
| Up to 200 threads (default) |   378 |  2,323 |      60.8% |
| Up to 10 threads            | 1,305 |    208 |       2.0% |

Every busy thread holds a request, a response, buffers and a persistence context on the heap. 200 of them push a 56 MiB heap off the
cliff. With 10 threads and 10 database connections, the rest wait in the queue, which costs no heap to speak of. This never shows up in a light test.

# Can you save memory by creating things yourself?

This is the question I got most curious about. If Spring's magic is expensive, can you do it with `new`? I built the same API five ways:

| Version                    | Classes loaded | RSS idle | RSS load | Private, load |
| -------------------------- | -------------: | -------: | -------: | ------------: |
| Defaults                   |         18,852 |      258 |      339 |           313 |
| Spring AOT on the JVM      |         17,974 |      238 |      348 |           322 |
| No Actuator                |         17,434 |      244 |      317 |           291 |
| No Actuator, wired by hand |         16,661 |      236 |      311 |           285 |
| `JdbcClient`, no Hibernate |         10,981 |      193 |      240 |           214 |
| No Spring                  |          4,441 |      112 |      142 |           116 |

**Wiring by hand isn't worth it.** `ManualApplication` has no component scan and no auto-configuration discovery. Each
configuration class is listed, and the beans are built like this:

```java
@Bean
static FlightService flightService(JpaRepositoryFactory repositories) {
    return new FlightService(repositories.getRepository(FlightRepository.class),
            repositories.getRepository(AircraftRepository.class),
            repositories.getRepository(AirportRepository.class));
}
```

Compare it with the row above, which also has no Actuator: 6 MiB less under load. Your beans are a handful of small objects.
The memory is in the framework classes they need, and hand wiring still loads 96% of them.

**Spring AOT does that wiring for you at build time.** It saved 20 MiB at idle and nothing under load. It also started faster.

**Hibernate is the expensive part.** Swapping it for Spring's own `JdbcClient` cut loaded classes by over 40% and RSS by 99 MiB, _with_ Actuator still
in. It was also about twice as fast here. You write the SQL yourself, and you lose dirty checking, lazy loading and portable queries. With five
queries, that's an easy trade. With two hundred, probably not.

**No Spring at all** is embedded Tomcat, Hikari, Jackson and a `main` method. It's by far the smallest, and it shows the floor, but
you've also given up everything you chose Spring for.

# Combined, and squeezed until it breaks

Now the changes that paid off, together, at 1 GiB:

| Configuration             | RSS idle | RSS load | Private, load | Start s | req/s | p99 ms |
| ------------------------- | -------: | -------: | ------------: | ------: | ----: | -----: |
| Defaults                  |      260 |      327 |           302 |     7.7 | 1,100 |     37 |
| `tuned`                   |      229 |      241 |           158 |     3.1 | 1,412 |     22 |
| `tuned-jdbc`              |      126 |      137 |            86 |     1.6 | 2,036 |     17 |
| `tuned-plain` (no Spring) |       82 |       93 |            71 |     1.1 | 2,084 |     26 |
| `native`                  |      187 |      198 |            83 |     0.8 | 1,404 |     32 |

`tuned` has no code changes and includes the fixed-address flag. `tuned-jdbc` also swaps Hibernate and drops Actuator. `native` is `tuned`'s app as a GraalVM CE 25 native image with
default settings.

Then I lowered the limit. Each row is three runs of 10 seconds warm-up and 60 measured seconds, starting with a cold page cache:

| Configuration |   Limit | Result                    | req/s | p99 ms | GC % | Major faults |
| ------------- | ------: | ------------------------- | ----: | -----: | ---: | -----------: |
| `defaults`    | 512 MiB | usable                    | 1,054 |     41 |  1.8 |            0 |
|               | 352 MiB | usable                    | 1,095 |     40 |  1.8 |            9 |
|               | 320 MiB | usable                    | 1,026 |     43 |  2.4 |        8,368 |
|               | 304 MiB | OOM-killed, 2 of 3        |   896 |     56 |  5.4 |       46,399 |
|               | 256 MiB | OOM-killed, 3 of 3        |     – |      – |    – |            – |
| `tuned`       | 512 MiB | usable                    | 1,314 |     26 |  1.6 |            0 |
|               | 256 MiB | usable                    | 1,238 |     28 |  1.5 |            2 |
|               | 224 MiB | usable                    | 1,225 |     27 |  1.6 |          812 |
|               | 208 MiB | usable                    | 1,215 |     28 |  1.5 |        4,518 |
|               | 192 MiB | usable                    | 1,115 |     37 |  2.5 |       23,348 |
|               | 176 MiB | failed requests in 2 of 3 |    40 |  3,131 |  0.9 |      502,234 |
|               | 160 MiB | failed requests in 3 of 3 |     0 |  4,758 |  0.2 |      680,169 |
| `tuned-jdbc`  | 512 MiB | usable                    | 1,793 |     21 |  1.0 |            2 |
|               | 144 MiB | usable                    | 1,741 |     22 |  1.0 |           28 |
|               | 128 MiB | usable                    | 1,767 |     21 |  1.0 |          318 |
|               | 112 MiB | usable                    | 1,803 |     21 |  1.0 |        9,649 |
|               | 104 MiB | usable                    | 1,562 |     41 |  2.4 |      101,124 |
|               |  96 MiB | failed requests in 1 of 3 |    57 |  3,170 |  1.2 |      559,199 |
| `tuned-plain` | 512 MiB | usable                    | 1,838 |     29 |  1.0 |            1 |
|               |  96 MiB | usable                    | 2,136 |     25 |  1.1 |            8 |
|               |  88 MiB | usable                    | 2,100 |     25 |  1.1 |           28 |
|               |  80 MiB | usable                    | 2,098 |     25 |  1.1 |          663 |
|               |  72 MiB | OOM-killed, 3 of 3        |     – |      – |    – |            – |
| `native`      | 512 MiB | usable                    | 1,315 |     33 |  0.0 |           71 |
|               | 128 MiB | usable                    | 1,353 |     35 |  0.0 |        1,488 |
|               | 112 MiB | usable                    | 1,392 |     37 |  0.0 |        3,312 |
|               |  96 MiB | usable                    | 1,353 |     39 |  0.0 |        9,805 |
|               |  80 MiB | OOM-killed, 1 of 3        | 1,234 |     43 |  0.0 |       28,220 |

Look at `tuned` between 192 and 176 MiB. **It wasn't OOM-killed at 176. It was much worse than that.** Private memory still fit, but almost nothing
was left for file pages, so the kernel kept throwing out the JVM's own code and reading it back: around 500,000 major page faults in a minute.
40 requests per second, multi-second p99, and GC time still under 1%, so your GC dashboard looks great. If a small Java container
gets inexplicably slow, check `majflt` or `container_memory_failures_total` before you blame the garbage collector.

**The fixed-address flag only matters near the bottom.** Without it, `tuned` had 200 MiB of private memory instead of about 163, and still passed
three out of three runs at both 256 and 224 MiB, with no loss of speed. `tuned-jdbc` passed all three at 128 MiB without it too. I didn't look for either floor below that.

The native image has a similar floor to the `JdbcClient` version, with Hibernate still in, and starts in about a second. The price is a build that
took six and a half to eight minutes here, against about a minute for the jar.

## Does it hold?

One run of 15 minutes of continuous load for each:

| Configuration                           |   Limit |                  Requests | Failed | req/s | p99 ms | GC % |
| --------------------------------------- | ------: | ------------------------: | -----: | ----: | -----: | ---: |
| `defaults`                              | 384 MiB |                 1,338,569 |      0 | 1,487 |     27 |  2.1 |
| `defaults`                              | 352 MiB |                 1,310,853 |      0 | 1,457 |     27 |  2.1 |
| `defaults`                              | 320 MiB | **OOM-killed after 98 s** |      – |     – |      – |    – |
| `tuned`                                 | 256 MiB |                 1,188,443 |      0 | 1,320 |     24 |  1.6 |
| `tuned`                                 | 208 MiB |                 1,158,931 |      0 | 1,288 |     25 |  1.6 |
| `tuned`                                 | 192 MiB |                   989,906 |      0 | 1,100 |     29 |  1.5 |
| `tuned-jdbc`                            | 128 MiB |                 1,372,543 |      0 | 1,525 |     25 |  0.9 |
| `tuned-jdbc`                            | 104 MiB |                 1,441,380 |      0 | 1,602 |     23 |  1.0 |
| `tuned`, no fixed address (recommended) | 256 MiB |                 1,167,592 |      0 | 1,297 |     24 |  1.5 |

The tuned versions survived everywhere, including at their floors. **The defaults didn't hold at 320 MiB.** They'd passed three
out of three one-minute runs there, and then the kernel killed them 98 seconds into the long one. That's why the table at the top says 352. Even there
it was tight: 322 MiB of the 352 was private memory. A one-minute test isn't enough to pick a limit.

I didn't soak `tuned-jdbc` without the fixed-address flag, so its 128 MiB recommendation rests on the three one-minute runs.

# The configuration

This is the 256 MiB version. First, train the AOT cache when you build the image. It has to use the same collector and header
flags as production, or the JVM ignores it:

```dockerfile
FROM eclipse-temurin:25.0.5.1_2-jre-noble
WORKDIR /app
COPY --from=build /out/jvm .
RUN java -XX:+UseSerialGC -XX:+UseCompactObjectHeaders -XX:AOTCacheOutput=/app/app.aot \
      -Dspring.context.exit=onRefresh \
      -Dspring.jpa.properties.hibernate.boot.allow_jdbc_metadata_access=false \
      -Dspring.jpa.database-platform=org.hibernate.dialect.PostgreSQLDialect \
      -jar app.jar
ENTRYPOINT ["java", "-jar", "/app/app.jar"]
```

The two JPA properties let training start without a database. `/out/jvm` is the
[extracted jar](/posts/docker-jar-packaging-benchmark). Then run it:

```yaml
services:
  app:
    mem_limit: 256m
    memswap_limit: 256m
    environment:
      JAVA_TOOL_OPTIONS: >-
        -Xmx56m
        -XX:+UseSerialGC
        -XX:+UseCompactObjectHeaders
        -XX:TieredStopAtLevel=1
        -XX:TrimNativeHeapInterval=5000
        -XX:AOTCache=/app/app.aot
      MALLOC_ARENA_MAX: "1"
      SERVER_TOMCAT_THREADS_MAX: "10"
```

| Setting                        | Why                                                                  |
| ------------------------------ | -------------------------------------------------------------------- |
| `-Xmx56m`                      | **Change this one.** Just above this app's GC cliff, not yours       |
| `UseSerialGC`                  | Already the default on JDK 25 at this size. Protects you from JDK 27 |
| `UseCompactObjectHeaders`      | Smaller live set, so a smaller heap works                            |
| `TieredStopAtLevel=1`          | No C2: the biggest single saving                                     |
| `TrimNativeHeapInterval=5000`  | Returns freed native memory every 5 seconds                          |
| `AOTCache`                     | Faster start, and less private memory                                |
| `MALLOC_ARENA_MAX=1`           | One glibc memory pool instead of several                             |
| `SERVER_TOMCAT_THREADS_MAX=10` | Keeps a traffic spike from filling the heap                          |

To size the heap for your own app, put it under load, run `jcmd 1 GC.run` and then `jcmd 1 GC.heap_info`, and look at what's used. My live set was
31 MiB. 40 was too small, 48 was fine, and I set 56 for some slack. Then watch time spent in GC, not just whether it stays up.

On Kubernetes, the same environment variables belong in the container spec with `limits.memory: 256Mi`. I haven't run this there. If you use pod-level
limits, [give the JVM container its own](/posts/kubernetes-pod-level-resources-jvm).

# What you give up

- **Headroom.** A 56 MiB heap has no room for a big upload, an unpaged query or a cache. One bad request can take the app down.
- **Peak throughput**, without C2. That was 1,297 requests per second against 1,457 in the 15-minute runs, and it'd be a bigger gap in compute-heavy code.
- **Diagnostics.** There's no space for a profiler or a heap dump at these limits, and `jcmd` isn't in the JRE image.
- **Simplicity.** An AOT cache is another build step, about 118 MB of image, and it goes stale without an error.

# How this fits my earlier numbers

In the [packaging benchmark](/posts/docker-jar-packaging-benchmark), a bigger app with Spring Security idled at 297 MB as an extracted jar. This one
idles at 258 MiB, and it's a smaller app, so that's consistent.

One result looks contradictory. There, the AOT cache _lowered_ idle memory from 297 to 271 MB, and here it raised RSS from 258 to 270 MiB. The two posts count
differently: that one used the container's memory figure, and this one uses RSS, which includes every mapped page of the archive. Private memory
did go down here too, from 313 to 300 MiB under load.

# What I'd do

**For a small service like this one: 256 MiB, and no code changes.** That's half of the 512 MiB I'd give the untuned app, it starts faster, and there's
slack above the real floor. You pay with some peak throughput.

**If you do only one thing**, set `-XX:TieredStopAtLevel=1` and measure your throughput. It's one flag, and it's most of the saving. Measure for minutes, not seconds.

**For a new, small service where memory really counts**, skip Hibernate. `JdbcClient` at 128 MiB beats anything you can do to JPA with flags.

**Don't run at the floor.** The distance between "fine" and "40 requests per second" was 16 MiB.

And the companion question: at 256 MiB for this and 140 for
[the small Postgres](/posts/postgres-on-less-than-150mb-of-memory), an API and its database add up to under 400 MiB. I measured them separately, not
together.

# What I didn't test

- ARM, cgroup v2, or a Raspberry Pi. The harness supports cgroup v2, but these numbers come from v1.
- Spring Security, Kafka, or anything else that loads thousands more classes. Expect your numbers to be higher.
- Runs longer than 15 minutes, so a slow leak wouldn't show up.
- Postgres on a real disk. It ran in memory to keep storage out of the results.

# Run it yourself

You need Docker and Python 3.11+. For the recommended setup:

```bash
git clone https://github.com/StevenPG/DemosAndArticleContent
cd DemosAndArticleContent/blog/spring-boot-minimal-memory
docker compose up --build -d
curl localhost:8080/api/flights/1
```

For the benchmark:

```bash
python3 scripts/bench.py build
python3 scripts/bench.py rows --only baseline,c1-only,jdbc
python3 scripts/bench.py limits tuned 512 256 192 176
python3 scripts/bench.py report
```

If you write your own version, watch out for the page cache. My first limit search said the app was happy at 184 MiB, and I couldn't trust it:
`libjvm.so` and the jars were still cached from the previous container and charged to _its_ cgroup, so mine got them for free. The harness
now removes the old container and drops the cache before every limit run.

The absolute numbers will be different on your machine and with your app. The order of what matters should hold: how many classes you load, then
the compiler, then the heap, and everything else a long way behind.
