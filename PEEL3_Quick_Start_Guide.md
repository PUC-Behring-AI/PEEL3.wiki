# PEEL3 — Quick Start Guide

> **PEEL has been tested only with ENGLISH documents; tests with other languages are underway.**

This page condenses the full PEEL3 workflow onto one reference: what you do by hand, what you hand to Claude, and what each phase gives back. It assumes you're already set up with the PEEL3 Package — for step-by-step depth on any part, follow the links inline or see the Researcher Guides.

## Phase 0 — Prepare your text (optional)

**Done by you · no Claude session**

Phase 1 cleans your text at its own Step 0, so Phase 0 is optional. Its only benefit is speed and cost: Step 0 reads the whole text, so less debris means a faster, cheaper step. One item below is *not* optional — the References/Bibliography.

**Get an editable file** (if you have a PDF editor, you are set!)

- Convert the PDF to .docx ([Acrobat online convert PDF to Word for free](https://www.adobe.com/acrobat/online/pdf-to-word.html)); don't copy raw text out of a reader.
- Save the edited result as plain .txt, **UTF-8** (Word: Save As → Plain Text → UTF-8).

**Remove by hand** (optional — except the References/Bibliography)

- The **References / Bibliography, in full** — heading included. Most important: Phase 1 does *not* check for it, and it can't be undone later.
- Headers, footers, running titles, page numbers.
- Template markers: watermarks, download stamps, badges, DOI/ORCID, "Corresponding author".
- Embedded images and numeric table content — keep captions and any body text discussing them.
- Front matter, acknowledgments, funding, raw-data appendices. Leave footnotes/endnotes in: Step 0 finds page-bottom notes, asks before removing them, and rejoins any sentence that split.

**Don't bother with**

- Hyphenation breaks, fused words, encoding glitches — Step 0 catches those efficiently.

## Get the PEEL3 Package

- Unzip the [PEEL3-Package.zip](https://github.com/PUC-Behring-AI/PEEL3/blob/main/PEEL3-Package.zip) into one **working folder**; set it as the working directory of a **Claude Code** session.
- Holds the three phase skills (`peel3-phase1-v1.31.md`, `peel3-phase2-v2.0.md`, `peel3-phase3-v2.57.md` — refer to them by their versioned names), `PEEL3templateSN.html`, `PEEL-DataCollection.html` (the Data Collection Notebook that Phases 1 and 3 need), `stop.en.smart.txt`, the Researcher Guides, and `PEEL3-Scripts/` (`session_log.py`, `_build_cell19.py`).
- Phase 1 uses NLTK data — WordNet, punkt, averaged_perceptron_tagger_eng, stopwords. If it is missing, Phase 1 falls back to embedded lists and warns you; install nltk and download that data for full fidelity. Check the [PEEL3_Python_Preflight_Guide](https://github.com/PUC-Behring-AI/PEEL3/wiki/PEEL3_Python_Preflight_Guide).
- Skill code carries sandbox paths (`/mnt/user-data/uploads/`); Claude adapts them to local paths — expected, not a bug.

## Keep Claude's memory clean

- Run **each phase in a new session** — all three together is costly and may be impossible for large texts.
- At the start of each phase, say exactly which files and folder to use; ask Claude to list what it sees before it proceeds.

**Voyant servers**

- Public: voyant-tools.org. PUC-Behring AI Institute: voyant.inf.puc-rio.br — used for all official PEEL notebooks. Advanced users may self-host.
- Phase 3 asks which server the notebook runs against; a wrong answer only surfaces later, when a comparison tool reports the corpus doesn't exist.

**Set-up suggestion**

Make it easy to access three things along your PEELing process:

1. Voyant tabs open in **Firefox (it works better than in other browsers)** with:
   - Your Voyant dashboard of your clean text after Phase 0 open.
   - Your [PEEL3-DataCollection](https://github.com/PUC-Behring-AI/PEEL3/blob/main/PEEL3-DataCollection.json) and [PEEL3templateSN](https://github.com/PUC-Behring-AI/PEEL3/blob/main/PEEL3templateSN.html) notebooks open in Spyral (see more [here](https://github.com/PUC-Behring-AI/PEEL3/wiki/Voyant-Tasks-Step-by-Step)).
2. Your original text file (pdf or another format) so you can make quick searches and check information if needed.
3. Your **Claude Code** session running PEEL3.

## Phase 1 — Vocabulary & Categories

**New session**

Turns your text plus two Voyant exports into the vocabulary and categories everything downstream depends on.

1. **Give Claude:**
   - Your Phase 0 .txt. Step 0 proposes fixes; confirm them and Claude writes `*-CLEANED.txt`.
2. **After Claude generates the CLEANED.txt, you do the Voyant round-trip — by hand** (see the detailed step-by-step [here](https://github.com/PUC-Behring-AI/PEEL3/wiki/Voyant-Tasks-Step-by-Step)):
   - Upload `*-CLEANED.txt` to Voyant. Note the **corpus ID** (32 hex chars, `?corpus=...`) — bookmark the URL.
   - In the Data Collection Notebook, paste the ID into `loadCorpus(...)`, run the **Terms** and **Phrases** cells, export both as TSV.
   - Upload **Terms.tsv** and **Phrases.tsv** to Claude. Collocates/Contexts only if asked.

**Confirm along the way**

- Which multi-word expressions stay; add any missed.
- Corpus ID and stopword list (default `stop.en.smart.txt`). Skipping it degrades everything downstream.
- The selected vocabulary, and anything flagged ambiguous.
- Categories: move, rename, add, or drop. Each uncategorized item decided one by one — kept as an uncoloured search term, or excluded.

**Output — keep all four**

- `*-CLEANED.txt` · `*-phase1-state.json` · `*-Phase1-results.md` · `*-Phase1-clusters.html`
- *The JSON is the contract to Phases 2 and 3 and carries the corpus ID forward. Never needs reading.*

## Phase 2 — Condensation

**New session**

**Give Claude**

- `*-CLEANED.txt` and the **latest** `*-phase1-state.json` — if two match, Claude stops and asks.

**Confirm along the way**

- What bibliographic material gets stripped, item by item.
- Rate(s) 5–30%, or the default bundle **10 / 15 / 20 / 25%**. Typical: 20% dense, 25% fuller.
- Read each draft: every rewritten span is typed — **Framing, Transition, Reformulation, Compression** — with a click-to-reveal source toggle.
- Address individually any enumerative mismatch, any compression merging 3+ source paragraphs, any category-balance shift; one batched reply covers borderline framing/transition flags.
- Any span can be kept, cut, or replaced with a verbatim quote. The checkpoint stays open.

**Output — four files per approved rate**

- `*_condensed_{rate}pct_v3_spyral.html` (for the notebook) · `*_v3.html` (browser preview) · `*-Phase2-results.md` · `*-Summary-{rate}pct.txt`
- *All four are rebuilt at every round of review.*

## Phase 3 — Notebook Assembly

**New session**

Nothing is re-selected or re-categorized here; Phases 1 and 2 are consumed as produced.

**Give Claude**

- `*-phase1-state.json` · `*-CLEANED.txt` · `stop.en.smart.txt` · `PEEL3templateSN.html` · per rate, Phase 2's three files (`-Phase2-results.md`, `_spyral.html`, `-Summary`). Current versions only.

**One combined check-in — four answers at once**

- Corpus name · category labels · one source-confirmed co-occurring word pair, picked by rank from a top-10 table (ask for more rows; a "possibly confounded" pair is still yours) · which Voyant server.

**First run only**

- Paste Claude's small script into an empty cell in the live notebook, run once, report the `catsId` back — done for good.

**The one mandatory pause — two uploads, two IDs**

- Claude delivers `*-stoplist-merged.txt` + `*-comparison-corpus.zip` first.
- A: in your corpus, **Options → Stopwords → Edit list** → upload the list → `keywords-<32 hex>`. B: upload the ZIP as a **new corpus** → plain 32-hex ID. Report both; nothing past this can be generated first.

**Then, with no further questions**

- `*-cell-config.js` · `*-colour-legend.html` · `*-cells-tools.js` · `*-Phase3-results.md` · `*-PEEL-Notebook.html`

**Final output & how to use it**

- Go to `your.voyant.server.url/spyral` → top-right icons → **"Open local notebook"** → select `*-PEEL-Notebook.html`.
- Claude then offers a live-render check in Voyant; declining is recorded plainly.

## Notes

- Only two things ever travel by hand: Phase 1's Terms/Phrases exports, and Phase 3's `catsId` plus the two upload IDs. Claude can't open Voyant's file dialog or run a live cell.
- Thirteen checkpoints end to end; any can be questioned, reopened, or rerun. They exist because Claude's judgment isn't infallible.
- The merged stopword list is corpus-specific — don't reuse it for another text without review.
- Companion docs: Core Concepts · one Researcher Guide per phase · Tips · Notebook demo — online, or in `PEEL3-Researcher-Guides.zip` (the online Phase 2 page predates v2.0; the zip is current).
