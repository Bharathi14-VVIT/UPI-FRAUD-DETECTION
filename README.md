# UPI Fraud Detection

**UPI Fraud Detection** is a machine learning project that detects potentially fraudulent Unified Payments Interface (UPI) transactions. The repository contains data preprocessing, exploratory data analysis, model training, evaluation, and inference scripts — plus notebooks and a simple demo to showcase results.

---

## 🚀 Project Overview

Digital payments via UPI have grown rapidly — but so have fraud attempts. This project builds and evaluates machine learning models to classify UPI transactions as `fraud` or `legitimate`. The goals are:

* Build an accurate, robust classifier for UPI fraud detection.
* Demonstrate end-to-end pipeline: data cleaning → feature engineering → model training → evaluation → deployment-ready inference.
* Provide reproducible code and documentation for researchers and engineers.

---

## 🔍 Key Features

* Data preprocessing and cleaning
* Feature engineering focused on temporal and behavioral features
* Handling imbalanced classes (oversampling, undersampling, class weights)
* Baseline and advanced models (Logistic Regression, Random Forest, XGBoost, LightGBM)
* Model evaluation with precision, recall, F1-score, ROC-AUC, and confusion matrix
* Jupyter notebooks for EDA and experimentation
* Example inference script for batch scoring

---

## 📁 Repository Structure

```
UPI-Fraud-Detection/
├── README.md
├── data/
│   ├── raw/                # raw dataset (not committed if large)
│   ├── processed/          # processed data used for training
│   └── sample_transactions.csv  # small sample for quick tests
├── notebooks/
│   ├── 01_EDA.ipynb
│   ├── 02_feature_engineering.ipynb
│   └── 03_modeling.ipynb
├── src/
│   ├── data_processing.py  # cleaning & feature engineering functions
│   ├── train.py            # training pipeline CLI
│   ├── inference.py        # batch/online inference helper
│   └── utils.py            # helper utilities
├── models/                 # saved model artifacts (.pkl, .joblib)
├── reports/
│   └── figures/            # plots and evaluation images
├── requirements.txt
└── experiments/            # experiment logs and notebooks
```

---

## 🧩 Data

> **Note:** The dataset used for this project may contain sensitive financial information. Do not commit raw or personally identifiable information to the repository.

Suggested dataset fields (example):

* `transaction_id` — unique ID
* `timestamp` — transaction datetime
* `payer_id` — anonymized payer identifier
* `payee_id` — anonymized payee identifier
* `amount` — transaction amount
* `merchant_category` — merchant / UPI handle category
* `transaction_type` — `payment`, `refund`, `collect`, etc.
* `device_id` — anonymized device or app identifier
* `location` — city or geolocation (anonymized)
* `is_fraud` — label (0 = non-fraud, 1 = fraud)

If using a third-party dataset, include a `data/README.md` explaining source, license, and how to obtain it.

---

## 🛠️ Installation

Create a virtual environment and install dependencies:

```bash
python -m venv venv
source venv/bin/activate   # macOS / Linux
venv\Scripts\activate     # Windows
pip install -r requirements.txt
```

`requirements.txt` should include common packages such as:

```
pandas
numpy
scikit-learn
xgboost
lightgbm
matplotlib
seaborn
jupyterlab
imbalanced-learn
joblib
```

---

## 🧹 Data preprocessing

Main steps included in `src/data_processing.py`:

1. Load raw data safely (no PII committed)
2. Handle missing values (drop or impute depending on column)
3. Convert `timestamp` to datetime and extract:

   * hour of day, day of week, is\_weekend
   * time since last transaction for payer (temporal behavior)
4. Transaction amount transformations (log/clip)
5. Encode categorical features (target encoding / one-hot / frequency encoding)
6. Aggregate behavioral features per user (e.g., avg\_amount\_7d)
7. Split into train/validation/test while preserving time order (time-based split)

---

## ⚖️ Handling Class Imbalance

Fraud is rare. The repo demonstrates strategies such as:

* Resampling: SMOTE, ADASYN, random oversampling/undersampling
* Using class weights in model training
* Precision/Recall optimization and threshold tuning

---

## 🧪 Modeling & Evaluation

* Baseline models: Logistic Regression with regularization
* Tree-based models: Random Forest, XGBoost, LightGBM
* Evaluation metrics: Precision, Recall, F1-score, PR-AUC, ROC-AUC
* Use stratified or time-based validation to avoid leakage
* Example evaluation is in `notebooks/03_modeling.ipynb`

---

## ▶️ Training

Basic training command (example):

```bash
python src/train.py --config configs/exp1.yaml
```

`train.py` will:

* Load `data/processed/train.csv`
* Train model(s) according to config
* Save best model in `models/` and logs in `experiments/`

---

## ▶️ Inference

Batch inference example:

```bash
python src/inference.py --model models/lgbm_v1.joblib --input data/processed/new_transactions.csv --output reports/predictions.csv
```

`inference.py` will output probabilities and predicted labels with a chosen threshold.

---

## 📊 Results & Analysis

Include a short summary of model performance in `reports/README.md` with key metrics and confusion matrix images. Keep model cards (hyperparameters, training data period) for reproducibility.

---

## 🧾 Reproducibility

* Fix random seeds (`numpy`, `random`, `scikit-learn`) in training scripts
* Save the training configuration (yaml/json) with each experiment
* Use versioned datasets or store dataset retrieval steps in `data/README.md`

---

## 🔐 Privacy & Ethics

* This project deals with financial data. Follow privacy best practices:

  * Never store PII in the repo
  * Anonymize or aggregate user identifiers
  * Follow regulations and obtain permissions for usi
