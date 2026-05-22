# House Price Analysis and Exploratory Data Analysis - Task 2

## Overview

This project focuses on performing data cleaning, exploratory data analysis (EDA), and housing market analysis using the House Prices dataset from Kaggle.

The primary objective of the project was to identify the key factors influencing residential property prices through statistical analysis and data visualization techniques using Python.

The analysis includes:

- Data cleaning and preprocessing
- Missing value handling
- Correlation analysis
- Housing feature analysis
- Neighborhood price comparison
- Property quality analysis
- Housing market trend visualization

---

# Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab / Jupyter Notebook

---

# Project Structure

```bash
TASK_2/
│
├── data/
│   └── train.csv
│
├── images/
│   ├── correlation_heatmap.png
│   ├── living_area_vs_sale_price.png
│   ├── neighbourhood_vs_sale_price.png
│   ├── overall_quality_vs_price.png
│   ├── sale_price_prediction.png
│   └── year_built_vs_sale_price.png
│
├── notebook/
│   └── SCT_DS_02.ipynb
│
└── README.md
```

---

# Data Cleaning and Preprocessing

The dataset contained several missing values across multiple features. Different preprocessing strategies were applied depending on the nature of the data:

- Highly sparse columns such as `PoolQC`, `MiscFeature`, `Alley`, and `Fence` were removed.
- Missing categorical values related to absent house features were filled with `"None"`.
- Remaining numerical missing values were filled using median imputation.
- Remaining categorical missing values were filled using mode imputation.

This preprocessing approach ensured that the dataset remained consistent and suitable for exploratory analysis.

---

# Exploratory Data Analysis (EDA)

## 1. Sale Price Distribution

This visualization shows the distribution of house sale prices across the dataset.

![Sale Price Distribution](images/sale_price_prediction.png)

### Insight
The sale price distribution is positively skewed, indicating that most houses fall within lower-to-middle price ranges while a smaller number of luxury properties exist at significantly higher prices.

---

## 2. Correlation Heatmap

This heatmap visualizes relationships between numerical variables within the dataset.

![Correlation Heatmap](images/correlation_heatmap.png)

### Insight
Several variables demonstrate strong correlations with sale price, particularly overall property quality, living area size, garage capacity, and basement size.

---

## 3. Living Area vs Sale Price

This scatter plot analyzes the relationship between property living area and sale price.

![Living Area vs Sale Price](images/living_area_vs_sale_price.png)

### Insight
There is a strong positive relationship between living area size and property prices, showing that larger homes generally command higher market values.

---

## 4. Neighborhood vs Sale Price

This visualization compares housing prices across different neighborhoods.

![Neighborhood vs Sale Price](images/neighbourhood_vs_sale_price.png)

### Insight
Property prices vary significantly across neighborhoods, highlighting the major influence of location on housing market value.

---

## 5. Overall Quality vs Sale Price

This chart examines the relationship between overall property quality and sale price.

![Overall Quality vs Sale Price](images/overall_quality_vs_price.png)

### Insight
Higher quality ratings are strongly associated with increased sale prices, making overall property quality one of the most influential pricing factors.

---

## 6. Year Built vs Sale Price

This scatter plot explores how construction year impacts property prices.

![Year Built vs Sale Price](images/year_built_vs_sale_price.png)

### Insight
Newer homes generally tend to sell at higher prices, suggesting that modern construction and updated features contribute positively to property value.

---

# Key Insights

- House prices are positively skewed due to the presence of luxury property outliers.
- Larger living areas significantly increase property value.
- Overall house quality strongly influences sale price.
- Neighborhood/location has a major impact on housing prices.
- Newer properties tend to command higher market prices.
- Features such as garage size and basement area also show strong correlations with housing value.

---

# How to Run the Project

## 1. Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn
```

---

## 2. Open Jupyter Notebook

```bash
jupyter notebook
```

---

## 3. Run the Notebook

Navigate to the `notebook/` directory and execute all notebook cells.

---

# Dataset

Dataset used:

- House Prices: Advanced Regression Techniques (Kaggle)

Dataset Link:  
https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques

---

# Author

Frank Ndagula  
Data Science Intern