# Reproducibility Audit

## Audit information

- Dates: 2026-12-15 to 2026-12-16
- Branch: `reproducibility-audit`
- Reference: `v1.0-academic`
- Environment: `credit-risk`, Windows x86-64, Python 3.13.18
- Status: both notebooks were executed locally, translated into English and rerun using the reconstructed environment. Full methodological auditing and independent replication remain pending.

## Supervised learning

Notebook: `notebooks/supervised.ipynb`

| Dataset checkpoint | Original | Local |
|---|---:|---:|
| Original records | 30000 | 30000 |
| Cleaned records | 29601 | 29601 |
| Training records | 23680 | 23680 |
| Test records | 5921 | 5921 |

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

Decision Tree and Gradient Boosting match the reported original precision. Random Forest differs slightly and has the highest local ROC-AUC; Gradient Boosting retains the highest AP and F1 among the supervised models. Original values are rounded to three decimal places.

Hyperparameter search times: Decision Tree 6.93 s, Random Forest 13.77 s, Gradient Boosting 22.71 s.

## Environment issues

- Windows Application Control initially blocked the scikit-learn `_sag_fast` component. Imports subsequently succeeded in the terminal and after restarting the notebook kernel. The underlying cause remains unconfirmed.
- Pandas Styler required Jinja2==3.1.6, subsequently installed and added to requirements.
- Notebook package installation commands were commented out to use the reconstructed environment.

## Unsupervised learning

Notebook: `notebooks/unsupervised-deep-learning.ipynb`

| K-Means profile (training set) | Original default rate (%) | Local default rate (%) |
|---|---:|---:|
| Recurrent late payers | 60.0 | 59.99 |
| Revolving credit users | 17.1 | 17.15 |
| Low-usage or inactive customers | 16.9 | 16.91 |

| Method | Recurrent late payers: local default rate (%) |
|---|---:|
| K-Means (6 features) | 59.99 |
| GMM (6 features) | 55.45 |
| Autoencoder + K-Means | 56.25 |
| GMM (9 features) | 56.72 |
| K-Means (9 features) | 59.37 |

The nine-feature GMM identifies a recovery segment (25.30% default rate; 9.28% of the training portfolio). The autoencoder has test reconstruction MSE 0.238 versus 0.307 for PCA, approximately 22.5% lower. These are local observations; exact historical values for all segmentation methods have not been independently compared.

## Deep learning

| Model | Metric | Original | Local |
|---|---|---:|---:|
| MLP | ROC-AUC | 0.774 | 0.773 |
| MLP | AP | 0.543 | 0.543 |
| MLP | F1 | 0.543 | 0.538 |
| LSTM | ROC-AUC | 0.777 | 0.777 |
| LSTM | AP | 0.556 | 0.557 |
| LSTM | F1 | 0.547 | 0.546 |
| GRU | ROC-AUC | 0.779 | 0.780 |
| GRU | AP | 0.553 | 0.553 |
| GRU | F1 | 0.543 | 0.543 |

### Paired bootstrap against Gradient Boosting (local)

| Model | Metric | Difference | 95% CI lower | 95% CI upper |
|---|---|---:|---:|---:|
| MLP | ROC-AUC | -0.0050 | -0.0113 | 0.0010 |
| MLP | AP | -0.0153 | -0.0303 | -0.0008 |
| LSTM | ROC-AUC | -0.0006 | -0.0066 | 0.0052 |
| LSTM | AP | -0.0015 | -0.0138 | 0.0120 |
| GRU | ROC-AUC | 0.0027 | -0.0029 | 0.0080 |
| GRU | AP | -0.0052 | -0.0173 | 0.0074 |

No neural architecture demonstrates a significant ROC-AUC improvement over Gradient Boosting in these comparisons. MLP AP is lower; the remaining AP comparisons are inconclusive. This does not establish equivalence.

## Decision thresholds

Local Gradient Boosting results:

| Threshold | Defaults detected | False alarms |
|---|---:|---:|
| 0.72 | 540 | 264 |
| 0.55 | 759 | 733 |
| 0.40 | 998 | 1672 |

The precision-oriented threshold reduces false alarms by approximately 64% relative to the balanced scenario, at the cost of lower recall. The original balanced scenario reported 760 detected defaults. The MLP recall-target scenario achieves 0.737 on test data, below the target of 0.75; a training-derived threshold is not guaranteed to meet its target on unseen data.

## Robustness across ten additional partitions

| Model | ROC-AUC mean +/- SD | AP mean +/- SD | F1 mean +/- SD |
|---|---|---|---|
| Gradient Boosting | 0.782 +/- 0.005 | 0.559 +/- 0.012 | 0.544 +/- 0.011 |
| MLP | 0.775 +/- 0.005 | 0.542 +/- 0.010 | 0.540 +/- 0.006 |
| LSTM | 0.781 +/- 0.005 | 0.552 +/- 0.009 | 0.545 +/- 0.008 |
| GRU | 0.782 +/- 0.004 | 0.554 +/- 0.008 | 0.542 +/- 0.010 |

Local elapsed time: 1097 seconds. Deep learning thresholds are fixed during this robustness experiment; results are not equivalent to independently reoptimising thresholds on each split. Overlapping partitions are not independent external validation sets.

## Exploratory temporal validation

| Model | Earlier-window ROC-AUC | Same-window reference ROC-AUC | Difference |
|---|---:|---:|---:|
| Gradient Boosting | 0.885 | 0.892 | -0.007 |
| MLP | 0.874 | 0.873 | +0.001 |

The experiment predicts repayment delays rather than the original default target. The test set includes 5921 clients, 599 with September delays; 197 of 5048 clients current in August develop delays. Earlier-window ROC-AUC for new delays only is 0.760 (Gradient Boosting) and 0.732 (MLP), with AP of 0.125 and 0.120 respectively. These results are exploratory, not external validation.

## English translation and final execution

Both notebooks were translated into British English, including Markdown documentation, code comments, printed messages, tables and visualisations.

The translated notebooks were executed using the existing `credit-risk` environment without intentionally changing the experimental configuration, hyperparameters or random seeds.

The historical academic implementation remains accessible through the `v1.0-academic` Git tag.

The final notebooks contain the locally generated outputs. Numerical comparisons between executions support the main research findings, although exact reproducibility is not guaranteed across environments, particularly for neural network training.

The historical TB1 benchmarks are explicitly distinguished from locally reproduced results.

These checks support computational reproducibility within the reconstructed environment but do not constitute independent scientific replication or statistical equivalence.

## Remaining checks

- Verify exact partition identity and investigate the Random Forest variation relative to the academic reference.
- Conduct a comprehensive methodological audit, including preprocessing, threshold selection and potential data leakage.
- Investigate numerical determinism across different software and hardware configurations.
- Perform independent replication and external validation.
- Confirm publication permissions and privacy before changing repository visibility.

The local results broadly support the original findings. Full statistical equivalence and independent replication have not been established.
