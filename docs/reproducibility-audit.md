# Reproducibility Audit

## 1. Audit Information

- Date: 2026-12-15
- Branch: reproducibility-audit
- Reference version: v1.0-academic
- Environment: credit-risk
- Operating system: Windows x86-64
- Python: 3.13.18

## 2. Supervised Learning

Notebook: `notebooks/supervised.ipynb`

Status: Successfully executed locally.

### Dataset Validation

| Checkpoint | Original | Local |
|---|---:|---:|
| Original records | 30000 | 30000 |
| Cleaned records | 29601 | 29601 |
| Training records | 23680 | 23680 |
| Test records | 5921 | 5921 |

### Model Performance

| Model | Metric | Original | Local |
|---|---|---:|---:|
| Decision Tree | ROC-AUC | 0.756 | 0.7563 |
| Decision Tree | AP | 0.515 | 0.5151 |
| Decision Tree | F1 | 0.534 | 0.5341 |
| Random Forest | ROC-AUC | 0.775 | 0.7804 |
| Random Forest | AP | 0.554 | 0.5514 |
| Random Forest | F1 | 0.538 | 0.5351 |
| Gradient Boosting | ROC-AUC | 0.778 | 0.7778 |
| Gradient Boosting | AP | 0.559 | 0.5588 |
| Gradient Boosting | F1 | 0.540 | 0.5396 |

### Observations

- Decision Tree and Gradient Boosting reproduced the
  original metrics to the reported decimal precision.
- Random Forest showed minor numerical differences.
- Gradient Boosting retained the highest AP and F1.
- Random Forest achieved the highest local ROC-AUC.
- Statistical equivalence has not yet been established.

### Environment Issues

1. Windows Application Control temporarily blocked
   a compiled scikit-learn component.
   Imports succeeded after retrying with a fresh kernel.
   The underlying cause remains unconfirmed.

2. Pandas Styler required an additional dependency:
   Jinja2==3.1.6.
   The dependency was installed and documented.

### Computational Performance

| Model | Hyperparameter search (seconds) |
|---|---:|
| Decision Tree | 6.93 |
| Random Forest | 13.77 |
| Gradient Boosting | 22.71 |

## 3. Unsupervised Learning

Status: Pending.

## 4. Deep Learning

Status: Pending.

## 5. Scientific Validation

Status: In progress.

Further investigation is required to verify numerical
stability, data partition identity, statistical
comparisons and methodological consistency.