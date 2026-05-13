# data-cleaning-recommendation
A Python project that generates automated data cleaning recommendations for datasets. It detects missing values, identifies outliers using the IQR method, and finds duplicate rows. Provides actionable suggestions to improve dataset quality and prepare data for analysis or modeling.

# Data Cleaning Recommendation

This project analyzes datasets and provides cleaning suggestions:
- Detects missing values
- Identifies outliers (IQR method)
- Finds duplicate rows

## Example Usage
```python
import pandas as pd
import numpy as np
from data_cleaning import data_cleaning_recommendations

data = {
    'Age': [25, 30, np.nan, 40, 35, np.nan, 28],
    'Salary': [30000, 50000, 700000, 45000, 48000, 52000, 60000],
    'Department': ['HR', 'IT', 'IT', 'Finance', None, 'HR', 'Finance']
}

df = pd.DataFrame(data)
recommendations = data_cleaning_recommendations(df)
for rec in recommendations:
    print("-", rec)
