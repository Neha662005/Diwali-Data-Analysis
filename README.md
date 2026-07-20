# Diwali Sales Data Analysis

![Python](https://img.shields.io/badge/Python-3.x-blue?style=for-the-badge&logo=python)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-black?style=for-the-badge&logo=pandas)
![NumPy](https://img.shields.io/badge/NumPy-Scientific%20Computing-blue?style=for-the-badge&logo=numpy)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-orange?style=for-the-badge)
![Seaborn](https://img.shields.io/badge/Seaborn-Statistical%20Visualization-green?style=for-the-badge)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?style=for-the-badge&logo=jupyter)

A comprehensive **Exploratory Data Analysis (EDA)** project on the **Diwali Sales Dataset** using Python. The project focuses on understanding customer purchasing behaviour through data cleaning, visualization, statistical analysis, and business insights to support data-driven decision-making.

---

# Table of Contents

- Overview
- Objectives
- Dataset Information
- Technologies Used
- Project Workflow
- Project Structure
- Data Cleaning
- Exploratory Data Analysis
- Statistical Analysis
- Visualizations
- Key Findings
- Challenges
- SWOT Analysis
- Future Improvements
- Author
- License

---

# Overview

The Diwali Sales dataset represents customer purchasing behaviour during one of the busiest shopping seasons. It contains demographic information, transaction details, and product categories that help businesses understand customer preferences and spending patterns.

This project demonstrates the complete data analysis lifecycle, including:

- Data Understanding
- Data Cleaning
- Feature Engineering
- Exploratory Data Analysis
- Statistical Testing
- Data Visualization
- Business Insight Generation

---

# Objectives

- Understand the structure of the dataset.
- Identify missing values and data quality issues.
- Clean and prepare the dataset for analysis.
- Explore customer purchasing behaviour.
- Analyse relationships between variables.
- Generate meaningful business insights.
- Perform statistical hypothesis testing.
- Visualize important trends using charts.

---

# Dataset Information

| Attribute | Description |
|-----------|-------------|
| Dataset | Diwali Sales Dataset |
| Domain | Retail / E-commerce |
| Records | 11,251 |
| Columns | 15 |
| File Type | CSV |

### Features Included

- User ID
- Customer Name
- Product ID
- Gender
- Age
- Age Group
- Marital Status
- State
- Zone
- Occupation
- Product Category
- Orders
- Amount

---

# Technologies Used

| Category | Technology |
|----------|------------|
| Language | Python |
| IDE | Jupyter Notebook |
| Data Manipulation | Pandas |
| Numerical Computing | NumPy |
| Visualization | Matplotlib |
| Statistical Visualization | Seaborn |
| Statistical Testing | SciPy |

---

# Project Workflow

```text
Dataset
   │
   ▼
Data Understanding
   │
   ▼
Data Cleaning
   │
   ▼
Feature Engineering
   │
   ▼
Exploratory Data Analysis
   │
   ▼
Statistical Analysis
   │
   ▼
Business Insights
```

---

# Project Structure

```text
Diwali-Sales-Analysis
│
├── Dataset
│   └── Diwali Sales Data.csv
│
├── Notebook
│   └── DiwaliSalesAnalysis.ipynb
│
├── Images
│   ├── Age Group VS Average Amount.png
│   ├── Averagae Amount by Product Category Group by Amount.png
│   ├── Distribution and KDE Curve of Age.png
│   ├── Distribution and KDE Curve of Amount.png
│   ├── Distribution and KDE Curve of Order.png
│   ├── Distribution of Gender across Product Category.png
│   ├── Heatmap.png
│   ├── Marital Status Impact on Orders.png
│   └── Total 5 States by Total Amount.png
│
└── README.md
```

---

# Data Cleaning

The following preprocessing steps were performed:

- Removed irrelevant columns
- Handled missing values
- Converted Age Group into Ordinal Category
- Created Purchase Value Category
- Verified data types
- Checked memory usage
- Listed unique categorical values

---

# Exploratory Data Analysis

The project includes:

- Dataset Overview
- Summary Statistics
- Mean
- Median
- Mode
- Describe Function
- Skewness
- Kurtosis
- Correlation Matrix
- Pairwise Correlation
- Heatmap Analysis

---

# Statistical Analysis

The following statistical techniques were applied:

## ANOVA Test

Used to determine whether different occupation groups have significantly different spending patterns.

## Chi-Square Test

Used to determine whether Product Category and Zone are statistically related.

---

# Visualizations

The project includes several visualizations such as:

- Top 5 States by Sales
- Gender Distribution across Product Categories
- Age Group vs Average Spending
- Marital Status vs Orders
- Grouped Bar Charts
- Correlation Heatmap
- Histograms with KDE Curves

---

# Key Findings

- The dataset contains **11,251 customer transactions**.
- Missing values were identified and cleaned.
- Customer spending varies across age groups.
- Different states contribute differently to total sales.
- Product preference varies by gender.
- Most numerical variables have weak correlations.
- ANOVA and Chi-Square tests provided statistical evidence for business analysis.

---

# Challenges

- Handling missing values
- Removing irrelevant features
- Feature engineering
- Choosing suitable statistical tests
- Interpreting weak correlations
- Creating meaningful visualizations

---

# SWOT Analysis

| Strengths | Weaknesses |
|------------|------------|
| Real-world retail dataset | Limited attributes |
| Multiple statistical analyses | Single dataset |
| Strong visualizations | No predictive modelling |
| Business-oriented insights | Limited time dimension |

| Opportunities | Threats |
|---------------|----------|
| Machine Learning | Data bias |
| Customer Segmentation | Missing information |
| Sales Prediction | Seasonal variation |
| Recommendation Systems | Changing customer behaviour |

---

# Future Improvements

- Customer Segmentation using Clustering
- Sales Prediction using Machine Learning
- Interactive Dashboard (Power BI/Tableau)
- Time-Series Sales Forecasting
- Customer Lifetime Value Analysis
- Recommendation System
- Deep Learning Models
- Business Intelligence Dashboard

---

# Author

**Neha K.C. (Khatri)**

---

# License

This project was developed as academic coursework.

It is intended solely for educational purposes.

Commercial use is not permitted.

© 2026 Neha K.C. All Rights Reserved.

---

# Acknowledgements

- Python Software Foundation
- Pandas Development Team
- NumPy Community
- Matplotlib Developers
- Seaborn Developers
- Open Source Community

---

If you found this project helpful, consider giving it a star!
