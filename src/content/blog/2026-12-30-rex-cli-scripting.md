---
author: StevenPG
pubDatetime: 2026-12-30T12:00:00.000Z
title: "Scripting the Rex Terminal: Spring Boot Builds, tmux and What Breaks"
slug: rex-cli-scripting
featured: false
draft: false
ogImage: /assets/default-og-image.png
tags:
  - software
  - java
  - spring boot
  - terminal
  - tmux
  - devops
description: "A real Spring Boot build, test and smoke-test pipeline driven by the Rex CLI, the same pipeline in tmux, and the exit-status, environment and restart traps I hit in Rex 1.0.1 and tmux 3.4."
---

# Scripting the Rex Terminal: Spring Boot Builds, tmux and What Breaks

## Table of Contents

[[toc]]

## The Short Version

[Rex](https://www.superlogical.com/rex/docs/what-is-rex) is the terminal multiplexer from Superlogical, the company of Ghostty's creator, Mitchell Hashimoto. It opened to everyone on December 3, 2026. (It has nothing to do with (R)?ex, the older Perl automation tool.)

There are already good reviews of it as a terminal. I wanted to know something narrower: can I trust it in a script? So I wrote one pipeline twice, once for Rex and once for tmux. It builds and tests two Spring Boot services in parallel, starts them, smoke-tests them and shuts them down.

Both versions work. Both also had a way to get an exit status wrong:

| Trap                                                                      | Tool      | Fix                                                                    |
| ------------------------------------------------------------------------- | --------- | ---------------------------------------------------------------------- |
| A build that **succeeded** reports exit 3                                 | Rex 1.0.1 | [Use `--keep-open`](#a-successful-build-can-report-exit-3)             |
| A timeout, a failure and an OOM-style `SIGKILL` all report exit 1         | Rex 1.0.1 | [Use `rex wait --json`](#exit-1-means-three-different-things)          |
| Your exported variables are missing in the pane                           | Rex 1.0.1 | [Pass `--env`](#exported-variables-dont-reach-the-pane)                |
| After a server restart, saved pane IDs point at new shells                | Rex 1.0.1 | [Start over after a restart](#pane-ids-survive-a-restart-jobs-dont)    |
| `rex send --submit` and `rex.block("label")` are in the docs but fail     | Rex 1.0.1 | [Use the 1.0.1 equivalents](#the-docs-are-ahead-of-the-stable-release) |
| A finished pane sometimes has no exit status, and `pane-died` never fires | tmux 3.4  | [Record the status yourself](#tmux-can-lose-an-exit-status)            |

I ran everything here on December 30, 2026, with Rex 1.0.1 (the current stable release), tmux 3.4, Spring Boot 4.2.1 and JDK 21, in an Ubuntu 24.04 container. The scripts and their saved output are in [DemosAndArticleContent/blog/rex-cli-scripting](https://github.com/StevenPG/DemosAndArticleContent/tree/main/blog/rex-cli-scripting). Rex is changing quickly, so check your version before relying on any of this.

## What Is Rex?

Rex is a terminal whose work lives on a server instead of in the window you're looking at. According to [its docs](https://www.superlogical.com/rex/docs/what-is-rex), it has two parts:

- **The server** runs your shells and programs and remembers their output. It runs on macOS, Linux, FreeBSD and Windows.
- **The clients** show you what's running. There are apps for Mac and iOS, a Windows beta, and the `rex` command. There's no Linux app yet, only the server and the command line.

Close the app and the build keeps going. tmux users already have that part. Rex adds native apps, connections to several servers at once, and a way for programs to report that they're working, waiting on you or failed.

It also has a command line that can do most of this from a script: open panes, run commands, wait for them and read the results. Coding agents use the same commands, so whatever trips up a script can trip up an agent too. That's the part this post tests.

## What I Tested and What I Didn't

| Topic                                                                   | Basis                                              |
| ----------------------------------------------------------------------- | -------------------------------------------------- |
| Running, waiting on, reading and stopping commands with the Rex CLI     | Tested, output saved in the demo                   |
| The Spring Boot pipeline in Rex and tmux, passing and failing           | Tested, output saved in the demo                   |
| The Lua build script                                                    | Tested, output saved in the demo                   |
| Every trap in the table above                                           | Tested; the two docs mismatches aren't in the demo |
| `rex skill setup` for Claude Code                                       | Tested against an empty config directory           |
| A coding agent working inside Rex                                       | Not tested, official docs only                     |
| Mac, iOS and Windows apps, remote hosts, program status, preview builds | Not tested, official docs only                     |

## Installing Rex Without Root or systemd

The [install script](https://www.superlogical.com/rex/docs/linux/installation) normally adds a package repository. `--user` installs only the binary, into `~/.local/bin`, and `--dry-run` prints what it would do:

```bash
curl -fsSL https://pkgs.superlogical.com/rex/install.sh -o install.sh
sh install.sh --user --dry-run
sh install.sh --user
```

Containers usually don't run systemd, so nothing starts the server for you. Start and stop it yourself:

```bash
rex server start
rex server stop
```

It's `rex version`, by the way. `rex --version` is an unknown flag.

## The Four Commands That Matter

```bash
session=$(rex new pipeline --json | jq -r .session_id)
block=$(rex run -s "$session" --keep-open --focus=false --json -- ./mvnw -B verify | jq -r '.block_ids[0]')
rex wait --for 300s "$block"
rex capture -b "$block" --trim --unwrap
```

Rex calls a pane a _block_ and a tab a _window_. `rex run` starts a command in a new window. `rex wait` blocks until the command finishes and exits with its status. `rex capture` reads the output back. There's also `rex send` for typing into a pane and `rex send-key` for keys like `ctrl+c`.

Two habits are worth starting with:

- **Keep the IDs.** Session labels aren't unique. With two sessions called `traps`, `rex run -s traps` failed with `session target "traps" is ambiguous` and exit 3.
- **Pass `--focus=false`**, so a script doesn't pull you out of the pane you're working in.

## The Pipeline in Rex

The demo has two small services. `orders` calls `inventory` over HTTP, so the smoke test only passes if both are really up. These are the parts that involve Rex:

```bash
# job DIR COMMAND...: run a command in a new pane and print the pane's ID.
job() {
  local dir=$1; shift
  rex run -s "$session" -c "$PWD/$dir" --keep-open --focus=false --json -- "$@" | jq -r '.block_ids[0]'
}

# wait_exit BLOCK DURATION: print the command's exit status, or what went wrong instead.
# With --json, a finished command always prints a payload. A timeout prints nothing.
wait_exit() {
  local result
  result=$(rex wait --json --for "$2" "$1" 2>/dev/null) || true
  if [ -z "$result" ]; then echo "none (timed out, or the pane is gone)"; return; fi
  jq -r 'if .exit_code == -1 then .error else .exit_code end' <<<"$result"
}

inventory=$(job inventory ./mvnw -B verify)
orders=$(job orders ./mvnw -B verify)
```

After both builds pass, the script starts the jars with the same `job` function, polls `/actuator/health`, calls the endpoint, and stops each service with `rex send-key -b "$block" ctrl+c`:

```text
[  0.1s] builds started
[ 10.2s] inventory build exit code: 0
[ 11.7s] orders build exit code: 0
[ 16.2s] services healthy
[ 16.3s] smoke test: {"sku":"bolt-m6","quantity":120,"accepted":true}
[ 16.4s] inventory stopped with exit code: 130
[ 16.8s] orders stopped with exit code: 130
```

The more useful run is the failing one. I changed a `<=` to `<` in `orders`, and the script picked out the right service and read the errors from its pane:

```text
[  0.1s] builds started
[ 10.2s] inventory build exit code: 0
[ 11.0s] orders build exit code: 1
[ERROR] Tests run: 2, Failures: 1, Errors: 0, Skipped: 0, Time elapsed: 0.133 s <<< FAILURE! -- in com.example.orders.OrderRulesTest
[ERROR] com.example.orders.OrderRulesTest.acceptsAnOrderForExactlyTheStockOnHand -- Time elapsed: 0.090 s <<< FAILURE!
[ERROR] Failures:
[ERROR]   OrderRulesTest.acceptsAnOrderForExactlyTheStockOnHand:11
[ERROR] Tests run: 3, Failures: 1, Errors: 0, Skipped: 0
[ 11.1s] stopping: a build failed
```

### The Same Build Step in Lua

Rex also runs [Lua scripts](https://www.superlogical.com/rex/docs/automate/lua-scripts) with `rex do`. Lua waits for events directly, so there's no `jq` and no polling. This is the waiting part of `builds.lua`:

```lua
local codes, failed = {}, false
for _ = 1, #w.block_ids do
  local ev = rex.wait("terminal.child_exited", function(ev)
    return ev.block_id == w.block_ids[1] or ev.block_id == w.block_ids[2]
  end, 300)
  if ev == nil then error("timed out", 0) end
  local name = ev.block_id == w.block_ids[1] and names[1] or names[2]
  codes[name] = ev.exit_code
  failed = failed or ev.exit_code ~= 0
end

print(rex.json.encode(codes))
rex.stop(failed and 1 or 0)
```

With the bug in place, it prints `{"inventory":0,"orders":1}` and exits 1. I'd use shell for a script that mostly runs other programs, and Lua once the layout or the events get complicated.

## What Breaks in Rex 1.0.1

`scripts/rex-traps.sh` and `scripts/rex-restart.sh` in the demo reproduce these. In the output below, `BLOCK` stands for a long ID.

### A Successful Build Can Report Exit 3

This is the one I'd warn a teammate about. Leave out `--keep-open`, do something else for two seconds, then wait on two finished commands. The first ran `true`. The second ran `exit 4`:

```text
Error: block, window, or session target "BLOCK" not found
exit 3
Error: exit status 4
exit 4
```

The pane of the command that succeeded closed itself, so there was nothing left to wait for. The failing command's pane stayed open. So a fast, passing job looks like a failure, and only when your script gets to `rex wait` late.

`rex wait --help` does say that a target that was already closed is reported as not found with status 3. It's still easy to miss. Use `--keep-open` for anything you'll wait on later, or `rex run --wait` if you don't need to do anything in between.

### Exit 1 Means Three Different Things

I waited on a command that outlived `--for 1s`, one that ran `exit 1`, and one that got `SIGKILL`:

```text
Error: wait timed out after 1s: context deadline exceeded
exit 1
Error: exit status 1
exit 1
Error: signal: killed
exit 1
```

A shell would give you 137 for the last one, which is how many of us spot an out-of-memory kill. `--json` tells them apart. A signal has an `exit_code` of `-1` and a reason, and a timeout prints no JSON at all:

```json
{ "exit_code": -1, "error": "signal: killed" }
```

The Spring Boot services report 130 after Ctrl-C because the JVM handles the signal and exits with that code itself. A plain `sleep` interrupted the same way made `rex wait` exit 1.

### Exported Variables Don't Reach the Pane

The server starts your command, not your script. I exported `DEMO_VAR=from-caller` and printed it from a pane, with and without `--env`:

```text
flags '': DEMO_VAR=[]
flags '--env DEMO_VAR': DEMO_VAR=[from-caller]
```

For a Java build, think `JAVA_HOME`, `MAVEN_OPTS` and `SPRING_PROFILES_ACTIVE`. Don't use `--env` for secrets: its own help text says that the values are saved with the terminal.

tmux has a version of this too. A new pane gets the environment the tmux server started with, so a variable changed later needs `new-window -e`.

### Captured Lines Are Wrapped at 80 Columns

With no client attached, my panes were 24 rows by 80 columns. A 200-character line came back from `rex capture` as three lines. Add `--unwrap`, or a `grep` for a long Maven error will miss half of it.

Scrollback has a limit as well. After writing 200,000 short lines, I could read back 95,714. The [docs](https://www.superlogical.com/rex/docs/automate/shell-scripting) put it at about 64 MiB per terminal, and recommend redirecting to a file if you need everything.

### Pane IDs Survive a Restart, Jobs Don't

After `rex server stop` and `rex server start`, my sessions, windows, labels and working directories came back with the same IDs. That's good for a person and risky for a script, because each pane is now a **new shell**:

```text
before: finished job exits 5
Rex server stopped.
Error: wait timed out after 3s: context deadline exceeded
after: exit 1
its output, searched for 'build output': 0 matches
the Python pane now says: -bash: syntax error near unexpected token `x'
```

Two things went wrong there. Waiting on a job that had already finished now waits for a shell that will never exit, so without `--for` it would hang. And the `print(x)` I sent to a Python prompt was typed into bash instead. That one was harmless, but not every line of input would be.

Rex can bring some programs back through [resume rules](https://www.superlogical.com/rex/docs/customize/resume-rules), which I didn't test. For a build script, treat a server restart as a failed run and start again.

### The Docs Are Ahead of the Stable Release

Two things I copied from the docs failed on 1.0.1:

| From the docs                      | On 1.0.1                                | What works                                    |
| ---------------------------------- | --------------------------------------- | --------------------------------------------- |
| `rex send --submit -b logs 'text'` | `unknown flag: --submit`                | `printf 'text\n' \| rex send -b logs`         |
| `rex.block("tests")` in Lua        | `attempt to call a non-function object` | Use the `block_ids` that `new_window` returns |

The [changelog](https://www.superlogical.com/rex/changelog) lists both under 1.0.2-preview.1, so they should arrive in the next stable release. I didn't test the preview builds.

## The Same Pipeline in tmux

The structure is the same, and so are the results: same exit codes for both runs, and 16.2 seconds against 16.8, which is noise. The difference is in how you learn that a command finished. `rex wait` is one command. In tmux you build it.

### tmux Can Lose an Exit Status

My first version used what the manual offers: `remain-on-exit`, a `pane-died` hook, and `#{pane_dead_status}`. It hung. A pane would be marked dead with no status and no signal, and the hook never fired for it.

It isn't rare on this machine. I ran `./mvnw -v` in 10 panes, three times:

```text
after 7 s:               10 exited, 2 without a status
after 'run-shell true':  10 exited, 0 without a status
after 7 s:               10 exited, 3 without a status
after 'run-shell true':  10 exited, 0 without a status
after 7 s:               10 exited, 1 without a status
after 'run-shell true':  10 exited, 0 without a status
```

The missing ones were zombie processes: they had exited, but tmux hadn't collected them. Giving tmux any new child process, even `true`, made it catch up. I found no upstream report of this, and I only tested the Ubuntu 24.04 package in one container, so run `scripts/tmux-lost-exit.sh` on your own machine before assuming you have the problem. In one run of the same 10 Maven panes in Rex, all of them reported their status.

The fix is to not depend on it. A small wrapper records the status and signals the script:

```bash
trap : INT   # let Ctrl-C stop the command, not this wrapper
"$@"
code=$?
tmux set-option -p -t "$TMUX_PANE" @exit "$code"
tmux wait-for -S "done-$TMUX_PANE"   # signal once: a second signal cancels an unread first one
exit "$code"
```

The script then waits with a timeout and reads the value:

```bash
timeout "$2" "${T[@]}" wait-for "done-$1" || return 124
return "$("${T[@]}" display-message -p -t "$1" '#{@exit}')"
```

The comment about signalling once is from experience. tmux remembers a signal sent before anyone is waiting, but a second one clears it, and the next `wait-for` hangs.

### Where tmux Is Still the Better Choice

- **It's already there.** tmux is packaged by the major Linux distributions. Rex 1.0 is four weeks old.
- **It changes slowly.** The Rex docs describe features that the stable release doesn't have yet, so check each flag against `--help`.
- **You can isolate a script completely.** `tmux -L rexdemo` gives my script its own server, and killing it can't touch my sessions. My Rex script shares my account's server and has to clean up after itself.
- **More control over panes.** I set the size (`-x 200 -y 50`) and the history limit from the script.

Rex is better at the part scripts care about most: starting a command, waiting for it, and getting JSON back. The Rex version needs no wrapper and no config file.

And if nobody will ever look at the panes, use neither. In CI, `&` and `wait` in plain bash do this job. A multiplexer is worth it when you want to watch the build, scroll through it, or take over the running service.

## What About Coding Agents?

This is a big part of how Rex is presented, so here's exactly how far I got. **I did not run a coding agent inside Rex.** I tested the setup command and read the [official docs](https://www.superlogical.com/rex/docs/automate/agent-skill).

What I ran: `rex skill setup --agent claude`, pointed at an empty config directory with `CLAUDE_CONFIG_DIR`. It created two things:

- A short skill file, `skills/rex/SKILL.md`. The full guide comes from `rex skill show`, which prints instructions for the version you have installed.
- A `SessionStart` hook in `settings.json` that runs a `rex` command each time Claude Code starts.

It edits your agent's settings, so preview it first with `--dry-run`. `rex skill remove` is documented as the way to undo it. The 1.0.1 command accepts `claude`, `codex`, `opencode` and `pi`.

What the docs say, which I haven't tested: the hook tells the agent which session and pane it's in, so it can run tests in a split beside itself and read the failures. Claude Code can also resume its conversation after a Rex server restart, if the hook is installed.

My own view is that the traps above matter more for an agent than for you. You'd notice that "exit 3" came with a "not found" message. An agent that only checks the status may start fixing a build that passed. The guide in `rex skill show` does tell agents to use `--keep-open` for output that should stay readable and `--wait` when they need an exit status. If you write your own agent instructions, I'd add: always use `rex wait --json`.

## Run It Yourself

```bash
git clone https://github.com/StevenPG/DemosAndArticleContent
cd DemosAndArticleContent/blog/rex-cli-scripting
scripts/pipeline-rex.sh
scripts/pipeline-tmux.sh
scripts/rex-traps.sh
```

The [README](https://github.com/StevenPG/DemosAndArticleContent/tree/main/blog/rex-cli-scripting) covers installation, the failing build, the Lua script and the restart test.

## Resources

- [Demo project for this post](https://github.com/StevenPG/DemosAndArticleContent/tree/main/blog/rex-cli-scripting)
- [Rex shell scripting guide](https://www.superlogical.com/rex/docs/automate/shell-scripting) and [CLI reference](https://www.superlogical.com/rex/docs/reference/cli)
- [Rex Lua scripts](https://www.superlogical.com/rex/docs/automate/lua-scripts) and [events reference](https://www.superlogical.com/rex/docs/reference/events)
- [Rex session restore](https://www.superlogical.com/rex/docs/features/session-restore)
- [Rex changelog](https://www.superlogical.com/rex/changelog)
- [tmux manual page](https://man.openbsd.org/tmux.1)
