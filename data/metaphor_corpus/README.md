# Metaphor Corpus — Reading Guide

Built 2026-12-15 · English · Personal research compilation of released annotations.
No sentences or labels were invented — all text and word-level annotations come from the original source datasets.

---

## What This Is

A merged corpus of English sentences annotated for metaphor, compiled from two released datasets:

- **VUA20** — the 2020 VU Amsterdam Metaphor Corpus shared task. Labels every word in a sentence as metaphorical (1) or not (0).
- **MUNCH** — Metaphor Understanding Challenge Dataset (Tong et al., 2024). Highlights specific metaphorical target words and pairs them with human-written paraphrases and novelty ratings. MUNCH is itself derived from VUA sentences, so there is overlap.

Where a sentence appears in both datasets, it has a single row in `sentences.csv` with both sources recorded.

VUA20 provides the breadth: wide sentence coverage, word-level binary labels, and the foundation for asking whether metaphor is present at all. MUNCH provides the depth: for a subset of those sentences it names the specific metaphorical targets, supplies human-written paraphrases of their meaning, and rates how novel each metaphor is. The combined corpus is therefore designed to support both detection tasks (is this word or sentence metaphorical?) and interpretation tasks (what does this metaphor mean, and how creative is it?) — something neither dataset enables on its own.

---

## Quick Start

Open **`starter_500_balanced.csv`** — it has 250 metaphor and 250 non-metaphor sentences and uses the same columns as `sentences.csv`.

Selection criteria for the starter set:
- Drawn only from VUA20 *training* sentences (not held-out test)
- 8–60 whitespace tokens
- At least one annotated verb or auxiliary
- No duplicate normalized text
- Balanced across genre where possible
- Fixed random seed `20261215`

This subset is for reading and initial experiments. It is **not** suitable for estimating natural metaphor prevalence or as an independent benchmark.

---

## How Sentences Are Labeled

VUA20 annotates at the **word level**, not the sentence level. This corpus derives a sentence-level label from those word labels using the following rules:

| Condition | `is_metaphor` | `metaphor_label` |
|---|---|---|
| At least one word is labeled metaphorical | `1` | `metaphor` |
| All alphanumeric tokens are covered by VUA20 labels **and** none are metaphorical | `0` | `no_annotated_metaphor` |
| Some tokens lack any annotation | *(blank)* | `uncertain_partial_coverage` |
| VUA20 says no metaphor but MUNCH identifies a metaphorical target | *(blank)* | `conflicting_sources` |

**Do not treat a blank `is_metaphor` as 0.** Blank means the evidence is insufficient or contradictory.

The coverage check applies to tokens containing at least one letter or digit. Punctuation-only tokens are excluded. This is a safeguard to avoid false negatives, not a reimplementation of MIPVU lexical segmentation.

MUNCH sentences have known metaphorical targets but do **not** supply complete word-level annotations for the whole sentence. So MUNCH alone cannot produce a confident negative label — it can only add positive evidence.

---

## Files

| File | Rows | Description |
|---|---|---|
| `sentences.csv` | 15,792 | One row per source sentence. Sorted by genre, label, document, and sentence number. |
| `target_annotations.csv` | 185,303 | One row per annotated word or target. Contains VUA20 word-level 0/1 labels and MUNCH highlighted targets with human paraphrases and novelty ratings. |
| `munch_interpretation_pairs.csv` | 2,984 | Candidate paraphrases rated apt/inapt. This measures whether a paraphrase correctly captures the metaphor's meaning — **not** whether the sentence is metaphorical. These ratings were never converted to metaphor/non-metaphor labels. |
| `starter_500_balanced.csv` | 500 | Readable starting subset; same columns as `sentences.csv`. |
| `summary.json` | — | Counts, source overlap, and integrity checks. |
| `study_coverage.csv` | — | What was and was not used from each of the ten source studies. |
| `source_file_checksums.csv` | — | SHA hashes of downloaded inputs for provenance. |
| `source_notices/` | — | Licensing notices. Original BNC terms may apply to VUA text. This compiled package has no blanket licence. |

---

## Column Reference

### `sentences.csv` / `starter_500_balanced.csv`

| Column | Type | Notes |
|---|---|---|
| `is_metaphor` | 0 / 1 / blank | Derived sentence-level label. See labeling rules above. Never treat blank as 0. |
| `metaphor_label` | string | Human-readable form of `is_metaphor`: `metaphor`, `no_annotated_metaphor`, `uncertain_partial_coverage`, or `conflicting_sources`. |
| `metaphor_words` | string | Known positive words joined by `\|`. Exhaustive only relative to available annotations — not a complete MIPVU analysis. Repeated spellings may occur. |
| `genre` | string | Document-level genre from MUNCH's mapping: `academic`, `news`, `fiction`, `conversation`, `unknown`. `unknown` means no mapping was available. |
| `token_count_including_punctuation` | int | Whitespace-separated token count (`sentence.split()`). Not an exact MIPVU lexical-unit count, and not the same as subword tokens a transformer model would produce. |
| `vua_annotated_word_count` | int | How many whitespace-split words VUA20 actually labeled. Not always equal to `token_count_including_punctuation` — some sentences have partial coverage. |
| `vua_metaphor_word_count` | int | Of those labeled words, how many were marked metaphorical. |
| `vua_metaphor_rate_per_1000_annotated_words` | float | Metaphor density computed for this compilation (not a metric from the original VUA20 release): `vua_metaphor_word_count / vua_annotated_word_count × 1000`. The ×1000 scaling keeps numbers readable instead of tiny decimals. **Example:** a sentence where 3 of 15 labeled words are metaphorical gets a rate of 200.0. If coverage is partial, the rate reflects only the labeled portion — it's not a whole-sentence density estimate. |
| `original_vua_split` | string | Whether this sentence was in VUA20's `train` or `test` split. Respect this when building a classifier — don't let VUA20 test sentences leak into your training data. MUNCH has no independent split. |
| `source_sentence_id` | string | Original ID linking back to the source dataset. |
| `source_document_id` | string | Original document ID. |
| `duplicate_text_group` | string | Groups sentences with matching text after lowercasing and removing punctuation. Check this before sampling or splitting — normalization can occasionally group superficially similar but distinct sentences, so inspect flagged examples. |
| `source_conflict` | bool | Flags rows where VUA20 is fully covered and negative but MUNCH identifies a metaphorical target. These rows have blank `is_metaphor` and require review. |

### `target_annotations.csv`

| Column | Notes |
|---|---|
| `target_word_index_zero_based` | For VUA rows: zero-based index into `sentence.split()` (whitespace split, same as all other token counts here). Left blank for MUNCH rows because MUNCH's original untokenized text differs from VUA's. **If you are aligning these indices to a transformer model's tokenizer** (e.g. BERT, RoBERTa), you will need to re-tokenize the sentence and remap indices yourself — subword tokenizers split words like "running" into multiple pieces, so the index positions will not match. |
| `target_text` | Preserves the original source form for MUNCH entries. |
| `human_paraphrases` | Raw source field — may contain multiple paraphrases, not a single curated answer. |
| `novelty_score` | Preserved as-is from the source; not renormalized. Can be negative. |

---

## Evaluation and Splitting Warnings

- **Keep sentence and document records together.** Do not split a document across train/test.
- **Do not mix MUNCH targets of VUA20 training sentences into an independent test set.** MUNCH is derived from VUA, so the two are not independent.
- **Source split labels were preserved, not newly randomized.**
- This corpus is a compilation of text from the British National Corpus (via VUA). It is not a sample of LLM-generated text and cannot be used to estimate spontaneous LLM metaphor frequency.

---

## Corpus Counts

| | |
|---|---|
| Sentence rows | 15,792 |
| Unique normalized texts | 14,204 |
| Metaphor sentences | 7,696 |
| No annotated metaphor | 6,190 |
| Uncertain / partial coverage | 1,906 |
| Target annotation rows | 185,303 |
| Interpretation pair rows | 2,984 |
| Starter rows | 500 |

**By genre:** academic 2,831 · conversation 7,102 · fiction 3,579 · news 2,280

**By source:** VUA20 only 13,434 · VUA20 + MUNCH 2,357 · MUNCH only 1

---

## Sources

Krennmayr & Steen (2017). VU Amsterdam Metaphor Corpus. https://doi.org/10.1007/978-94-024-0881-2_39

Steen et al. (2010). *A Method for Linguistic Metaphor Identification: From MIP to MIPVU.* Dataset creators.

Leong et al. (2020). A Report on the 2020 VUA and TOEFL Metaphor Detection Shared Task. https://aclanthology.org/2020.figlang-1.3/

VUA20 release mirror: https://huggingface.co/datasets/CreativeLang/vua20_metaphor

Tong et al. (2024). Metaphor Understanding Challenge Dataset for LLMs. https://aclanthology.org/2024.acl-long.193/

MUNCH release: https://github.com/xiaoyuisrain/metaphor-understanding-challenge
