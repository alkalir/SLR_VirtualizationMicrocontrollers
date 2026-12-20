# STAGE 2 — Semi-Automatic Filtering (Deduplication and Consolidation)

**Input**: 5,364 articles (from STAGE 1)
**Output**: 637 articles (input of STAGE 3)
**Criteria applied**: EX2, EX3, EX5, EX6, EX7

## Description

STAGE 2 consists of a semi-automatic filtering process that consolidates the per-database results of STAGE 1 into a single list, removes duplicates, and filters out articles that can already be excluded from the title and abstract alone based on a subset of the global exclusion criteria (see `../README.md`).

The process is split into **two sub-steps**:

1. **STAGE 2.1 — Automatic deduplication (EX5)** — Automated identification and removal of cross-database duplicates based on DOI and title matching.
2. **STAGE 2.2 — Manual filtering (EX2, EX3, EX5 residual, EX6, EX7)** — Manual review of the consolidated list to remove non-English articles, non-primary document types, articles outside the computer science area, and articles that, although from CS, clearly do not address any aspect of the SLR topic. Residual duplicates missed by the automatic step are also removed here.

## Sub-step Results

| Sub-step | File | Input | Output | Notes |
|----------|------|------:|-------:|-------|
| STAGE 2.1 — Automatic deduplication (EX5) | `STAGE2_1_EX5.xlsx` | 5,364 | **3,384** | 1,980 cross-database duplicates removed |
| STAGE 2.2 — Manual filtering (EX2, EX3, EX5, EX6, EX7) | `STAGE2_2_EX2_EX3_EX5_EX6_EX7.xlsx` | 3,384 | **637** | See color legend and exclusion breakdown below |

### STAGE 2.2 — Exclusion breakdown

Each row in `STAGE2_2_EX2_EX3_EX5_EX6_EX7.xlsx` is color-coded, and the cell of an excluded article reports the code of the exclusion criterion applied. The breakdown of the 2,747 articles excluded in this sub-step (Final Opinion after discussion) is the following:

| Exclusion Criterion | Meaning | Papers excluded |
|---------------------|---------|----------------:|
| EX7 | CS articles that do not address any aspect of the SLR topic | 1,748 |
| EX6 | Articles outside the computer science area | 906 |
| EX2 | Secondary studies, tutorials, editorials, non-peer-reviewed articles | 78 |
| EX5 | Residual duplicates found during manual review | 15 |
| **Total excluded** | | **2,747** |

EX3 (non-English articles) was also checked in this sub-step, but no article was excluded because of it.

## Two-reviewer process

Each article was independently evaluated by two reviewers: Reviewer 1 is Leonardo Fazzini (LF) and Reviewer 2 is Giacomo Valente (GV). Their decisions are reported in the `Reviewer 1` and `Reviewer 2` columns of `STAGE2_2_EX2_EX3_EX5_EX6_EX7.xlsx`, and the outcome of the discussion in the `Final Opinion after discussion` column. A reviewer excluded an article only when certain that it met an exclusion criterion; in any doubtful case the article was marked as borderline (yellow) and kept for STAGE 3.

The two reviewers disagreed on 20 articles: Reviewer 1 marked them as borderline and Reviewer 2 excluded them for EX7. After discussion they were kept as borderline. Since the articles kept are the same as those of Reviewer 1, the 637 articles that proceed to STAGE 3 do not change.

| Evaluation | 🔴 Excluded (Red) | 🟡 Borderline (Yellow) | 🟢 Kept (Green) | Total |
|------------|-----------------:|----------------------:|----------------:|------:|
| Reviewer 1 | 2,747 | 134 | 503 | 3,384 |
| Reviewer 2 | 2,767 | 114 | 503 | 3,384 |
| **Final Opinion after discussion** | **2,747** | **134** | **503** | **3,384** |

## Agreement between the reviewers

The agreement between the two reviewers on the independent evaluations (`Reviewer 1` and `Reviewer 2` columns, before the discussion), measured with Cohen's kappa on three categories (excluded, maybe, included), is **0.98**, with an observed agreement of 99.4% (3,364 of 3,384 articles). Restricted to the 2,385 articles on which EX7 was applied, the kappa is 0.98 and the observed agreement 99.2% (2,365 of 2,385). By the Landis and Koch scale, this corresponds to almost perfect agreement.

## Color Legend

Starting from STAGE 2.2, each row is highlighted with a background color that encodes the decision taken during the manual review. The same convention is used throughout the later stages of the selection pipeline.

| Color | Meaning | Action | Count (Final Opinion) |
|-------|---------|--------|-------------------:|
| 🟢 **Green** | **Included** — the paper clearly passes the criteria of this stage and proceeds to the next one | Keep → STAGE 3 | 503 |
| 🟡 **Yellow** | **Borderline (included with doubt)** — the paper could potentially be excluded (most often for EX7) but the decision is postponed to the next stages | Keep → STAGE 3 (flagged for re-evaluation) | 134 |
| 🔴 **Red** | **Excluded** — the paper is excluded at this stage based on one of the applied exclusion criteria (EX2, EX5, EX6, EX7); the specific criterion is reported in the cell | Discard | 2,747 |

**Green + Yellow** rows constitute the set of papers that proceed to **STAGE 3** (title, abstract, and introduction screening).

As in STAGE 3, in the `Reviewer 1`, `Reviewer 2` and `Final Opinion after discussion` columns the red cells contain the code of the exclusion criterion applied (EX2, EX5, EX6 or EX7), whereas the yellow and green cells are left empty.

## Contents

| File | Description |
|------|-------------|
| `STAGE2_1_EX5.xlsx` | Automatic deduplication results — all 3,384 articles that survived the DOI/title-based deduplication (EX5) |
| `STAGE2_2_EX2_EX3_EX5_EX6_EX7.xlsx` | Manual filtering results — consolidated list with the independent decisions of Reviewer 1 (LF) and Reviewer 2 (GV) and the `Final Opinion after discussion`, all color-coded (green/yellow/red); the red cells report the code of the exclusion criterion applied |

## Related Documents

- `../STAGE1/README.md` — STAGE 1 results and per-database exports used as input.
- `../STAGE3/README.md` — next stage (title, abstract, and introduction screening).
- `../README.md` — overview of the full selection pipeline and exclusion/inclusion criteria.
- `../../README.md` — main repository README, including the full SR Protocol.

## Next Step

The 637 articles kept at the end of STAGE 2 (green + yellow) are the input of **STAGE 3**, where each paper is screened by reading its title, abstract, and introduction, and the exclusion criteria EX2–EX9 are applied.
