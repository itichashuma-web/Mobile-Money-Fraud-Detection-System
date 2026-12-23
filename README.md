# Mobile Money Fraud Detection System with Isolation Forest and SVM

Course: DASC6012 | Student:Iticha Shuma ID GSR0093/19 Instructor: Girma Neshir(PhD Submitted: 23 December 2026

A fraud-detection and risk-assessment prototype for mobile-money transactions, with an implementation plan for local financial institutions. Six models (Logistic Regression, Random Forest, Isolation Forest, One-Class SVM, RBF-SVM, Gaussian Naive Bayes) are combined into one stacked risk score with four action tiers (LOW, MEDIUM, HIGH, CRITICAL). A Beta-Binomial model gives Bayesian fraud-rate estimates with 95% credible intervals by transaction type.

## Data Source

| Item | Details |
|---|---|
| **Origin type** | **Synthetic** (simulated) and **public**. Not self-collected. |
| Dataset | PaySim, "Synthetic Financial Datasets For Fraud Detection" |
| File in this repo | `mobile_dataset.csv` (1,048,575 rows, 11 columns) |
| How it was generated | Produced by the PaySim agent-based simulator, which was calibrated on aggregated logs of a real mobile-money service. All accounts and transactions are simulated; no real customers are included. |
| Simulated period | 95 hourly steps (about four days) |
| Fraud cases | 1,142 (0.109%), only in `TRANSFER` (564) and `CASH_OUT` (578) |
| Original URL | https://www.kaggle.com/datasets/ealaxi/paysim1 |
| Simulator paper | E. A. Lopez-Rojas, A. Elmir and S. Axelsson, "PaySim: A financial mobile money simulator for fraud detection," EMSS 2016, pp. 249-255. |
| License | [VERIFY ON THE KAGGLE PAGE: I understand it to be CC BY-SA 4.0] |
| Download date | [ENTER DATE] |
| Consent / privacy | Not applicable: synthetic data, no personal information. |
| Note on the file | This file appears to be a subset (the first ~1.05 million rows) of the full public dataset of about 6.36 million rows. |

Credit for the data belongs to the PaySim authors. The work in this repository (feature engineering, models, stacked risk score, tiers, cost analysis, evaluation and plan) is my own.

## Repository contents

| File | Purpose |
|---|---|
| `fraud_detection_anaconda.ipynb` | Main runnable notebook (Anaconda / Jupyter) |
| `mobile_dataset.csv` | [Dataset (if too large for GitHub, see below](https://drive.google.com/file/d/1oolcFr8wSae602rrVjrIudI92NfbIoh_/view?usp=sharing
)) |
| `report.pdf` | Final report |
| `fraud_outputs/` | Charts, `model_comparison.csv` and the saved model |

GitHub rejects single files over 100 MB. If `mobile_dataset.csv` exceeds that, use Git LFS or put the download link above in this README and keep the notebook's `DATA_PATH` pointing to the downloaded file.

## How to run

### Anaconda
```
conda create -n fraud python=3.11 -y
conda activate fraud
conda install -y numpy pandas scipy scikit-learn matplotlib joblib jupyter
jupyter notebook
```
Open `fraud_detection_anaconda.ipynb`, set `DATA_PATH` in the first code cell to the dataset file, and use Kernel, then Restart & Run All. Runtime is about 2 minutes on a laptop CPU for the full file. Set `SAMPLE_FRAC = 0.3` for a faster test run.

### Google Colab
Open `fraud_detection_colab.ipynb`, choose Runtime, then Run all, and upload the dataset when prompted.

## Main results (test set: 209,715 transactions, 228 frauds)

| Model | ROC-AUC | PR-AUC |
|---|---|---|
| Stacked risk score | 0.9985 | 0.9910 |
| Random Forest | 0.9974 | 0.9880 |
| Logistic Regression | 0.9976 | 0.9652 |
| RBF-SVM | 0.9972 | 0.7631 |
| Naive Bayes | 0.9932 | 0.4236 |
| Isolation Forest | 0.9615 | 0.1430 |
| One-Class SVM | 0.8880 | 0.0540 |

The CRITICAL tier captured 225 of 228 frauds with 90% precision.

## Limitations

The data are synthetic and the simulated fraud follows a simple pattern (draining an account through TRANSFER or CASH_OUT), so these scores demonstrate the method and are not a prediction of real-world performance. Validation on real, consented data is required before any deployment.

## Demo

`score_transaction()` (last code section of the notebook) scores a single transaction and returns a risk score, tier and recommended action. [ADD LINK TO DEMO VIDEO, 5 minutes maximum, if recorded]

## References

See Section 11 of the report (IEEE format).
