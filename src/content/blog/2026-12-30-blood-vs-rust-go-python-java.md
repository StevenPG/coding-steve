---
author: StevenPG
pubDatetime: 2026-12-30T12:00:00.000Z
title: "Blood vs Rust, Go, Python and Java: I Gave the Same Agent the Same Tasks"
slug: blood-vs-rust-go-python-java
featured: false
draft: false
ogImage: /assets/default-og-image.png
tags:
  - software
  - ai
  - rust
  - golang
  - python
  - java
  - performance
description: Blood is a week-old language from the team behind OpenCode, and the press calls it a language for AI agents. I ran the same coding agent on the same three tasks in Blood, Rust, Go, Python and Java, 36 runs graded by hidden tests, then benchmarked the languages themselves. Every run passed. Blood cost about 2.4 times as much as Rust to get there.
---

## Table of Contents

[[toc]]

# Is a language for agents better for agents?

[Blood](https://blood-lang.org) was announced on December 22 by Anomaly, the team behind the OpenCode coding agent. It
compiles to native code, checks memory ownership at compile time, and has no garbage collector and no lifetime
annotations. It's also, in its own README's words, "early pre-alpha", and not for production.

Within days it was being described as a language "[built specifically to be fast and easy for AI coding
agents](https://www.mindstudio.ai/blog/blood-programming-language-ai-agents/)". I went looking for where Blood's makers say
that, and didn't find it. The website calls it "a stupidly fast language for building anything", and the README doesn't
claim it's for agents either. What Blood does have is good _support_ for agents: a skill file in the download, a `blood guide`
command with offline docs, and an `AGENTS.md` in every new project.

Either way, it's a testable question. So I gave the same coding agent the same tasks in five languages:

- **All 36 runs passed every hidden test**, in every language, including the one that was eight days old.
- **Blood cost about 2.4× as much as Rust**, and used about 7× the tokens, mostly because the agent had to read the manual first.
- **As a language, Blood is properly fast.** It matched or beat Rust in my three small benchmarks, with one big asterisk.

Everything is in
[DemosAndArticleContent/blog/blood-vs-rust-go-python-java](https://github.com/StevenPG/DemosAndArticleContent/tree/main/blog/blood-vs-rust-go-python-java):
the prompts, the hidden tests, all 36 transcripts and the code each run wrote.

I ran it all on 2026-12-30 with **Blood 0.0.27**, released that same day. Blood changes almost daily, so treat this as a
snapshot. (There's an unrelated project called jkindrix/blood. This is
[anomalyco/blood](https://github.com/anomalyco/blood).)

## What was already out there

I found one other test of an agent in Blood and another language. Rumen Dimov
[compared Blood and Rust](https://dev.to/rumendimov/blood-vs-rust-i-tested-opencodes-new-ai-first-language-in-claude-code-tokens-speed-traps-1am9)
in Claude Code on two tasks and reported 6.35× the tokens and 2.31× the cost for Blood, with all tests passing in both. On the
runtime side, Ranielli Montagna
[built the same HTTP API](https://ranimontagna.com/blog/blood-e-rattle-contra-rust-go-e-node) in Blood, Rust, Go and Node, and
Blood was fastest at reads and behind Rust on writes. Anomaly publishes
[its own numbers](https://github.com/anomalyco/blood-benchmarks), losses included.

I didn't find an agent comparison that includes Python or Java, so that's what I added.

# The agent test

## The setup

The agent is **Claude Code 2.1.358** at medium effort, running a Claude model: **[MODEL: to be filled in by StevenPG]**. Each run starts in
a fresh directory with a hello-world project and a `TASK.md`, and gets the same prompt, tools and limits. There's no web access,
and the agent can't see the hidden tests or any other run.

| Task     | What it is                                                     | Why it's there                                                                       |
| -------- | -------------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| `sheet`  | A spreadsheet evaluator with cycles and 64-bit overflow errors | Plain logic that shouldn't favour anyone                                             |
| `sweep`  | Archive or delete dated files by policy, with a dry-run mode   | Tests must use a fake clock and file system, which Blood's services are designed for |
| `logtop` | Summarise a 500,000-line log without copying a value per line  | Borrowed data, where an ownership checker earns its keep                             |

Blood ran twice over: once as installed, and once with its skill file added as a project skill. That makes six arms,
three tasks and two repeats: 36 runs. The hidden tests, 63 per arm per repeat, only look at output, exit codes and
files on disk, so they're identical for every language.

One thing to know about the "no skill" arm: it isn't a "no docs" arm. `blood --help` points at `blood guide`, and so does the
`AGENTS.md` that `blood new` writes. The agent found it every time.

## Results

Each row is the mean of six runs, two per task. Cost is the API list price that Claude Code reports.

| Arm           | Hidden tests | Total tokens | Output tokens |  Cost | Wall time | Turns | Rejected builds |
| ------------- | -----------: | -----------: | ------------: | ----: | --------: | ----: | --------------: |
| Blood         |      126/126 |         503k |         13.0k | $0.40 |      93 s |    11 |             1.3 |
| Blood + skill |      126/126 |         476k |         12.6k | $0.40 |      89 s |    13 |             1.2 |
| Rust          |      126/126 |          72k |         10.3k | $0.17 |      62 s |     4 |               0 |
| Go            |      126/126 |          69k |          9.2k | $0.16 |      54 s |     4 |               0 |
| Python        |      126/126 |          75k |          8.8k | $0.16 |      61 s |     4 |               0 |
| Java          |      126/126 |         101k |         12.0k | $0.21 |      83 s |     5 |               0 |

A "rejected build" is a command whose output has a compiler error in the project's own code. The ranges matter more than usual
with so few runs. Here's total tokens per task, with both runs shown:

| Arm           |   `sheet` |   `sweep` |  `logtop` |
| ------------- | --------: | --------: | --------: |
| Blood         | 257k–281k | 815k–918k | 334k–414k |
| Blood + skill | 308k–451k | 554k–598k | 396k–549k |
| Rust          |   71k–80k |   76k–77k |   62k–65k |
| Go            |   70k–73k |   73k–74k |   60k–61k |
| Python        |   70k–70k |   76k–77k |   62k–93k |
| Java          |  79k–108k |  89k–122k | 104k–106k |

No Blood run overlaps with any run in another language.

## What the numbers say

**An agent can write correct Blood today.** The language had been public for eight days, and every run still ended with a program
that handled 50,000-cell reference chains, or invalid UTF-8, or archive name collisions, without any human help. The flip
side is that my tasks were too easy to separate the languages on correctness. Harder ones might.

**The extra cost is reading, not writing.** Blood's output tokens were only about 1.25× Rust's. But every Blood run read between 44
and 112 KB of documentation and API listings before and during the work, and no other run read any. All of that stays in the context and is
re-read, mostly from cache, on every later turn. Cache reads are cheap, which is why 7× the tokens became 2.4× the cost.

**The skill file made no clear difference.** The two Blood arms are within each other's ranges on nearly everything. With the skill,
the agent read the skill _and_ `blood guide`. The built-in guide seems to be doing the work, which is a point in favour of
languages shipping their docs in the binary.

**Only Blood had failed builds.** Ten of the 12 Blood runs hit at least one, 15 in total. The other 24 runs had
none. They also never failed a unit test. Most of Blood's were small things like an untyped literal or a missing `needs`
clause, usually fixed on the next try. One was a compiler bug: `blood check` passed, then the test build stopped with
`unsupported construct: invalid_bir`, and the agent restructured the function until it went away.

**Ownership never came up.** Not one of those errors was an ownership error. In `logtop`, both Rust runs returned borrowed
slices from the parser (`path: &'a [u8]`). All four Blood runs returned index ranges instead:

```blood
/// The required fields of a valid line. `path` indexes into the line; nothing is copied.
@derive(Copy)
pub struct Fields { pub path: Span, pub status: u64, pub dur: u64 }
```

My task allowed that, and Java and Go programmers do it all the time. But it means this test says little about how agents cope with Blood's
borrowing rules.

## Where Blood's design did help

In `sweep`, the retention logic has to be tested without touching the real disk or clock. In Blood, both are _services_ that a
function declares in its signature, and the standard library ships in-memory versions. This is from one of the runs:

```blood
test "age equal to DAYS is kept, one more is acted on" {
    provide { std.sys.MemFs, std.sys.Clock.Test, std.sys.Stdio.Capture } {
        setup(".log 10 delete\n")?
        put("d/a-2026-12-20.log", "")?
        put("d/b-2026-12-19.log", "")?
        sweep("d", false)?
        assert has("d/a-2026-12-20.log")?
        assert !has("d/b-2026-12-19.log")?
    }
}
```

(I trimmed three lines.) If you live in Spring, think of `@MockitoBean`, except the compiler checks the wiring and there's no
container. The agent used `MemFs` in all four Blood runs. In every other language it wrote a file system interface, a real
implementation and an in-memory fake by hand:

| Mean lines of code in `sweep` | Program | Tests, fakes included |
| ----------------------------- | ------: | --------------------: |
| Blood                         |     282 |                   124 |
| Blood + skill                 |     280 |                   107 |
| Rust                          |     338 |                   244 |
| Go                            |     288 |                   194 |
| Java                          |     338 |                   152 |
| Python                        |     183 |                   120 |

That's a real saving over Rust and Go, and it's code that nobody has to review. It didn't make the task cheaper, though:
`sweep` was Blood's most expensive task.

## Is it the language or the training data?

I can't tell, and neither can any test like this one. Claude has seen a huge amount of Rust, Go, Python and Java, and
Blood is probably too new to be in its training data at all. An agent that has to read 60 KB of docs to write a `for` loop is
going to lose on tokens to one that doesn't, whatever the language is like.

So I'd read the results this way. The 2.4× is the price of Blood being _new_ as much as it is of Blood being Blood, and it could
shrink as models learn it. What the test does show is that good offline docs and a clear compiler were enough to get a language
the model probably didn't know to a 100% pass rate on small tasks.

# The languages themselves

The second part doesn't involve an agent. Three small programs, written the same way in each language, that must print identical
output:

- **`wordcount`:** the ten most common words in a 60 MB file. Blood and Rust borrow their map keys from the input, Go copies
  each distinct word once, and Java and Python create an object per word.
- **`nbody`:** two million steps of a floating-point simulation.
- **`trees`:** build, walk and free lots of small binary trees, with one allocation per node.

I ran them on a shared cloud container (4 vCPUs of an Intel Xeon at 2.10 GHz, 15 GB of RAM), so don't read anything into small
gaps. Ten rounds after a warm-up, with the languages interleaved. Blood, Rust and Go all target x86-64-v3. The others are Rust
1.100.1, Go 1.27.5, OpenJDK 21.0.13.1 and Python 3.13.18, all with default release settings.

## Speed

Median wall time in seconds, with min–max:

| Language |         `wordcount` |             `nbody` |             `trees` |
| -------- | ------------------: | ------------------: | ------------------: |
| Blood    | 0.539 (0.484–1.020) | 0.089 (0.087–0.099) | 0.175 (0.172–0.258) |
| Rust     | 0.581 (0.528–0.706) | 0.120 (0.118–0.123) | 0.420 (0.411–0.486) |
| Go       | 0.584 (0.557–0.824) | 0.197 (0.195–0.211) | 0.451 (0.423–0.504) |
| Java     | 1.591 (1.452–1.886) | 0.210 (0.196–0.226) | 0.310 (0.273–0.409) |
| Python   | 1.933 (1.839–2.011) | 6.484 (6.338–7.009) | 1.744 (1.714–1.892) |

**`wordcount` is a tie** between Blood, Rust and Go. The ranges overlap completely.

**Blood won `nbody`** by about 25% over Rust. I haven't found out why, and one loop is no basis for a general claim. Setting
`codegen-units=1` for Rust didn't close the gap.

**`trees` is the asterisk.** Blood was 2.4× faster than Rust, which looked too good. Blood's runtime keeps a per-thread
cache of freed memory, and the Rust program uses the system allocator. Turning the cache off with `BLOOD_RT_NOCACHE=1` took Blood
from 0.175 s to 0.700 s, _slower_ than Rust. So that's a win for Blood's allocator, not for its generated code. You still get it
by default, but a Rust program could switch allocators too. I didn't test that.

**Java includes JVM startup**, about 0.06 s here, which is a good part of its `nbody` time. A long-running service wouldn't
pay it.

**Blood checks integer overflow, even in release builds.** Rust's release builds, Go and Java silently wrap. I also ran
Rust with `overflow-checks = true`, and it made little difference: 0.547 s, 0.120 s and 0.451 s.

## Memory

Median peak memory in MiB:

| Language | `wordcount` | `nbody` | `trees` |
| -------- | ----------: | ------: | ------: |
| Blood    |          73 |     1.8 |     9.9 |
| Rust     |          70 |     2.1 |      18 |
| Go       |          95 |     2.0 |      18 |
| Java     |         408 |      43 |     403 |
| Python   |         428 |      12 |      28 |

Java's number is mostly default heap sizing, since the JVM had 15 GB to play with and no reason to hold back. I didn't set `-Xmx`.

If you measure this yourself from a script, watch out: on Linux, a child's `ru_maxrss` starts at the size of the process that forked
it. My first run said that every program needed at least 17 MiB, and that was my Python harness. The demo has a small C launcher that
fixes it.

## Build times and binaries

These are for `wordcount`. "Cold" means empty compiler caches, and an "edit" changes one constant.

| Language | Cold build | Build after an edit | Check after an edit |  Artifact |
| -------- | ---------: | ------------------: | ------------------: | --------: |
| Blood    |     0.87 s |              0.36 s |             0.075 s |   153 KiB |
| Rust     |     0.45 s |              0.41 s |             0.063 s |   473 KiB |
| Go       |     4.47 s |              0.19 s |             0.071 s | 2,441 KiB |
| Java     |     0.76 s |              0.76 s |              0.62 s |     3 KiB |

"Check" is `blood check`, `cargo check`, `go vet` and `javac`. Go's cold build compiles its standard library, once per machine. Java's
3 KiB jar needs a JVM to run.

Fast incremental checks are Blood's headline feature. Anomaly says a one-line change in its 3.6 million lines checks in about 0.2
seconds. A 50-line program can't test that, and at this size everyone's check is instant except Java's. Blood's are the
smallest native binaries by a wide margin.

# Writing Blood without copying

Here's a trap worth knowing about. The obvious way to split text into words without copying is refused:

```blood
for line in std.text.split_views(text, "\n") {
    for w in std.text.split_views(line, " ") {
        counts.insert(w, 1)
    }
}
```

```
[access] rejected view_escapes: borrowed view (borrowed at expr 4) (va:va.count) at main.blood:5:18 (expr 8)
```

The words are really slices of `text`, but the checker ties them to `line`, which is gone after each iteration. In Rust, a lifetime on
the function signature carries that information. Blood has no lifetime syntax to say it with. What works is to take the slices from
`text` yourself, and `Map` is happy with borrowed keys:

```blood
let counts: Map<view str, u64> = Map.new()
// ...
let word: view str = text[start..i]
if counts.index_of_opt(word) is .Some(at) {
    counts.with_value_mut(at) { mut c => c += 1 }
} else {
    counts.insert(word, 1)
}
```

`std.text.words_views(text)` also works if you only need to split on whitespace.

# What this test can't tell you

- **It's one agent.** Claude Code, one model, one effort setting. Others may do better or worse.
- **It's a small sample.** Two runs per task and language. I'd trust "Blood costs roughly 2–3× as much", and not the second digit.
- **The tasks are small and start from nothing.** Changing a large codebase is where fast checks should pay off, and where agents
  spend most of their time. I didn't test that.
- **Three runs shared the machine at a time**, so agent wall times include some contention.
- **Java's token counts are slightly high.** The JVM in my container printed its proxy settings on every start, which added 3–9 KB of
  noise to each Java run.
- **Claude Code also helped build this**: the tasks, hidden tests, harness and benchmark programs. The specs were the same for every
  language, but read them and judge for yourself.

# What I'd do

- **Don't pick Blood for agents today.** On these tasks it got the same results as the other four at more than twice the cost, and
  its makers tell you not to use it in production.
- **If agent cost is what you care about, use what you already know.** Go, Python and Rust were within about 10% of each other, and Java
  cost about 30% more. None of that is worth switching languages over.
- **Steal the good ideas.** Offline docs that an agent can read from the command line clearly worked. So would an in-memory file system
  and clock in your own test utilities, so that neither you nor an agent writes another fake.
- **Try Blood for fun.** It's fast, the binaries are tiny, and its compiler errors usually say how to fix the problem. Pin
  the version. And there's no formatter yet: `blood fmt` says "formatting is not implemented yet".

This is worth rerunning in six months. If the gap closes with a newer model and the same language, it was mostly training data.

# Run it yourself

The benchmarks take about five minutes and don't need an agent:

```bash
git clone https://github.com/StevenPG/DemosAndArticleContent
cd DemosAndArticleContent/blog/blood-vs-rust-go-python-java

curl -fsSL https://blood-lang.org/install.sh -o install.sh
sh install.sh --version 0.0.27
export PATH="$HOME/.blood/bin:$PATH"

cd bench
python3 bench.py build
python3 bench.py verify
python3 bench.py run
```

The README covers the rest, including how to repeat the agent runs. Those cost real money or usage. My 36 came to $9.01 at list price.
