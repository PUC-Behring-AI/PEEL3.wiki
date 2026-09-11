*The hands-on Voyant work in Phase 1 and Phase 3, with screenshots — including how to keep your own copy of the two live Spyral notebooks PEEL uses. A companion to the Phase 1, 2 and 3 Researcher Guides — it does not replace them.*

Screenshots are from voyant.inf.puc-rio.br (the PUC-Behring AI Institute server, used for all official PEEL notebooks). The public server voyant-tools.org looks the same.

> **The two live notebooks used throughout this guide:**
>
> Data Collection Notebook: <https://voyant.inf.puc-rio.br/spyral/pbai-serg@gh/PEEL3-DataCollection/>
>
> Blank master template (= PEEL3templateSN.html): <https://voyant.inf.puc-rio.br/spyral/pbai-serg@gh/PEEL2-SNtemplate/>

## What is yours to do by hand

Almost all of PEEL runs inside your Claude session. Only a few things cross over to Voyant by hand, because Claude cannot open Voyant's file-upload dialog or run a live notebook cell:

- Phase 1 — **the Terms and Phrases exports** you generate from your corpus and send back to Claude.

- Phase 3 — **the catsId** (first run only) and **two upload IDs** (the merged stopword list, and the comparison corpus).

*Everything else in Voyant is optional exploration. This guide covers only the required hand-offs.*

## Part 1 · Get your own copy of the notebooks

Both notebooks above live under the project's own GitHub account (pbai-serg@gh) on the PUC-Behring Voyant server. You can use them exactly as they are — just open the URL — but Spyral also lets you keep a personal, editable copy, which is worth doing if you'll return to a notebook across sessions or want your own record of it. Every Spyral notebook carries the same toolbar, top right:

![Spyral notebook toolbar — the eight icons](https://raw.githubusercontent.com/wiki/PUC-Behring-AI/PEEL3/media/image1.png)

*1 Save (to a new URL) · 2 New notebook · 3 Open by file upload · 4 Run all cells · 5 Edit metadata · 6 Notebook catalogue · 7 Your account (GitHub) · 8 Export*

### 1.1 Option A — Save your own copy to GitHub

**1. Click icon 7** (the person icon) — *“View your account.”*

![Sign in with GitHub — appears if you're not already connected.](https://raw.githubusercontent.com/wiki/PUC-Behring-AI/PEEL3/media/image2.png)

*Sign in with GitHub — appears if you're not already connected.*

**2.** Sign in with your own GitHub account. This authorizes Spyral once; it does not touch the original PEEL notebook.

**3.** Make any small edit in the notebook (even adding a space) — icon **1** (Save) stays disabled until there's a change to save.

**4. Click icon 1** — *“Save this notebook (to a different URL).”* Voyant creates a new copy under your own username, e.g.

> voyant.inf.puc-rio.br/spyral/\<your-github-username\>@gh/PEEL3-DataCollection/

**5.** Bookmark that URL — it's yours to edit, rerun, and return to.

### 1.2 Option B — Use the files already in the package, or fetch them from GitHub

No GitHub sign-in needed. Both files sit in the PEEL3 repository, alongside PEEL3-Package.zip itself:

![github.com/PUC-Behring-AI/PEEL3 — the file you already have, plus its neighbours.](https://raw.githubusercontent.com/wiki/PUC-Behring-AI/PEEL3/media/image3.png)

*github.com/PUC-Behring-AI/PEEL3 — the file you already have, plus its neighbours.*

**1. Blank master template** — you already have it: PEEL3templateSN.html ships inside PEEL3-Package.zip. Only fetch it again if you want to check you have the current version.

**2. Data Collection Notebook** — for this one, **don't** use an HTML copy. Neither Voyant's own HTML export nor the package's PEEL-DataCollection.html reopens reliably. Use the .json version the project publishes instead: PEEL3-DataCollection.json.

**3.** To fetch either file fresh, open its GitHub page, click **Raw**, then save the page (Ctrl+S / Cmd+S) — keep its exact name and extension.

> https://github.com/PUC-Behring-AI/PEEL3/blob/main/PEEL3templateSN.html  
> https://github.com/PUC-Behring-AI/PEEL3/blob/main/PEEL3-DataCollection.json

![Click Download raw file, then save the file.](https://raw.githubusercontent.com/wiki/PUC-Behring-AI/PEEL3/media/image4.png)

*Click Download raw file, then save the file.*

**4. Reopen either file in Voyant the same way: click icon 3** — *“Open a Spyral Notebook (by uploading a file).”* It takes both .html and .json notebook files.

![The Open dialog behind icon 3.](https://raw.githubusercontent.com/wiki/PUC-Behring-AI/PEEL3/media/image5.png)

*The Open dialog behind icon 3.*

> *The Data Collection Notebook is explicitly transient — you don't need to save it at all for a single Phase 1 or Phase 3 session; the live URL is enough. When you do want a saved copy, use PEEL3-DataCollection.json (above), never an HTML export of this particular notebook. The blank master template has no such problem — its HTML round-trips fine, and your saved copy is exactly what you hand to Claude in Phase 3 (see 3.1).*

## Part 2 · Phase 1 — Text in, vocabulary out

_**More guidance about Voyant see here:**_ [https://beta.voyant-tools.org/docs/tutorial-start.html](https://beta.voyant-tools.org/docs/tutorial-start.html)

### 2.1 Upload your cleaned text

**1.** Go to https://voyant.inf.puc-rio.br.

**2.** In the **Add Texts** panel, click **Upload** — not the paste box. PEEL always uploads the file Claude wrote.

**3.** Choose your \*-CLEANED.txt (produced at the end of Phase 1, Step 0), then click **Reveal**.

![Add Texts panel. Use Upload (boxed); ignore the URL/paste box.](https://raw.githubusercontent.com/wiki/PUC-Behring-AI/PEEL3/media/image6.png)

*Add Texts panel. Use Upload (boxed); ignore the URL/paste box.*

### 2.2 Note your corpus ID and bookmark the URL

**1.** After Reveal, the Voyant dashboard opens. Look at the browser address bar.

![The 32 hex characters after ?corpus= are your corpus ID.](https://raw.githubusercontent.com/wiki/PUC-Behring-AI/PEEL3/media/image7.png)

*The 32 hex characters after ?corpus= are your corpus ID.*

**2. Bookmark this URL.** You will paste the ID into the Data Collection Notebook and give it to Claude. The corpus ID also travels forward inside Phase 1's JSON, so you are normally asked for it only once.

![The dashboard: five linked tool panels around your text.](https://raw.githubusercontent.com/wiki/PUC-Behring-AI/PEEL3/media/image8.png)

*The dashboard: five linked tool panels around your text.*

### 2.3 Open the Data Collection Notebook

**1.** Go straight to the live notebook — no download needed for a single session:

> https://voyant.inf.puc-rio.br/spyral/pbai-serg@gh/PEEL3-DataCollection/

**2.** Prefer your own copy? Use the URL you bookmarked in **0.1**, or reopen your downloaded .html via icon **3** as in **0.2**.

![The live Data Collection Notebook — same content either way you opened it.](https://raw.githubusercontent.com/wiki/PUC-Behring-AI/PEEL3/media/image9.png)

*The live Data Collection Notebook — same content either way you opened it.*

_**More guidance about Spyral see here:**_ [https://beta.voyant-tools.org/docs/tutorial-notebook.html](https://beta.voyant-tools.org/docs/tutorial-notebook.html)

### 2.4 Paste your corpus ID into the first cell

**1.** Find the cell under the heading **Your Text Panel**.

![The Text Panel cell, as it appears before you edit it.](https://raw.githubusercontent.com/wiki/PUC-Behring-AI/PEEL3/media/image10.png)

*The Text Panel cell, as it appears before you edit it.*

**2.** Replace \[Paste your Corpus ID here\] with your 32-character corpus ID, keeping the quotes:

> loadCorpus("5d4c4dd121b99cd2808ad4592014253b").assign("myCorpus");

**3.** Run the cell (▶). It should report myCorpus … corpusid: "…".

### 2.5 Run the Terms cell and export it as TSV

**1.** Under **Terms Data Collection**, run the cell. It calls myCorpus.tool("documentterms", config) and shows a table of terms and frequencies.

![The Terms cell — code, then its Document Terms table.](https://raw.githubusercontent.com/wiki/PUC-Behring-AI/PEEL3/media/image11.png)

*The Terms cell — code, then its Document Terms table.*

**2.** Click the table's **Export** icon (top-right of the tool) → open **Export Current Data** → choose **export all available data as tab separated values (text)** — the cell's own instruction — → **Export**.

![Export dialog — pick the boxed option.](https://raw.githubusercontent.com/wiki/PUC-Behring-AI/PEEL3/media/image12.png)

*Export dialog — pick the boxed option.*

**3.** Save the file with a .tsv extension, e.g. mytext-terms.tsv.

### 2.6 Run the Phrases (N-Grams) cell and export it the same way

**1.** Under **N-Grams Collection**, run the cell — myCorpus.tool("phrases", config). Note its instruction is worded slightly differently: *export current data as tab separated values (text)*.

![The N-Grams cell — code, then its Phrases table.](https://raw.githubusercontent.com/wiki/PUC-Behring-AI/PEEL3/media/image13.png)

*The N-Grams cell — code, then its Phrases table.*

**2.** Export as above, matching that cell's own wording, and save as mytext-phrases.tsv.

### 2.7 Send both files to Claude

**1.** In your Phase 1 chat, upload mytext-terms.tsv and mytext-phrases.tsv.

**2.** When Claude asks for the corpus ID, paste the 32 hex characters (or the bookmarked URL).

- **Collocates / Contexts:** only if Claude specifically asks — these cells (*Correlations Data Collection*, *Contexts (KWIC) Data Collection*) start out intentionally empty (PENDING) until Claude gives you the exact query to paste in, scoped to your confirmed term list.

## Part 3 · Phase 3 — Two uploads, two IDs

Phase 3 pauses once. Claude hands you two files together —

> \*-stoplist-merged.txt \*-comparison-corpus.zip

*Nothing past this point can be generated until you upload both and report the IDs Voyant assigns.*

### 3.1 Open your notebook (and corpus)

**1.** Open your \*-PEEL-Notebook.html (**spyral → icon 3, Open by file upload**), or just open your bookmarked corpus URL.

**2.** If you don't have PEEL3templateSN.html locally, or want to check you have the current version, fetch it from GitHub as in **Part 1, Option B**:

> https://github.com/PUC-Behring-AI/PEEL3/blob/main/PEEL3templateSN.html

**3.** Give that file to Claude in place of the package copy. (You can also preview the template live, unrelated to downloading it, at voyant.inf.puc-rio.br/spyral/pbai-serg@gh/PEEL2-SNtemplate/.)

![The blank master template, live — same content as PEEL3templateSN.html.](https://raw.githubusercontent.com/wiki/PUC-Behring-AI/PEEL3/media/image14.png)

*The blank master template, live — same content as PEEL3templateSN.html.*

### 3.2 First run only — register categories (catsId)

**1.** On the **very first** Phase 3 run for a corpus, Claude gives you a short script.

**2.** Paste it into any empty code cell in the live notebook and run it once.

**3.** It prints a catsId. Report that string to Claude. Later runs skip this step entirely.

### 3.3 Upload A — the merged stopword list

**1.** In your corpus, open any tool's **Options** (the gear icon, top-right of the tool) and find the **Stopwords** row.

![Options dialog — the Stopwords row (boxed).](https://raw.githubusercontent.com/wiki/PUC-Behring-AI/PEEL3/media/image15.png)

![Options dialog — the Stopwords row (boxed).](https://raw.githubusercontent.com/wiki/PUC-Behring-AI/PEEL3/media/image16.png)

*Options dialog — the Stopwords row (boxed).*

**2.** Open the **Stopwords** dropdown and choose **New User-Defined List**.

![Stopwords dropdown → New User-Defined List.](https://raw.githubusercontent.com/wiki/PUC-Behring-AI/PEEL3/media/image17.png)

*Stopwords dropdown → New User-Defined List.*

**3.** The **Edit Stoplist** box opens. Open \*-stoplist-merged.txt in a text editor, select all, and paste it in (one term per line). Click **Save**, then **Confirm**.

![Edit Stoplist — paste the whole merged list here.](https://raw.githubusercontent.com/wiki/PUC-Behring-AI/PEEL3/media/image18.png)

*Edit Stoplist — paste the whole merged list here.*

**4.** Voyant stores the list and gives it an ID shaped keywords-\<32 hex\>. Report that keywords-… string to Claude.

### 3.4 Sanity-check the stopword upload

**Voyant can accept a broken stopword list with no error and filter nothing. Always check before moving on.**

**1.** Open **Cirrus** (or **Terms**). Confirm ordinary words — the, and, of — are *not* showing.

![Cirrus after a good stopword upload — no function words.](https://raw.githubusercontent.com/wiki/PUC-Behring-AI/PEEL3/media/image19.png)

*Cirrus after a good stopword upload — no function words.*

**2.** If they still appear, tell Claude. It is almost always a line-ending or encoding problem in the uploaded file, and Claude can rebuild it.

### 3.5 Upload B — the comparison-corpus ZIP

**1.** Go back to voyant.inf.puc-rio.br (or click the ↺ “start over” icon). In **Add Texts → Upload**, choose \*-comparison-corpus.zip.

**2.** Click **Reveal**. Voyant unzips it into a multi-document corpus (your source text plus each approved condensation rate).

**3.** Read the new corpus ID from the address bar — a *plain* 32-hex string, *no* keywords- prefix. Report it to Claude.

### 3.6 Report both IDs, then answer the server question

**1.** Send Claude: the keywords-\<hex\> from step 3.3, and the plain \<hex\> from step 3.5. Claude then builds the rest of the notebook with no further questions.

**2.** At the Phase 3 check-in Claude also asks **which Voyant server** the notebook runs against. Answer with the host you actually used — voyant.inf.puc-rio.br for official PEEL work. A wrong answer only errors much later, when a comparison tool reports the corpus doesn't exist.

## Appendix · Finding the corpus ID, three ways

**1. Address bar** — …/?corpus=\<32 hex\>. Bookmark it.

**2. Export dialog** — any tool → **Export** icon → **a URL for this view** → copy the URL.

**3. The notebook** — after you run the **Your Text Panel** cell it prints corpusid: "…".

## Appendix · The two notebooks, at a glance

**1. Data Collection Notebook** — PEEL3-DataCollection. Used in Phase 1 (Terms/Phrases exports) and again in Phase 3 if Claude needs a further Correlations or Contexts export. Transient — saving a copy is optional; if you do, use the PEEL3-DataCollection.json file from GitHub, never an HTML export — the HTML round-trip for this notebook doesn't work.

**2. Blank master template** — PEEL2-SNtemplate (the hosted source of PEEL3templateSN.html). Phase 3 populates this into your final \*-PEEL-Notebook.html. Worth keeping a current downloaded copy of (Part 1, Option B).

**3.** Both are hosted under the project's GitHub account (pbai-serg@gh). Part 1 covers saving your own editable copy of either one.

PEEL3 · Protocols for Epistemically Engaged Literacy in AI · Voyant Tasks
