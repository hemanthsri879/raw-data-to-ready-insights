# Raw-Data-To-Ready-Insights

From raw data to ready insights — a beginner-friendly Data Cleaning, Exploratory Data Analysis (EDA), and Data Visualization pipeline built using Python, Pandas, Matplotlib, and Seaborn.

This project demonstrates how to transform raw datasets into meaningful insights by handling missing values, removing duplicates, standardizing formats, and creating visualizations.

---

# Data Science Internship Tasks

This repository covers all three core data science tasks:

1. Data Cleaning & Preprocessing
2. Exploratory Data Analysis (EDA)
3. Data Visualization

---

## Project Structure

```text
Raw-Data-To-Ready-Insights/
│
├── README.md
│
├── dataset/
│   └── raw_data.csv
│
├── notebook/
│   └── level1_tasks.ipynb
│
├── outputs/
│   ├── histogram.png
│   ├── boxplot.png
│   ├── correlation_heatmap.png
│   ├── bar_plot.png
│   ├── line_chart.png
│   └── scatter_plot.png
│
└── cleaned_dataset.csv
```

---

## Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn

---

## Installation

Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn
```

---

## Import Required Libraries

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
```

---

## Dataset

You can use any dataset containing:

- Missing values
- Duplicate records
- Inconsistent formats

### Recommended Datasets

#### Titanic Dataset

```text
C:\Users\SIVA PRASAD\Downloads\Titanic-Dataset.csv
```

#### Superstore Sales Dataset

```text
C:\Users\SIVA PRASAD\Downloads\Sample - Superstore.csv.zip
```

#### Alternative

Any retail, sales, or customer dataset from Kaggle.

---

# Task 1: Data Cleaning & Preprocessing

### Load Dataset

```python
df = pd.read_csv('dataset.csv')
```

### Initial Exploration

```python
print(df.shape)
df.info()
df.head()
```

### Check Missing Values

```python
print(df.isnull().sum())
```

### Handle Missing Values

```python
for col in df.columns:
    if df[col].dtype in ['float64', 'int64']:
        df[col] = df[col].fillna(df[col].median())
    else:
        df[col] = df[col].fillna(df[col].mode()[0])
```

### Remove Duplicate Rows

```python
before = len(df)

df = df.drop_duplicates()

print(f"Removed {before - len(df)} duplicate rows")
```

### Standardize Formats

```python
# Example

# df['date_col'] = pd.to_datetime(df['date_col'], errors='coerce')

# df['category_col'] = df['category_col'].str.strip().str.lower()
```

### Save Cleaned Dataset

```python
df.to_csv('cleaned_dataset.csv', index=False)
```

### Outcomes

- Missing values handled
- Duplicate rows removed
- Data formats standardized
- Clean dataset generated

---

# Task 2: Exploratory Data Analysis (EDA)

### Load Cleaned Dataset

```python
df = pd.read_csv('cleaned_dataset.csv')
```

### Summary Statistics

```python
print(df.describe())

print(df.mode().iloc[0])
```

### Histogram

```python
df['numeric_column'].hist(bins=30)

plt.title('Distribution of numeric_column')
plt.xlabel('numeric_column')
plt.ylabel('Frequency')

plt.savefig('histogram.png')
plt.show()
```

### Boxplot

```python
sns.boxplot(x=df['numeric_column'])

plt.title('Boxplot of numeric_column')

plt.savefig('boxplot.png')
plt.show()
```

### Scatter Plot

```python
sns.scatterplot(
    x='feature_1',
    y='feature_2',
    data=df
)

plt.title('feature_1 vs feature_2')

plt.savefig('scatter_eda.png')
plt.show()
```

### Correlation Heatmap

```python
corr = df.select_dtypes(include=[np.number]).corr()

sns.heatmap(
    corr,
    annot=True,
    cmap='coolwarm'
)

plt.title('Correlation Heatmap')

plt.savefig('correlation_heatmap.png')
plt.show()
```

### Key EDA Activities

- Statistical summary
- Distribution analysis
- Outlier detection
- Feature relationship analysis
- Correlation analysis

---

# Task 3: Data Visualization

### Bar Plot

```python
df['category_column'].value_counts().plot(
    kind='bar',
    color='teal'
)

plt.title('Count by Category')
plt.xlabel('Category')
plt.ylabel('Count')

plt.savefig('bar_plot.png')
plt.show()
```

### Line Chart

```python
df.groupby('date_col')['value_column'].sum().plot(
    kind='line'
)

plt.title('Trend Over Time')
plt.xlabel('Date')
plt.ylabel('Value')

plt.savefig('line_chart.png')
plt.show()
```

### Scatter Plot

```python
plt.scatter(
    df['feature_1'],
    df['feature_2'],
    alpha=0.6
)

plt.title('Feature 1 vs Feature 2')
plt.xlabel('Feature 1')
plt.ylabel('Feature 2')

plt.legend(['Data Points'])

plt.savefig('scatter_plot.png')
plt.show()
```

### Visualizations Created

- Histogram
- Boxplot
- Correlation Heatmap
- Bar Plot
- Line Chart
- Scatter Plot

---

# Results

After completing this project:

✔ Raw data was cleaned and prepared for analysis

✔ Missing values and duplicates were handled

✔ Statistical patterns and relationships were explored

✔ Visual insights were generated using charts and graphs

✔ Actionable insights were derived from the dataset

---

# Future Improvements

- Feature Engineering
- Advanced EDA Techniques
- Interactive Dashboards using Power BI
- Machine Learning Model Building
- Automated Data Cleaning Pipelines

---

