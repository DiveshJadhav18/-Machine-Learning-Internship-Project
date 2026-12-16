# Week 3 – Train Two Machine Learning Models

## 📌 Overview

This project is part of my Machine Learning Internship. The objective of Week 3 is to train, evaluate, and compare two machine learning classification models using the **Credit Card Approval / Credit History Dataset**.

The project uses applicant information from `application_record.csv` and credit history information from `credit_record.csv` to classify applicants based on whether they have a history of delayed payments.

## 🎯 Objectives

- Prepare and combine applicant and credit history datasets.
- Perform Exploratory Data Analysis (EDA).
- Define a binary classification target.
- Train Logistic Regression and Random Forest models.
- Evaluate both models using classification metrics.
- Compare model performance and identify the better-performing model.

## 📂 Dataset

Two datasets are used:

| Dataset | Description |
|---|---|
| `application_record.csv` | Contains applicant details such as income, education, family status, occupation, and employment information. |
| `credit_record.csv` | Contains monthly credit history and repayment status for applicants. |

The datasets are joined using the `ID` column.

## ⚙️ Data Preprocessing

The following preprocessing steps were performed:

1. Removed duplicate applicant records using the `ID` column.
2. Aggregated monthly credit history into one record per applicant.
3. Created a binary target variable:
   - `0` – Non-delinquent: No recorded overdue status.
   - `1` – Delinquent: At least one overdue status (1–5).
4. Excluded applicants whose credit history contained only `X` statuses.
5. Converted `DAYS_BIRTH` into `AGE_YEARS`.
6. Converted `DAYS_EMPLOYED` into `EMPLOYMENT_YEARS`.
7. Treated the special `365243` employment value as missing.
8. Handled missing numerical values using median imputation.
9. Handled missing categorical values using the `Unknown` category.
10. Applied StandardScaler to numerical features.
11. Applied One-Hot Encoding to categorical features.

Preprocessing was fitted on the training data to avoid data leakage.

## 📊 Exploratory Data Analysis (EDA)

Important findings:

- The merged dataset contains **33,110 applicants**.
- Non-delinquent applicants: **28,819 (87.04%)**.
- Delinquent applicants: **4,291 (12.96%)**.
- Approximately **31.33%** of applicants had missing occupation information.
- The special employment value `365243` was identified and treated as missing.
- The dataset showed class imbalance, so balanced class weights were used during model training.

## 🤖 Models Implemented

### 1. Logistic Regression

Logistic Regression was used as the baseline classification model. It estimates the probability that an applicant belongs to the delinquent or non-delinquent class.

### 2. Random Forest Classifier

Random Forest was used as the second model. It combines multiple decision trees to improve classification performance and capture more complex patterns in the data.

## 📈 Model Evaluation

Both models were evaluated using Accuracy, Precision, Recall, and F1-Score.

| Evaluation Metric | Logistic Regression | Random Forest |
|---|---:|---:|
| Accuracy | 56.18% | 83.89% |
| Precision | 14.19% | 40.42% |
| Recall | 47.20% | 51.40% |
| F1-Score | 21.82% | 45.25% |

### Confusion Matrices

**Logistic Regression**

| | Predicted Non-delinquent | Predicted Delinquent |
|---|---:|---:|
| Actual Non-delinquent | 3315 | 2449 |
| Actual Delinquent | 453 | 405 |

**Random Forest**

| | Predicted Non-delinquent | Predicted Delinquent |
|---|---:|---:|
| Actual Non-delinquent | 5114 | 650 |
| Actual Delinquent | 417 | 441 |

## 🏆 Model Comparison and Conclusion

Random Forest performed better than Logistic Regression across all four evaluation metrics.

- Random Forest achieved **83.89% accuracy**.
- Its precision was **40.42%**, compared with 14.19% for Logistic Regression.
- Its recall was **51.40%**, meaning it identified a larger proportion of delinquent applicants.
- Its F1-score of **45.25%** was higher than Logistic Regression's 21.82%.

Therefore, Random Forest was the better-performing model for this experiment.

However, the precision and F1-score show that there is still room for improvement. The model should not be considered production-ready.

**Important limitation:** The target represents delinquency found anywhere in the observed credit history. This experiment classifies historical credit behaviour; it does not establish that the model can predict future loan defaults.

## 🛠️ Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## 📚 Learning Outcomes

Through this assignment, I learned how to:

- Perform EDA on real-world datasets.
- Combine multiple datasets using a common identifier.
- Create a target variable for classification.
- Handle missing values and categorical data.
- Build preprocessing pipelines.
- Train Logistic Regression and Random Forest models.
- Evaluate classification models using multiple metrics.
- Compare models and interpret their performance.

---

**Machine Learning Internship – Week 3**  
**Task: Train Two Models and Compare Their Performance**
