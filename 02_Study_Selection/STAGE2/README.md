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

Each row in `STAGE2_2_EX2_EX3_EX5_EX6_EX7.xlsx` is classified by the `Additional Manual filtering` column and color-coded. The breakdown of the 2,747 articles excluded in this sub-step is the following:

| Exclusion Criterion | Meaning | Papers excluded |
|---------------------|---------|----------------:|
| EX7 | CS articles that do not address any aspect of the SLR topic | 1,748 |
| EX6 | Articles outside the computer science area | 906 |
| EX2 | Secondary studies, tutorials, editorials, non-peer-reviewed articles | 78 |
| EX5 | Residual duplicates found during manual review | 15 |
| **Total excluded** | | **2,747** |

EX3 (non-English articles) was also checked in this sub-step, but no article was excluded because of it.

## Reviewers and verification

STAGE 2 was performed by one reviewer (LF). All the decisions were then verified by a second reviewer (GV), and the disagreements were resolved through discussion. The second reviewer saw the decisions of the first one, so this verification is not an independent second screening and no inter-rater agreement is computed for this stage.

This choice is justified by the nature of the criteria applied:

- **EX2, EX3, EX5 and EX6** rely on information available in the metadata (document type, language, duplicate records, subject area as indexed by the digital libraries), with little room for interpretation.
- **EX7** requires a judgement, and it was applied conservatively: an article was excluded only if it clearly does not address any aspect of the SLR topic. Every doubtful case was kept and marked as borderline (yellow), 134 articles in total.
- All the 637 articles that survived STAGE 2, including the borderline ones, were screened again in STAGE 3 by two independent reviewers.

The residual risk is that an article wrongly excluded at STAGE 2 (red) is not recovered by the later stages. This limitation is discussed in the Threats to Validity of the paper.

## Color Legend

Starting from STAGE 2.2, each row is highlighted with a background color that encodes the decision taken during the manual review. The same convention is used throughout the later stages of the selection pipeline.

| Color | Meaning | Action | Count in STAGE 2.2 |
|-------|---------|--------|-------------------:|
| 🟢 **Green** | **Included** — the paper clearly passes the criteria of this stage and proceeds to the next one | Keep → STAGE 3 | 503 |
| 🟡 **Yellow** | **Borderline (included with doubt)** — the paper could potentially be excluded (most often for EX7) but the decision is postponed to the next stages | Keep → STAGE 3 (flagged for re-evaluation) | 134 |
| 🔴 **Red** | **Excluded** — the paper is excluded at this stage based on one of the applied exclusion criteria (EX2, EX5, EX6, EX7); the specific criterion is reported in the `Additional Manual filtering` column | Discard | 2,747 |

**Green + Yellow** rows constitute the set of papers that proceed to **STAGE 3** (title, abstract, and introduction screening).

The same decision is also written in plain text in the last column of `STAGE2_2_EX2_EX3_EX5_EX6_EX7.xlsx` (`Decision`): *Kept* (green), *Maybe* (yellow), *Excluded* (red).

## Contents

| File | Description |
|------|-------------|
| `STAGE2_1_EX5.xlsx` | Automatic deduplication results — all 3,384 articles that survived the DOI/title-based deduplication (EX5) |
| `STAGE2_2_EX2_EX3_EX5_EX6_EX7.xlsx` | Manual filtering results — consolidated list with `Additional Manual filtering` column, color coding (green/yellow/red) and a textual `Decision` column (Kept/Maybe/Excluded) |

## Related Documents

- `../STAGE1/README.md` — STAGE 1 results and per-database exports used as input.
- `../STAGE3/README.md` — next stage (title, abstract, and introduction screening).
- `../README.md` — overview of the full selection pipeline and exclusion/inclusion criteria.
- `../../README.md` — main repository README, including the full SR Protocol.

## Next Step

The 637 articles kept at the end of STAGE 2 (green + yellow) are the input of **STAGE 3**, where each paper is screened by reading its title, abstract, and introduction, and the exclusion criteria EX2–EX9 are applied.
