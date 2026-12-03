# EU Regulation RAG Evaluation

Evaluating how retrieval method (BM25, dense, hybrid) and chunk size affect evidence recall over the English GDPR and EU AI Act texts, under a fixed context-token budget. Results are compared across question types; answer faithfulness is a secondary outcome evaluated at the generation stage.

> This system is a research/engineering exercise. It does not provide legal advice.

## Research question
On the English texts of the GDPR and the EU AI Act, how do retrieval method (BM25, dense, hybrid) and chunk size affect evidence recall under a fixed context-token budget, and does this effect differ by question type (single-hop, multi-hop, conditional, numeric)? Unanswerable questions have no gold evidence, so they are analysed only at the generation stage (does the system correctly abstain?). Answer faithfulness is a secondary outcome with a fixed generation model.

## Hypotheses (write BEFORE running experiments)
- H1: Holding the total retrieved context fixed (about 2,000 tokens, so k = budget / chunk size), evidence recall is an inverted U in chunk size: chunks of roughly 800–1,200 characters outperform both small (≤ 400 characters) and large chunks (≥ 2,000 characters). Sizes stay within the embedding model's input limit, except a whole-article baseline evaluated with BM25 only. A monotonic trend falsifies H1.
- H2: (a) On questions with high lexical overlap with their evidence, BM25's recall is at most 0.05 below dense retrieval's (margin fixed in advance). (b) On low-overlap questions and multi-hop questions, dense or hybrid retrieval has higher recall than BM25. (c) Hybrid is not significantly worse than the better single method on any question type (95% bootstrap CI).
- H3 (recall vs. answer quality): On multi-hop questions, gains in recall translate into smaller gains in answer correctness than on single-hop questions (“retrieved does not equal answered correctly”). This hypothesis can be tested only after the generation stage and is stated in advance.

## Dataset freeze

`eval/questions.csv` was frozen on **2026-11-20** (Asia/Shanghai). The data snapshot is Git commit `983bd2b85d1aaf1d56d68d67978dd0c227539296`.

SHA-256 of the exact CSV bytes: `a998781a7eeac836b131a30b53188a184440d6a30f37ff81a872e4fef507675e`.

Record every future question change in the [dataset changelog](eval/CHANGELOG.md), including its QID, affected fields, reason and any prior inspection of retrieval output. Renew the recorded hash and snapshot reference when freezing a revised dataset. The [Dev Pilot metadata](eval/dev_pilot_metadata.json) records prior inspections separately from the CSV.

## Deviations / Pilot Analysis Decisions

1. For H2(a), Dev Pilot grouped lexical overlap scores below 0.30 as Low and scores of 0.30 or higher as High. The cutoff comes from the [question-writing rules (R-Q3)](eval/question_rules.md) and was adopted for this analysis without an explicit preregistered H2 threshold.
2. H2(a) retains its original 0.05 recall difference margin. The Dev Pilot has yet to establish the predicted margin result.
3. The original preregistration specified no H2(c) non-inferiority margin. A nonsignificant difference cannot establish non-inferiority.
4. All H1 and H2 analyses to date are exploratory Dev Pilot analyses. A confirmatory evaluation remains pending.
5. Of the 33 answerable Dev questions, 25 were AI-drafted. Human review is pending, with no complete verification record for those 25 questions.
6. After the Dev Pilot, the multi-hop portion of H2(b) moved from the primary family to exploratory analysis. The primary family tests the two Low Overlap comparisons.
7. After the Dev Pilot, H2(c) moved from per-question-type tests to one overall test across answerable questions. Hybrid must meet the fixed 0.10 non-inferiority margin against both BM25 and Dense. Question-type results are descriptive. These decisions are prospective for the confirmatory evaluation. [Expansion protocol](eval/dev_pilot_p1/expansion_protocol.md)

8. On 2026-11-27, following independent review of Dev80, the study fixed a total of 300 questions. Dev remains at 80. The locked evaluation comprises 220 questions, retaining the original 40 and adding 90 each for GDPR and the EU AI Act. The earlier 200-question protocol and the 300-question 100/200 planning scenario are retained in the study history. H2(b) uses a minimum meaningful Recall gain of +0.10 for planning and interpretation. Planning uses the Dev80 SD upper bounds and a design effect of 1.10. These are prospective post-Pilot decisions. [v3.1 protocol](eval/dev_pilot_p1/expansion_protocol_v3.md) · [Previous protocol](eval/dev_pilot_p1/expansion_protocol.md)
9. On 2026-12-03 the coordinator accepted the pre-scoring GDPR amendment and gdpr-04 v7. The [current v3.2 protocol](eval/dev_pilot_p1/expansion_protocol_v3_2.md) records the quota and Q185 changes. The approved analysis settings follow v3.1. [Revision history](eval/dev_pilot_p1/locked_test_changelog.md)

## Repository layout
```
data/raw/          official EUR-Lex HTML source files (see data/README.md)
data/processed/    structured article/recital units generated by extract_text.py (not retrieval chunks)
eval/              evaluation questions, annotation guidance, and experiment outputs
src/               corpus loading, chunking, retrieval, and evaluation metrics
tests/             unit tests
extract_text.py    extract structured JSONL units from source HTML
WEEK1.md           week 1 task checklist and BM25 reading notes
```

## Quick start

### Requirements

- Python 3.10 or higher

```bash
# Activate your existing project environment, or create a new one:
python -m venv .venv
source .venv/bin/activate

pip install -r requirements.txt
python extract_text.py
python -m src.check_questions
python -m pytest -q
```

### Frozen embedding snapshot

For reproducible Dense or Hybrid runs, point `--embedding-snapshot` at a local SentenceTransformer snapshot. Use `--embedding-sha256` to check it against the frozen manifest digest before loading. Final Dense and Hybrid evaluation requires both arguments.

```bash
python -m src.run_retrieval_eval --split dev \
  --embedding-snapshot "$MODEL_SNAPSHOT" --embedding-sha256 "$MODEL_SNAPSHOT_SHA256" \
  --out results/frozen_dev_validation.csv
```

The manifest digest is the SHA-256 of the UTF-8 JSON map from relative filenames to file SHA-256 digests, serialized with sorted keys, ASCII escapes and no extra whitespace. It covers weights, tokenizer and configuration. The runner writes a companion `<results.csv>.metadata.json` with the snapshot revision, manifest digest, individual file hashes, SentenceTransformers version and results CSV hash. A Hugging Face cache snapshot uses its revision directory name. Other local snapshots use the manifest digest as their version identifier.

The reference BGE snapshot used for Dev validation has revision `5c38ec7c405ec4b44b94cc5a9bb96e735b38267a`, manifest SHA-256 `d07b955e88fe2b07e3b40b7b117a43e75cabe4159cb20df2839eed0336134d5b`, and weights SHA-256 `3c9f31665447c8911517620762200d2245a2518d6e7208acc78cd9db317e21ad`.

## Results
[Dev Pilot P1 analysis and reproducibility files](eval/dev_pilot_p1/README.md) cover paired inference, sensitivity checks, and the Hybrid diagnosis.

TODO: add tables with 95% bootstrap confidence intervals after experiments.

## Limitations
The initial 20-question evaluation set is intended to test the pipeline, not to support robust performance conclusions. A larger set (target: at least 150 questions) is needed for comparative claims. Other limitations include a single regulatory domain, annotation ambiguity, and potential judge bias. Some questions may have multiple valid evidence passages, while the current annotation format records only one gold evidence reference; these alternatives should be documented during error analysis. Unanswerable questions are assessed separately at the generation/abstention stage.
