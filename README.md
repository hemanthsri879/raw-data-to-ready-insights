# raw-data-to-ready-insights
From raw data to ready insights — a beginner-friendly data cleaning, exploratory data analysis (EDA), and visualization pipeline built with Python, pandas, matplotlib, and seaborn. Covers handling missing values, duplicates, inconsistent formats, and building clear visual insights.
# Data Science Internship – Level 1 (Basic): Start-to-End Guide

Covers all 3 tasks: **Data Cleaning → EDA → Data Visualization → GitHub → LinkedIn**

## Step 0: Set Up Your Environment 
```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
```
All these libraries are pre-installed on Colab. If working locally instead, run:
```bash
pip install pandas numpy matplotlib seaborn
```

---

## Step 1: Get a Dataset (10 min)

You need a **messy, real-world-ish dataset** (missing values + duplicates + inconsistent formats).

**Option A — Reuse your existing retail e-commerce dataset.** You already built a full cleaning → EDA → visualization pipeline on a synthetic Indian retail dataset — that already matches this exact task scope. Just re-run/tidy that code under this new project structure. Fastest path.

**Option B — Pick a fresh one from Kaggle** (common choices interns use for this exact task set):
- Titanic dataset — https://www.kaggle.com/datasets/yasserh/titanic-dataset
- Superstore Sales — https://www.kaggle.com/datasets/vivek468/superstore-dataset-final
- Any Indian retail/sales dataset (fits your niche better for job-market relevance)

Download the CSV, upload it to Colab (folder icon on the left → upload), rename the path in the code below.

---

## Step 2: Task 1 — Data Cleaning & Preprocessing

```python
# Load the dataset
df = pd.read_csv('your_dataset.csv')

# First look
print(df.shape)
df.info()
df.head()

# Check missing values
print(df.isnull().sum())

# Handle missing values
for col in df.columns:
    if df[col].dtype in ['float64', 'int64']:
        df[col] = df[col].fillna(df[col].median())      # numeric → median
    else:
        df[col] = df[col].fillna(df[col].mode()[0])      # categorical → mode

# Remove duplicate rows
before = len(df)
df = df.drop_duplicates()
print(f"Removed {before - len(df)} duplicate rows")

# Standardize formats (uncomment/adjust to your columns)
# df['date_col'] = pd.to_datetime(df['date_col'], errors='coerce')
# df['category_col'] = df['category_col'].str.strip().str.lower()

# Save cleaned version
df.to_csv('cleaned_dataset.csv', index=False)
```

**What to note down for your README:** how many missing values you found, how you handled them, how many duplicates you removed.

---

## Step 3: Task 2 — Exploratory Data Analysis (EDA)

```python
df = pd.read_csv('cleaned_dataset.csv')

# Summary statistics
print(df.describe())
print(df.mode().iloc[0])

# Distribution — histogram
df['numeric_column'].hist(bins=30)
plt.title('Distribution of numeric_column')
plt.xlabel('numeric_column'); plt.ylabel('Frequency')
plt.savefig('histogram.png')
plt.show()

# Boxplot (spot outliers)
sns.boxplot(x=df['numeric_column'])
plt.title('Boxplot of numeric_column')
plt.savefig('boxplot.png')
plt.show()

# Scatter plot between two numeric features
sns.scatterplot(x='feature_1', y='feature_2', data=df)
plt.title('feature_1 vs feature_2')
plt.savefig('scatter_eda.png')
plt.show()

# Correlation heatmap
corr = df.select_dtypes(include=[np.number]).corr()
sns.heatmap(corr, annot=True, cmap='coolwarm')
plt.title('Correlation Heatmap')
plt.savefig('correlation_heatmap.png')
plt.show()
```

**What to note down:** 2-3 real patterns you found (e.g. "X and Y are strongly correlated", "most values cluster around Z").

---

## Step 4: Task 3 — Data Visualization

```python
# Bar plot
df['category_column'].value_counts().plot(kind='bar', color='teal')
plt.title('Count by Category')
plt.xlabel('Category'); plt.ylabel('Count')
plt.savefig('bar_plot.png')
plt.show()

# Line chart (trend over time)
df.groupby('date_col')['value_column'].sum().plot(kind='line')
plt.title('Trend Over Time')
plt.xlabel('Date'); plt.ylabel('Value')
plt.savefig('line_chart.png')
plt.show()

# Scatter plot with full labeling
plt.scatter(df['feature_1'], df['feature_2'], alpha=0.6)
plt.title('Feature 1 vs Feature 2')
plt.xlabel('Feature 1'); plt.ylabel('Feature 2')
plt.legend(['Data points'])
plt.savefig('scatter_plot.png')
plt.show()
```

Keep the `.png` files — you'll attach these to your LinkedIn post and GitHub README.

---

## Step 5: Organize Your GitHub Repo

Suggested structure:
```
data-science-level1/
├── README.md
├── dataset/
│   └── raw_data.csv
├── notebook/
│   └── level1_tasks.ipynb
└── outputs/
    ├── histogram.png
    ├── boxplot.png
    ├── correlation_heatmap.png
    └── bar_plot.png
```

README.md template:
```markdown
# Data Science Internship — Level 1 (Basic)

## Task 1: Data Cleaning & Preprocessing
- Dataset: [name/source/link]
- Missing values handled: [method used]
- Duplicates removed: [count]

## Task 2: Exploratory Data Analysis
- Key findings: [2-3 bullet points]

## Task 3: Data Visualization
- Charts created: bar plot, line chart, scatter plot

## Tools
Python, pandas, matplotlib, seaborn
```

---

## Step 6: Push to GitHub

```bash
git init
git add .
git commit -m "Level 1: Data cleaning, EDA, and visualization tasks"
git branch -M main
git remote add origin https://github.com/hemanthsri879/data-science-level1.git
git push -u origin main
```

---

## Step 7: Post on LinkedIn

Use the **"Completed all 3 tasks"** post draft from earlier. Before posting:
- [ ] Replace `[add your GitHub link]` with your actual repo URL
- [ ] Attach 1-2 of your saved `.png` charts as images
- [ ] Tag the company page if this is a formal internship program
- [ ] Post, then engage with any comments within the first hour (helps reach)

---

## Total time estimate
- Cleaning: 20-30 min
- EDA: 30-40 min
- Visualization: 20-30 min
- GitHub + README: 20 min
- LinkedIn post: 10 min

**~2 hours total** if using a familiar dataset, more if exploring a new one.
