<div align="center">

# 📄 OCR E-Policy
### Turn messy insurance policy PDFs into structured, traceable data: no AI, no guesswork.

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![OCR](https://img.shields.io/badge/OCR-Tesseract-orange)
![Approach](https://img.shields.io/badge/Approach-Rule--based%20(Regex)-success)
![Self-check](https://img.shields.io/badge/Self--check-14%2F14%20PASS-brightgreen)
![Evidence](https://img.shields.io/badge/Evidence%20verified-312%2F312-brightgreen)

*Case Study · Operational Excellence Internship · An Insurance Company in Indonesia*

[**Codes**]([https://colab.research.google.com/github/USERNAME/REPO-NAME/blob/main/Codes/OCR_EPolicy.ipynb](https://github.com/najwaputrif/epolicy-ocr-pipeline/blob/main/Codes/OCR_EPolicy.ipynb)) · [Results](#-run-results) · [How to Run](#-how-to-run) · [Limitations](#-limitations) · [Next Steps](#-next-steps)

</div>

---

## 🎯 The Problem

E-policies (digital policy documents) are usually **bilingual PDFs (Indonesian + English)**, often scanned or laid out in columns, and frequently amended through **endorsements** mid-term. To understand a single policy, an operations team has to:

- read dozens of clauses by hand, twice (ID and EN),
- check whether the numbers match across both languages,
- track which endorsement changed which benefit limit, and **from what date**.

This is slow, error-prone, and hard to audit.

## 💡 The Solution

This notebook turns **a folder of e-policy PDFs** into **structured output files** automatically. Every answer can be traced back to the original page and quote.

> **PDF → page text → ID/EN clauses → facts, category, summary, evidence, flags → timeline & relations → output files**

The approach is deliberately **rule-based (OCR + regex)**:

| Principle | What it means |
|---|---|
| 🔍 **Traceable** | Every summary and figure carries an evidence quote that is verified to exist in the page text |
| 🚩 **No guessing** | When unsure (ID ≠ EN numbers, missing attachment, poor OCR), the clause is **flagged for review**, not guessed |
| 🛡️ **Fault-tolerant** | One corrupted PDF never stops the batch |
| ♻️ **Idempotent** | An identical file (checked by content hash) is never processed twice, even if renamed |
| 💸 **Zero API cost** | No LLM or paid API. Everything runs on free Colab |

---

## 🔄 Workflow

```mermaid
flowchart LR
    A[📥 E-policy PDFs<br/>Google Drive] --> B[🖼️ Read pages<br/>text layer or OCR]
    B --> C[✂️ Split clauses<br/>separate ID and EN]
    C --> D[🧠 Extraction<br/>facts, category,<br/>summary, evidence]
    D --> E[🚩 Review flags<br/>ID vs EN conflicts,<br/>missing attachments]
    D --> F[📅 Timeline<br/>values per period<br/>after endorsements]
    D --> G[🔗 Relations<br/>AMENDS, SUBJECT_TO,<br/>REFERENCES]
    E --> H[📦 8 output files]
    F --> H
    G --> H
    H --> I[☁️ Upload to Drive]
```

---

## 📊 Run Results

Run on the 5 Train PDFs (`RUN_20261112_152643`):

| Metric | Result |
|---|---|
| PDFs processed | **5 files / 26 pages** |
| Logical clauses extracted | **78 clauses** |
| Total processing time | **167 seconds** (about 30–60 s per PDF) |
| Clauses flagged for review | **3** |
| Endorsements in timeline | **8 endorsements → 13 periods** |
| Clause relationships | **88** (63 REFERENCES · 14 SUBJECT_TO · 11 AMENDS) |
| Evidence quotes verified | **312 / 312** |
| Automated self-checks | **14 / 14 PASS** |
| API cost | **0** |

> A second run, `RUN_20261118_105334`, processed the 3 holdout PDFs in `Input/Test/` (policies 03, 07, 08) to check the pipeline on policies it had not been developed on. Its files are in `Output/RUN_20261118_105334/`.

### 🚩 Example flagged findings

| Policy | Clause | Finding |
|---|---|---|
| DEMO-EP-002 | C02 (Free Look) | The ID version says **14 days**, the EN version says **30 days** |
| DEMO-EP-005 | A07 | The ID version says **120 days**, the EN version says **90 days** |
| DEMO-EP-006 | K10 | References **Attachment P**, which is not in the document |

### 📅 Example endorsement timeline (DEMO-EP-004)

| Period | Annual limit | Room limit / day | Changed by |
|---|---|---|---|
| 1 Jan – 30 Jun 2026 | IDR 500,000,000 | IDR 1,500,000 | base rules |
| 1 Jul – 31 Aug 2026 | IDR 650,000,000 | IDR 1,500,000 | Endorsement C16 |
| 1 Sep – 31 Dec 2026 | IDR 800,000,000 | IDR 2,000,000 | Endorsement C17 |

Every value has a `source_clause` and a source page, so it is easy to verify.

### ✅ Robustness tests

| Run | Scenario | Result |
|---|---|---|
| `RUN_..._152643` | First run, 5 PDFs | 2 SUCCESS, 3 NEEDS_REVIEW |
| `RUN_..._153634` | Rerun with no changes | 5 SKIPPED_DUPLICATE (0.04–0.09 s per file) |
| `RUN_..._153755` | Added `nama_beda.pdf` (copy of file 01) and `rusak.pdf` (corrupted) | Renamed copy skipped via hash, corrupted file **FAILED**, batch still completed |

All three runs produced output that is **byte-for-byte identical**.

---

## 📁 Repository Structure

```
.
├── README.md
├── Codes/
│   └── OCR_EPolicy.ipynb          # main notebook (run in Google Colab)
├── Input/
│   ├── Train/                     # 5 dummy PDFs used for development
│   │   ├── Dummy_EPolicy_01.pdf
│   │   ├── Dummy_EPolicy_02.pdf
│   │   ├── Dummy_EPolicy_04.pdf
│   │   ├── Dummy_EPolicy_05.pdf
│   │   └── Dummy_EPolicy_06.pdf
│   └── Test/                      # 3 holdout PDFs for testing
│       ├── Dummy_EPolicy_03.pdf
│       ├── Dummy_EPolicy_07.pdf
│       └── Dummy_EPolicy_08.pdf
└── Output/
    ├── RUN_20261112_152643/       # Train run (policies 01, 02, 04, 05, 06)
    │   ├── Clause_Relationships.json
    │   ├── Clauses.json / .csv / .xlsx
    │   ├── Page_Text.json
    │   ├── Policy_Summary.md
    │   ├── Processing_Log.csv / .xlsx
    │   ├── Processing_Log_All_Runs.csv / .xlsx
    │   ├── Rule_Timeline.json
    │   ├── registry.json
    │   └── taxonomy_config.json
    └── RUN_20261118_105334/       # Test run (policies 03, 07, 08), same files
```

---

## 📦 Output Files

| File | Contents | Use it for |
|---|---|---|
| `Clauses.json` / `.csv` / `.xlsx` | One row per clause: ID and EN text, pages, evidence, summary, category, structured facts, review status | **Main result.** Filter `needs_review = true` |
| `Rule_Timeline.json` | Benefit values (annual limit, room, ICU, deductible, co-pay) per period after endorsements | Checking which values apply on a given service date |
| `Clause_Relationships.json` | Links between clauses (`AMENDS`, `SUBJECT_TO`, `EXCEPTION_TO`, `REFERENCES`) | Tracing endorsement chains and missing references |
| `Policy_Summary.md` | 200–350 word summary per policy, each line cited as `[clause_id, p. n]` | A quick overview of one policy |
| `Page_Text.json` | Raw text per page, extraction method, OCR confidence, OCR corrections | Auditing |
| `Processing_Log.csv` / `.xlsx` | Per-file status: `SUCCESS` · `NEEDS_REVIEW` · `SKIPPED_DUPLICATE` · `FAILED` | Batch monitoring |
| `Processing_Log_All_Runs.csv` / `.xlsx` | Combined log of every run | History |
| `registry.json` | Document hashes, filenames, run history, active version per policy | Deduplication and versioning |
| `taxonomy_config.json` | The 8 clause categories and review rules | Configuration |

The `.xlsx` files are Excel versions of the CSVs, handy for opening and filtering directly.

**Suggested reading order for a demo:** `Processing_Log` → `Clauses` (filter for review) → `Rule_Timeline` → `Clause_Relationships` → `Policy_Summary` → `Page_Text` (only when auditing).

---

## 🚀 How to Run

> The notebook reads and writes through **Google Drive**, so the PDFs in this repo's `Input/` folder need to be copied to Drive first.

1. **Set up a Drive folder** with two subfolders named exactly like this:
   ```
   Main_Folder/
   ├── Input/     ← put PDFs here
   └── Output/    ← run results are written here
   ```
2. Open the notebook with the **Open in Colab** button above, then **File → Save a copy in Drive**.
3. In the **CONFIG** cell (2.1), replace `drive_folder_id` with the ID of `Main_Folder` (the part of the link after `folders/`).
4. Click **Runtime → Run all**, sign in with Google, and click **Allow**.
5. Results are saved to `Output/RUN_YYYYMMDD_HHMMSS/`.

Other settings (OCR language, review thresholds, summary length, `run_error_test`) live in the **CONFIG** cell. Categories can be edited in the **TAXONOMY** cell, and all files are automatically reprocessed with the new taxonomy.

### Processing statuses

| Status | Meaning |
|---|---|
| `SUCCESS` | Processed with no review notes |
| `NEEDS_REVIEW` | Processed, but some clauses need a human check |
| `SKIPPED_DUPLICATE` | The file's content hash was already processed, so the earlier result is reused |
| `FAILED` | The file could not be opened or no clauses were detected. Other files keep running |

---

## 🧰 Tech Stack

`Python` · `Tesseract OCR` · `PyMuPDF` · `pytesseract` · `pyspellchecker` · `regex` · `pandas` · `Pillow` · `NumPy` · `Google Colab` · `Google Drive`

---

## 🚧 Limitations

Stated openly, since none of these cases appear in the 5 dummy policies.

| # | Limitation | Planned fix |
|---|---|---|
| 1 | For policies **without a prevailing-language clause**, the "effective value is `null`" rule only covers the 8 timeline parameters. Other facts in the summary still read as if the ID version was chosen | Change the note to "ID says X, EN says Y, effective value not yet determined" |
| 2 | **Clauses without a printed number** are not detected and get merged into the previous clause | Use the bilingual `ID Title \| EN Title` pattern as a fallback header, and derive a stable ID from a hash of the title |
| 3 | **Extractive summaries capped at 4 sentences** can miss exception sentences (e.g. K10 in DEMO-EP-006) | Always include the sentence that triggers a review flag, plus exception sentences, in the summary |

General limitations: PDF layouts that differ greatly (e.g. no clause headers) may fail to segment. Uncertain cases are **not guessed**; they are flagged for review or set to `null`. ID/EN conflicts are detected from numbers, references, dates, operators, units, and scope; differences in meaning without these markers are not yet detected. Tested with Tesseract 5 (local) and Tesseract 4 (Colab), with identical results on the 5 dummies.

---

## 🔭 Next Steps

*Suggested by users.* The current version is deliberately rule-based, so it is free, reproducible, and easy to audit. The natural next step is a **hybrid approach**: keep the rules as the first pass, and connect **Gemini** only for the cases rules cannot handle.

```mermaid
flowchart LR
    A[⚙️ Rule-based extraction] --> B{Rules<br/>confident?}
    B -- Yes --> E[📦 Output]
    B -- No or ambiguous --> C[✨ Gemini API]
    C --> D{Verify:<br/>quote found in page text,<br/>numbers match source}
    D -- Pass --> E
    D -- Fail --> F[🚩 Flag for review]
```

### Where Gemini would help

| Idea | How Gemini helps | Addresses |
|---|---|---|
| **Semantic ID vs EN conflicts** | Compares the two versions by meaning when no number, date, or unit differs | Conflicts the rules cannot see today |
| **Clauses without a printed number, or new layouts** | Suggests clause boundaries, while the rules still assign stable IDs | Limitation 2 |
| **Better summaries** | Rewrites the extractive summary into clearer text, always keeping exception sentences and the sentence that triggered a review flag | Limitation 3 |
| **Ambiguous categories** | Breaks ties when keyword scores are equal (`ambiguous_category`) | Fewer manual reviews |

### Guardrails

- **Rules stay primary.** Gemini is only called for flagged or ambiguous cases, so cost and latency stay low.
- **Same checks apply.** Every Gemini output must pass the existing verification: quotes exist in the page text and numbers exist in the source. Anything that fails is flagged `needs_review`, never silently accepted.
- **Fully logged.** The processing log already has `model`, `prompt_tokens`, `output_tokens`, and `cost_usd` columns, which are empty today because no API is called.
- **Off by default.** A config switch (for example `use_gemini = False`) keeps the default run at zero cost and byte-for-byte reproducible.
- **Data privacy.** Real policies contain personal data. Check the company's data policy before sending them to any external API, and use dummy or approved data only until then.

### How it would connect

1. Create an API key in Google AI Studio.
2. Store it in **Colab Secrets**, not in the notebook.
3. Add a small function that is called only when a rule flags a clause as ambiguous, then pass its output through the verification step above.

The three rule-level fixes in [Limitations](#-limitations) stay the first priority, since they are free and need no API.

---

## 🔒 Data Note

All PDFs in this repository are **dummy documents** (`DEMO-EP-00X`) created for the case study. There is no real customer or policy data.
