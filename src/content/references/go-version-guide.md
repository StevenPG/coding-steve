---
title: Go Version Guide
description: What's new in each major Go release, with support status marked and links to release notes.
slug: go-version-guide
pubDatetime: 2026-06-26T12:00:00.000Z
modDatetime: 2026-12-22T12:00:00.000Z
tags:
  - golang
order: 2
# Upkeep: keep the intro and tables short. Release, patch, and preview details go
# in a collapsible ref-box, one bullet per change, never a running paragraph.
---

A scannable "what's new" for every major Go release. Go ships a major version roughly every **six months** (February
and August) under the [Go 1 compatibility promise](https://go.dev/doc/go1compat), so upgrades are almost always
painless.

**Jump to:** [Current versions](#current-versions) &middot; [Release history](#release-history) &middot;
[Release details](#release-details) &middot; [How support works](#how-go-support-works)

## Current Versions

| Line     | Run this      | Released    | Support                 |
| :------- | :------------ | :---------- | :---------------------- |
| **1.27** | **go1.27.5**  | Dec 8, 2026 | Until 1.29 ships        |
| **1.26** | **go1.26.12** | Dec 8, 2026 | Until 1.28 ships        |
| 1.25     | -             | -           | Ended when 1.27 shipped |

- **Go has no LTS.** Only the two most recent major releases get security and critical bug fixes.
- **Upgrade promptly** if you run a reverse proxy, serve HTTP/1, parse headers from untrusted sources, or run `cgo` on
  untrusted code. The last two security batches cover all of these.
- **Next up:** Go 1.28, expected around February 2027.

## Release History

Version numbers link to the official release notes.

| Version                           | Released | Highlights                                                                                                                                                                                                                                                                         |
| :-------------------------------- | :------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [1.27](https://go.dev/doc/go1.27) | Aug 2026 | **Generic methods** (methods can declare their own type parameters), `encoding/json/v2` & `jsontext` GA, `crypto/mldsa` (post-quantum ML-DSA) and a new `uuid` package, GA goroutine leak profiles, ~30% faster small allocations, experimental `simd` package, macOS 13+ required |
| [1.26](https://go.dev/doc/go1.26) | Feb 2026 | **Green Tea GC default** (10–40% GC overhead reduction), self-referential generics, `go fix` rewrite with modernizers, `crypto/hpke`, `errors.AsType()`, `log/slog.NewMultiHandler()`, post-quantum TLS hybrids default, ~30% faster cgo calls                                     |
| [1.25](https://go.dev/doc/go1.25) | Aug 2025 | Container-aware `GOMAXPROCS`, experimental Green Tea GC, `testing/synctest` graduated, experimental `encoding/json/v2`                                                                                                                                                             |
| [1.24](https://go.dev/doc/go1.24) | Feb 2025 | Generic type aliases, faster Swiss Table maps, tool dependencies in `go.mod` (`go tool`), `os.Root`, weak pointers, FIPS 140-3                                                                                                                                                     |
| [1.23](https://go.dev/doc/go1.23) | Aug 2024 | **Range-over-function iterators** (`iter`), `unique` package, timer/ticker GC improvements                                                                                                                                                                                         |
| [1.22](https://go.dev/doc/go1.22) | Feb 2024 | **Per-iteration loop variables**, range over integers, enhanced `net/http` routing patterns, `math/rand/v2`                                                                                                                                                                        |
| [1.21](https://go.dev/doc/go1.21) | Aug 2023 | `min`/`max`/`clear` builtins, `slices`/`maps`/`cmp` packages, structured logging (`log/slog`), PGO GA                                                                                                                                                                              |
| [1.20](https://go.dev/doc/go1.20) | Feb 2023 | `errors.Join` (wrapping multiple errors), profile-guided optimization (preview)                                                                                                                                                                                                    |
| [1.18](https://go.dev/doc/go1.18) | Mar 2022 | **Generics (type parameters)**, native fuzzing, multi-module workspaces                                                                                                                                                                                                            |
| [1.16](https://go.dev/doc/go1.16) | Feb 2021 | `embed` package, modules on by default, `io/fs` abstraction                                                                                                                                                                                                                        |
| [1.13](https://go.dev/doc/go1.13) | Sep 2019 | Error wrapping (`%w`, `errors.Is`/`errors.As`), new number literal syntax                                                                                                                                                                                                          |
| [1.11](https://go.dev/doc/go1.11) | Aug 2018 | **Go Modules** (experimental), WebAssembly port                                                                                                                                                                                                                                    |
| [1.7](https://go.dev/doc/go1.7)   | Aug 2016 | `context` package moved into the standard library, SSA compiler backend                                                                                                                                                                                                            |
| [1.5](https://go.dev/doc/go1.5)   | Aug 2015 | Compiler & runtime rewritten in Go, concurrent low-latency GC, `GOMAXPROCS` defaults to all CPUs                                                                                                                                                                                   |
| [1.0](https://go.dev/doc/go1)     | Mar 2012 | First stable release, the Go 1 compatibility guarantee begins                                                                                                                                                                                                                      |

## Release Details

<details class="ref-box">
<summary><span class="ref-box-title">go1.27.5 and go1.26.12</span><span class="ref-box-date">Dec 8, 2026</span></summary>

Six security fixes, all in `net/http` and the packages built on it:

- **Cross-request leak in an HTTPS proxy** (CVE-2026-97053): a proxied connection was cached under the target host's address, letting the proxy see a client's later requests to that target
- **Slow hostname conversion** (CVE-2026-97044): long, invalid Unicode hostnames used excessive CPU in IDNA
- **Unbounded memory in `encoding/json`** (CVE-2026-97050): from error values while decoding malicious input
- **Memory pinned by `Content-Disposition`** (CVE-2026-97049): large headers were kept despite short field and file names
- **Excessive allocations from headers** (CVE-2026-97048): unused RFC 2231 continuation parameters in `Content-Type` and `Content-Disposition`
- **Heavy CPU in `httputil.ReverseProxy`** (CVE-2026-97047): inefficient trailer deduplication when a backend sends many trailers

</details>

<details class="ref-box">
<summary><span class="ref-box-title">go1.27.4 and go1.26.11</span><span class="ref-box-date">Nov 10, 2026</span></summary>

Twelve security fixes, including:

- **HTTP/1 server crash** reachable through `http.MaxBytesReader` (CVE-2026-97054)
- **`cgo` build-flag issues** that can lead to arbitrary code execution or file writes at build or link time (CVE-2026-97033 through CVE-2026-97036)

</details>

<details class="ref-box">
<summary><span class="ref-box-title">go1.27.2 and go1.27.3</span><span class="ref-box-date">Oct 2026</span></summary>

- **go1.27.3** (Oct 19): a `crypto/x509` fix, paired with **go1.26.10** for the 1.26 line
- **go1.27.2** (Oct 8): fixes across the `go` command, `crypto/tls`, `html/template`, `net/http`, `net/textproto`, and `os`

</details>

<details class="ref-box">
<summary><span class="ref-box-title">Go 1.27: smaller changes</span><span class="ref-box-date">Aug 2026</span></summary>

Beyond the highlights in the table:

- **Build tools**: response-file (`@file`) support in `compile`, `link`, `asm`, `cgo`, `cover`, and `pack`
- **Language**: generalized function type inference, and struct literal keys can be any field selector
- **`go mod tidy`** merges duplicate `require` blocks
- **`go test`** runs the `stdversion` vet check by default
- **Unicode tables** move from version 15 to 17
- **`gofmt`** alignment changed slightly, so expect small whitespace diffs the first time you reformat

[Release notes →](https://go.dev/doc/go1.27)

</details>

<details class="ref-box">
<summary><span class="ref-box-title">Go 1.28 preview</span><span class="ref-box-date">Expected Feb 2027</span></summary>

From the draft notes as of November 2026:

- **New `go vet` analyzers**: `scannererr` and `sqlrowserr`
- **Bootstrap** requires Go 1.26.0 or newer
- **`crypto/x509`** parsing is stricter and rejects trailing data
- **New helpers**: `flag.FlagSet.All`, `Flag.IsSet`, `net/url.MustParse`, and `regexp` iterator methods
- **`net/http`**: an HTTP/2 server change around idle goroutines
- **Linux**: Landlock policy support in `syscall.SysProcAttr`
- **Deprecated**: `debug/pe.ImportDirectory`, `go/build.ArchChar`, and `net.DNSConfigError`

Follow along in the [draft release notes](https://tip.golang.org/doc/go1.28) and the [milestone tracker](https://github.com/golang/go/milestones).

</details>

## How Go Support Works

- **No LTS, no exceptions.** Only the latest two major releases get fixes. Upgrading promptly is the intended workflow.
- The **compatibility promise** means code written for Go 1.x keeps compiling on later 1.y releases, which makes those
  frequent upgrades low-risk.
- Since 1.21, the **toolchain line in `go.mod`** lets a module request a minimum Go version and auto-download it.

## Sources

- [Go release history](https://go.dev/doc/devel/release): official notes for every version
- [Go release policy](https://go.dev/doc/devel/release#policy): the two-release support window
- [endoflife.date/go](https://endoflife.date/go): support timelines
