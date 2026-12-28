
# FinRec — Two-Stage and Graph-Based Recommendation

**Course:** VBA343E — Recommender Systems  
**Project Team:** Serva Karabay & Dila Ergül

## Overview

This study investigates two-stage and graph-based recommendation methods within FinRec, a financial strategy recommendation system developed for Turkish companies using KAP financial statements.

The objective is to evaluate whether advanced recommendation architectures improve personalized financial strategy ranking compared with traditional baseline models.

The three main financial strategies are:

- S2 — Reduce Debt
- S3 — Improve Profitability
- S4 — Improve Asset Efficiency

An additional experiment expands the recommendation catalog to 11 technical sub-strategies.

## Repository Structure

| Folder | Description |
|---|---|
| `03_Code/` | Experiment scripts and FinRec V4 engine |
| `04_Results/` | Model predictions and evaluation results |
| `05_Run_Registry/` | MLflow logs and experiment run IDs |
| `06_Submission/` | Ranked financial strategy recommendations |
| `07_Report/` | Graph-based recommendation report |
| `docs/` | Data card, hypotheses and requirement audit |

## Dataset and Evaluation

| Property | Description |
|---|---|
| Source | KAP financial statements |
| Period | 2020–2025 |
| Original interactions | 10,296 |
| Companies | 800 |
| Main strategies | 3 |
| Technical sub-strategies | 11 |
| Training | 2020–2023 |
| Validation | 2024 |
| Testing | 2025 |

Financial strategy ratings are generated from financial indicators. Invalid ratings identified during the data quality audit are excluded from the final experiments.

## Installation

Run the following commands from the `experiments/` directory.

```bash
pip install -r 03_Code/requirements.txt
python ../setup_data.py path/to/FinRec_Data_Package.zip
```

The dataset is provided separately in `FinRec_Data_Package.zip`.

See [Data Access](../docs/DATA_ACCESS.md) for additional information.

## Running the Experiments

```bash
./make_smoke.sh
python 03_Code/run_homework.py
```

To access MLflow experiment records:

```bash
mlflow ui --backend-store-uri sqlite:///05_Run_Registry/mlflow.db
```

## Experiment Architecture

| ID | Experiment | Description |
|---|---|---|
| BASE01–06 | Baseline Models | Popularity, ItemKNN, EASE-R, matrix factorization and company history |
| EXP01 | Two-Stage Recommendation | Two-Tower retrieval and NeuMF re-ranking |
| EXP02 | Ablation Studies | Model component evaluation and hypothesis testing |
| EXP03 | Graph-Based Recommendation | Graph statistics, Random Walk, P3α, RP3β, DeepWalk and LightGCN |
| EXP04 | Data Forensics | Data anomalies, flagged companies and error analysis |
| EXP05 | Business Constraint | Proposed constraint and recommendation re-ranking |
| EXP06 | Recommendation Output | Ranked strategy recommendations |
| EXP07 | Model Optimization | Hyperparameter tuning and validation |

## Graph-Based Recommendation

FinRec represents companies and financial strategies as a bipartite graph.

The graph analysis investigates:

- Node degree distributions
- Connected components
- K-core structure
- Communities
- Random-walk recommendations
- Graph embeddings
- LightGCN layer depth
- Performance across company groups
- Robustness after removing flagged companies

## Model Performance

### Three-Strategy Catalog

History-only evaluation on 602 companies in 2025.

| Model | NDCG@3 |
|---|---:|
| Two-Tower Retriever | 0.942 |
| Two-Tower + NeuMF | 0.941 |
| Tuned SVD | 0.937 |
| Tuned NMF | 0.934 |
| Random Walk with Restart | 0.928 |
| P3α | 0.927 |
| RP3β | 0.927 |
| LightGCN | 0.926 |
| DeepWalk | 0.919 |
| MostPopular | 0.882 |

The graph-based models do not outperform the strongest baseline. The limited number of strategy nodes restricts the amount of additional structural information available to graph models.

The two-stage model achieves competitive performance but does not significantly outperform tuned SVD.

### Expanded Catalog — 11 Sub-Strategies

| Model | NDCG@3 |
|---|---:|
| RP3β — Best Baseline | 0.487 |
| Two-Tower Retriever | 0.520 |
| Two-Tower + NeuMF | 0.542 |

The expanded catalog experiment demonstrates an approximately 11.3% relative improvement over the best evaluated baseline.

The improvement is statistically significant. However, the recommendation targets are rule-generated, and the experiment uses a different catalog and test sample from the three-strategy evaluation.

## Recommendation Explanations

```bash
python 03_Code/explain.py --user C0002
python 03_Code/explain.py --user C0002 --submission
python 03_Code/explain.py --user C0002 --submission --cap 0.50
```
