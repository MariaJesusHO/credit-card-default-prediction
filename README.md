# Credit Card Default Prediction & Risk Segmentation

A comparative experimental study of supervised machine learning, unsupervised customer segmentation and deep learning for credit risk assessment.

`Python` | `Machine Learning` | `Deep Learning` | `Statistical Validation`

## Project Overview

Credit card default prediction presents a significant challenge for financial institutions, particularly when identifying high-risk customers without generating excessive false alarms.

This project investigates the effectiveness of traditional machine learning algorithms, unsupervised learning techniques and neural network architectures using historical credit card data from Taiwan.

Inspired by Bhandary and Ghosh (2025), the study extends the reference research by exploring class imbalance, decision threshold optimisation, behavioural feature engineering, customer segmentation and statistical model comparison.

## Research Notebooks

| Notebook | Research Focus |
|---|---|
| [Supervised Learning](notebooks/supervised.ipynb) | Exploratory data analysis, preprocessing, class imbalance, supervised classification and decision threshold optimisation. |
| [Unsupervised Learning & Deep Learning](notebooks/unsupervised-deep-learning.ipynb) | Customer segmentation, representation learning, neural network architectures and statistical model comparison. |
| [Reproducibility Audit](docs/reproducibility-audit.md) | Environment reconstruction, experimental reproduction and analysis of discrepancies with the original academic results. |

## Research Objectives

- Compare supervised learning algorithms for credit card default prediction.

- Identify meaningful customer segments without using default labels during clustering.

- Evaluate whether deep learning architectures outperform traditional tree-based models.

- Investigate the trade-off between default detection and false alarms.

- Assess model robustness across multiple data partitions and exploratory temporal scenarios.

## Dataset

The study uses the **Default of Credit Card Clients** dataset from the UCI Machine Learning Repository.

| Characteristic | Value |
|---|---|
| Original observations | 30,000 |
| Observations after cleaning | 29,601 |
| Predictor variables | 23 |
| Target variable | Binary default indicator |
| Default rate after cleaning | Approximately 22.3% |
| Historical period | April-September 2005 |
| Geographic context | Taiwan |

The dataset includes demographic information, credit limits, monthly repayment status, billed amounts and payment amounts.

Data is retrieved programmatically through the `ucimlrepo` package using dataset ID 350. No local dataset download is required.

Dataset reference: https://doi.org/10.24432/C55S3H

## Experimental Methodology

The main experiments follow a common evaluation framework:

- Data exploration and cleaning.

- Stratified 80/20 train-test split.

- Five-fold stratified cross-validation for supervised model selection.

- Class weighting to address imbalanced classification.

- Hyperparameter optimisation.

- Decision threshold selection using out-of-fold predictions.

- Evaluation on held-out test data.

- Paired bootstrap comparisons where applicable.

- Robustness analysis across ten additional data partitions.

## Models & Architecture

### Supervised Learning

- Dummy Classifier - baseline

- Decision Tree

- Random Forest

- Gradient Boosting

### Unsupervised Learning

- K-Means

- Gaussian Mixture Model (GMM)

- Autoencoder combined with K-Means

- Principal Component Analysis (PCA) for representation comparison and visualisation

Behavioural features were engineered to represent credit utilisation, payment ratios, repayment delays and changes in repayment behaviour.

### Deep Learning

- Multilayer Perceptron (MLP)

- Long Short-Term Memory (LSTM)

- Gated Recurrent Unit (GRU)

The recurrent architectures process six months of financial history in chronological order, combining sequential payment behaviour with static customer attributes.

## Results

### Predictive Model Comparison

Results from the held-out test set following local reproduction in the reconstructed Python environment.

| Model | ROC-AUC | Average Precision | F1-score |
|---|---:|---:|---:|
| Decision Tree | 0.756 | 0.515 | 0.534 |
| Random Forest | 0.780 | 0.551 | 0.535 |
| Gradient Boosting | 0.778 | 0.559 | 0.540 |
| MLP | 0.773 | 0.543 | 0.538 |
| LSTM | 0.777 | 0.557 | 0.546 |
| GRU | 0.780 | 0.553 | 0.543 |

Random Forest and GRU achieved the highest ROC-AUC values at the reported precision. However, paired bootstrap comparisons did not demonstrate a statistically significant ROC-AUC improvement for any neural architecture over Gradient Boosting.

Gradient Boosting remained the preferred predictive model within the experimental study due to its competitive performance, computational efficiency and relative interpretability.

Historical academic results and differences observed during local reproduction are documented in the [Reproducibility Audit](docs/reproducibility-audit.md).

### Customer Risk Segmentation

K-Means using six engineered behavioural features identified three customer profiles:

| Segment | Default rate (training set) |
|---|---:|
| Recurrent late payers | 60.0% |
| Revolving credit users | 17.1% |
| Low-usage or inactive customers | 16.9% |

The recurrent late-payment segment exhibited approximately **2.7 times the overall default rate**.

GMM with additional temporal behavioural features also identified a customer segment showing signs of repayment recovery.

### Decision Threshold Analysis

Changing the decision threshold produced substantial differences in operational outcomes for Gradient Boosting.

| Scenario | Threshold | Defaults detected | False alarms |
|---|---:|---:|---:|
| Fewer false alarms | 0.72 | 540 | 264 |
| Balanced F1 | 0.55 | 759 | 733 |
| Higher default detection | 0.40 | 998 | 1,672 |

Compared with the balanced F1 scenario, the precision-oriented threshold reduced false alarms by approximately 64%, at the cost of detecting fewer defaults.

## Key Findings

- More complex neural network architectures did not provide statistically significant predictive improvements over Gradient Boosting.

- Behavioural feature engineering improved the practical usefulness of customer segmentation.

- Decision threshold selection had a greater operational impact than choosing between models with similar predictive performance.

- Model selection should consider computational cost, statistical evidence and the consequences of classification errors.

- Customer segmentation can complement supervised prediction by identifying distinct behavioural profiles.

## Repository Structure

```
credit-card-default-prediction/
|-- docs/
|   `-- reproducibility-audit.md
|-- notebooks/
|   |-- supervised.ipynb
|   `-- unsupervised-deep-learning.ipynb
|-- .gitattributes
|-- .gitignore
|-- requirements.txt
`-- README.md
```

- `requirements.txt`: pinned direct dependencies for the reconstructed local environment.

## Installation & Reproducibility

The original experiments were conducted in Google Colab using TensorFlow 2.21.0.

A local environment has been reconstructed using Python 3.13.18 on Windows x86-64.

### 1. Clone the repository

```bash

git clone https://github.com/MariaJesusHO/credit-card-default-prediction.git

cd credit-card-default-prediction

```

### 2. Create an isolated environment

```bash

conda create -n credit-risk python=3.13.18 pip

conda activate credit-risk

```

### 3. Install dependencies

```bash

python -m pip install -r requirements.txt

```

### 4. Register the Jupyter kernel

```bash

python -m ipykernel install --user --name credit-risk --display-name "Python (Credit Risk)"

```

Open the notebooks using an existing Jupyter installation and select the `Python (Credit Risk)` kernel.

An internet connection is required to retrieve the dataset from UCI.

### Reproducibility Status

Both research notebooks have been successfully executed locally using the reconstructed `credit-risk` environment.

The notebooks have been translated into British English and rerun to regenerate their tables, visualisations and experimental outputs. The locally reproduced results broadly support the original research findings.

- Original academic implementation: Git tag `v1.0-academic`.
- Current implementation: English notebooks with locally reproduced results.
- Environment: Python 3.13.18, Windows x86-64.
- Dependencies: pinned in `requirements.txt`.
- Experimental audit: [Reproducibility Audit](docs/reproducibility-audit.md).

The complete historical Colab environment could not be recovered. Differences in software versions, hardware and numerical operations may affect subsequent results.

Computational reproduction has been completed in the reconstructed environment. Independent scientific replication, comprehensive methodological auditing and statistical equivalence remain unestablished.

## Limitations & Future Work

- The dataset represents historical credit card behaviour from Taiwan in 2005.

- External validation using data from another financial institution has not been performed.

- The exploratory temporal transfer experiment predicts repayment delays rather than the original default target.

- Decision thresholds require monitoring and recalibration when population characteristics change.

- Probability calibration, fairness assessment and input validation require further investigation before considering operational deployment.

Additional experiments documented in the academic report include XGBoost, SHAP-based interpretability, Bayesian hyperparameter optimisation and stacking. Their implementation is not currently included in this repository.

This project is intended for academic research and experimentation, not production credit decision-making.

## Academic Context

This project was developed as a collaborative academic research study for the Data Analytics and Predictive Systems course within the Systems Engineering programme at Universidad Peruana de Ciencias Aplicadas (UPC), Peru, in 2026.

### Research Team

- Maria Jesus Huacha Olivos
- Maribel Alejandra Pilquinao Manquel
- Nilsa Milvia Garrido Diaz
- Bryan Jesus Corpus Huamani

### Individual Contribution - Maria Jesus Huacha Olivos

My contributions to the research included:

- Exploratory data analysis, data preprocessing and class imbalance assessment.
- Experimentation with supervised learning models, including Decision Tree, Random Forest and Gradient Boosting.
- Customer segmentation using K-Means and autoencoder-based feature representations.
- Experimentation with multilayer perceptron (MLP) architectures.
- Integration and consolidation of the group's experimental implementations into the two final research notebooks.
- Review of experimental methodology, including training and validation procedures, potential data leakage and consistency across model comparisons.
- Comparative analysis of model performance, decision thresholds and the trade-off between default detection and false alarms.

The final notebooks represent a consolidation of collaborative research contributions. This repository also documents my subsequent work on environment reconstruction, reproducibility, version control and technical documentation.

The original research results are preserved, and any subsequent experiments will be documented separately.

## References

Bhandary, R., & Ghosh, B. K. (2025). Credit Card Default Prediction: An Empirical Analysis on Predictive Performance Using Statistical and Machine Learning Methods. *Journal of Risk and Financial Management, 18*(1), 23.

https://doi.org/10.3390/jrfm18010023

Yeh, I.-C. (2009). Default of Credit Card Clients. UCI Machine Learning Repository.

https://doi.org/10.24432/C55S3H

Yeh, I.-C., & Lien, C.-H. (2009). The comparisons of data mining techniques for the predictive accuracy of probability of default of credit card clients. *Expert Systems with Applications, 36*(2), 2473-2480.

https://doi.org/10.1016/j.eswa.2007.12.020


