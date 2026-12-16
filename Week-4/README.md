# Week 4 – Improve and Present

## 📌 Overview

This project is part of my Machine Learning Internship. The objective of Week 4 is to improve the best-performing machine learning model from Week 3, compare its performance before and after improvement, identify important features, and present the results in a simple way for non-technical stakeholders.

In Week 3, Random Forest performed better than Logistic Regression. Therefore, Random Forest was selected for further improvement using hyperparameter tuning and feature engineering.

The project focuses on classifying applicants based on their historical credit repayment behaviour.

## 🎯 Objectives

- Improve the existing Random Forest model using two different techniques.
- Apply GridSearchCV for hyperparameter tuning.
- Create additional meaningful features through feature engineering.
- Compare the baseline and improved model performance.
- Identify the most important features using Random Forest feature importance.
- Create a feature importance visualization.
- Prepare a management summary explaining the problem, results, and limitations.

## 📂 Dataset

Two datasets were used:

| Dataset | Description |
|---|---|
| `application_record.csv` | Contains applicant information such as income, education, occupation, family status, and employment details. |
| `credit_record.csv` | Contains monthly credit repayment history and payment status. |

Both datasets were joined using the common `ID` column.

After removing duplicate applicant IDs and aggregating credit history, the final modelling dataset contained **33,110 applicants**.

## ⚙️ Data Preparation

The following steps were performed:

1. Removed duplicate applicant records.
2. Aggregated monthly credit history at the applicant level.
3. Created a binary target variable:
   - `0` – Non-delinquent: No recorded overdue status.
   - `1` – Delinquent: At least one overdue status from 1 to 5.
4. Excluded applicants whose credit history contained only `X` statuses.
5. Created `AGE_YEARS` from `DAYS_BIRTH`.
6. Created `EMPLOYMENT_YEARS` from `DAYS_EMPLOYED`.
7. Treated the special employment value `365243` as missing.
8. Used median imputation for numerical features.
9. Used the `Unknown` category for missing categorical values.
10. Applied StandardScaler and One-Hot Encoding.
11. Divided the data into 80% training and 20% testing using stratified sampling.

### Target Distribution

| Class | Applicants | Percentage |
|---|---:|---:|
| Non-delinquent | 28,819 | 87.04% |
| Delinquent | 4,291 | 12.96% |
| **Total** | **33,110** | **100%** |

## 🤖 Model Selected

**Random Forest Classifier**

Random Forest was selected because it achieved better performance than Logistic Regression in Week 3.

The Week 3 baseline performance was:

- Accuracy: 83.89%
- Precision: 40.42%
- Recall: 51.40%
- F1-score: 45.25%

## 🚀 Model Improvement Techniques

### 1. Hyperparameter Tuning using GridSearchCV

GridSearchCV was used to find better Random Forest hyperparameters.

Parameters tested:

| Parameter | Values Tested |
|---|---|
| `n_estimators` | 100, 160 |
| `max_depth` | None, 18 |
| `min_samples_leaf` | 2 |

A stratified 2-fold cross-validation strategy was used, with F1-score as the selection metric because the dataset contains fewer delinquent applicants than non-delinquent applicants.

The best parameters found were:

- Number of trees: 160
- Maximum depth: None
- Minimum samples per leaf: 2

### 2. Feature Engineering

Three additional features were created to provide more information about applicants:

| New Feature | Description |
|---|---|
| `INCOME_PER_FAMILY_MEMBER` | Total applicant income divided by family size. |
| `EMPLOYMENT_TO_AGE_RATIO` | Employment years divided by age in years. |
| `CHILDREN_PER_FAMILY_MEMBER` | Number of children divided by family size. |

These features were created using applicant information only. Credit status columns were not used as model inputs because they were used to define the target variable.

## 📊 Model Performance Comparison

The baseline and improved models were evaluated on the same held-out test set.

| Model | Accuracy | Precision | Recall | F1-score |
|---|---:|---:|---:|---:|
| Week 3 Baseline Random Forest | 83.89% | 40.42% | 51.40% | 45.25% |
| GridSearchCV Tuned Random Forest | 83.92% | 40.44% | 51.05% | 45.13% |
| Feature-Engineered Random Forest | **84.01%** | **40.77%** | **51.75%** | **45.61%** |

### Results and Interpretation

- GridSearchCV slightly increased accuracy but did not improve the F1-score.
- Feature engineering achieved the highest accuracy, precision, recall, and F1-score among the three experiments.
- The F1-score improved from 45.25% to 45.61%.
- The improvement was modest, so further experimentation is needed.

## 📈 Feature Importance Analysis

Random Forest feature importance was used to identify the features that contributed most to the model's decisions.

A horizontal bar chart was generated to display the top 10 important features.

The chart uses mean decrease in impurity as the feature importance measure.

**Important:** Feature importance indicates how the model uses features for its predictions. It does not establish causation or prove that a particular feature directly causes delinquency.

## 👨‍💼 Management Summary

The project explores whether applicant information can help distinguish people with a recorded history of overdue credit payments from those without such a record.

Applicant details and monthly credit history were combined to create a dataset of 33,110 applicants. Random Forest was selected as the best model from Week 3 and improved using GridSearchCV and feature engineering.

The feature-engineered model achieved 84.01% accuracy and a 45.61% F1-score. Although this was the best result in the experiment, the improvement over the baseline was relatively small.

The model has limitations because the target represents historical delinquency rather than verified future loan defaults. It should not be used as the sole basis for real lending decisions.

## 🛠️ Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Random Forest
- GridSearchCV
- Jupyter Notebook


## 📚 Learning Outcomes

Through this assignment, I learned how to:

- Improve a machine learning model through hyperparameter tuning.
- Use GridSearchCV for parameter selection.
- Perform feature engineering to create meaningful input variables.
- Compare model performance before and after improvement.
- Interpret Random Forest feature importance.
- Create visualizations to communicate model results.
- Explain machine learning findings to non-technical stakeholders.
- Identify limitations and risks before considering real-world model use.

---

**Machine Learning Internship – Week 4**  
**Task: Improve and Present the Machine Learning Model**
