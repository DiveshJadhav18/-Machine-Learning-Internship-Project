# Week 2 – Prepare the Data

## Overview
This task focuses on preparing the `application_record.csv` dataset for a future Machine Learning workflow. The main objective is to clean the dataset, handle missing values, encode categorical variables, scale numerical features, split the data into training and testing sets, and identify five important features.

## Objectives
- Handle missing values in the dataset.
- Convert categorical text columns into numerical representations.
- Scale numerical features.
- Split the dataset into 80% training data and 20% testing data.
- Select five relevant features and explain their importance.

## Dataset
**Dataset Name:** `application_record.csv`

The dataset contains applicant information such as income, age, education, occupation, family details and housing information.

The `ID` column was excluded because it is only a record identifier and does not represent a meaningful applicant characteristic.

## Data Preprocessing

### 1. Handling Missing Values
- Missing values in `OCCUPATION_TYPE` were replaced with `Unknown`.
- Numerical missing values were handled using median imputation.
- This approach helps preserve records instead of unnecessarily deleting them.

### 2. Feature Engineering
Two new features were created:

- **AGE_YEARS:** Converted `DAYS_BIRTH` into age in years.
- **EMPLOYMENT_YEARS:** Converted valid `DAYS_EMPLOYED` values into years. The special value `365243` was treated as missing.

The original day-based columns were removed after creating the new features.

### 3. Encoding Categorical Variables
One-Hot Encoding was applied to convert categorical columns into numerical indicator columns.

The encoder was configured with `handle_unknown='ignore'` to handle categories that may appear only in the testing dataset.

### 4. Scaling Numerical Features
`StandardScaler` was used to standardize numerical features so that they have comparable scales.

### 5. Train-Test Split
The dataset was divided into:
- 80% Training Data
- 20% Testing Data

The preprocessing pipeline was fitted only on training data and then applied to testing data to prevent data leakage.

## Five Selected Features

| Feature | Reason |
|---|---|
| `AMT_INCOME_TOTAL` | Represents the applicant's total income. |
| `AGE_YEARS` | Represents the applicant's age in years. |
| `EMPLOYMENT_YEARS` | Represents the duration of employment. |
| `NAME_EDUCATION_TYPE` | Provides information about the applicant's education level. |
| `OCCUPATION_TYPE` | Provides information about the applicant's occupation. |

These features were selected based on domain understanding, not model-generated feature-importance scores.

## Results

| Description | Result |
|---|---:|
| Training Records | 159,567 |
| Testing Records | 39,892 |
| Total Records Used | 199,459 |
| Processed Training Shape | (159567, 55) |
| Processed Testing Shape | (39892, 55) |

Both processed datasets contain 55 features.

## Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- Google Colab
- Jupyter Notebook

## Project Files
- `Week2_Prepare_Data.ipynb` – Notebook containing the preprocessing code and execution results.
- `Week2_Prepare_Data_Report_Final.docx` – Detailed report describing the task and its results.

## Important Note
The current `application_record.csv` dataset does not contain an explicit target column, such as loan approval or default status. Therefore, this task focuses on data preparation and does not include supervised model training or evaluation.

## Conclusion
The dataset was successfully prepared through missing-value handling, feature engineering, categorical encoding, numerical scaling and an 80/20 train-test split. The resulting data is ready for a future machine learning modelling stage once an appropriate target variable is available.
