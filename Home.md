# Welcome to the PEEL3 wiki!

PEEL3 (Protocols for Epistemically Engaged Literacy) is a package for running a three-phase, Claude-guided text analysis protocol against your own corpus in Voyant Tools. Almost all of it runs inside a Claude session; a few steps — described in the guides below — are done by hand in Voyant.

Current skill versions: **phase1 v1.31 · phase2 v2.0 · phase3 v2.57**. If you have an older copy of the package anywhere on your system, replace it — don't run two copies side by side.

## Pages in this wiki

| Page | What it covers |
|---|---|
| [PEEL3 Quick Start Guide](PEEL3_Quick_Start_Guide) | The whole workflow on one page — what you do by hand, what you hand to Claude in each phase, and what each phase gives back. Start here if you just want the checklist. |
| [Voyant Tasks, Step by Step](Voyant-Tasks-Step-by-Step) | The hands-on Voyant work in Phase 1 and Phase 3, with screenshots — uploading your text, exporting Terms/Phrases, registering categories, uploading the stopword list and comparison corpus, and keeping your own copy of the two live Spyral notebooks. |
| [PEEL3 Python Preflight Guide](PEEL3_Python_Preflight_Guide) | How to avoid the "no working Python 3" interruption when starting Phase 1 in a new Claude Code / Cowork session — a quick preflight check to run before invoking the skill, plus one-time install steps if you're running PEEL3 outside a Claude session. |

*(This table grows as new pages are added — see any page's edit history for the full list, or the wiki's own page sidebar.)*

## Full documentation

The complete Researcher Guides live as hosted Spyral notebook pages, not in this wiki. This is the primary, most current documentation:

- [Why PEEL is built this way (Core Concepts)](https://voyant.inf.puc-rio.br/spyral/pbai-serg@gh/PEEL3-Documentation-Concepts/)
- [How to run Phase 1](https://voyant.inf.puc-rio.br/spyral/pbai-serg@gh/PEEL3-Documentation-Phase1/)
- [How to run Phase 2](https://voyant.inf.puc-rio.br/spyral/pbai-serg@gh/PEEL3-Documentation-Phase2/) *(the online copy hasn't caught up to v2.0 yet — until it does, treat it as describing the prior pipeline; the Researcher Guides zip in the package already reflects v2.0)*
- [How to run Phase 3](https://voyant.inf.puc-rio.br/spyral/pbai-serg@gh/PEEL3-Documentation-Phase3/)
- [Example / worked notebook](https://voyant.inf.puc-rio.br/spyral/pbai-serg@gh/PEEL3-NotebookDemo/)
- [Tips and known issues](https://voyant.inf.puc-rio.br/spyral/pbai-serg@gh/PEEL3-Documentation-Tips/)

The same content is also available as plain text in `PEEL3-Researcher-Guides.zip`, inside the package below.

## Get the package

Everything needed to run PEEL3 yourself — the three phase skill files, the Researcher Guides, supporting scripts, the Voyant notebook template, and the standard stopword list — is in the [PEEL3 repository](https://github.com/PUC-Behring-AI/PEEL3):

- **`PEEL3-Skills/`** — the three phase skill files Claude reads to run PEEL3 (`peel3-phase1-v1.31.md`, `peel3-phase2-v2.0.md`, `peel3-phase3-v2.57.md`). Older superseded Phase 2 files are kept only for reference — don't run them directly.
- **`PEEL3-Scripts/`** — supporting scripts (`_build_cell19.py`, `session_log.py`).
- **`PEEL3templateSN.html`** — the blank master Spyral notebook template.
- **`PEEL3-DataCollection.json`** — the Data Collection notebook, for the Voyant round-trips Phase 1 and Phase 3 need.
- **`stop.en.smart.txt`** — the standard English stopword list.
- **`session-logs/`** — where you archive your own finished session logs once you start running PEEL3.
- **`PEEL3-Package.zip`** — all of the above, bundled.

## Contact

Questions about PEEL3? Reach the PEEL Research team at **[pbai.serg@puc-rio.br](mailto:pbai.serg@puc-rio.br)**.
