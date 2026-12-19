
# FedShield-XAI: Experimental Results

## Dataset
- Dataset: CICIDS2017
- Total records: 2,830,743
- Retained numerical features: 69
- Traffic classes: 15
- Federated clients: 10 per scenario

## Test Set
All models were evaluated on the same held-out test set of 432,921 records.

## Main Performance Results

| Model | Accuracy | Macro-F1 | Weighted-F1 |
|---|---:|---:|---:|
| Centralized MLP | 97.30% | 53.54% | 97.24% |
| Original FedAvg IID | 92.60% | 28.68% | 91.65% |
| Original FedAvg NonIID-A | 90.52% | 21.29% | 89.09% |
| Original FedAvg NonIID-B | 86.90% | 15.64% | 83.07% |
| Weighted FedAvg IID | 94.65% | 39.15% | 94.89% |
| Weighted FedAvg NonIID-A | 92.37% | 32.83% | 91.49% |
| Weighted FedAvg NonIID-B | 87.89% | 16.75% | 84.20% |

## Key Findings
- Class-weighted FedAvg improved Macro-F1 in all three client scenarios.
- The largest improvement was observed under NonIID-A: approximately 11.54 percentage points.
- Under IID, Macro-F1 improved by approximately 10.47 percentage points.
- Under NonIID-B, the improvement was approximately 1.10 percentage points.
- Class imbalance and rare traffic classes remain challenging.

## Explainability
SHAP GradientExplainer was used for exploratory feature-importance analysis.
The comparison between IID and NonIID-A produced a Spearman rank correlation of 0.943.

## Implementation Limitations
- Federated clients were simulated sequentially on one CPU machine.
- Physical multi-device deployment was not performed.
- Secure aggregation and differential privacy were not implemented.
- Noise sensitivity experiments used validation data, not the held-out test set.

## Reproducibility
See the project notebook and requirements.txt for the experimental workflow and dependencies.
