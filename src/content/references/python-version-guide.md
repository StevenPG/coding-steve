---
title: Python Version Guide
description: What's new in each Python 3 release, with support status marked and links to the official What's New notes.
slug: python-version-guide
pubDatetime: 2026-06-26T12:00:00.000Z
modDatetime: 2026-12-22T12:00:00.000Z
tags:
  - python
order: 3
# Upkeep: keep the intro and tables short. Release, patch, and preview details go
# in a collapsible ref-box, one bullet per change, never a running paragraph.
---

A scannable "what's new" for modern Python 3 releases. Python ships one feature release per year (every **October**).

**Jump to:** [Current versions](#current-versions) &middot; [Release history](#release-history) &middot;
[Release details](#release-details) &middot; [How support works](#how-python-support-works)

## Current Versions

| Line     | Run this    | Released     | Gets                                |
| :------- | :---------- | :----------- | :---------------------------------- |
| **3.15** | **3.15.3**  | Dec 8, 2026  | Bug and security fixes              |
| **3.14** | **3.14.11** | Dec 8, 2026  | Bug and security fixes              |
| 3.13     | 3.13.18     | Oct 25, 2026 | Security fixes only, since Oct 2026 |
| 3.12     | 3.12.16     | Oct 25, 2026 | Security fixes only                 |
| 3.11     | 3.11.18     | Oct 25, 2026 | Security fixes only                 |
| 3.10     | 3.10.22     | Oct 1, 2026  | Nothing: end of life since Oct 2026 |

- **Python has no LTS.** Every release gets about 2 years of bug fixes, then 3 years of security fixes.
- **Still on 3.10?** Plan the jump now.
- **Next up:** Python 3.16, targeted for October 5, 2027.
- For exact dates, check the [official version status page](https://devguide.python.org/versions/).

## Release History

Version numbers link to the official "What's New" notes.

| Version                                              | Released | Status        | Highlights                                                                                                                                                                 |
| :--------------------------------------------------- | :------- | :------------ | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [3.15](https://docs.python.org/3/whatsnew/3.15.html) | Oct 2026 | Active        | **Explicit lazy imports** (PEP 810), **UTF-8 default text encoding** (PEP 686), `frozendict` & `sentinel` builtins, unpacking in comprehensions, Tachyon sampling profiler |
| [3.14](https://docs.python.org/3/whatsnew/3.14.html) | Oct 2025 | Active        | **Template strings (t-strings)**, free-threading officially supported, deferred annotation evaluation, `concurrent.interpreters`                                           |
| [3.13](https://docs.python.org/3/whatsnew/3.13.html) | Oct 2024 | Security-only | Experimental **free-threaded (no-GIL)** build, experimental JIT, new interactive REPL, better error messages                                                               |
| [3.12](https://docs.python.org/3/whatsnew/3.12.html) | Oct 2023 | Security-only | Type parameter syntax (PEP 695), per-interpreter GIL, improved f-strings, `type` statement                                                                                 |
| [3.11](https://docs.python.org/3/whatsnew/3.11.html) | Oct 2022 | Security-only | **10–60% faster** (Faster CPython), exception groups & `except*`, fine-grained tracebacks, `tomllib`                                                                       |
| [3.10](https://docs.python.org/3/whatsnew/3.10.html) | Oct 2021 | End of life   | **Structural pattern matching** (`match`/`case`), much better error messages, `X \| Y` union types                                                                         |
| [3.9](https://docs.python.org/3/whatsnew/3.9.html)   | Oct 2020 | End of life   | Dict union operators (`\|`), builtin generic types (`list[int]`), `zoneinfo`, `str.removeprefix/suffix`                                                                    |
| [3.8](https://docs.python.org/3/whatsnew/3.8.html)   | Oct 2019 | End of life   | Walrus operator (`:=`), positional-only params (`/`), f-string `=` debugging, `typing.Protocol`                                                                            |
| [3.7](https://docs.python.org/3/whatsnew/3.7.html)   | Jun 2018 | End of life   | `dataclasses`, `breakpoint()`, deferred annotation imports, guaranteed dict ordering                                                                                       |
| [3.6](https://docs.python.org/3/whatsnew/3.6.html)   | Dec 2016 | End of life   | **f-strings**, variable annotations, async generators & comprehensions, `secrets`                                                                                          |

## Release Details

<details class="ref-box">
<summary><span class="ref-box-title">October 2026 security releases</span><span class="ref-box-date">Oct 2026</span></summary>

- **3.15.1, 3.14.9, and 3.13.17** (Oct 21): emergency releases that bundle pip 26.2.2 with certifi 2026.10.19. They block a compromised eMudhra/emSign root CA whose guessable intermediate keys could be used to forge HTTPS certificates.
- **3.15.2, 3.14.10, and 3.13.18** (Oct 25): routine follow-ups

</details>

<details class="ref-box">
<summary><span class="ref-box-title">Python 3.15</span><span class="ref-box-date">Oct 9, 2026</span></summary>

- **Explicit lazy imports**: `lazy import` and `lazy from` defer loading a module until first use ([PEP 810](https://peps.python.org/pep-0810/))
- **UTF-8 is the default text encoding**: `open()` no longer follows the locale ([PEP 686](https://peps.python.org/pep-0686/))
- **New builtins**: `frozendict` ([PEP 814](https://peps.python.org/pep-0814/)) and `sentinel` ([PEP 661](https://peps.python.org/pep-0661/))
- **Unpacking in comprehensions**: for example, `[*L for L in lists]` ([PEP 798](https://peps.python.org/pep-0798/))
- **New `profiling` package** with the Tachyon sampling profiler ([PEP 799](https://peps.python.org/pep-0799/))
- **Frame pointers** on by default ([PEP 831](https://peps.python.org/pep-0831/))
- **Stable ABI for free-threaded builds**: the `abi3t` target ([PEP 803](https://peps.python.org/pep-0803/))

It shipped a week late, after rc3 was held back to fix a lazy-import regression.

[What's new in Python 3.15 →](https://docs.python.org/3/whatsnew/3.15.html)

</details>

<details class="ref-box">
<summary><span class="ref-box-title">Python 3.16 preview</span><span class="ref-box-date">Due Oct 5, 2027</span></summary>

Still in alpha, so details can change until beta freezes the feature set.

- **None-coalescing operator**: `x ?? y` gives `y` only when `x` is `None` ([PEP 824](https://peps.python.org/pep-0824/))
- **`re`**: nested character sets, set operations, and matching by Unicode properties
- **`uuid4()` and `uuid7()`** in C, roughly 15-30x faster than the pure-Python versions
- **Faster startup** from garbage collection and built-in object construction changes
- **Friendlier `SyntaxError`s**: suggests the Python equivalent for `switch x:`, `delete x`, `&&`, and `||`
- **`ssl`**: Encrypted Client Hello when built against OpenSSL 4.0 or later
- **`math`**: half-turn functions `cospi()`, `sinpi()`, and `tanpi()`
- **`os.pidfd_getfd()`**: duplicates a file descriptor from another process (Linux 5.6+)
- **`curses`** rewrite with wide-character support and a new complex-character type
- **New build targets**: tvOS, watchOS, and visionOS, not yet official [PEP 11](https://peps.python.org/pep-0011/) tiers
- **Planned removals**: `collections.abc.ByteString` in 3.17, and the `ast` slice classes in 3.21

**Schedule** ([PEP 826](https://peps.python.org/pep-0826/)):

- [Alpha 1](https://www.python.org/downloads/release/python-3160a1/): October 13, 2026
- [Alpha 2](https://www.python.org/downloads/release/python-3160a2/): November 10, 2026
- [Alpha 3](https://www.python.org/downloads/release/python-3160a3/): December 15, 2026
- Beta 1: May 4, 2027
- Release candidate 1: July 27, 2027
- Final: October 5, 2027

</details>

## How Python Support Works

- **No LTS branch.** Each annual release follows the same lifecycle: ~24 months of bug-fix releases, then security-only
  patches until it reaches roughly 5 years old.
- The **latest one or two releases** are the ones receiving regular bug fixes (the "Active" rows above). Older supported
  versions get security fixes only.
- **Free-threading** (PEP 703 / 779) is the big ongoing shift: experimental in 3.13, officially supported in 3.14. It
  removes the GIL but is still opt-in via a separate build.

## Sources

- [Python version status](https://devguide.python.org/versions/): authoritative support & EOL dates
- [What's New in Python](https://docs.python.org/3/whatsnew/): full release notes
- [endoflife.date/python](https://endoflife.date/python): support timelines
