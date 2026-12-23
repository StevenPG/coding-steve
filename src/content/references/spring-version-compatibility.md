---
title: "Spring Boot Compatibility Matrix: Java, Spring Cloud and Gradle Versions"
description: Spring Boot compatibility matrix showing which Java, Spring Cloud and Gradle versions work with each Spring Boot release, updated as new versions ship.
slug: spring-version-compatibility
pubDatetime: 2025-05-04T12:00:00.000Z
modDatetime: 2026-12-23T12:00:00.000Z
tags:
  - gradle
  - java
  - spring
order: 0
# Upkeep: keep notes under each table to a few short bullets. Release and patch
# details go in that section's collapsible ref-box, one bullet per change.
---

Which Java, Spring Cloud, and Gradle versions work with your Spring Boot version. For the official matrix, see Spring's
[Support Mapping](https://spring.io/projects/generations).

**Jump to:** [Current versions](#current-versions) &middot;
[Spring Boot &harr; Java](#spring-boot--java) &middot;
[Spring Cloud &harr; Spring Boot](#spring-cloud--spring-boot) &middot;
[Gradle &harr; Java](#gradle--java)

## Current Versions

Find your Spring Boot line and read across.

| Spring Boot | Latest patch | Java    | Spring Cloud           | Open-source support |
| :---------- | :----------- | :------ | :--------------------- | :------------------ |
| **4.2.x**   | 4.2.1        | 17 - 27 | 2026.0.x (Paddington)  | Until Dec 31, 2027  |
| **4.1.x**   | 4.1.4        | 17 - 26 | 2025.1.x (Oakwood)     | Until July 31, 2027 |
| **4.0.x**   | 4.0.11       | 17 - 25 | 2025.1.x (Oakwood)     | Until Dec 31, 2026  |
| **3.5.x**   | 3.5.16       | 17 - 25 | 2025.0.x (Northfields) | Ended June 30, 2026 |

**Gradle:** run **9.9.4**, or **8.14.9** if you're still on 8.x. Earlier 9.9 releases have known security flaws.

> **Patch your JDK for Java4Shell** ([CVE-2026-114938](https://nvd.nist.gov/vuln/detail/CVE-2026-114938)). It affects
> every Java version that current Spring Boot releases target. Oracle lists 21.0.13, 25.0.5, and 27.0.1 as fixed.
> [Details below](#java4shell).

## Spring Boot &harr; Java

| Spring Boot Version | Compatible Java Versions (Min - Max Targeted) |
| :------------------ | :-------------------------------------------- |
| 4.2.x               | Java 17 - 27                                  |
| 4.1.x               | Java 17 - 26                                  |
| 4.0.x               | Java 17 - 25                                  |
| 3.5.x               | Java 17 - 25                                  |
| 3.4.x               | Java 17 - 24                                  |
| 3.3.x               | Java 17 - 23                                  |
| 3.0.x - 3.2.x       | Java 17 - 21                                  |
| 2.7.x               | Java 8 - 21                                   |
| 2.6.x               | Java 8 - 19                                   |
| 2.5.x               | Java 8 - 18                                   |
| 2.4.x               | Java 8 - 16                                   |
| 2.2.x - 2.3.x       | Java 8 - 15                                   |
| 2.1.x               | Java 8 - 12                                   |
| 2.0.x               | Java 8 - 9                                    |
| 1.5.x               | Java 6 - 8                                    |

- Spring Boot 3.x and 4.x need **Java 17 or later**.
- Spring Boot 3.5.x is out of open-source support; commercial support continues.
- Source: [endoflife.date](https://endoflife.date/spring-boot#java-compatibility)

<details class="ref-box">
<summary><span class="ref-box-title">Spring Boot 4.2.0</span><span class="ref-box-date">Nov 19, 2026</span></summary>

- **Pulls in** Spring Framework 7.1.0, Spring Security 7.2.0, and Spring Batch 6.1.0
- **New default Buildpacks builder**: `paketobuildpacks/ubuntu-resolute-builder`, based on Ubuntu 26.04
- **Forwarded headers**: reactive servers no longer trust them by default on cloud platforms
- **Deprecated**: Apache Pulsar support
- **Released the same day**: patches 4.1.3 and 4.0.10

</details>

<details class="ref-box">
<summary><span class="ref-box-title">Java4Shell</span><span class="ref-box-date">CVE-2026-114938</span></summary>

- <span id="java4shell">**What it is**</span>: a critical heap out-of-bounds write in OpenJDK's hardware-accelerated Base64 decoder
- **Affected**: OpenJDK 17.0.6 and later, plus all 21, 25, and 27 builds, before the November 2026 patch level
- **Not affected**: Java 8 and 11
- **Fixed**: across vendor builds on November 17, 2026 (Oracle lists 21.0.13, 25.0.5, and 27.0.1)
- **What to do**: update your JDK distribution, whichever Spring Boot line you're on

</details>

## Spring Cloud &harr; Spring Boot

| Spring Cloud Release Train                                                                                  | Corresponding Spring Boot Version                                             |
| :---------------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------- |
| [2026.0.x (Paddington)](https://github.com/spring-cloud/spring-cloud-release/releases/tag/v2026.0.0)        | Spring Boot 4.2.x                                                             |
| [2025.1.x (Oakwood)](https://spring.io/blog/2025/11/25/spring-cloud-2025-1-0-aka-oakwood-has-been-released) | [Spring Boot 4.0.x / 4.1.x](https://spring.io/blog/2026/06/10/spring-boot-4/) |
| [2025.0.x (Northfields)](https://spring.io/blog/2025/05/29/spring-cloud-2025-0-0-is-abvailable)             | Spring Boot 3.5.x                                                             |
| [2024.0.x (Moorgate)](https://spring.io/blog/2024/12/03/spring-cloud-2024-0-0)                              | Spring Boot 3.4.x                                                             |
| [2023.0.x (Leyton)](https://spring.io/blog/2023/12/06/spring-cloud-2023-0-0-aka-leyton-is-now-available)    | Spring Boot 3.2.x / 3.3.x                                                     |
| 2022.0.x (Kilburn)                                                                                          | Spring Boot 3.0.x / 3.1.x                                                     |
| 2021.0.x (Jubilee)                                                                                          | Spring Boot 2.6.x / 2.7.x                                                     |
| 2020.0.x (Ilford)                                                                                           | Spring Boot 2.4.x / 2.5.x                                                     |
| Hoxton                                                                                                      | Spring Boot 2.2.x / 2.3.x                                                     |
| Greenwich                                                                                                   | Spring Boot 2.1.x                                                             |
| Finchley                                                                                                    | Spring Boot 2.0.x                                                             |
| Edgware                                                                                                     | Spring Boot 1.5.x                                                             |

- **On Boot 4.2.x:** use Paddington.
- **On Boot 4.0.x or 4.1.x:** stay on the latest Oakwood patch.
- Don't mix trains and Boot versions; check the release train's own docs.

<details class="ref-box">
<summary><span class="ref-box-title">Spring Cloud 2026.0.0 (Paddington)</span><span class="ref-box-date">Nov 20, 2026</span></summary>

- **Built alongside** Spring Boot 4.2.0, with 14 modules at version 5.1.0
- **Spring Cloud Bus is gone** as a standalone module; its functionality is now part of Spring Cloud Stream

</details>

<details class="ref-box">
<summary><span class="ref-box-title">Spring Cloud 2025.1.5 (Oakwood)</span><span class="ref-box-date">Nov 20, 2026</span></summary>

- **Supports** Spring Boot 4.0.x and 4.1.x
- **Bundles** Commons 5.0.5, Config 5.0.7, and Gateway 5.0.5

</details>

## Gradle &harr; Java

Each row is the Gradle version that _first_ supported running on that Java release.

| Gradle Version | Latest Supported Java Version |
| :------------- | :---------------------------- |
| 9.8            | Java 27                       |
| 9.4            | Java 26                       |
| 9.1            | Java 25                       |
| 8.14           | Java 24                       |
| 8.10           | Java 23                       |
| 8.8            | Java 22                       |
| 8.5            | Java 21                       |
| 8.3            | Java 20                       |
| 7.6            | Java 19                       |
| 7.5            | Java 18                       |
| 7.3            | Java 17                       |
| 7.0            | Java 16                       |
| 6.7            | Java 15                       |

- Gradle 9.8 and later run on **Java 17 - 27**. Java 28 isn't supported yet.
- Gradle isn't tested on macOS `AMD64` with Java 27 or later.
- You can compile and test against a newer JDK with toolchains while Gradle itself runs on an older one.
- Source: [Gradle compatibility docs](https://docs.gradle.org/current/userguide/compatibility.html)

<details class="ref-box">
<summary><span class="ref-box-title">Gradle 9.9.4 and 8.14.9</span><span class="ref-box-date">Dec 10, 2026</span></summary>

Both releases include:

- **Critical security fix (9.3)**: code injection in Kotlin DSL plugin accessors
- **High-severity security fix (8.9)**: a repository content filter's `includeModule` matched by regular expression instead of exact module name
- **Dependency upgrades** for vulnerable Apache Commons Codec, Apache MINA SSHD, and dd-plist versions

Only in 9.9.4:

- **`wrapper` task fix**: regenerating keeps the distribution type, timeouts, retries, and paths in `gradle-wrapper.properties`; `distributionUrl` still regenerates

Only in 8.14.9:

- **Java 24 support** for the Gradle daemon and toolchains
- **Startup fix** when `GRADLE_USER_HOME` is on an ImDisk RAM disk (fixed for 9.x in 9.9.3)

</details>

<details class="ref-box">
<summary><span class="ref-box-title">Gradle 9.9.0 to 9.9.3</span><span class="ref-box-date">Nov 2026</span></summary>

- **9.9.3** (Nov 27): fixes a 9.9.2 regression where Gradle failed to start with `GRADLE_USER_HOME` on an ImDisk RAM disk
- **9.9.2** (Nov 19): four security fixes, including an SFTP host-key-verification bypass and a daemon registry briefly readable by other local users; also fixes plugin resolution against repositories that return 401 for the plugin marker jar
- **9.9.1** (Nov 10): three security fixes
- **9.9.0** (Nov 6):
  - Incremental compilation for Kotlin DSL scripts, up to 65% faster after a `buildSrc` or included-build change in large multi-project builds
  - Test filtering for non-method JUnit Platform tests, such as ArchUnit rules and Spek scopes
  - Predefined Problems API groups

</details>

---

Disclaimer: Version compatibility changes over time. Always confirm against the official Gradle, Spring Boot, and Spring
Cloud documentation for your project.
