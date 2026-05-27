# Intelligence-Based Survival in the COWGENE Population Model

**Course project (КП1) — HSE Faculty of Computer Science, 2025–2026**  
Author: Alexander Kireev · Section 2.7 — Intelligence and Survival

---

## Overview

This project investigates how different intelligence strategies affect individual survival within the COWGENE discrete population model. The central question: **does more sophisticated decision-making actually improve survival, or does cognitive overhead outweigh the benefit?**

Three foraging algorithms of increasing complexity are compared across environments that differ in resource distribution and movement cost.

---

## Research Question

> Does higher intelligence always confer a survival advantage, or does the cost-benefit balance depend on environmental conditions?

---

## Intelligence Algorithms

| Algorithm | Description |
|---|---|
| **Random Walk** | No memory, no sensing — moves randomly each tick |
| **Greedy Search** | Senses nearby cells and moves toward highest grass density |
| **Memory-Based Search** | Builds an internal map, avoids depleted areas, plans routes |

---

## Experimental Scenarios

| Scenario | Environment | Key pressure |
|---|---|---|
| **A** | Sparse grass / desert-like | Resource scarcity |
| **B** | High resource competition | Cow density pressure |
| **C** | Expensive movement | Energy cost of locomotion |

Each scenario is run with 3 random seeds. Each run: **3000 cows** (1000 per intelligence group), **5000 ticks**.

---

## Key Findings

- **Memory-Based Search dominates** in Scenarios A and B — spatial learning provides a decisive advantage under resource scarcity and competition.
- **Greedy Search** consistently places second — local sensing helps, but without memory, the agent revisits depleted cells.
- **Random Walk wins in Scenario C** — when movement is energetically expensive, minimal locomotion outperforms smart-but-active strategies. This cost-benefit reversal is the central non-trivial result of the study.

---

## Repository Structure

```
.
├── src/
│   └── intelligence_experiments_v2.ipynb   # main simulation notebook
│
├── configs/
│   ├── scenario_A.json
│   ├── scenario_B.json
│   └── scenario_C.json
│
├── data/
│   └── results/                            # CSV outputs from all 9 runs
│
├── figures/                                # generated plots
│
└── report/
    └── report_final.pdf                    # final course report
```

---

## How to Run

**Requirements:** Python 3.10+, Jupyter, numpy, pandas, matplotlib, scipy

```bash
pip install numpy pandas matplotlib scipy jupyter
jupyter notebook src/intelligence_experiments_v2.ipynb
```

Scenario configs are loaded automatically from `configs/`. Results are written to `data/results/`.

---

## Model Base

Built on top of the **COWGENE** discrete population simulation framework (HSE, 2025).  
Key modifications introduced in this section:
- Per-cell grass competition
- Phased tick structure: metabolism → movement → eating → reproduction
- Fixed per-tick movement cost
- Cow density awareness in smart algorithms

---

## Report

The full analysis, methodology, and statistical results are in [`report/report_final.pdf`](report/report_final.pdf).

---

## License

MIT
