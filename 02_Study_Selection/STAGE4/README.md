# STAGE 4 — Full-Text Analysis

**Input**: 144 articles (from STAGE 3)
**Output**: 11 primary studies (input of STAGE 5) + 4 papers kept for snowballing
**Criteria applied**: EX1–EX10 

## Description

STAGE 4 consists of a comprehensive full-text analysis of the candidate articles against the **full set of exclusion criteria EX1–EX10**, with particular focus on **EX10 — "Does not address mixed-criticality aspects"**, which is applied here for the first time in the selection pipeline.

The process is divided into two sub-steps, both performed by two reviewers (Reviewer 1 and Reviewer 2) working independently and reconciling disagreements through discussion, as described in the SR Protocol section of the main [`../../README.md`](../../README.md).

| Sub-step | Activity | File | Input | Output |
|----------|----------|------|------:|-------:|
| STAGE 4.1 | EX10 keyword pre-screening on the full text | `STAGE4_1_EX10_Check.xlsx` | 144 | 65 |
| STAGE 4.2 | Full-text analysis against EX1–EX10 | `STAGE4_2_FullText_Analysis.xlsx` | 65 | **11 + 4** |


## STAGE 4.1 — EX10 Screening

For each paper the full text is retrieved and EX10 is applied through an explicit keyword rule: a paper passes this check only if its full text contains at least one of the terms `criticality`, `mixed-critical` or `safety-critical`. The generic term `critical` is also recorded, but it is not sufficient on its own (it also occurs in unrelated contexts, e.g., critical sections or critical paths).

The `STAGE4_1_EX10_Check.xlsx` file reports, for each paper:

- `Full text available` — Yes/No. If the full text cannot be obtained, the paper is excluded for EX4.
- `criticality`, `mixed-critical`, `safety-critical`, `critical` — one column per keyword (Yes/No), stating whether the term occurs in the full text.
- `Decision STAGE 4.1` — empty (green) if the paper passes to STAGE 4.2; otherwise (red) the code of the exclusion criterion applied: `EX10`, `EX1`, `EX2` or `EX4`. When more than one criterion applies, EX1, EX2 and EX4 are recorded before EX10.
- `Reference notes` — the reviewers' notes (e.g., NOTE3 – Security solutions) that apply to the paper. The full text of every note is in the `Notes` sheet of the same file and in the section *Reviewers' notes* below.

### Results

| Decision STAGE 4.1 | Meaning | Papers |
|--------------------|---------|-------:|
| 🟢 empty | At least one of the three keywords occurs → proceeds to STAGE 4.2 | 62 |
| 🔴 `EX10` | None of the keywords `criticality`, `mixed-critical`, `safety-critical` occurs in the full text → excluded | 75 |
| 🔴 `EX2` | Secondary study → excluded | 3 |
| 🔴 `EX1` | Published outside the time window → excluded | 1 |
| 🔴 `EX4` | Full text not available | 3 |
| **Total** | | **144** |

The three papers with `EX4` (IDs 18, 180 and 354) are also listed in STAGE 4.2, where their exclusion is recorded together with the other full-text decisions. The input of STAGE 4.2 is therefore 62 + 3 = **65 papers**.

## STAGE 4.2 — Full-Text Analysis Against EX1–EX10

The 65 papers that survived the EX10 pre-screening (62 with the keyword check passed, plus the 3 papers whose full text could not be obtained, EX4) are read in full and independently evaluated by the two reviewers (Reviewer 1 and Reviewer 2) against **all** exclusion criteria (EX1–EX10) and inclusion criteria (IN1–IN7). The final decision on each paper is reconciled through discussion and recorded in the `Final Opinion` column of `STAGE4_2_FullText_Analysis.xlsx`.

In the columns `Reviewer 1`, `Reviewer 2` and `Final Opinion`, a red cell contains the code(s) of the exclusion criterion applied (e.g., `EX8`, or `EX8, EX9` when more than one applies), while a green cell, left empty, means that the paper is included. The free-text motivations given by the reviewers are in the columns `Reviewer 1 rationale` and `Reviewer 2 rationale`, at the end of the table.

Each row is additionally annotated with the `Paper excluded, but keep it for snowballing` column: papers that are excluded from the primary-study set but are still considered relevant seed papers for the snowballing procedure of STAGE 5 are flagged with ✓ in this column.

### Results

| Final Opinion | Meaning | Papers |
|---------------|---------|-------:|
| 🟢 empty | **Included as primary study** — the paper satisfies all inclusion criteria and none of the exclusion criteria | **11** |
| 🔴 code(s) `EXn` | **Excluded** — the paper fails one or more exclusion criteria | 54 |
| **Total** | | **65** |

### Exclusion breakdown for STAGE 4.2

The 54 red papers are excluded for the following reasons (a paper can be excluded by more than one criterion, so totals may exceed 54):

| Exclusion Criterion | Meaning | Papers |
|---------------------|---------|-------:|
| EX8 | Does not focus on virtualization | 33 |
| EX9 | Does not focus on MCU-based systems (e.g., MMU-based, cloud, application processors) | 14 |
| EX2 | Secondary studies, tutorials, editorials | 4 |
| EX7 | Does not address virtualization in the context of MCU-based mixed-criticality systems | 3 |
| EX4 | Full text not available | 3 |

### Inter-rater agreement

Cohen's kappa on the decisions of the two reviewers in STAGE 4.2 (65 papers; categories: excluded, maybe, included) is 0.95, with an observed agreement of 98.5% (64 of 65 papers). The only disagreement is paper 138, which Reviewer 1 marked as maybe and Reviewer 2 as included; the final decision is included.

## Papers Kept for Snowballing

Among the 54 papers excluded in STAGE 4.2, **4 papers are flagged with ✓ in the `Paper excluded, but keep it for snowballing` column**. These papers, although they do not satisfy all of our inclusion criteria (and therefore are not counted among the 11 primary studies from the database search), are considered particularly relevant to the research questions and are used as **additional seeds for the forward and backward snowballing** performed in STAGE 5. They are carried forward alongside the 11 primary studies and their reference lists / citing papers are inspected during snowballing.

| Paper ID | Year | Authors | Title | DOI |
|---------:|------|---------|-------|-----|
| 120 | 2017 | Pinto S.; Pereira J.; Gomes T.; Tavares A.; Cabral J. | LTZVisor: TrustZone is the key | [10.4230/LIPIcs.ECRTS.2017.4](https://doi.org/10.4230/LIPIcs.ECRTS.2017.4) |
| 200 | 2017 | S. Pinto; J. Pereira; T. Gomes; M. Ekpanyapong; A. Tavares | Towards a TrustZone-Assisted Hypervisor for Real-Time Embedded Systems | [10.1109/LCA.2016.2617308](https://doi.org/10.1109/LCA.2016.2617308) |
| 223 | 2022 | D. Oliveira; T. Gomes; S. Pinto | uTango: An Open-Source TEE for IoT Devices | [10.1109/ACCESS.2022.3152781](https://doi.org/10.1109/ACCESS.2022.3152781) |
| 227 | 2021 | Sundar Rajan A.K.; Nirmala Devi M. | Virtualizing an Automotive State-of-the-Art Microcontroller: Techniques and Its Evaluation | [10.1007/978-3-030-59897-6_2](https://doi.org/10.1007/978-3-030-59897-6_2) |

## Color Legend

The same convention used in STAGE 2 and STAGE 3 is applied to the `Decision STAGE 4.1` column of `STAGE4_1_EX10_Check.xlsx` and to the `Final Opinion` column of `STAGE4_2_FullText_Analysis.xlsx`:

| Color | Meaning | Action |
|-------|---------|--------|
| 🟢 **Green** | The paper passes the criteria of the current sub-step | Keep → next sub-step / primary studies |
| 🔴 **Red** | The paper fails one or more exclusion criteria | Discard (or keep for snowballing if flagged in the dedicated column) |

## Reviewers' notes

The notes below were agreed by the reviewers during the filtering and guided the inclusion/exclusion decisions. Each note is cited in at least one decision. The same text is in the `Notes` sheet of `STAGE4_1_EX10_Check.xlsx`.

### NOTE1 – Scheduling solutions

Scheduling can be interpreted as a virtualization management mechanism, since it enables temporal isolation among tasks.

During the filtering at STAGE 4, we include all the papers that discuss scheduling algorithms for microcontroller-based systems. Examples of these papers are:

- ID24: scheduler in a hypervisor for MCUs
- ID46: scheduling for multicore MCUs
- ID84: scheduling algorithm for real-time multicore MCUs
- ID102: scheduling for hypervisors in MCUs

All the papers for which it is not clear whether the scheduling is for microcontroller-based systems are included until it is clear whether the scheduling is implemented in MCUs. Examples of these papers found at STAGE 4 - Step 1 are:

- ID10: scheduler in a microkernel
- ID18: scheduler in an RTOS
- ID46: scheduling for multicore
- ID86: scheduling algorithm for a flight controller (RTOS)

Note for STAGE 5 and beyond: a middle ground that differs from including all the papers about scheduling is to include ONLY the papers that focus on scheduling for virtualized environments, such as ID24 and ID102. This inclusion/exclusion criterion could be discussed at STAGE 5.

### NOTE2 – Papers not about mixed-criticality (MC) applications

Many papers propose virtualization mechanisms (implementation or management) for general-purpose or IoT systems without explicitly targeting mixed-criticality (MC) applications. However, the same mechanisms often provide features that can be used in MC systems, such as isolation (spatial, temporal, and fault) and multi-tenancy, and therefore may be reusable in MC contexts.

Decision rule:

- At STAGE 4, we include all the papers that propose or evaluate virtualization mechanisms achieving isolation and multi-tenancy on MCU-based platforms, even if mixed-criticality is not mentioned.
- At STAGE 5, we can decide to include only the papers aligned with the objective of mixed-criticality applications.

Examples:

- ID116 ("Lightweight IO virtualization on MPU-enabled microcontrollers"): it implements I/O virtualization to support safe dynamic code loading. Although its stated goal is over-the-air update rather than MC operation, it enforces spatial and fault isolation through the MPU. Include at STAGE 4 as potentially relevant; re-evaluate at STAGE 5.
- ID176 ("ShieLD: Shielding Cross-Zone Communication Within Limited-Resourced IoT Devices Running Vulnerable Software Stack"): it introduces ShieLD, a framework providing secure cross-world communication between the Normal and Secure domains in TrustZone-M-enabled Cortex-M microcontrollers. Although it focuses on IoT security rather than mixed-criticality, it implements isolation between execution domains and leverages the MPU. These mechanisms align with the same isolation principles used in mixed-criticality systems (spatial and fault isolation).

### NOTE3 – Security solutions

Many papers discuss security solutions. At STAGE 4 we keep all the papers that define mechanisms for the implementation or management of virtualization in MCUs.

Examples of papers to exclude:

- ID21: the solution (Secure Informer) enhances IoT security using TrustZone but does not define or extend virtualization mechanisms; it only applies an authentication mechanism within an existing TEE.
- ID107: excluded because the paper focuses on security for data integrity, and it uses existing debug hardware and a Trusted Execution Environment (TrustZone-M) to verify write operations. It does not introduce or extend any virtualization or isolation mechanism between execution contexts.

Examples of papers to include:

- ID77: the proposed FLAShadow introduces a software-based memory isolation scheme that provides integrity of the stack pointer, thus representing a virtualization-enabling mechanism.
- ID127 (MicroGuard): included because, although the paper focuses on security, it defines component-level sandboxing that provides software isolation of application components on bare-metal MCUs. This mechanism represents a lightweight virtualization layer enabling spatial separation between execution contexts.
- ID164: included because, although the paper primarily addresses security, it introduces software-based memory isolation for bare-metal MCUs lacking hardware protection.

### NOTE4 – Type of virtualization of interest: the case of portability

Virtualization can be used for multiple goals. In this review, we are mainly interested in the following goals of virtualization:

- Multi-tenancy
- Isolation

Regarding the papers that discuss the use of virtualization for the portability of code, at STAGE 4 we include them.

Example of a paper that discusses portability:

- ID232 ("WebAssembly in Avionics: Decoupling Software from Hardware"): it uses WebAssembly in an ARINC 653 hypervisor to improve the portability of avionic applications.

## Contents

| File | Description |
|------|-------------|
| `STAGE4_1_EX10_Check.xlsx` | Full-text availability and EX10 keyword pre-screening for the 144 papers entering STAGE 4, with the decision code of each paper and a `Notes` sheet with the reviewers' notes |
| `STAGE4_2_FullText_Analysis.xlsx` | Complete full-text analysis against EX1–EX10 for the 65 papers that survived STAGE 4.1, including reviewer decisions, final opinion, and the snowballing flag |

## Related Documents

- `../STAGE3/README.md` — previous stage (title, abstract, and introduction screening).
- `../STAGE5/README.md` — next stage (forward and backward snowballing).
- `../README.md` — overview of the full selection pipeline and exclusion/inclusion criteria.
- `../../README.md` — main repository README, including the full SR Protocol.

## Next Step

STAGE 4 produces two sets of papers that are carried forward to **STAGE 5 (snowballing)**:

1. **11 primary studies** — the papers included by the full-text analysis. These form the authoritative seed set of the SLR and are the starting point of both forward and backward snowballing.
2. **4 additional snowballing seeds** — papers excluded from the primary-study set but flagged in the `Paper excluded, but keep it for snowballing` column because their bibliographies and citation graphs are still considered valuable sources of candidate primary studies.
