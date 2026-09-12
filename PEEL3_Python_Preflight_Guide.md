# PEEL3 — Avoiding the "No Python 3 Found" Interruption

## Why this happens

PEEL3 Phase 1's own protocol runs real code for its verification checks (term-coverage counts, the Zipf-elbow cutoff math, etc.) rather than estimating them. It's built to refuse to fake those numbers, so if the session it's running in has no working `python3`/`python`/`py`, it stops and asks how to proceed — which is the prompt you saw.

**The fix depends on what kind of session PEEL3 is actually running in.** Figure out which of these before doing anything else — the error messages look similar but need different fixes:

- **A disposable cloud container** (a fresh Claude Code/Cowork session that spins up a throwaway Linux sandbox each time) — nothing you install there survives to the next session.
- **A native session on your own computer** (Claude Code running directly on your Windows or Mac machine, with a real shell on that machine — you'll see `PowerShell`, `cmd`, or a Mac shell prompt, not a generic Linux container) — this is a real, persistent OS. Installing Python here is a **one-time** fix that sticks around for every future session.

If Claude's error message says things like "PowerShell" or "this is a native Windows session," you're in the second case — jump to the matching section below. Don't run apt-get-style advice there; it doesn't apply to a native Windows or Mac shell.

Each section below gives you one message to paste to Claude as your first message in a new session, before invoking PEEL3 Phase 1. Claude checks for Python, installs it if it's missing, and confirms with a real version number before you proceed.

## Case 1: Disposable cloud container (Linux sandbox)

Most cloud-container images ship with Python 3 preinstalled, but not all do, and the container is discarded when the session ends — so there's no "install once" fix here. Paste this at the start of every new session:

> Before we start PEEL3, check whether `python3` runs in this session (`python3 --version`). If it's missing, install it with the container's package manager (e.g. `apt-get update && apt-get install -y python3 python3-pip` on Debian/Ubuntu images) and confirm the version once it's installed. Then tell me it's ready.

Wait for Claude to show a real version string (e.g. `Python 3.11.15`) before starting Phase 1. If the install itself fails (no network access to fetch packages in that container), that's a genuinely blocked environment — switch sessions rather than let PEEL3 proceed unverified.

## Case 2: Native Windows session (Claude Code / Claude Desktop on your PC)

This is a real, persistent Windows machine, so installing Python here is a **one-time job** — do it once and every future PEEL3 session on this machine will find Python already there. Paste this as your first message:

> Check whether Python 3 is available in this session: run both `python --version` and `python3 --version`. If neither prints a real version number, install it with `winget install -e --id Python.Python.3.12` (3.13 is fine too if that's current). PATH changes from winget don't apply to a terminal that's already open, so after installing, tell me you need a fresh session before you can re-verify — don't just assume it worked. Once you can open a new one, re-run both version checks. If `python`/`python3` still fail afterward — especially if running them silently opens the Microsoft Store, or the error mentions an "app execution alias" — that means Windows' built-in alias stub is shadowing the real install rather than Python being genuinely missing; tell me that specifically so I can turn it off (Settings → Apps → Advanced app settings → App execution aliases → toggle off `python.exe` and `python3.exe`), then re-check. Only confirm Python is ready once you've actually seen a version string printed — never assume the install worked.

A few things worth knowing about what that prompt is guarding against:

- **The alias-stub gotcha:** Windows ships fake `python.exe`/`python3.exe` stubs that, when no real Python is installed, silently open the Microsoft Store instead of running anything. That's exactly what produces a "python3 isn't found... Windows has wired up the app-execution alias stub" message, and it can persist even after a real install if the stub still comes first in PATH.
- **New terminal required:** a session that was already open before the winget install won't see the updated PATH — that's not a failed install, just a stale shell.
- **`python` vs `python3`:** Windows installs from winget/python.org typically register `python`, not always `python3`. PEEL3's own preflight should check both rather than failing on `python3` alone.
- **Alternative:** downloading the installer from [python.org/downloads](https://www.python.org/downloads/) works too — just check "Add python.exe to PATH" during setup, and still watch for the alias-stub gotcha afterward.

## Case 3: Native Mac session

Also a one-time, persistent install. Paste this as your first message:

> Check whether Python 3 is available in this session by running `python3 --version`. If it's missing, install it with `brew install python3`. If that fails because Homebrew itself isn't installed, tell me — Homebrew needs its own one-time setup from brew.sh before it can install anything — rather than trying to work around it another way. Once the install finishes, re-run `python3 --version` in this same session and only tell me it's ready once you see a real version string.

## If you maintain the PEEL3 skill/prompt itself

The most durable fix is to put an environment check inside the skill's own opening steps, so it runs automatically every time Phase 1 starts instead of depending on the researcher recognizing which case they're in and pasting the right prompt. That preflight should: detect whether it's in a disposable Linux container vs. a native Windows/Mac session, and branch to the right fix above — including checking *both* `python` and `python3`, since a native Windows install often only registers the former, and watching for the Windows alias-stub symptom specifically rather than treating it as a plain "not installed" case.
