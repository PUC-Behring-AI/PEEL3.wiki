# PEEL3 — Avoiding the "No Python 3 Found" Interruption

## Why this happens

PEEL3 Phase 1's own protocol runs real code for its verification checks (term-coverage counts, the Zipf-elbow cutoff math, etc.) rather than estimating them. It's built to refuse to fake those numbers, so if the session it's running in has no working `python3`/`py`, it stops and asks how to proceed — which is the prompt you saw.

This is a **Claude Code / Cowork session** issue, not a one-time PEEL3 install. Each new Claude Code or Cowork session starts a fresh, disposable Linux container. Most container images ship with Python 3 already on the `PATH`, but not all do — so the first time PEEL3 tries to run a check in a session built from a bare image, it finds nothing.

Because the container is thrown away when the session ends, there's no OS you can "install Python onto once and be done forever" the way you would on your own laptop. The fix is a 10-second check you run **at the start of each new session**, before invoking PEEL3 Phase 1.

## Step-by-step: before you start Phase 1 in a new session

1. **Open your new Claude Code / Cowork session as usual**, but don't invoke the PEEL3 skill yet.
2. **Ask Claude to verify Python first.** Paste this as your first message:

   > Before we start PEEL3, check whether `python3` runs in this session (`python3 --version`). If it's missing, install it with the container's package manager (e.g. `apt-get update && apt-get install -y python3 python3-pip` on Debian/Ubuntu images) and confirm the version once it's installed. Then tell me it's ready.

3. **Wait for Claude to confirm** it printed a real version string (e.g. `Python 3.11.15`) — not a guess, an actual command output.
4. **Only then start PEEL3 Phase 1.** With Python confirmed present, the verification checks run for real and you won't see the interruption.

If the install step itself fails (e.g. the container has no network access to fetch packages), that's a genuinely blocked environment — tell Claude to report exactly what error the install command gave, and switch to a different session/environment rather than letting PEEL3 proceed unverified.

## If you maintain the PEEL3 skill/prompt itself

The more durable fix is to put this check inside the skill's own opening steps, so it runs automatically every time Phase 1 starts, rather than depending on the researcher remembering to ask for it first. A short "environment preflight" block at the top of the Phase 1 protocol — check for `python3`, self-install if missing and the package manager is available, only then proceed — removes the manual step above entirely and makes the interruption impossible to hit by surprise.

## One-time setup instead (only if this applies to you)

If you're actually running PEEL3's code on your **own computer's terminal** (not a fresh Claude Code/Cowork container each time), this is a genuine one-time install:

- **Windows:** install from [python.org/downloads](https://www.python.org/downloads/) — check "Add python.exe to PATH" during setup.
- **Mac:** `brew install python3` (Homebrew), or the python.org installer.
- **Linux:** `sudo apt-get update && sudo apt-get install -y python3 python3-pip` (Debian/Ubuntu) or your distro's equivalent.

Verify with `python3 --version` in a fresh terminal. On your own machine this persists across sessions, so you'd only need to do it once.
