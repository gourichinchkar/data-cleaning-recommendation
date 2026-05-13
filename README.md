# data-cleaning-recommendation
A Python project that generates automated data cleaning recommendations for datasets. It detects missing values, identifies outliers using the IQR method, and finds duplicate rows. Provides actionable suggestions to improve dataset quality and prepare data for analysis or modeling.

# Data Cleaning Recommendation

This project analyzes datasets and provides cleaning suggestions:
- Detects missing values
- Identifies outliers (IQR method)
- Finds duplicate rows

## Example Usage
import pandas as pd
import numpy as np

def data_cleaning_recommendations(df):
    recommendations = []

    # Missing values
    missing = df.isnull().sum()
    for col, count in missing.items():
        if count > 0:
            recommendations.append(f"Column '{col}' contains {count} missing values. "
                                   f"Recommendation: Fill missing values using mean/median/mode.")

    # Outlier detection (IQR method for numeric columns)
    numeric_cols = df.select_dtypes(include=[np.number]).columns
    for col in numeric_cols:
        Q1 = df[col].quantile(0.25)
        Q3 = df[col].quantile(0.75)
        IQR = Q3 - Q1
        outliers = ((df[col] < (Q1 - 1.5 * IQR)) | (df[col] > (Q3 + 1.5 * IQR))).sum()
        if outliers > 0:
            recommendations.append(f"Column '{col}' contains {outliers} outliers. "
                                   f"Recommendation: Consider removing or scaling values.")

    # Duplicates
    duplicates = df.duplicated().sum()
    if duplicates > 0:
        recommendations.append(f"Dataset contains {duplicates} duplicate rows. "
                               f"Recommendation: Remove duplicates.")

    return recommendations

data = {
    'Age': [25, 30, np.nan, 40, 35, np.nan, 28],
    'Salary': [30000, 50000, 700000, 45000, 48000, 52000, 60000],
    'Department': ['HR', 'IT', 'IT', 'Finance', None, 'HR', 'Finance']
}

df = pd.DataFrame(data)

recommendations = data_cleaning_recommendations(df)
print("Data Cleaning Recommendations:\n")
for rec in recommendations:
    print("-", rec)
