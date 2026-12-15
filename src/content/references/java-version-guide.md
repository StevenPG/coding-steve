---
title: Java Version Guide
description: What's new in each Java release from 8 onward, with LTS versions marked and links to release notes.
slug: java-version-guide
pubDatetime: 2026-06-26T12:00:00.000Z
modDatetime: 2026-12-15T12:00:00.000Z
tags:
  - java
order: 1
---

A "what's new" for every Java feature release since Java 8. Since Java 9, a feature release ships every **six months**
(March and September). **LTS** (Long-Term Support) releases, the ones most teams standardize on, now
arrive every **two years**; earlier they were three years apart.

**LTS line:** 8 &middot; 11 &middot; 17 &middot; 21 &middot; 25 (next: **29** in September 2027, per
[Oracle's roadmap](https://www.oracle.com/java/technologies/java-se-support-roadmap.html)). Expand any release below for its
highlights and a link to the release notes. For the complete picture of any version, see the
[JEP index](https://openjdk.org/jeps/0).

## Releases

<details class="ref-box" open>
<summary><span class="ref-box-title">Java 27</span><span class="ref-box-date">Sep 2026</span></summary>

- **G1 is now the default garbage collector in all environments**: replaces the serial/parallel picks that used to kick in on small or single-core machines ([JEP 523](https://openjdk.org/jeps/523))
- **Compact object headers on by default**: smaller per-object overhead across the heap, previously experimental ([JEP 534](https://openjdk.org/jeps/534))
- **Post-quantum hybrid key exchange for TLS 1.3**: hardens the TLS handshake against future quantum attacks ([JEP 527](https://openjdk.org/jeps/527))
- **JFR in-process data redaction**: strip sensitive fields from Flight Recorder output before it ever leaves the process ([JEP 536](https://openjdk.org/jeps/536))
- Still in preview/incubator: lazy constants (3rd preview, [JEP 531](https://openjdk.org/jeps/531)), primitive types in patterns (5th preview, [JEP 532](https://openjdk.org/jeps/532)), structured concurrency (7th preview, [JEP 533](https://openjdk.org/jeps/533)), PEM encodings (3rd preview, [JEP 538](https://openjdk.org/jeps/538)), Vector API (12th incubator, [JEP 537](https://openjdk.org/jeps/537))

[Release notes →](https://openjdk.org/projects/jdk/27/)

</details>

<details class="ref-box">
<summary><span class="ref-box-title">Java 26</span><span class="ref-box-date">Mar 2026</span></summary>

- **HTTP/3 for the HTTP Client API**: talk to HTTP/3 servers with minimal code change ([JEP 517](https://openjdk.org/jeps/517))
- **Ahead-of-time object caching with any GC**: Project Leyden's AOT cache now works with ZGC and friends ([JEP 516](https://openjdk.org/jeps/516))
- **G1 throughput boost**: dual card tables cut synchronization; 5–15% gains for write-heavy apps ([JEP 522](https://openjdk.org/jeps/522))
- **Warnings for deep-reflection mutation of final fields**: first step toward making `final` really mean final ([JEP 500](https://openjdk.org/jeps/500))
- The **Applet API is gone** at last ([JEP 504](https://openjdk.org/jeps/504))
- Still in preview/incubator: lazy constants (formerly stable values, [JEP 526](https://openjdk.org/jeps/526)), structured concurrency ([JEP 525](https://openjdk.org/jeps/525)), primitive types in patterns ([JEP 530](https://openjdk.org/jeps/530)), PEM encodings ([JEP 524](https://openjdk.org/jeps/524)), Vector API ([JEP 529](https://openjdk.org/jeps/529))

[Release notes →](https://openjdk.org/projects/jdk/26/)

</details>

<details class="ref-box">
<summary><span class="ref-box-title">Java 25</span><span class="ref-box-date">Sep 2025</span><span class="ref-box-lts">LTS</span></summary>

- **Flexible constructor bodies**: run statements before `this()`/`super()` ([JEP 513](https://openjdk.org/jeps/513))
- **Module import declarations**: `import module M` to pull in a module's exported packages ([JEP 511](https://openjdk.org/jeps/511))
- **Compact source files & instance `main` methods**: much smaller "hello world", great for learning ([JEP 512](https://openjdk.org/jeps/512))
- **Scoped values** standardized: a safer, immutable alternative to thread-locals ([JEP 506](https://openjdk.org/jeps/506))
- Still in preview: primitive types in patterns, structured concurrency, stable values

[Release notes →](https://openjdk.org/projects/jdk/25/)

</details>

<details class="ref-box">
<summary><span class="ref-box-title">Java 24</span><span class="ref-box-date">Mar 2025</span></summary>

- **Stream Gatherers** standardized: custom intermediate stream operations ([JEP 485](https://openjdk.org/jeps/485))
- **Class-File API** standardized: parse/generate `.class` files without ASM ([JEP 484](https://openjdk.org/jeps/484))
- Quantum-resistant cryptography: ML-KEM ([JEP 496](https://openjdk.org/jeps/496)) and ML-DSA ([JEP 497](https://openjdk.org/jeps/497))
- **Ahead-of-time class loading & linking**: faster startup, part of Project Leyden ([JEP 483](https://openjdk.org/jeps/483))
- Compact object headers (experimental); the Security Manager is now permanently disabled

[Release notes →](https://openjdk.org/projects/jdk/24/)

</details>

<details class="ref-box">
<summary><span class="ref-box-title">Java 23</span><span class="ref-box-date">Sep 2024</span></summary>

- **Markdown in Javadoc**: write doc comments in Markdown ([JEP 467](https://openjdk.org/jeps/467))
- Generational ZGC becomes the default mode ([JEP 474](https://openjdk.org/jeps/474))
- Primitive types in patterns, `instanceof`, and `switch` (preview)

[Release notes →](https://openjdk.org/projects/jdk/23/)

</details>

<details class="ref-box">
<summary><span class="ref-box-title">Java 22</span><span class="ref-box-date">Mar 2024</span></summary>

- **Foreign Function & Memory API** standardized: call native code and manage off-heap memory, no JNI ([JEP 454](https://openjdk.org/jeps/454))
- **Unnamed variables & patterns** (`_`) standardized ([JEP 456](https://openjdk.org/jeps/456))
- Multi-file source-code programs via `java` launcher; statements before `super()` (preview)

[Release notes →](https://openjdk.org/projects/jdk/22/)

</details>

<details class="ref-box">
<summary><span class="ref-box-title">Java 21</span><span class="ref-box-date">Sep 2023</span><span class="ref-box-lts">LTS</span></summary>

- **Virtual threads** standardized: cheap, massively scalable concurrency ([JEP 444](https://openjdk.org/jeps/444))
- **Record patterns** standardized: destructure records in `switch`/`instanceof` ([JEP 440](https://openjdk.org/jeps/440))
- **Pattern matching for `switch`** standardized ([JEP 441](https://openjdk.org/jeps/441))
- **Sequenced collections**: uniform first/last access ([JEP 431](https://openjdk.org/jeps/431))
- Generational ZGC; string templates & unnamed patterns (preview)

[Release notes →](https://openjdk.org/projects/jdk/21/)

</details>

<details class="ref-box">
<summary><span class="ref-box-title">Java 20</span><span class="ref-box-date">Mar 2023</span></summary>

- Second previews of virtual threads, record patterns, and pattern matching for `switch`
- Scoped values (incubator)

[Release notes →](https://openjdk.org/projects/jdk/20/)

</details>

<details class="ref-box">
<summary><span class="ref-box-title">Java 19</span><span class="ref-box-date">Sep 2022</span></summary>

- Virtual threads (preview) and structured concurrency (incubator) debut
- Record patterns (preview); pattern matching for `switch` (preview); FFM API (preview)

[Release notes →](https://openjdk.org/projects/jdk/19/)

</details>

<details class="ref-box">
<summary><span class="ref-box-title">Java 18</span><span class="ref-box-date">Mar 2022</span></summary>

- **UTF-8 as the default charset** everywhere ([JEP 400](https://openjdk.org/jeps/400))
- Simple web server (`jwebserver`) for quick static hosting; code snippets in Javadoc

[Release notes →](https://openjdk.org/projects/jdk/18/)

</details>

<details class="ref-box">
<summary><span class="ref-box-title">Java 17</span><span class="ref-box-date">Sep 2021</span><span class="ref-box-lts">LTS</span></summary>

- **Sealed classes** standardized: restrict which types can extend/implement ([JEP 409](https://openjdk.org/jeps/409))
- New macOS rendering pipeline (Metal); strong encapsulation of JDK internals
- The long-time baseline for Spring Boot 3.x and much of the modern ecosystem

[Release notes →](https://openjdk.org/projects/jdk/17/)

</details>

<details class="ref-box">
<summary><span class="ref-box-title">Java 16</span><span class="ref-box-date">Mar 2021</span></summary>

- **Records** standardized ([JEP 395](https://openjdk.org/jeps/395)); **pattern matching for `instanceof`** standardized ([JEP 394](https://openjdk.org/jeps/394))
- `Stream.toList()`, Unix-domain socket channels, Vector API (incubator)

[Release notes →](https://openjdk.org/projects/jdk/16/)

</details>

<details class="ref-box">
<summary><span class="ref-box-title">Java 15</span><span class="ref-box-date">Sep 2020</span></summary>

- **Text blocks** standardized: multi-line string literals ([JEP 378](https://openjdk.org/jeps/378))
- Sealed classes (preview); ZGC and Shenandoah become production-ready

[Release notes →](https://openjdk.org/projects/jdk/15/)

</details>

<details class="ref-box">
<summary><span class="ref-box-title">Java 14</span><span class="ref-box-date">Mar 2020</span></summary>

- Records and pattern matching for `instanceof` debut (preview)
- **Switch expressions** standardized ([JEP 361](https://openjdk.org/jeps/361)); helpful `NullPointerException` messages

[Release notes →](https://openjdk.org/projects/jdk/14/)

</details>

<details class="ref-box">
<summary><span class="ref-box-title">Java 13</span><span class="ref-box-date">Sep 2019</span></summary>

- Text blocks (preview); switch expressions (second preview)
- Dynamic CDS archives

[Release notes →](https://openjdk.org/projects/jdk/13/)

</details>

<details class="ref-box">
<summary><span class="ref-box-title">Java 12</span><span class="ref-box-date">Mar 2019</span></summary>

- Switch expressions (preview); Shenandoah GC (experimental)
- Compact number formatting

[Release notes →](https://openjdk.org/projects/jdk/12/)

</details>

<details class="ref-box">
<summary><span class="ref-box-title">Java 11</span><span class="ref-box-date">Sep 2018</span><span class="ref-box-lts">LTS</span></summary>

- **Standardized HTTP Client** (`java.net.http`) with HTTP/2 and WebSocket ([JEP 321](https://openjdk.org/jeps/321))
- `var` allowed in lambda parameters; run a single source file directly (`java Foo.java`)
- Flight Recorder open-sourced; new `String` methods (`isBlank`, `strip`, `lines`, `repeat`)

[Release notes →](https://openjdk.org/projects/jdk/11/)

</details>

<details class="ref-box">
<summary><span class="ref-box-title">Java 10</span><span class="ref-box-date">Mar 2018</span></summary>

- **`var`**: local-variable type inference ([JEP 286](https://openjdk.org/jeps/286))
- Application class-data sharing; parallel full GC for G1

[Release notes →](https://openjdk.org/projects/jdk/10/)

</details>

<details class="ref-box">
<summary><span class="ref-box-title">Java 9</span><span class="ref-box-date">Sep 2017</span></summary>

- **Module system (JPMS / Project Jigsaw)** ([JEP 261](https://openjdk.org/jeps/261))
- JShell (the REPL); collection factory methods (`List.of`, `Map.of`); private interface methods

[Release notes →](https://openjdk.org/projects/jdk/9/)

</details>

<details class="ref-box">
<summary><span class="ref-box-title">Java 8</span><span class="ref-box-date">Mar 2014</span><span class="ref-box-lts">LTS</span></summary>

- **Lambda expressions** and the **Stream API**: the biggest language shift in Java's history
- The `java.time` (JSR-310) date/time API; default methods on interfaces; `Optional`
- Still widely deployed; the last LTS before the modular era

[What's new in Java 8 →](https://www.oracle.com/java/technologies/javase/8-whats-new.html)

</details>

> **Java 27 reached GA on September 15, 2026**, shipping the nine JEPs listed above exactly as frozen at Rampdown
> Phase Two. **Java 28** (non-LTS) is next, with Rampdown Phase One on December 3, 2026, Rampdown Phase Two on
> January 14, 2027, and GA now scheduled for **March 9, 2027**, per the [JDK 28 project page](https://openjdk.org/projects/jdk/28/).
> As of November 2026 it carries ten targeted JEPs: deprecating the **macOS/x64 port** for removal
> ([JEP 541](https://openjdk.org/jeps/541)), a **Simple JSON API** incubator ([JEP 540](https://openjdk.org/jeps/540)),
> finalized **PEM encodings** ([JEP 542](https://openjdk.org/jeps/542)), **strict field initialization in the JVM**
> (preview, [JEP 539](https://openjdk.org/jeps/539)), **generational Shenandoah by default**
> ([JEP 535](https://openjdk.org/jeps/535)), and a preview of **value objects** ([JEP 401](https://openjdk.org/jeps/401)),
> Project Valhalla's first appearance in a feature release. Four more JEPs were targeted since our last review:
> **structured concurrency** finalizing after seven rounds of preview ([JEP 543](https://openjdk.org/jeps/543)),
> **ahead-of-time code compilation** ([JEP 544](https://openjdk.org/jeps/544), which stores JIT-compiled native code
> in the AOT cache, see our [benchmark deep-dive](/posts/java-28-aot-code-compilation-jep-544/) for the numbers), and
> two ZGC improvements for **faster startup and warmup** ([JEP 545](https://openjdk.org/jeps/545)) and **adaptive
> heap sizing** ([JEP 546](https://openjdk.org/jeps/546)). An eleventh JEP joined on November 9: a fourth, no-change
> preview of **lazy constants** ([JEP 547](https://openjdk.org/jeps/547), formerly Stable Values / Computed
> Constants), whose review closed November 18 without objection. **JDK 28 entered Rampdown Phase One in late
> November 2026**: Mark Reinhold forked the mainline to a stabilization repository, locking in a twelfth and final
> JEP, a thirteenth incubator round of the **Vector API** ([JEP 548](https://openjdk.org/jeps/548)), with no further
> JEPs to be added before the March 2027 GA. Early-access builds are up to **build 27** as of this review.

> **Security advisory: patch now.** The November 17, 2026 quarterly Critical Patch Update fixes
> [CVE-2026-114938](https://nvd.nist.gov/vuln/detail/CVE-2026-114938), nicknamed "Java4Shell": a heap out-of-bounds
> write in the hardware-accelerated (AVX-512/C2 intrinsic) Base64 decoder that can corrupt memory and, in some
> application paths, lead to remote code execution without authentication. It affects OpenJDK **17.0.6 and later**,
> and every **21**, **25**, and **27** build older than the November 2026 patch level (Oracle's fixed baselines are
> **21.0.13**, **25.0.5**, and **27.0.1**; check your specific distribution, such as Temurin, Corretto, or Zulu, for
> its matching fixed build). **Java 8 and 11 are not affected**, since they predate the vulnerable intrinsic. Until
> you can patch, the JVM flag `-XX:-UseBASE64Intrinsics` disables the affected code path as a mitigation. Oracle,
> OpenJDK, Corretto, and Zulu shipped fixes on November 17; Temurin and some Linux distributions followed within a
> few days. Confirm your build number against your vendor's own advisory. No further Java security releases landed
> in the four weeks since; Oracle's next quarterly Critical Patch Update is scheduled for **January 19, 2027**.

## How Java Support Works

- **Feature releases** ship every 6 months; each is supported only until the next one unless it's an LTS.
- **LTS releases** (8, 11, 17, 21, 25, …) receive years of updates from OpenJDK distributors: Adoptium / Eclipse
  Temurin, Amazon Corretto, Azul Zulu, Microsoft, Red Hat, and others. Most production systems run the latest LTS.
- **Previews & incubators** are off by default and require `--enable-preview`. They can change or be removed before
  standardization, so don't ship them to production.

## Sources

- [OpenJDK JDK projects](https://openjdk.org/projects/jdk/): per-release JEP lists
- [JEP index](https://openjdk.org/jeps/0): every JDK Enhancement Proposal
- [endoflife.date/java](https://endoflife.date/java): support and EOL timelines
