# ColumnTransformer-Handling-Multiple-Categorical-Feature
Learning Scikit-learn ColumnTransformer to apply Ordinal Encoding and One-Hot Encoding to categorical features in the Student Performance dataset.
# ColumnTransformer – Student Performance Dataset

## Overview
This notebook demonstrates how to use `ColumnTransformer` from Scikit-learn to preprocess multiple categorical features in the Student Performance dataset.

## Concepts Learned

- **Ordinal Encoding:** Converts ordered categorical data into numerical values.
- **One-Hot Encoding:** Converts nominal categorical data into numerical columns.
- **ColumnTransformer:** Applies different preprocessing techniques to different columns.
- **Remainder:** Uses `passthrough` to retain columns that are not explicitly transformed.
- **fit_transform() and transform():** Applies preprocessing to training and testing data correctly.

## Preprocessing Techniques

| Feature | Encoding Method |
|---|---|
| Parental level of education | Ordinal Encoding |
| Gender | One-Hot Encoding |
| Lunch | One-Hot Encoding |
| Race/Ethnicity | One-Hot Encoding |
| Test preparation course | One-Hot Encoding |

## Libraries Used
- Python
- Pandas
- NumPy
- Scikit-learn
- Jupyter Notebook

## Objective
To understand how different categorical features can be transformed using a single `ColumnTransformer` and prepare the dataset for machine learning.

## Learning Outcome
Learned to combine multiple encoding techniques using Scikit-learn's `ColumnTransformer` for efficient data preprocessing.
