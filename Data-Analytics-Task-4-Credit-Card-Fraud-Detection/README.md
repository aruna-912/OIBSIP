# Credit Card Fraud Detection Using Machine Learning

## Project Overview

This project develops a machine learning-based system to classify credit card transactions as:

- **0 – Normal transaction**
- **1 – Fraudulent transaction**

The notebook uses the Credit Card Fraud Detection dataset and compares two classification algorithms: **Logistic Regression** and **Random Forest**. It also explores the dataset, handles class imbalance using SMOTE, evaluates model performance, and saves the trained models for later use.

## Objectives

- Explore and understand the transaction dataset.
- Identify missing values and remove duplicate records.
- Study the distribution of normal and fraudulent transactions.
- Handle the highly imbalanced target classes.
- Train Logistic Regression and Random Forest classifiers.
- Evaluate the models using metrics suitable for imbalanced classification.
- Identify important features and save the trained models.

## Dataset

The notebook expects a CSV file named:

```text
creditcard.csv
```

Place it in the **same folder as the Jupyter Notebook**.

The CSV must contain:
- `Time` – elapsed time value recorded for each transaction.
- `Amount` – transaction amount.
- `V1` to `V28` – anonymized numerical features.
- `Class` – target label (`0` for normal and `1` for fraud).

The notebook initially loads the file with:

```python
df = pd.read_csv("creditcard.csv")
```

If your CSV is stored in another folder, update this path to its correct location.

> **Dataset note:** The notebook's preprocessing removes duplicate rows. Therefore, the number of records used for analysis may be lower than the original CSV row count.

## Project Workflow

1. **Import libraries** – Load the data analysis, visualization, machine learning, and imbalanced-learning libraries.
2. **Load the dataset** – Read `creditcard.csv` into a pandas DataFrame.
3. **Initial inspection** – Check the dataset shape, column information, and data types.
4. **Data cleaning** – Check missing values, identify duplicate records, remove duplicates, and reset the index.
5. **Exploratory Data Analysis (EDA)** – Examine class distribution, transaction amounts, and transaction-time patterns using charts.
6. **Class imbalance demonstration** – Show why accuracy alone can be misleading when fraud cases are rare.
7. **Preprocessing** – Separate input features (`X`) from the target (`y`) and split the data into training and testing sets using an 80:20 stratified split.
8. **SMOTE** – Apply Synthetic Minority Over-sampling Technique to the training data only.
9. **Model training** – Train Logistic Regression and Random Forest classifiers.
10. **Prediction and evaluation** – Generate predictions and compare Accuracy, Precision, Recall, F1-score, and ROC-AUC.
11. **Model analysis** – Plot confusion matrices, ROC curves, Precision-Recall curves, the Precision-Recall trade-off, and Random Forest feature importance.
12. **Model saving** – Save both trained pipelines using Joblib.

## Algorithms and Techniques

### Logistic Regression
A supervised classification algorithm that estimates the probability that a transaction belongs to the fraud class. The notebook uses a pipeline with feature preprocessing, SMOTE, and Logistic Regression.

### Random Forest
An ensemble classifier that combines multiple decision trees. The notebook uses `class_weight='balanced_subsample'` to give additional weight to the minority class in tree samples.

### SMOTE
SMOTE generates synthetic minority-class examples to help address class imbalance. In this notebook, it is applied only to the training data to avoid leaking information from the test set into training.

### Feature scaling
`StandardScaler` is used for the `Time` and `Amount` columns. The remaining features are passed through without scaling by the configured column transformer.

## Evaluation Metrics

| Metric | Meaning |
|---|---|
| Accuracy | Overall proportion of correctly classified transactions. |
| Precision | Proportion of transactions predicted as fraud that are actually fraud. |
| Recall | Proportion of actual fraud cases correctly detected. |
| F1-score | Harmonic mean of precision and recall. |
| ROC-AUC | Measures how well the model separates the two classes across thresholds. |
| Average Precision | Summarizes the Precision-Recall curve. |

Because fraudulent transactions are a very small part of the dataset, **accuracy should not be considered on its own**. Precision, recall, F1-score, ROC-AUC, Average Precision, and the confusion matrix provide additional insight.

## Technologies and Libraries

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- imbalanced-learn
- Joblib

## Installation

Use Python 3.9 or later where possible. Install the required packages in your active Python environment:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn imbalanced-learn joblib jupyter
```

If you use Anaconda, activate the environment in which you intend to run Jupyter before installing the packages.

## How to Run

1. Download or copy this project folder to your computer.
2. Make sure `Fraud_detection.ipynb` and `creditcard.csv` are in the same folder.
3. Open a terminal or Anaconda Prompt in that folder.
4. Start Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

5. Open `Fraud_detection.ipynb`.
6. Run the notebook cells from top to bottom.
7. Review the printed evaluation metrics and visualizations.
8. At the end, confirm that the model files have been created.

## Expected Project Files

After running the notebook successfully, the folder should contain:

```text
Fraud-Detection/
│
├── Fraud_detection.ipynb
├── creditcard.csv
├── README.md
├── logistic_regression_fraud_model.pkl
└── random_forest_fraud_model.pkl
```

The two `.pkl` files are generated when the model-saving cell runs. They do not need to exist before starting the notebook.

## Using the Saved Models

The notebook saves the complete trained pipelines, including preprocessing and (for Logistic Regression) the SMOTE training step, with Joblib. To load a saved model later:

```python
import joblib

lr_model = joblib.load("logistic_regression_fraud_model.pkl")
rf_model = joblib.load("random_forest_fraud_model.pkl")
```

For new transaction data, provide the same input feature columns used during training, excluding `Class` and the EDA-only `Hour` column.

```python
prediction = rf_model.predict(new_transactions)
fraud_probability = rf_model.predict_proba(new_transactions)[:, 1]
```

`new_transactions` should be a pandas DataFrame with the same feature names and compatible data format as the training features.

## Important Notes and Limitations

- The dataset's `V1`–`V28` columns are anonymized PCA-transformed features; their original financial meanings are not directly available in the notebook.
- The `Hour` column is created from `Time` for exploratory analysis only. The notebook removes it before model training.
- The hourly values are approximate intervals derived from elapsed seconds, not actual clock times.
- SMOTE is applied to the training data only. The test set retains its original class distribution for evaluation.
- The notebook compares two models; the best model should be selected using the evaluation results and the operational cost of false positives and false negatives, not accuracy alone.
- This is an educational machine learning project, not a production-ready banking fraud prevention service. Real deployment requires additional validation, monitoring, security, privacy controls, and review of false alerts.

## Conclusion

The project demonstrates an end-to-end machine learning workflow for credit card fraud detection. It includes data cleaning, exploratory analysis, class-imbalance handling, model training, evaluation, visualization, and model persistence. Comparing Logistic Regression with Random Forest helps illustrate different approaches to detecting rare fraudulent transactions.

---

**Project notebook:** `Fraud_detection.ipynb`  
**Dataset file required to run:** `creditcard.csv`
