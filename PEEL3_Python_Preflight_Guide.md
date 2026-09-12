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

## Installing Python manually, without Claude

If you'd rather just get Python installed once, up front, before ever starting a PEEL3 session — or Claude's own install attempt got stuck — here's the by-hand version for a native Windows or Mac machine. (There's no "manual" version for Case 1's disposable cloud container — you don't have a desktop or file browser on that machine to install anything from, which is exactly why that case uses the per-session prompt instead.)

### Windows, by hand

1. Go to [python.org/downloads](https://www.python.org/downloads/) in your browser and click the yellow "Download Python 3.x.x" button (it auto-detects Windows).
2. Run the downloaded installer.
3. **Important:** on the very first screen, tick the checkbox at the bottom, **"Add python.exe to PATH,"** before clicking anything else. This is the step people miss, and skipping it is what causes the "not found" problem in the first place.
4. Click **Install Now**. If offered, "Disable path length limit" at the end is safe to accept.
5. Click **Close** when it finishes.
6. Open a **new** Command Prompt or PowerShell window — not one that was already open, since it won't see the updated PATH.
7. Type `python --version` and press Enter. You should see something like `Python 3.12.7`.
8. If it doesn't work — especially if it silently opens the Microsoft Store instead of printing a version — Windows' built-in alias stub is shadowing the real install. Go to **Settings → Apps → Advanced app settings → App execution aliases**, and turn **off** the toggles for `python.exe` and `python3.exe`. Open another new terminal and try step 7 again.

**Alternative (also manual, just faster if you're comfortable with a terminal):** open PowerShell and run `winget install -e --id Python.Python.3.12`, then open a new terminal and verify with step 7 above.

### Mac, by hand

1. Open **Terminal** (Spotlight → type "Terminal") and check first whether you already have it: `python3 --version`. If that prints a version, you're done.
2. If not, the simplest path is Homebrew. Check if you have it with `brew --version`. If that fails, install Homebrew itself first by pasting the command from [brew.sh](https://brew.sh) into Terminal and following its on-screen prompts — it will ask for your Mac login password, and at the end it prints one or two lines you need to copy and run to finish adding Homebrew to your PATH. Do that before continuing.
3. Once `brew --version` works, run `brew install python3`.
4. Verify with `python3 --version` in the same Terminal window.

**Alternative:** download the macOS installer (a `.pkg` file) from [python.org/downloads](https://www.python.org/downloads/), run it, and click through the installer wizard, then verify with `python3 --version` in a new Terminal window.

## If you maintain the PEEL3 skill/prompt itself

The most durable fix is to put an environment check inside the skill's own opening steps, so it runs automatically every time Phase 1 starts instead of depending on the researcher recognizing which case they're in and pasting the right prompt. That preflight should: detect whether it's in a disposable Linux container vs. a native Windows/Mac session, and branch to the right fix above — including checking *both* `python` and `python3`, since a native Windows install often only registers the former, and watching for the Windows alias-stub symptom specifically rather than treating it as a plain "not installed" case.
