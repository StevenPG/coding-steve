---
author: StevenPG
pubDatetime: 2026-12-22T12:00:00.000Z
title: "Spring Batch 5 to 6 Migration Guide: Every Breaking Change"
slug: spring-batch-5-to-6-migration-guide
featured: false
draft: false
ogImage: /assets/default-og-image.png
tags:
  - software
  - java
  - spring boot
  - spring batch
  - migration
description: "A tested Spring Batch 5 to 6 migration guide: an ordered checklist, the schema script, chunk() and JobLauncher deprecations, retry changes, and four upgrade problems that raise no error, each reproduced on PostgreSQL."
---

# Spring Batch 5 to 6 Migration Guide: Every Breaking Change

## Table of Contents

[[toc]]

## Introduction

My goal is to make posts like this the SIMPLEST place on the internet to learn how to do things that caused me trouble. Spring Batch 6 is a migration where the compiler finds the easy problems. The expensive ones start up fine, exit with code 0, and write the wrong rows.

To find those, I wrote one order import job twice, on Spring Batch 5.2.6 (Spring Boot 3.5.16) and on Spring Batch 6.1.1 (Spring Boot 4.2.1). Then I ran both jars, one after the other, against the same PostgreSQL 18 database, the way a production upgrade does. Every result below marked **Tested** comes from that project, and the output is copied from it. The rest links to the official source. The code is at [DemosAndArticleContent/blog/spring-batch-5-to-6-migration](https://github.com/StevenPG/DemosAndArticleContent/tree/main/blog/spring-batch-5-to-6-migration).

**Four changes raise no error at all.** Check these even if you skip the rest:

| What you do                                               | What Batch 6 does                                    | Section                                                          |
| --------------------------------------------------------- | ---------------------------------------------------- | ---------------------------------------------------------------- |
| Keep `spring-boot-starter-batch` on Boot 4                | Stores no metadata, so nothing stops a duplicate run | [Starter](#the-starter-changed-meaning)                          |
| Re-run parameters that Batch 5 completed                  | Runs the job again                                   | [Job keys](#batch-6-does-not-recognize-batch-5-job-instances)    |
| Pass parameters to a job with an incrementer              | Ignores your parameters                              | [Incrementers](#jobs-with-an-incrementer-ignore-your-parameters) |
| Keep a listener that overrides `afterChunk(ChunkContext)` | Never calls it on the new step                       | [ChunkListener](#chunklistener-runs-inside-the-transaction)      |

This post is only about upgrading. For how to build jobs with Batch 6, see [The Ultimate Guide to Spring Batch 6](/posts/ultimate-guide-spring-batch-6).

## Upgrade Checklist

**Before you upgrade, still on Batch 5**

1. Get to the latest Spring Boot 3.5.x and fix every deprecation warning.
2. Restart each failed job until it completes, or abandon it. Batch 6 [cannot resume it](#batch-6-does-not-recognize-batch-5-job-instances).
3. List the jobs that rely on "this instance is already complete" to prevent duplicates, and the jobs that use a `JobParametersIncrementer`.
4. Back up the `BATCH_*` tables.

**Change the code**

5. Move to Spring Boot 4. The [Spring Boot 4 migration guide](/posts/ultimate-guide-spring-boot-4-migration) covers the parts outside Batch.
6. Replace `spring-boot-starter-batch` with [`spring-boot-starter-batch-jdbc`](#the-starter-changed-meaning).
7. Rewrite the [moved packages](#moved-packages). There is a script for that.
8. Fix what no longer compiles: [removed APIs](#removed-and-renamed-apis), [`@EnableBatchProcessing` attributes](#enablebatchprocessing-and-defaultbatchconfiguration) and [`JobParameter` calls](#jobparameter-is-a-record).
9. Remove the incrementer from any job that takes [parameters from outside](#jobs-with-an-incrementer-ignore-your-parameters).

**Change the database, with every Batch 5 application stopped**

10. Run the [6.0 migration script](#database-schema-changes) for your database.
11. Decide what to do about [existing job keys](#batch-6-does-not-recognize-batch-5-job-instances).

You can release at this point. Steps built with `chunk(int, PlatformTransactionManager)` still behave as they did in Batch 5.

**Then move each step to the new implementation**

12. Change `chunk(n, transactionManager)` to [`chunk(n).transactionManager(transactionManager)`](#chunkint-platformtransactionmanager-is-deprecated).
13. Subtract 1 from every [`retryLimit`](#the-retry-limit-counts-retries-not-attempts), and check that each retried write [is safe to repeat](#retries-run-inside-the-chunk-transaction).
14. Move [`ChunkListener`](#chunklistener-runs-inside-the-transaction) code to the new methods, and stop [listeners from throwing](#a-listener-exception-now-fails-the-step).
15. Replace `JobLauncher` with [`JobOperator`](#joblauncher-to-joboperator), and `JobLauncherTestUtils` with [`JobOperatorTestUtils`](#joblaunchertestutils-to-joboperatortestutils).

## Versions and the Java Baseline

**Spring Batch 6 still runs on Java 17.** The [official migration guide](https://github.com/spring-projects/spring-batch/wiki/Spring-Batch-6.0-Migration-Guide) says so in its first paragraph, and my whole test suite compiles and runs on JDK 17. You do not need Java 21.

| Spring Boot | Spring Batch | Spring Framework |
| ----------- | ------------ | ---------------- |
| 3.5.16      | 5.2.6        | 6.2.19           |
| 4.0.0       | 6.0.0        | 7.0.1            |
| 4.1.0       | 6.0.4        | 7.0.8            |
| 4.2.1       | 6.1.1        | 7.1.1            |

Use the newest patch. The new chunk step had serious bugs in early 6.0 releases, including [lost items on restart](https://github.com/spring-projects/spring-batch/issues/5182) (fixed in 6.0.2) and [reads silently lost on retry](https://github.com/spring-projects/spring-batch/issues/5627) (fixed in 6.0.7 and 6.1.0).

## The Starter Changed Meaning

On Boot 4, `spring-boot-starter-batch` runs Batch **without a database**. The one you had is now called `spring-boot-starter-batch-jdbc`:

```kotlin
// Boot 3
implementation("org.springframework.boot:spring-boot-starter-batch")

// Boot 4: the same behavior as before
implementation("org.springframework.boot:spring-boot-starter-batch-jdbc")
```

The [Boot 4.0 migration guide](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.0-Migration-Guide) does mention it: "Spring Batch will no longer store metadata in your existing database."

**Tested.** I kept the old starter name and ran the import twice for the same day:

```text
spring-boot-starter-batch on Boot 4.2, same runDate twice
  exit codes 0 and 0, batch_job_execution rows 0, orders rows 40
```

There are 20 orders in the file. Both runs succeeded, neither logged a warning, and every order is in the table twice. A configured `DataSource` makes no difference.

If you don't use restarts or run history, the new default is a good simplification. Just choose it on purpose.

## Database Schema Changes

One sequence was renamed: `BATCH_JOB_SEQ` is now `BATCH_JOB_INSTANCE_SEQ`. Without the rename, the first launch fails. **Tested:**

```text
org.postgresql.util.PSQLException: ERROR: relation "batch_job_instance_seq" does not exist
```

The scripts ship inside `spring-batch-core`, under `org/springframework/batch/core/migration/6.0/`, and are [on GitHub](https://github.com/spring-projects/spring-batch/tree/main/spring-batch-core/src/main/resources/org/springframework/batch/core/migration/6.0). For PostgreSQL it is one line:

```sql
ALTER SEQUENCE BATCH_JOB_SEQ RENAME TO BATCH_JOB_INSTANCE_SEQ;
```

Some databases need more:

| Database       | What the 6.0 script does                                                                                                    |
| -------------- | --------------------------------------------------------------------------------------------------------------------------- |
| PostgreSQL     | Renames the sequence                                                                                                        |
| MySQL, MariaDB | Renames the table that stands in for the sequence                                                                           |
| Oracle         | Renames the sequence and adds an index on `BATCH_JOB_EXECUTION_PARAMS`                                                      |
| SQL Server     | Renames the sequence and changes the text columns from `VARCHAR` to `NVARCHAR`, which drops and re-adds a unique constraint |
| H2             | Creates a new sequence from the old value, then drops the old one                                                           |
| Db2            | The script only suits Informix. Db2 LUW cannot rename a sequence, so you have to create a new one from the last value       |

I ran only the PostgreSQL script. Take the scripts from the version you deploy, because several were corrected after 6.0.0: [SQL Server in 6.0.3](https://github.com/spring-projects/spring-batch/issues/5276), [H2 in 6.0.7 and 6.1.1](https://github.com/spring-projects/spring-batch/issues/5698). If you use a custom table prefix, change the names in the script to match. If you use Flyway or Liquibase, copy the script into a normal migration.

Batch 6.1 has no schema changes of its own.

### Don't use initialize-schema=always instead

It looks like a shortcut, because it creates the missing sequence. It creates it **starting at 1**, next to a table that already has rows. **Tested:**

```text
initialize-schema=always instead of the migration
  exit 1
  ERROR: duplicate key value violates unique constraint "batch_job_instance_pkey"
  Detail: Key (job_instance_id)=(1) already exists.
```

### Running Batch 5 and Batch 6 on one database

After the rename, Batch 5 applications stop working. If several applications share one metadata schema and you can't move them together, leave the sequence alone and tell Batch 6 to use the old name. This arrived in [6.0.3](https://github.com/spring-projects/spring-batch/pull/5332), and the migration guide doesn't mention it:

```bash
export SPRING_BATCH_JDBC_SCHEMA_LEGACY=true
```

The system property `spring.batch.jdbc.schema.legacy=true` does the same. It has to be a real system property (`-D`), because Batch reads it directly and not through Spring's `Environment`, so `application.yml` has no effect.

**Tested.** I ran Batch 5, then Batch 6, then Batch 5 again. All three worked, with instance ids 1, 2 and 3. Batch 6 confirms it in the log:

```text
Using legacy name for job instance incrementer: JOB_SEQ
```

## Batch 6 Does Not Recognize Batch 5 Job Instances

This is the change I'd worry about most in production.

Batch identifies a job instance by `JOB_KEY`, an MD5 hash of its identifying parameters. Batch 6 turns the parameters into a different string before hashing. So the same job with the same parameters gets a different key:

```text
Batch 5: runDate={value=2026-12-01, type=class java.time.LocalDate, identifying=true};
Batch 6: JobParameter{name='runDate', value=2026-12-01, type=class java.time.LocalDate, identifying=true}
```

The Batch team [confirmed it](https://github.com/spring-projects/spring-batch/issues/5283), and the migration guide now says you can't restart Batch 5's failed instances. The guide doesn't mention completed ones, and those are the bigger risk.

**Tested, a completed run.** Batch 5 imported December 1. I ran the same date again on each version:

```text
Batch 5: JobInstanceAlreadyCompleteException: A job instance already exists and is complete ...
Batch 6: exit 0, orders rows 40 (20 expected)
```

**Tested, a failed run.** Batch 5 failed at order 13, with 10 orders committed. Batch 6 got the same parameters. It didn't resume and didn't complain. It started a new instance from the first row:

```text
orders rows 30 (20 expected)
job_instance_id, job_execution_id, status, read_count, write_count
1, 1, FAILED, 15, 10
2, 2, COMPLETED, 20, 20
```

Jobs with no identifying parameters keep the same key, and jobs where every run has a unique parameter are not affected.

### What to do about it

**Finish or abandon failed runs before the upgrade.** That is the official advice. This query finds them, using the last execution of each instance:

```sql
SELECT i.job_name, i.job_instance_id, e.job_execution_id, e.status
FROM batch_job_instance i
JOIN batch_job_execution e ON e.job_execution_id = (
    SELECT max(job_execution_id) FROM batch_job_execution WHERE job_instance_id = i.job_instance_id)
WHERE e.status NOT IN ('COMPLETED', 'ABANDONED');
```

**For completed runs, choose one:**

- **Make the job safe to repeat**, with an upsert or a delete before the insert. This is the best fix, and it doesn't depend on Batch at all.
- **Don't re-run old parameters** after the upgrade. This is enough for many daily jobs, but someone has to remember it.
- **Recalculate the keys.** My demo has a [`JobKeyMigration`](https://github.com/StevenPG/DemosAndArticleContent/blob/main/blog/spring-batch-5-to-6-migration/batch6-job/src/main/java/com/example/orders/JobKeyMigration.java) class that updates `JOB_KEY` once, and only where the stored key is exactly what Batch 5 would have produced.

**Tested.** After `JobKeyMigration`, Batch 6 refused the completed date again. It also resumed the failed run where it stopped: 10 more orders, no duplicates.

```text
job_instance_id, job_execution_id, status, read_count, write_count
1, 1, COMPLETED, 20, 20
2, 2, FAILED, 15, 10
2, 3, COMPLETED, 10, 10
```

That is my workaround and not something the Batch team supports. It edits framework tables, so back up `BATCH_JOB_INSTANCE` and try it on a copy first. I tested it with one `LocalDate` parameter and a simple reader. The key format may also change again in Batch 7, where there is [an open issue](https://github.com/spring-projects/spring-batch/issues/5678) for it.

## Jobs With an Incrementer Ignore Your Parameters

A `RunIdIncrementer` plus parameters on the command line is a very common setup:

```java
new JobBuilder("dailyReportJob", jobRepository)
    .incrementer(new RunIdIncrementer())
    .start(reportStep)
    .build();
```

```bash
java -jar app.jar runDate=2026-12-03,java.time.LocalDate
```

On Boot 3, the job got both `run.id` and your `runDate`. In Batch 6, an incrementer means that the framework calculates **all** the parameters, and [anything you pass is ignored](https://github.com/spring-projects/spring-batch/issues/4910).

**Tested.** It is worse than losing the parameter. The incrementer starts from the _previous_ run's parameters, so the job silently repeated the last date:

```text
WARN ... Attempting to launch job: [dailyReportJob] which defines an incrementer with
additional parameters: [...runDate, value=2026-12-03...]. Additional parameters will be ignored.

batch, run_date
batch 5, 2026-12-01
batch 5, 2026-12-02
batch 6, 2026-12-02
```

I asked for December 3 and got December 2 again, with exit code 0 and one `WARN` line.

**The fix:** remove `.incrementer(...)` from any job that takes parameters from outside. If you need to run the same date more than once, pass your own unique parameter as well, such as `run.id=42,java.lang.Long`. Search your logs for `Additional parameters will be ignored` to find the jobs you missed.

## chunk(int, PlatformTransactionManager) Is Deprecated

This is the warning most people see first. `javac` prints it like this:

```text
warning: [removal] <I,O>chunk(int,PlatformTransactionManager) in StepBuilder has been deprecated and marked for removal
            .<String, String>chunk(10, transactionManager)
            ^
```

In an IDE you may see the same warning worded like this:

```text
'chunk(int, org.springframework.transaction.PlatformTransactionManager)' is deprecated since version 6.0 and marked for removal
```

The fix is to split the call in two:

```java
// Batch 5
new StepBuilder("importStep", jobRepository)
    .<Order, Order>chunk(5, transactionManager)
    .reader(orderReader)
    .writer(orderWriter)
    .build();

// Batch 6
new StepBuilder("importStep", jobRepository)
    .<Order, Order>chunk(5)
    .transactionManager(transactionManager)
    .reader(orderReader)
    .writer(orderWriter)
    .build();
```

**This is not only a rename.** The two methods build different steps:

|          | `chunk(5, transactionManager)`        | `chunk(5)`                 |
| -------- | ------------------------------------- | -------------------------- |
| Builder  | `SimpleStepBuilder`                   | `ChunkOrientedStepBuilder` |
| Behavior | Same as Batch 5                       | New implementation         |
| Future   | Deprecated, removal scheduled for 7.0 | The supported one          |

So you don't have to switch every step on the day you upgrade. The old method is the safer first step, and the changes in the next four sections apply only once you switch.

**Don't leave out `transactionManager(...)`.** It is optional now, so the code compiles without it, and the step then uses a `ResourcelessTransactionManager`. Your writes are no longer covered by a chunk transaction.

### Builder methods that are gone

I compared the two builders. These exist after `.faultTolerant()` on the old one and not on the new one:

| Missing method                                                                        | What to do                                                                          |
| ------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `noSkip`, `noRetry`                                                                   | List only what you want skipped or retried, or pass a `SkipPolicy` or `RetryPolicy` |
| `backOffPolicy`                                                                       | Set the delay in Spring Framework's `RetryPolicy` and pass it to `retryPolicy(...)` |
| `noRollback`                                                                          | No replacement                                                                      |
| `retryContextCache`, `keyGenerator`                                                   | Not needed, because retry no longer keeps state between transactions                |
| `chunkOperations`, `stepOperations`, `exceptionHandler`, `readerIsTransactionalQueue` | No replacement                                                                      |

Two types changed as well. `RetryPolicy` now comes from Spring Framework (`org.springframework.core.retry`) and not Spring Retry. And `taskExecutor(...)` needs an `AsyncTaskExecutor`, so a variable typed as `TaskExecutor` no longer compiles.

## The Retry Limit Counts Retries, Not Attempts

In Batch 5, `retryLimit(3)` meant three attempts in total. On the new step it means three retries **after** the first attempt.

**Tested,** with a call that always fails and `retryLimit(3)`:

| Step                                     | Attempts |
| ---------------------------------------- | -------- |
| Batch 5                                  | 3        |
| Batch 6, `chunk(10, transactionManager)` | 3        |
| Batch 6, `chunk(10)`                     | **4**    |

A processor and a writer give the same numbers. I tested the middle row with a writer only. To keep your old behavior, use one less: `retryLimit(3)` becomes `retryLimit(2)`.

## Retries Run Inside the Chunk Transaction

Batch 5 rolled the transaction back before each retry of a write. Batch 6 calls the writer again [in the same transaction](https://docs.spring.io/spring-batch/reference/step/chunk-oriented-processing/retry-logic.html#retryAndTransactions). That breaks two kinds of code that used to work.

**A failed SQL statement can't be retried on PostgreSQL.** PostgreSQL refuses everything in a transaction after an error, so each retry fails too. **Tested,** with a writer whose first attempt runs a bad statement and whose second attempt is fine:

| Step                                        | Result                           |
| ------------------------------------------- | -------------------------------- |
| Batch 5, `retry(DataAccessException.class)` | `COMPLETED`, 2 attempts, 2 rows  |
| Batch 6, `retry(DataAccessException.class)` | **`FAILED`**, 4 attempts, 0 rows |
| Batch 6, `skip(DataAccessException.class)`  | `COMPLETED`, 2 rows, 0 skipped   |

The last row is the documented replacement. With `skip`, Batch rolls back and tries each item again in its own transaction. Here every item then succeeded, so nothing was actually skipped. If you retried deadlocks on PostgreSQL, this affects you.

**A half-finished write is not undone.** **Tested,** with a writer that inserts `a`, fails, and then writes both items on the retry:

```text
Batch 5: COMPLETED, rows [a, b]
Batch 6: COMPLETED, rows [a, a, b]
```

A duplicate row, and a green job. Retry a writer only when a failed attempt leaves nothing behind. Otherwise use `skip`.

## A Listener Exception Now Fails the Step

In Batch 5, an exception from an `ItemProcessListener` counted as a failure of that item, so it could be skipped. In Batch 6 it is always fatal.

**Tested,** with `skip(Exception.class)` and a listener that throws for one of three items:

```text
Batch 5: COMPLETED, skipped 1, rows 2
Batch 6: FAILED, skipped 0, rows 0, FatalStepExecutionException <- IllegalStateException: audit log unavailable
```

Catch and log inside your listeners. If a problem there really should skip the item, move that code to the processor.

## ChunkListener Runs Inside the Transaction

The callbacks have new signatures, and `afterChunk` moved to before the commit:

```java
// Batch 5
public void afterChunk(ChunkContext context) { }

// Batch 6
public void afterChunk(Chunk<Order> chunk) { }
```

**Tested:**

|                     | Batch 5                           | Batch 6, new step                     |
| ------------------- | --------------------------------- | ------------------------------------- |
| `beforeChunk`       | In transaction                    | In transaction                        |
| `afterChunk`        | No transaction, already committed | **In transaction, not committed yet** |
| `afterChunk` throws | Step fails, rows stay             | Step fails, **rows roll back**        |

So don't send a notification from `afterChunk` any more, because the commit can still fail. The migration guide suggests a `TransactionExecutionListener` on the transaction manager. `afterChunkError(ChunkContext)` became `onChunkError(Exception, Chunk)`, and its database writes roll back with the chunk unless you use `REQUIRES_NEW`.

### The old methods compile but are never called

The Batch 5 methods still exist on the interface, deprecated. The new step doesn't call them. **Tested,** with a listener that overrides `afterChunk(ChunkContext)`:

```text
chunk(1):                     0 calls
chunk(1, transactionManager): 3 calls
```

Your only hint is a deprecation warning. If you log progress or record metrics in a `ChunkListener`, move it in the same commit that changes `chunk()`.

## @EnableBatchProcessing and DefaultBatchConfiguration

With Spring Boot and its auto-configuration, skip this section. You don't need either of them.

Both now set up a **resourceless** job repository by default, which stores nothing. **Tested:** `@EnableBatchProcessing` alone, and a plain `DefaultBatchConfiguration` subclass, both give you a `ResourcelessJobRepository`, even with a `DataSource` bean in the context. Both also turn off Boot's Batch auto-configuration.

The JDBC settings moved to a new annotation and a new base class:

```java
// Batch 5
@EnableBatchProcessing(dataSourceRef = "batchDataSource", taskExecutorRef = "batchTaskExecutor")

// Batch 6
@EnableBatchProcessing(taskExecutorRef = "batchTaskExecutor")
@EnableJdbcJobRepository(dataSourceRef = "batchDataSource")
```

```java
// Batch 5
class BatchConfiguration extends DefaultBatchConfiguration { }

// Batch 6
class BatchConfiguration extends JdbcDefaultBatchConfiguration { }
```

If you set `dataSourceRef`, the compiler tells you (`cannot find symbol: method dataSourceRef()`). If you didn't, it can't, so search for both names by hand.

`@EnableBatchProcessing(modular = true)` is deprecated, in favor of [context hierarchies and `GroupAwareJob`](https://github.com/spring-projects/spring-batch/wiki/Spring-Batch-6.0-Migration-Guide#changes-related-to-the-modular-batch-configurations-through-enablebatchprocessingmodular--true).

## JobLauncher to JobOperator

**`JobLauncher` is deprecated, not removed.** `JobOperator` now extends it, and `JobRepository` now extends `JobExplorer`:

| Type                                                | Status in 6.1                                      | Use                                                |
| --------------------------------------------------- | -------------------------------------------------- | -------------------------------------------------- |
| `JobLauncher`                                       | Deprecated                                         | `JobOperator`                                      |
| `TaskExecutorJobLauncher`                           | Deprecated                                         | `TaskExecutorJobOperator`                          |
| `JobExplorer`                                       | Deprecated, and moved to `core.repository.explore` | `JobRepository`                                    |
| `CommandLineJobRunner`                              | Deprecated                                         | `CommandLineJobOperator`                           |
| `JobOperator` methods that take a job name or an id | Deprecated                                         | The versions that take a `Job` or a `JobExecution` |
| `JobBuilderFactory`, `StepBuilderFactory`           | Already gone in **5.2**                            | `JobBuilder`, `StepBuilder`                        |

**These may not last until Batch 7.** The Javadoc in 6.1.1 schedules all the deprecated ones for removal "in 6.2 or later", and the same goes for `JobLauncherTestUtils` and the old `ChunkListener` methods. The old `chunk` method has until 7.0. So do these first.

```java
// Batch 5
jobLauncher.run(orderImportJob, parameters);

// Batch 6
jobOperator.start(orderImportJob, parameters);
```

**Tested.** Injecting a `JobLauncher` still works: you get the `jobOperator` bean. Injecting a `JobExplorer` gives you the `jobRepository` bean. There is no separate `jobLauncher` bean, so a `@Qualifier("jobLauncher")` has to go.

The two calls differ for one kind of job. If the job has an incrementer, `start` ignores your parameters and the deprecated `run` still uses them. Fix the [incrementer](#jobs-with-an-incrementer-ignore-your-parameters) before you change the call.

## JobLauncherTestUtils to JobOperatorTestUtils

`JobLauncherTestUtils` is **also deprecated and not removed**. `@SpringBatchTest` now registers a `JobOperatorTestUtils`, which extends the old class. **Tested:** a test that still injects `JobLauncherTestUtils` and calls `launchJob(parameters)` compiles with a warning and passes.

| Batch 5                                | Batch 6                                                       |
| -------------------------------------- | ------------------------------------------------------------- |
| `launchJob(parameters)`                | `startJob(parameters)`                                        |
| `launchStep("importStep")`             | `startStep("importStep")`                                     |
| `launchStep("importStep", parameters)` | `startStep("importStep", parameters, new ExecutionContext())` |

JUnit 4 support in `@SpringBatchTest` is deprecated too.

## Moved Packages

Almost every import changes. The unchanged Batch 5 job gave me 27 compiler errors for a job with two steps.

| Batch 5                                                                                                                        | Batch 6                                |
| ------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------- |
| `batch.item`, `batch.repeat`, `batch.support`, `batch.poller`                                                                  | `batch.infrastructure.item`, and so on |
| `Job`, `JobExecution`, `JobInstance` in `batch.core`                                                                           | `batch.core.job`                       |
| `JobParameters`, `JobParameter`, `JobParametersBuilder` in `batch.core`                                                        | `batch.core.job.parameters`            |
| `RunIdIncrementer` in `batch.core.launch.support`                                                                              | `batch.core.job.parameters`            |
| `Step`, `StepExecution`, `StepContribution` in `batch.core`                                                                    | `batch.core.step`                      |
| All `*Listener` types in `batch.core`                                                                                          | `batch.core.listener`                  |
| `batch.core.explore`                                                                                                           | `batch.core.repository.explore`        |
| `Partitioner`, `PartitionStep` in `batch.core.partition.support`                                                               | `batch.core.partition`                 |
| `JobInstanceAlreadyCompleteException`, `JobRestartException`, `JobExecutionAlreadyRunningException` in `batch.core.repository` | `batch.core.launch`                    |
| JDBC and MongoDB DAOs in `batch.core.repository.dao`                                                                           | `...dao.jdbc` and `...dao.mongodb`     |

The demo has a script for this. It edits files in place, so commit first:

```bash
scripts/rewrite-imports.sh path/to/your/src
```

I checked [`rewrite-imports.sh`](https://github.com/StevenPG/DemosAndArticleContent/blob/main/blog/spring-batch-5-to-6-migration/scripts/rewrite-imports.sh) against all 685 classes that exist in both 5.2.6 and 6.1.1, and it gets each one right. **Tested:** after running it, my Batch 5 job compiles against Batch 6 with one message, the `chunk` deprecation. It can't fix wildcard imports like `org.springframework.batch.core.*`.

## Removed and Renamed APIs

These are the ones you're most likely to use. The [official list](https://github.com/spring-projects/spring-batch/wiki/Spring-Batch-6.0-Migration-Guide#removed-apis) has them all.

| Removed                                                                                                                               | Use                                                  |
| ------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------- |
| `new JobBuilder(name)`, `new StepBuilder(name)`                                                                                       | The constructors that take a `JobRepository`         |
| `throttleLimit(int)`                                                                                                                  | Limit the threads in your `TaskExecutor`             |
| `JobExecutionListenerSupport`, `StepExecutionListenerSupport`, `ChunkListenerSupport`, `SkipListenerSupport`, `RepeatListenerSupport` | Implement the interface, whose methods have defaults |
| `JobRegistryBeanPostProcessor`                                                                                                        | Delete it. The registry fills itself                 |
| `MongoItemReader`                                                                                                                     | `MongoPagingItemReader` or `MongoCursorItemReader`   |
| `Neo4jItemReader`, `Neo4jItemWriter`                                                                                                  | No replacement in Batch                              |
| `lobHandlerRef`, `setLobHandler`                                                                                                      | Delete it                                            |
| `JobParametersBuilder.getNextJobParameters(job)`                                                                                      | `jobOperator.startNextInstance(job)`                 |
| `JobParametersInvalidException`                                                                                                       | Renamed to `InvalidJobParametersException`           |
| `ChunkHandler` (integration)                                                                                                          | Renamed to `ChunkRequestHandler`                     |

A few methods also take a `JobOperator` where they took a `JobLauncher`. The common one is `JobStepBuilder.launcher(...)`, now `operator(...)`.

The `batch:` XML namespace still works. It is deprecated and [scheduled for removal in Batch 7](https://github.com/spring-projects/spring-batch/wiki/Spring-Batch-6.0-Migration-Guide#deprecated-features).

## JobParameter Is a Record

A parameter now knows its own name, and `JobParameters` holds a `Set` where it used to hold a `Map`:

```java
// Batch 5
Map<String, JobParameter<?>> all = jobParameters.getParameters();
Object value = jobParameters.getParameter("runDate").getValue();
new JobParameter<>(LocalDate.now(), LocalDate.class);

// Batch 6
Set<JobParameter<?>> all = jobParameters.parameters();
Object value = jobParameters.getParameter("runDate").value();
new JobParameter<>("runDate", LocalDate.now(), LocalDate.class);
```

`getType()` and `isIdentifying()` became `type()` and `identifying()`. The `JobParametersBuilder` methods most jobs use, such as `addString`, `addLong` and `addLocalDate`, haven't changed, and neither have `getString` and `getLong`.

The rest of the domain model [is stricter too](https://github.com/spring-projects/spring-batch/wiki/Spring-Batch-6.0-Migration-Guide#batch-domain-model-changes). Ids are `long` and can't be reassigned, and you can't create a `StepExecution` without its `JobExecution`. That mostly shows up in tests that build these objects by hand. Many readers and writers also take their required dependencies in the constructor now. If you use the builders, you won't notice.

## Metrics Need an ObservationRegistry

Batch 5 sent some of its metrics to Micrometer's static `Metrics.globalRegistry` with no configuration. Batch 6 needs an `ObservationRegistry` bean.

**With Spring Boot and Actuator, you have one.** **Tested:** both versions of my job publish the same six meters, including `spring.batch.job`, `spring.batch.step` and `spring.batch.item.read`.

**Without Boot, your metrics disappear.** **Tested:**

| Setup without Boot                          | Meters |
| ------------------------------------------- | ------ |
| Batch 5, global registry only               | 4      |
| Batch 6, global registry only               | **0**  |
| Batch 6, with an `ObservationRegistry` bean | 6      |

```java
@Bean
ObservationRegistry observationRegistry(MeterRegistry meterRegistry) {
    ObservationRegistry registry = ObservationRegistry.create();
    registry.observationConfig()
        .observationHandler(DefaultMeterObservationHandler.builder(meterRegistry).build());
    return registry;
}
```

The builder is new in Micrometer 1.18, which Boot 4.2 uses. On older versions, call `new DefaultMeterObservationHandler(meterRegistry)`.

If you chart `spring.batch.job.active` or `spring.batch.step.active`, they are off by default on Boot 4.2. Set `management.metrics.observations.include-active-long-task-timer=true` to get them back.

## Jackson 3 and the ExecutionContext

The JSON reader, the JSON writer and `JacksonExecutionContextStringSerializer` now use Jackson 3. There is no Jackson 2 version of the reader or writer. `Jackson2ExecutionContextStringSerializer` is still there, deprecated.

**Tested.** The Jackson 3 serializer read a context that Batch 5 wrote with Jackson 2, with every type intact:

```text
{@class=java.util.LinkedHashMap (String), lastId=42 (Long), orderReader.read.count=10 (Integer), runDate=2026-12-01 (LocalDate)}
```

The only difference is an extra `@class` entry, which matters if your code loops over the whole context.

**The default serializer now blocks your own classes.** Since [6.0.5](https://github.com/spring-projects/spring-batch/issues/5497), `DefaultExecutionContextSerializer` only reads types from an allowlist of JDK and Batch packages. **Tested,** with a `Checkpoint` record of mine in the context:

```text
IllegalArgumentException: Failed to deserialize object <- InvalidClassException: filter status: REJECTED
```

It writes the object without complaint and fails when it reads it back, so you find out during a restart. Store plain values, or allow your package:

```java
DefaultExecutionContextSerializer serializer = new DefaultExecutionContextSerializer();
serializer.setObjectInputFilter(ObjectInputFilter.Config.createFilter(
    "com.example.orders.*;" + DefaultExecutionContextSerializer.DEFAULT_FILTER_PATTERN));
```

With Boot, declare it as an `ExecutionContextSerializer` bean and it gets picked up.

## What Batch 6.1 Changes

Boot 4.2 brings Batch 6.1, so going from Boot 3.5 to 4.2 gets you these too. The full list is in [What's new in Spring Batch 6.1](https://docs.spring.io/spring-batch/reference/6.1/whatsnew.html).

**Can break your build or your job:**

- **Builder variables.** `targetType`, `fieldSetMapper`, `delimited`, `formatted`, `columnMapped` and `beanMapped` now return a different type. Chained calls are fine. Storing the result in a variable is not. **Tested:** `TargetTypeStage<String> cannot be converted to FlatFileItemReaderBuilder<String>`.
- **JDBC DAOs.** Classes like `JdbcJobInstanceDao` need a `JdbcClient` in the constructor. This matters only if you create them yourself.
- **Avro.** Reading or writing your own classes now fails until you trust them with `org.apache.avro.SERIALIZABLE_PACKAGES`.
- **Remote steps over JMS.** Since [6.0.5](https://github.com/spring-projects/spring-batch/releases/tag/v6.0.5), Spring Integration maps only listed headers, so remote chunking and partitioning need a header mapper.

**Deprecated, still works:**

- `AsyncItemProcessor`, `AsyncItemWriter` and `ChunkTaskExecutorItemWriter` moved from `spring-batch-integration` to `spring-batch-core`. The old names still compile.
- `RemoteChunkingManagerStepBuilder`, in favor of `RemoteChunkingManagerBuilder`.
- `getJobExecutionId()` on `StepExecution`, and `getJobInstanceId()` on `JobExecution`.
- Apache Derby support.

**Worth using:** `@JobParameter String inputFile` replaces `@Value("#{jobParameters['inputFile']}")`.

## What I Didn't Test

- **Databases other than PostgreSQL.** I read the other migration scripts but didn't run them.
- **MongoDB job repositories, remote chunking, remote partitioning and the XML namespace.** What I say about them comes from the official docs.
- **Batch 6.0.x.** I ran 6.1.1. The job key and incrementer code is the same in the 6.0.0 source.

## Resources

- [Sample code for this post](https://github.com/StevenPG/DemosAndArticleContent/tree/main/blog/spring-batch-5-to-6-migration), with the [full test output](https://github.com/StevenPG/DemosAndArticleContent/blob/main/blog/spring-batch-5-to-6-migration/reference-output.md)
- [Spring Batch 6.0 Migration Guide](https://github.com/spring-projects/spring-batch/wiki/Spring-Batch-6.0-Migration-Guide)
- [What's new in Spring Batch 6.1](https://docs.spring.io/spring-batch/reference/6.1/whatsnew.html)
- [Retry and transactions in the reference documentation](https://docs.spring.io/spring-batch/reference/step/chunk-oriented-processing/retry-logic.html#retryAndTransactions)
- [The Ultimate Guide to Spring Batch 6](/posts/ultimate-guide-spring-batch-6)
- [The Ultimate Guide to Spring Boot 4 Migration](/posts/ultimate-guide-spring-boot-4-migration)
- [Spring Boot 4.1 → 4.2: What's New and What Breaks](/posts/spring-boot-4-2-whats-new-what-breaks)
