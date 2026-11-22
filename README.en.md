# End-to-End Data Analysis Methodology Case Study (Douban Top250)

[简体中文](README.md) | [English](README.en.md)

> Using a Douban Top250 review-quality analysis as a concrete specimen, this repository documents the complete workflow from an ambiguous prompt to a fully reproducible, auditable 14-stage pipeline.

This repository is **a methodology case study**, not a showcase of flashy final slides. It answers *"how do you break an ill-defined analytical task into reproducible, verifiable stages?"* rather than *"what did the charts say?"* Code serves as supporting evidence here.

| Where you might be stuck | Guide |
|---|---|
| Received an ambiguous task with unclear scope | [01 Background & Goals](case/01-background.md) |
| Unsure how to decompose and sequence the analysis | [02 Overall Design](case/02-design.md) |
| Need exact stage order and dependencies | [03 Workflow & Stages](case/03-workflow.md) |
| Want exact CLI commands and environment setup | [04 Toolbox & Commands](case/04-toolbox.md) |
| Hit unexpected bugs or suspicious metrics mid-run | [05 Problems & Fixes](case/05-problems.md) |
| Want to port this methodology to your own project | [06 Reusable Lessons](case/06-lessons.md) |

---

## Core Takeaway: Question Results That Look "Clean"

Every "clever" conclusion in this project was rebuilt after data falsified the first attempt:

- **V1 sentiment scoring** achieved only `0.0901` correlation with star ratings—until inspection showed the off-the-shelf model labelled 71% of 1-star reviews as positive.
- **V1 "underrated index"** just ranked `9.3+` top films at the top—re-sorting the existing leaderboard instead of finding hidden gems.
- **V1 primary genre extraction** took the first token in a genre string, silently dropping 11 films from cross-tabs.

All three bugs ran with **zero exceptions and neat charts**. Only questioning intermediate distributions caught them.

---

## Workflow Diagram

```mermaid
flowchart TD
    S0["Ambiguous Analytical Task"] --> S1["1. Define Data & Claim Boundaries<br/>(What is observable vs out of scope)"]
    S1 --> S2["2. Split into 14 Independent Stages<br/>(Explicit inputs, outputs & failure modes)"]
    S2 --> S3["3. Run Minimal End-to-End Baseline<br/>(python main.py)"]
    S3 --> S4["4. Audit Every Stage's Distribution<br/>(Sanity-check against domain sense)"]
    S4 -->|Suspicious or broken logic| S5["5. Separate Code Bug vs Framing Error<br/>(Fix & re-run)"]
    S5 --> S4
    S4 -->|Verified| S6["6. Document Decisions & 111 Unit Tests<br/>(Export figures, tables & reports)"]
```

---

## Verified Project Snapshot

| Item | Value | Source |
|---|---|---|
| Film corpus | 250 films (ranks 1–250) | `data/raw/top250_raw.csv` |
| Review corpus | 12,828 reviews covering 141 films (56.4%) | `data/raw/reviews_raw.csv` |
| Manual labels | 300 rows (human ground truth) | `data/processed/manual_validation.csv` |
| Pipeline stages | 14 stages, all `ok` | `outputs/run_summary.json` |
| Full pipeline runtime | ~36 s (offline cached data) | `outputs/run_summary.json` |
| Automated tests | 111 passing | `pytest tests/ -q` |
| Codebase size | 9,561 lines of Python (`src/`: 8,420) | Measured via `wc -l` |

---

## Quick Start (Offline, 3 Commands)

```bash
pip install -r requirements.txt
python main.py                          # Execute all 14 stages sequentially
python -m pytest tests/ -q              # Run all 111 unit/pipeline tests
```

No internet access is required—raw datasets and HTML snapshots are bundled. Network requests only occur if `DOUBAN_FORCE_REFETCH=1` is explicitly set. Requires Python 3.10+ (tested on 3.13.15).

---

## Repository Layout

```
.
├── README.md                  # Chinese entry README
├── README.en.md               # English guide (you are here)
├── case/                      # 6-part methodology write-up (01..06)
├── src/                       # 19 supporting pipeline modules
├── main.py                    # 14-stage pipeline orchestrator
├── config.py                  # Centralized configuration & thresholds
├── tests/                     # 111 automated tests
├── docs/                      # methodology.md, usage.md, data_dictionary.md
├── data/                      # raw/, external/, processed/
└── outputs/                   # 18 figures, 35 tables, reports/, screenshots/
```

---

## Data Sourcing & Methodological Boundaries

- **Top250 list**: Public `movie.douban.com/top250` pages archived respectfully (2 s delay).
- **Detail & short-review pages behind login/anti-bot gates**: **Not bypassed or scraped**; public GitHub dataset `xiaobing0222/Douban-Movie-Review-Dataset` (2024-04) was used instead, yielding 56.4% film coverage (141/250) so review findings explicitly refrain from extrapolating to the entire Top250.
- Unverifiable aspects (e.g., 69.33% sentiment accuracy, subjective Q5 weights, single-snapshot Q2 time series, copyright status) are explicitly flagged as limitations in the report rather than hidden.
