# PEEL3 — Avoiding the "No Python 3 Found" Interruption

## Why this happens

PEEL3 Phase 1's own protocol runs real code for its verification checks (term-coverage counts, the Zipf-elbow cutoff math, etc.) rather than estimating them. It's built to refuse to fake those numbers, so if the session it's running in has no working `python3`/`python`/`py`, it stops and asks how to proceed — which is the prompt you saw.

**The fix depends on what kind of session PEEL3 is actually running in.** Figure out which of these two you're in before doing anything else — the two error messages look similar but need opposite fixes:

- **A disposable cloud container** (a fresh Claude Code/Cowork session that spins up a throwaway Linux sandbox each time) — nothing you install there survives to the next session.
- **A native session on your own computer** (Claude Code running directly on your Windows or Mac machine, with a real shell on that machine — you'll see `PowerShell`, `cmd`, or a Mac shell prompt, not a generic Linux container) — this is a real, persistent OS. Installing Python here is a **one-time** fix that sticks around for every future session.

If Claude's error message says things like "PowerShell" or "this is a native Windows session," you're in the second case — skip straight to the Windows section below. Don't run apt-get-style advice there; it doesn't apply to a native Windows shell.

## Case 1: Disposable cloud container (Linux sandbox)

Each new Claude Code/Cowork cloud session starts a fresh, throwaway Linux container. Most images ship with Python 3 preinstalled, but not all do, and the container is discarded when the session ends — so there's no "install once" fix here. Instead, run a 10-second preflight at the start of every new session, before invoking PEEL3 Phase 1:

1. Before calling the PEEL3 skill, tell Claude:

   > Before we start PEEL3, check whether `python3` runs in this session (`python3 --version`). If it's missing, install it with the container's package manager (e.g. `apt-get update && apt-get install -y python3 python3-pip` on Debian/Ubuntu images) and confirm the version once it's installed. Then tell me it's ready.

2. Wait for Claude to show a real version string (e.g. `Python 3.11.15`) before starting Phase 1.

If the install itself fails (no network access to fetch packages in that container), that's a genuinely blocked environment — switch sessions rather than let PEEL3 proceed unverified.

## Case 2: Native Windows session (Claude Code / Claude Desktop on your PC)

This is a real, persistent Windows machine, so installing Python here is a **one-time job** — do it once and every future PEEL3 session on this machine will find Python already there.

**Recommended: install with winget** (Windows' built-in package manager — no browser download needed). When Claude asks "how should Python 3 be installed on this Windows machine," tell it to run:

```
winget install -e --id Python.Python.3.12
```

(3.13 is fine too if that's what's current — any recent Python 3 works for PEEL3's checks.)

**Known Windows gotcha — the Microsoft Store alias stub:** Windows ships fake `python.exe`/`python3.exe` stubs that, when no real Python is installed, silently open the Microsoft Store instead of running anything. This is exactly what produces the "python3 isn't found... Windows has wired up the app-execution alias stub" message. Two things matter after installing:

1. **Open a brand-new terminal/session** after the winget install finishes — PATH changes don't apply to the terminal that's already open.
2. **If `python`/`python3` still doesn't work after that**, the Store stub is still shadowing the real install in PATH. Turn it off manually: Windows Settings → Apps → Advanced app settings → App execution aliases → turn **off** the toggles for `python.exe` and `python3.exe`. Then open a new terminal and try again.

Verify with `python --version` (Windows' winget install typically registers `python`, not always `python3` — PEEL3's own preflight should check both).

**Alternative:** downloading the installer from [python.org/downloads](https://www.python.org/downloads/) works too — just make sure to check "Add python.exe to PATH" during setup, and still watch for the alias-stub gotcha above afterward.

## Case 3: Native Mac session

Also a one-time, persistent install:

```
brew install python3
```

(or the python.org installer). Verify with `python3 --version` in a new terminal.

## If you maintain the PEEL3 skill/prompt itself

The most durable fix is to put an environment check inside the skill's own opening steps, so it runs automatically every time Phase 1 starts instead of depending on the researcher recognizing which case they're in. That preflight should: detect whether it's in a disposable Linux container vs. a native Windows/Mac session, and branch to the right fix above — including checking *both* `python` and `python3`, since a native Windows install often only registers the former.
