# Virtualization for Microcontroller-based Mixed-Criticality Systems: A Systematic Literature Review

## Repository Overview

This repository contains all the documentation and supporting materials related to the Systematic Literature Review (SLR) presented in the paper:

> **"Virtualization for Microcontroller-based Mixed-Criticality Systems: A Systematic Literature Review."**

The SLR investigates how virtualization is implemented and managed in microcontroller-based mixed-criticality systems, covering the period 2015–August 2025. It follows the Kitchenham guidelines for systematic literature reviews in software engineering and identifies **19 primary studies** from an initial pool of **10,678 research articles** retrieved across five digital libraries.

The repository is organized to ensure **transparency**, **reliability**, and **replicability** of the review process.

---

## Repository Structure

```
SLR_VirtualizationMicrocontrollers/
│
├── README.md                              # This file (repository overview + SR Protocol)
│
├── 00_Related_Work/                       # List of the related work (Table 1 of the paper)
│   └── README.md
│
├── 01_Queries/                            # Search strings applied to each digital library
│   ├── README.md
│   └── Search_Queries_per_Database.xlsx
│
├── 02_Study_Selection/                    # Complete five-stage study selection process
│   ├── README.md
│   ├── STAGE1/                            # Automatic filtering in digital libraries (10,678 → 5,364)
│   │   └── README.md
│   ├── STAGE2/                            # Semi-automatic deduplication and consolidation (5,364 → 637)
│   │   └── README.md
│   ├── STAGE3/                            # Title, abstract, and introduction screening (637 → 144)
│   │   └── README.md
│   ├── STAGE4/                            # Full-text analysis (144 → 11 + 4 snowballing seeds)
│   │   └── README.md
│   ├── STAGE5/                            # Forward and backward snowballing (838 candidates → +8 = 19)
│   │   └── README.md
│   └── Included_and_Excluded_Research_Articles_recap.xlsx
│
├── 03_Included_PaPers/                    # List of the 19 included primary studies
│   └── README.md
│
└── 04_Data Extraction/                    # Data extraction form, completed extraction, quality assessment
    ├── README.md
    ├── Data_Extraction_Form.xlsx
    ├── Extracted_Data.xlsx
    └── Quality_Assessment.xlsx
```

Each subfolder contains its own `README.md` with a detailed description of the content and of the activities performed at that stage of the review.

---

## Study Selection Process

The study selection followed a five-stage filtering procedure:

| Stage | Description | Criteria | Articles Before | Articles After |
|-------|-------------|----------|-----------------|----------------|
| STAGE 1 | Automatic filtering in digital libraries | EX1, EX2, EX3, EX6 | 10,678 | 5,364 |
| STAGE 2 | Semi-automatic filtering (consolidation, deduplication) | EX2, EX3, EX5, EX6, EX7 | 5,364 | 637 |
| STAGE 3 | Title, abstract, and introduction screening | EX2–EX9 | 637 | 144 |
| STAGE 4 | Full-text analysis | All criteria | 144 | 11 |
| STAGE 5 | Forward and backward snowballing | All criteria | 838 candidates | 11 + 8 = **19** |

---

## Research Questions

The SLR addresses the following overall research question:

> **How is virtualization implemented and managed in MCU-based mixed-criticality systems?**

This is decomposed into five specific research questions:

- **RQ1**: How do virtualization solutions differ across virtualization dimensions?
- **RQ2**: What hardware platforms are targeted?
- **RQ3**: How is virtualization implemented across memory, processor, and I/O?
- **RQ4**: How is virtualization managed across the system life cycle?
- **RQ5**: What is the impact of virtualization in terms of performance?

---

## Data Extraction Form

The data extraction form comprises **44 parameters** organized into **6 colour-coded groups**:

| Group | Addressed RQ | Parameters |
|-------|-------------|------------|
| General Paper Information | — | Year, Author, Title, Database, DOI, Venue |
| Virtualization Dimensions | RQ1 | Virtualized resource, Partitioned resource, VL origin, VL category, VL deployment, Guest interface approach, Guest privilege model |
| Targeted HW Platforms | RQ2 | Instruction-set architecture, Processor model, Clock frequency, Processor configuration, Privilege levels, Memory HW protection mechanisms, Additional HW protection mechanisms, SW protection mechanisms |
| Virtualization Implementation | RQ3 | Tenant scheduling, Tenant privilege interface, Exception handling, Interrupt handling, I/O access method, I/O sharing |
| Virtualization Configuration and Management | RQ4 | Tenant creation, Tenant configuration, Boot sequence, Max tenants, Service API, Task scheduling, Tenant shared memory, Tenant communication, Protection management |
| Performance Impact | RQ5 | General execution time overhead, Context switch overhead, Hypercall overhead, Interrupt handling overhead, I/O access overhead, HW resource overhead, Power overhead, Memory footprint |

---

## Data Sources

The search was conducted in **July and August 2025** across the following digital libraries:

- ACM Digital Library
- IEEE Xplore
- Scopus
- ScienceDirect
- Web of Science

---

## Search Query

```
((virtualiz* OR partition* OR isolat* OR hypervisor* OR container* OR separation kernel*
  OR microkernel* OR unikernel* OR TEE* OR trusted execution environment*)
AND
(microcontroller* OR micro controller* OR MCU* OR TrustZone-M
  OR ((resource constrained OR low end)
  AND (system* OR device* OR processor* OR core OR hardware OR HW OR platform))))
```

---

## 19 Included Primary Studies

| # | Reference | Year | Title |
|---|-----------|------|-------|
| 1 | Reinhardt et al. | 2015 | Virtualized Communication Controllers in Safety-Related Automotive Embedded Systems |
| 2 | Zuepke et al. | 2015 | AUTOBEST: A United AUTOSAR-OS and ARINC 653 Kernel |
| 3 | Kohn et al. | 2017 | Timing Analysis for Hypervisor-Based I/O Virtualization in Safety-Related Automotive Systems |
| 4 | Pan et al. | 2018 | Predictable Virtualization on Memory Protection Unit-Based Microcontrollers |
| 5 | Rajan et al. | 2018 | Hypervisor for Consolidating Real-Time Automotive Control Units |
| 6 | Jiang et al. | 2019 | BlueIO: A Scalable Real-Time Hardware I/O Virtualization System |
| 7 | Jiang et al. | 2019 | MCS-IOV: Real-Time I/O Virtualization for Mixed-Criticality Systems |
| 8 | Pan et al. | 2019 | MxU: Towards Predictable, Flexible, and Efficient Memory Access Control |
| 9 | Pinto et al. | 2019 | Virtualization on TrustZone-Enabled Microcontrollers? Voilà! |
| 10 | Dasari et al. | 2020 | Applying Reservation-Based Scheduling to a μC-Based Hypervisor |
| 11 | Li et al. | 2022 | iSotEE: A Hypervisor Middleware for IoT-Enabled Resource-Constrained Reliable Systems |
| 12 | Pan et al. | 2022 | SBIs: Application Access to Safe, Baremetal Interrupt Latencies |
| 13 | Jiang et al. | 2023 | Towards Hard Real-Time and Energy-Efficient Virtualization for Manycore Embedded Systems |
| 14 | Barletta et al. | 2024 | Integrating Containers and Partitioning Hypervisors for Dependable Real-Time Industrial Clouds |
| 15 | Ottaviano et al. | 2024 | The Omnivisor: A Real-Time Static Partitioning Hypervisor Extension |
| 16 | Fazzini et al. | 2025 | Multi-Context Execution on a RISC-V Core for Mixed-Criticality Systems |
| 17 | Li et al. | 2025 | FVM: Practical Feather-Weight Virtualization on Commodity Microcontrollers |
| 18 | Rivera | 2025 | HiRTOS: A Multi-core RTOS Written in SPARK Ada |
| 19 | Seidler et al. | 2025 | Wasm-IO: Enabling Low-Level Device Interaction in WebAssembly for Industry Automation |

---

# SR Protocol

Review protocol for **Virtualization for Microcontroller-based Mixed-Criticality Systems**.


## Review Research Question

**Full Review Question**

> How is virtualization implemented and managed in MCU-based mixed-criticality systems?

This overall question is decomposed into five specific research questions:

- **RQ1** — How do virtualization solutions differ across virtualization dimensions?
- **RQ2** — What hardware platforms are targeted?
- **RQ3** — How is virtualization implemented across memory, processor, and I/O?
- **RQ4** — How is virtualization managed across the system life cycle?
- **RQ5** — What is the impact of virtualization in terms of performance?

## Search Strategy

### Search String

The full search string applied to the selected digital libraries is:

```
((virtualiz* OR partition* OR isolat* OR hypervisor* OR container* OR separation kernel*
  OR microkernel* OR unikernel* OR TEE* OR trusted execution environment*)
AND
(microcontroller* OR micro controller* OR MCU* OR TrustZone-M
  OR ((resource constrained OR low end)
  AND (system* OR device* OR processor* OR core OR hardware OR HW OR platform))))
```

The string was adapted to the syntax of each digital library; the exact queries effectively submitted are recorded in `01_Queries/Search_Queries_per_Database.xlsx`.

### Digital Resources

The following bibliographic databases were searched between July and August 2025:

1. Scopus — <https://www.scopus.com>
2. ACM Digital Library — <https://dl.acm.org>
3. IEEE Xplore Digital Library — <https://ieeexplore.ieee.org>
4. ScienceDirect — <https://www.sciencedirect.com>
5. Web of Science — <https://www.webofscience.com>

### Hand Searching

No manual journal-by-journal hand searching was performed: all candidate articles came either from the database searches listed above (STAGE 1) or from the snowballing procedure (STAGE 5).

### Reference Searches

Forward and backward snowballing, as recommended by Wohlin's guidelines, were performed in STAGE 5 starting from **15 seed papers** (the 11 primary studies identified in STAGE 4 plus 4 additional papers flagged as "kept for snowballing" in STAGE 4.2):

- **Backward snowballing** — inspection of the reference lists of each seed paper, to identify relevant older papers cited by the seeds.
- **Forward snowballing** — inspection of the papers citing each seed (via Google Scholar, Scopus, IEEE Xplore, Web of Science), to identify relevant newer papers that cite the seeds.

The snowballing process, performed in January 2026 and applying the same publication window (2015–August 2025), produced 838 raw candidates (670 unique titles after deduplication), from which 8 additional primary studies were identified. Details are reported in `02_Study_Selection/STAGE5/README.md`.

## Inclusion Criteria

| Code | Description |
|------|-------------|
| **IN1** | Research articles published between 2015 and August 2025 |
| **IN2** |  Research articles published in peer-reviewed journals and conference proceedings |
| **IN3** | Research articles presenting primary studies (i.e., original empirical research reporting first-hand data) |
| **IN4** |  Research articles with full text available (i.e., not limited to title and abstract) |
| **IN5** | Research articles written in English |
| **IN6** | Research articles focusing on the implementation of virtualization in microcontroller-based mixed-criticality systems|
| **IN7** |  Research articles focusing on the management of virtualization in microcontroller-based mixed-criticality systems |

## Exclusion Criteria

| Code | Description |
|------|-------------|
| **EX1** |Research articles published before 2015 or after August 2025 |
| **EX2** | Research articles of the following types: secondary studies (e.g., surveys, reviews, systematic literature reviews, systematizations of knowledge), tutorials, editorials, dissertations, technical reports, posters, and non-peer-reviewed articles.|
| **EX3** | Not written in English |
| **EX4** | Research articles whose full text is neither available nor obtainable after a request to the authors. |
| **EX5** | Duplicate research articles|
| **EX6** | Research articles not classified within the Computer Science subject area according to the indexing provided by the selected digital libraries |
| **EX7** | Research articles that do not address virtualization in the context of microcontroller-based mixed-criticality systems |
| **EX8** | Research articles not focusing on virtualization|
| **EX9** | Research articles not focusing on microcontroller-based systems. |
| **EX10** | Research articles not focusing on mixed-criticality systems. |

## Data Extraction

A dedicated data-extraction form was designed to systematically record the information needed to answer the five research questions. The form is implemented as an electronic spreadsheet (`04_Data Extraction/Data_Extraction_Form.xlsx`) and defines **44 parameters**, organised into **6 thematic colour-coded groups**:

1. **General Paper Information** (—) — 6 parameters: Year, Author, Title, Database, DOI, Venue.
2. **Virtualization Dimensions** (RQ1) — 7 parameters: Virtualized resource, Partitioned resource, VL origin, VL category, VL deployment, Guest interface approach, Guest privilege model.
3. **Targeted HW Platforms** (RQ2) — 8 parameters: Instruction-set architecture, Processor model, Clock frequency, Processor configuration, Privilege levels, Memory HW protection mechanisms, Additional HW protection mechanisms, SW protection mechanisms.
4. **Virtualization Implementation** (RQ3) — 6 parameters: Tenant scheduling, Tenant privilege interface, Exception handling, Interrupt handling, I/O access method, I/O sharing.
5. **Virtualization Configuration and Management** (RQ4) — 9 parameters: Tenant creation, Tenant configuration, Boot sequence, Max tenants, Service API, Task scheduling, Tenant shared memory, Tenant communication, Protection management.
6. **Performance Impact** (RQ5) — 8 parameters: General execution time overhead, Context switch overhead, Hypercall overhead, Interrupt handling overhead, I/O access overhead, HW resource overhead, Power overhead, Memory footprint.

Data extraction was performed **independently by two reviewers** (Leonardo Fazzini and Giacomo Valente) reading the full text of each of the 19 primary studies. Disagreements were resolved through discussion until consensus was reached; in cases of persistent disagreement, a third reviewer (Luigi Pomante) was consulted. A single completed row per paper is reported in the final extraction table (`04_Data Extraction/Extracted_Data.xlsx`).

## Study Quality Assessment

All included research articles are peer-reviewed (IN2), so the quality assessment is **qualitative**: it supports the interpretation of the findings and is **not used to exclude** research articles. Each of the 19 primary studies was examined against four criteria, each marked as satisfied (✓) or not satisfied (—):

- **QA1** — clarity of the description of the virtualization solution;
- **QA2** — experimental validation of a prototype on real HW or FPGA;
- **QA3** — transparency of the performance evaluation, i.e., metrics, baseline, experimental setup, number of repetitions, and worst-case or dispersion values;
- **QA4** — explicit discussion of limitations and assumptions.

The outcome for each study is reported in `04_Data Extraction/Quality_Assessment.xlsx`. Overall, 18 of the 19 studies satisfy QA1, 18 satisfy QA2 (validation on real HW or FPGA), 11 satisfy QA3 (fully documented performance evaluation), and 16 satisfy QA4. This heterogeneity is taken into account in the interpretation of the RQ5 findings.

## Data Synthesis

The extracted data were analysed and summarised through **descriptive analysis** and **taxonomy-based classification**. For each research question, the answers recorded in the extraction form were aggregated and classified according to the taxonomy of virtualization dimensions adopted in the SLR. The results of the synthesis are reported in the manuscript as tables, charts and narrative discussion addressing each research question (RQ1–RQ5).

## Research Team Member Roles

| Abbreviation | Name |
|--------------|------|
| LF | Leonardo Fazzini |
| GV | Giacomo Valente |
| FC | Federica Caruso |
| LP | Luigi Pomante |
| TDM | Tania Di Mascio |

| Task | Description | Responsible |
|------|-------------|-------------|
| **DATABASE SEARCH** | Search in selected databases | LF |
| **STAGE 1** | Automatic filtering on the selected digital libraries | LF |
| **STAGE 2** | Semi-automatic consolidation and deduplication of the results | LF, with a verification of all the decisions by GV (disagreements resolved through discussion) |
| **STAGE 3** | Screening of title, abstract, and introduction against EX2–EX9 | LF, GV |
| **STAGE 4** | Full-text analysis against EX1–EX10 (including EX10 keyword pre-screening) | LF, GV |
| **STAGE 5** | Forward and backward snowballing + full-text analysis of candidates | LF, GV |
| **Study Quality Assessment** | Assessment of the quality of each included primary study | LF, GV |
| **Data Extraction** | Extraction of the 44 parameters from the 19 included primary studies | LF, GV; LP as third reviewer, consulted in case of persistent disagreement |
| **Data Synthesis** | Aggregation, classification, and narrative synthesis of the extracted data | LF, GV, FC, LP, TDM |

In STAGE 3, STAGE 4 and STAGE 5 the two reviewers worked independently, and disagreements were resolved through discussion. In STAGE 2 the second reviewer verified the decisions of the first one, so that stage does not provide an independent agreement measure (see `02_Study_Selection/STAGE2/README.md`).

## References

- Kitchenham, B., Charters, S. (2007). *Guidelines for performing Systematic Literature Reviews in Software Engineering*. EBSE Technical Report EBSE-2007-01.
- Wohlin, C. (2014). *Guidelines for snowballing in systematic literature studies and a replication in software engineering*. In Proceedings of the 18th International Conference on Evaluation and Assessment in Software Engineering (EASE '14), ACM.

## Copyright and public-release notice

The bibliographic metadata, the screening decisions, the extracted data and the quality assessment records collected during the review are shared in this repository as replication material. The package does not redistribute the full texts of the reviewed publications, which remain subject to the licence of their publishers and can be retrieved through the DOI reported in `00_Related_Work` and `03_Included_PaPers`. The repository is released under the [Apache-2.0 licence](LICENSE).

## Citation

Please cite the associated paper when using this package. Replace the placeholder below with the final bibliographic record after publication.

```bibtex
@misc{slr_virtualization_mcu_mcs,
  title  = {Virtualization for Microcontroller-based Mixed-Criticality Systems: A Systematic Literature Review},
  author = {Fazzini, Leonardo and Valente, Giacomo and Caruso, Federica and Pomante, Luigi and Di Mascio, Tania},
  year   = {2026},
  note   = {Replication package; replace with the final publication metadata}
}
```
