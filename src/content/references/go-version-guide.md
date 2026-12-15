---
title: Go Version Guide
description: What's new in each major Go release, with support status marked and links to release notes.
slug: go-version-guide
pubDatetime: 2026-06-26T12:00:00.000Z
modDatetime: 2026-12-15T12:00:00.000Z
tags:
  - golang
order: 2
---

A scannable "what's new" for every major Go release. Go ships a major version roughly every **six months** (February
and August) under the [Go 1 compatibility promise](https://go.dev/doc/go1compat), so upgrades are almost always
painless.

> **Go has no LTS.** The Go team provides security and critical bug fixes for the **two most recent** major releases
> only. In practice, staying within one or two versions of the latest is the supported path; there is no
> long-term branch to pin to. Version numbers below link to the official release notes.

## Release History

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

> **[Go 1.27](https://go.dev/doc/go1.27) shipped on schedule in August 2026.** Beyond the table above, it also added
> response-file (`@file`) support to `compile`/`link`/`asm`/`cgo`/`cover`/`pack`, generalized function type inference,
> struct literal keys as any field selector, `go mod tidy` merging duplicate `require` blocks, the `stdversion` vet
> check on by default in `go test`, and bumped the bundled Unicode tables from 15 to 17. `gofmt`'s alignment logic
> changed slightly, so expect minor whitespace diffs the first time you reformat. Security-only patches followed:
> **go1.27.2** (October 8, 2026, fixes across the `go` command, `crypto/tls`, `html/template`, `net/http`,
> `net/textproto`, and `os`) and **go1.27.3** (October 19, 2026, a `crypto/x509` fix, paired with **go1.26.10** for
> anyone still on the 1.26 line). A larger security batch followed: **go1.27.4** and **go1.26.11** (November 10, 2026) together fix 12 vulnerabilities, including an HTTP/1 server crash reachable through `MaxBytesReader`
> (CVE-2026-97054) and a cluster of `cgo` build-flag issues that can lead to arbitrary code execution or file writes
> at build or link time (CVE-2026-97033 through CVE-2026-97036). Upgrade promptly if your build pipeline runs `cgo`
> against untrusted source, or if you serve HTTP/1 traffic with `http.MaxBytesReader`.
>
> A second security batch followed on **December 8, 2026**: **go1.27.5** and **go1.26.12** together fix six more
> vulnerabilities, this time all in `net/http` and the packages built on it. The headline fix closes a cross-request
> leak in an HTTPS proxy, where a proxied connection got cached under the *target* host's address instead of the
> proxy's, letting the proxy see a client's later requests to that target (CVE-2026-97053). The rest are
> resource-exhaustion bugs reachable from untrusted input: excessive CPU converting long, invalid Unicode hostnames
> via IDNA (CVE-2026-97044); unbounded memory from error values while decoding malicious `encoding/json` input
> (CVE-2026-97050); large `Content-Disposition` headers pinned in memory despite short field/file names
> (CVE-2026-97049); excessive allocations from unused RFC 2231 continuation parameters in `Content-Type` /
> `Content-Disposition` headers (CVE-2026-97048); and heavy CPU use in `net/http/httputil.ReverseProxy` from
> inefficient trailer deduplication when a backend sends many trailers (CVE-2026-97047). Upgrade promptly if you run
> a reverse proxy or parse headers from untrusted clients or backends.
>
> **Go 1.28** is next, expected around **February 2027** under the usual six-month cadence. As of November 2026 the
> draft notes have real content: two new `go vet` analyzers (`scannererr`, `sqlrowserr`), a bootstrap requirement of
> Go 1.26.0 or newer, stricter `crypto/x509` parsing that rejects trailing data, new `flag.FlagSet.All` and
> `Flag.IsSet` helpers, a `net/url.MustParse` convenience, new `regexp` iterator methods, an `net/http` HTTP/2 server
> change around idle goroutines, and Landlock policy support in `syscall.SysProcAttr` on Linux, alongside several
> deprecations (`debug/pe.ImportDirectory`, `go/build.ArchChar`, `net.DNSConfigError`). Track progress via
> the [draft release notes](https://tip.golang.org/doc/go1.28), the
> [release history](https://go.dev/doc/devel/release) for published versions, and the
> [milestone tracker](https://github.com/golang/go/milestones) for what's landing.

## How Go Support Works

- **No LTS, no exceptions.** Only the latest two major releases get fixes. Upgrading promptly is the intended workflow.
- The **compatibility promise** means code written for Go 1.x keeps compiling on later 1.y releases, which makes those
  frequent upgrades low-risk.
- Since 1.21, the **toolchain line in `go.mod`** lets a module request a minimum Go version and auto-download it.

## Sources

- [Go release history](https://go.dev/doc/devel/release): official notes for every version
- [Go release policy](https://go.dev/doc/devel/release#policy): the two-release support window
- [endoflife.date/go](https://endoflife.date/go): support timelines
