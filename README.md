
# FedShield-XAI

### Federated Intrusion Detection with Class-Weighted FedAvg and Explainable AI

## Overview

FedShield-XAI investigates federated learning for multi-class network intrusion detection using the CICIDS2017 dataset.

The project compares:
- Centralized Multi-Layer Perceptron (MLP)
- Original Federated Averaging (FedAvg)
- Class-Weighted FedAvg
- IID and Non-IID client data distributions

Explainability is investigated using SHAP feature importance.

## Dataset

CICIDS2017

- Original records: 2,830,743
- Original features: 79
- Retained numerical features: 69
- Traffic classes: 15

## Experimental Setup

- 10 logical federated clients per scenario
- Flower federated learning framework
- 3 communication rounds
- 1 local epoch per round
- CPU-based sequential simulation

## Main Research Components

1. Data preprocessing and group-aware splitting
2. IID and Non-IID client partitioning
3. Centralized MLP baseline
4. Original FedAvg
5. Class-Weighted FedAvg
6. Multi-class performance evaluation
7. SHAP explainability
8. Validation noise sensitivity
9. Client heterogeneity analysis

## Important Implementation Note

Federated clients were simulated sequentially on a single CPU machine. This experiment does not represent deployment across physically distributed devices.

Secure aggregation and differential privacy were not implemented.

## Repository Structure

```text
FedShield-XAI/
├── README.md
├── notebooks/
├── src/
├── configs/
├── reports/
│   └── figures/
├── docs/
├── requirements.txt
└── .gitignore
```

## Reproducibility

The repository will contain the research notebook, implementation code, experiment configurations, selected result tables, and figures.

Dataset files and large intermediate artifacts are excluded.

## Research Status

Experimental evaluation and figure generation completed.



## Results and Visualizations

Detailed experimental results are available in:

- [Results Summary](reports/RESULTS_SUMMARY.md)

### Figures

All research figures are available in [`reports/figures/`](reports/figures/), including:
- Research architecture
- Model performance comparison
- SHAP explainability analysis
- Noise sensitivity
- Confusion matrices
- Client distribution and heterogeneity analysis

## Repository Contents

- Research notebook: experimental workflow
- `requirements.txt`: Python dependencies
- `.gitignore`: excluded datasets and temporary artifacts
- `reports/`: results and research figures

