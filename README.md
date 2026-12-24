# Credit Card Fraud Prediction using Artificial Intelligence

## Project Overview

A machine learning research project focused on identifying
fraudulent credit card transactions and addressing the
challenge of imbalanced datasets.

This project was developed as a team research project
at the Department of Computer Science, Faculty of Science,
Silpakorn University.

## Achievement

- 13th Asia Undergraduate Conference on Computing
  (AUCC 2025)
- Good Award — Oral Research Presentation
- February 19–21, 2025
- Article ID: O-DSA-0037

## Objectives

- Detect fraudulent credit card transactions.
- Investigate the impact of class imbalance.
- Compare machine learning classification models.
- Evaluate feature selection and oversampling techniques.

## Dataset

- Source: Kaggle Credit Card Fraud Detection
- Total transactions: 284,807
- Task: Binary Classification
- Classes: Fraudulent and Non-Fraudulent

## Technologies

- Python
- Google Colab
- Pandas
- NumPy
- Scikit-learn
- Imbalanced-learn
- Matplotlib
- Seaborn

## Machine Learning Models

1. Support Vector Machine (SVM)
2. K-Nearest Neighbors (KNN)
3. Logistic Regression
4. Decision Tree
5. Random Forest
6. Artificial Neural Network (ANN)

## Experimental Methods

### Method 1
Baseline classification using the original dataset.

### Method 2
Feature selection using RFE and ANOVA.

### Method 3
Feature selection combined with SMOTE to address
class imbalance.

## Evaluation Metrics

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

## Research Findings

The original conference paper reported that Random
Forest combined with SMOTE and ANOVA achieved the
highest accuracy among the evaluated configurations.

Further validation using leakage-safe preprocessing
and an untouched test set is recommended before
drawing conclusions about real-world performance.

## Source Code

The repository contains the original experimental scripts.

## Research Credit

Team research project, Silpakorn University.

Pawarisa Rattanathianthong — Co-author

## Award Certificate

![AUCC 2025 Good Award](awards/AUCC_Award-Cetificate.png)

## Installation

Clone the repository:

```bash
git clone https://github.com/pawarisa-rattanathianthong/Credit_card_fraud_detection.git
cd Credit_card_fraud_detection
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

## Running the Experiments

Obtain the original credit card transaction dataset (`creditcard.csv`) and update the dataset path in the Python scripts before running.

```bash
python src/method1.py
python src/medthod2.py
python src/medthod3.py
python src/medthod3_v.2.py
```

## Research Limitations

The original SMOTE experiments applied oversampling before splitting the dataset, which may introduce data leakage. The original source code is preserved for research documentation. Further independent evaluation is required.
