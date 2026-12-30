# Data

This folder contains the metaphor corpus and a derived categories file.

---

## Files and Folders

| Path | Description |
|---|---|
| `metaphor_corpus/` | Full compiled corpus from VUA20 and MUNCH — see its own README for complete documentation. |
| `metaphor_categories.csv` | Derived file: one row per confirmed metaphorical target word, labeled by grammatical category and novelty. |

---

## `metaphor_corpus/`

The core dataset. 15,792 English sentences annotated for metaphor, compiled from two released sources:

- **VUA20** — VU Amsterdam Metaphor Corpus (2020 shared task). Every word in each sentence is labeled metaphorical (1) or not (0), with POS tags.
- **MUNCH** — Metaphor Understanding Challenge Dataset (Tong et al., ACL 2024). Highlights specific metaphorical target words, pairs them with human-written paraphrases, and rates how novel each metaphor is.

Sentences that appear in both datasets are merged into a single row. VUA20 provides breadth (binary detection, full sentence coverage); MUNCH provides depth (target identity, paraphrase, novelty rating).

**Key files inside `metaphor_corpus/`:**

| File | Rows | What it contains |
|---|---|---|
| `sentences.csv` | 15,792 | One row per sentence with sentence-level metaphor label and genre. |
| `target_annotations.csv` | 185,303 | One row per annotated word or MUNCH target. VUA20 rows have POS and binary labels; MUNCH rows have target text, paraphrases, and novelty scores. |
| `starter_500_balanced.csv` | 500 | 250 metaphor + 250 non-metaphor sentences — a readable starting subset. |
| `munch_interpretation_pairs.csv` | 2,984 | Candidate paraphrases rated apt or inapt. |
| `summary.json` | — | Row counts and integrity checks. |

See `metaphor_corpus/README.md` for full column documentation, labeling rules, and splitting guidance.

---

## `metaphor_categories.csv`

A derived file built from `target_annotations.csv`. It keeps only the confirmed metaphorical targets (`target_is_metaphor = 1`) and adds two research-standard category labels.

**26,106 rows.** Each row is one metaphorical word occurrence.

### Columns

| Column | Values | Notes |
|---|---|---|
| `sentence_id` | string | Links back to `sentences.csv` and `target_annotations.csv`. |
| `sentence` | string | Full sentence the target word appears in. |
| `target_text` | string | The specific metaphorical word or phrase. Blank for some VUA20 rows where the target is identified by index only. |
| `pos_category` | noun · verb · adjective · adverb · preposition_particle · other | Mapped from VUA20 POS tags. Blank for MUNCH-only rows, which do not carry token-level POS. |
| `novelty_category` | conventional · novel | Derived from MUNCH novelty score: score ≤ 0 → conventional, score > 0 → novel. Blank for VUA20-only rows. |
| `novelty_score` | float | Raw MUNCH novelty score. Blank for VUA20-only rows. |
| `genre` | academic · news · fiction · conversation | Document-level genre from MUNCH's mapping, joined from `sentences.csv`. |
| `source_dataset` | VUA20 · MUNCH | Which dataset contributed this annotation row. |

### Label coverage

Not every row has every label — coverage depends on which source annotated it:

| Source | Rows | Has `pos_category` | Has `novelty_category` |
|---|---|---|---|
| VUA20 | 23,153 | yes | no |
| MUNCH | 2,953 | no | yes |

There is no overlap: a row comes from one source at a time. Sentences can appear in both datasets, but their annotation rows are separate.

### Category counts

**POS category** (VUA20 rows only):

| Category | Count |
|---|---|
| verb | 6,722 |
| noun | 5,955 |
| preposition_particle | 5,634 |
| adjective | 2,051 |
| other | 1,519 |
| adverb | 1,272 |

**Novelty category** (MUNCH rows only):

| Category | Count |
|---|---|
| novel | 1,596 |
| conventional | 1,357 |

**By genre** (all rows):

| Genre | Count |
|---|---|
| academic | 9,259 |
| news | 7,831 |
| fiction | 5,492 |
| conversation | 3,524 |

### How to use this file

Use `pos_category` for questions about grammatical distribution of metaphor (e.g., are verbs more frequently metaphorical than nouns in news vs. academic text?).

Use `novelty_category` and `novelty_score` for questions about metaphor creativity (e.g., do novel metaphors cluster in certain genres or POS categories?).

Because the two label types come from different source datasets, any analysis combining `pos_category` and `novelty_category` requires joining rows that share a `sentence_id` across VUA20 and MUNCH — do not analyze them in the same rows directly.
