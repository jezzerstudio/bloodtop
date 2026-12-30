# bloodtop

A tiny [htop](https://htop.dev/) clone written in [Blood](https://blood-lang.org/),
the pre-alpha systems language. Built on 2026-12-30 against **Blood
0.0.28**. Blood is early pre-alpha with no backward compatibility, so
expect this code to need changes as the language moves.

## Usage

```
bloodtop [OPTIONS]
  --once        print one snapshot and exit (default)
  --watch N     refresh every N seconds until Ctrl-C
  --count M     with --watch, stop after M frames (0 = forever)
  --sort KEY    cpu (default) or mem
  -n N          show at most N processes (default 15, 0 = all)
  -h, --help    this help
  -V, --version version
```

```sh
bloodtop                 # one snapshot, top 15 by CPU
bloodtop --sort=mem -n 5
bloodtop --watch 2       # refresh every 2 seconds
```

Reads `/proc/loadavg`, `/proc/meminfo`, `/proc/uptime`, and each
process's `stat`/`status`/`cmdline`. Shows load average, uptime, task
counts, memory and swap bars, then PID, UID, %CPU, %MEM, RSS, state,
and command line.

## Limits

- Linux only (reads `/proc` directly).
- %CPU is a **lifetime average** (CPU time / wall time since the
  process started, assuming `USER_HZ=100`), not an instantaneous
  sample like htop's. Short-lived busy processes can look hotter than
  they are right now.
- No interactive UI, no per-CPU bars, no kill/renice, no mouse.
- Memory "used" is `MemTotal - MemAvailable`, as in `free`.

## Build

```sh
blood check && blood test && blood build   # produces ./bloodtop
```

MIT licensed; see `LICENSE`.
