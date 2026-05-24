# 🐼 Pandas Assignment — Day 10

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-2.0+-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-1.24+-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-22c55e?style=for-the-badge)

> A hands-on Pandas assignment covering Series, DataFrames, Concatenation, Function Application, Indexing, GroupBy, and Date Ranges — with 40 step-by-step solutions.

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Topics Covered](#-topics-covered)
- [Installation](#-installation)
- [Assignment Walkthrough](#-assignment-walkthrough)
- [Key Concepts](#-key-concepts)
- [File Structure](#-file-structure)

---

## 🔍 Overview

This assignment is part of a structured Python data science curriculum. It walks through the core functionality of the **Pandas** library — from basic Series operations all the way to GroupBy aggregations and DatetimeIndex creation.

Each section builds on the previous one, making it ideal for beginners solidifying their Pandas fundamentals.

---

## 📚 Topics Covered

| # | Topic | Key Operations |
|---|-------|---------------|
| 1 | **Pandas Series** | Create, index, sort, concat |
| 2 | **DataFrames** | Build, shape, head/tail, add columns |
| 3 | **Concatenation** | `pd.concat()`, filter rows |
| 4 | **Applying Functions** | `apply()`, custom functions |
| 5 | **Indexing & Selecting** | `iloc`, boolean filters |
| 6 | **GroupBy** | `sum`, `count`, `mean`, `min/max`, multi-column |
| 7 | **Date Range** | `pd.date_range()`, `DatetimeIndex` |

---

## ⚙️ Installation

```bash
# 1. Clone the repository
git clone https://github.com/your-username/pandas-assignment-day10.git
cd pandas-assignment-day10

# 2. Install dependencies
pip install pandas numpy jupyter

# 3. Launch Jupyter Notebook
jupyter notebook Pandas_Assignment_Day10_Answered.ipynb
```

---

## 📖 Assignment Walkthrough

### 🔷 Part 1 — Pandas Series

```python
import pandas as pd
import numpy as np

# Create a Series
a = pd.Series([100, 200, 300, 400])

# Change index
a.index = ['c', 'a', 'b', 'd']

# Sort by index
a.sort_index()

# Append another Series
b = pd.Series([800, 450, 100], index=['e', 'f', 'g'])
a = pd.concat([a, b])

# Sort descending
a = a.sort_values(ascending=False)
```

---

### 🔷 Part 2 — DataFrames

```python
# Create DataFrame from Series
df = pd.DataFrame(a, columns=['points'])

# Check shape
print(df.shape)   # (7, 1)

# Add a new column with random fruits
np.random.seed(42)
fruits = pd.Series(
    np.random.choice(['orange', 'mango', 'apple'], size=7),
    index=df.index
)
df['fruits'] = fruits
```

---

### 🔷 Part 3 — Concatenation & Filtering

```python
d1 = pd.DataFrame({
    'city': ['Chandigarh', 'Delhi', 'Kanpur', 'Chennai', 'Manali'],
    'Temperature': [15, 22, 20, 26, -2]
})

d2 = pd.DataFrame({
    'city': ['Bengaluru', 'Coimbatore', 'Srirangam', 'Pondicherry'],
    'Temperature': [24, 35, 36, 39]
})

d3 = pd.concat([d1, d2], ignore_index=True)

# Filter cities
cool_cities = d3[d3['Temperature'] <= 20]   # 3 cities
hot_cities  = d3[d3['Temperature'] >= 35]   # 3 cities
```

---

### 🔷 Part 4 — Applying Functions

```python
# Boolean column: is the city a Union Territory?
def is_ut(x):
    return x in ['Chandigarh', 'Delhi', 'Pondicherry']

d3['is_ut'] = d3['city'].apply(is_ut)

# Celsius → Fahrenheit conversion
def c_to_f(temp):
    return temp * 9/5 + 32

d3['temp_fahrenheit'] = d3['Temperature'].apply(c_to_f)
```

---

### 🔷 Part 5 — Indexing & Selection

```python
# Union territories only
d3[d3['is_ut'] == True]

# Cities above 90°F
d3[d3['temp_fahrenheit'] > 90]

# First 3 rows
d1.iloc[:3]

# All rows, last 2 columns
d3.iloc[:, -2:]
```

---

### 🔷 Part 6 — GroupBy

```python
data = pd.DataFrame({
    'Department': ['HR','IT','IT','HR','Finance','Finance','IT'],
    'Employee':   ['Alice','Bob','Charlie','Dave','Eve','Frank','Grace'],
    'Salary':     [50000, 70000, 65000, 52000, 80000, 75000, 68000],
    'Experience': [3, 5, 4, 2, 6, 7, 3]
})

# Single column aggregation
data.groupby('Department')[['Salary', 'Experience']].sum()
data.groupby('Department')['Employee'].count()
data.groupby('Department')[['Salary']].agg(['min', 'max'])

# Multi-column aggregation
data.groupby(['Department', 'Experience'])[['Salary']].mean()
data.groupby(['Department', 'Experience'])[['Salary']].agg(['min', 'max'])
```

---

### 🔷 Part 7 — Date Range

```python
a = pd.date_range(start='2020-01-01', end='2021-04-01')

print(len(a))    # 457 days
print(type(a))   # <class 'pandas.DatetimeIndex'>
```

---

## 💡 Key Concepts

| Concept | Description |
|---------|-------------|
| `pd.Series()` | 1D labeled array; supports custom index |
| `pd.concat()` | Combines Series/DataFrames along an axis |
| `df.apply()` | Applies a function element-wise to a column |
| `df.iloc[]` | Integer-location based row/column selection |
| `df.groupby()` | Groups rows and applies aggregate functions |
| `pd.date_range()` | Generates a fixed-frequency DatetimeIndex |
| `np.random.choice()` | Randomly samples from a given list |

---

## 📁 File Structure

```
pandas-assignment-day10/
│
├── Pandas_Assignment_Day10_Answered.ipynb   # Completed notebook with all answers
├── README.md                                # This file
└── requirements.txt                         # Python dependencies
```

---

## 🧑‍💻 Author

Made with 🐼 and ☕ as part of a Python Data Science course.

---

> **Tip:** Run each cell one by one in Jupyter to see the output of every step clearly.
