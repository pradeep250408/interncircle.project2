# interncircle.project2
# Titanic Data Analysis & Visualization (`interncircle.project2`)

An exploratory data analysis (EDA) project using the Titanic dataset to examine how passenger class, gender, age, and ticket fare relate to survival rates. All visualizations use a **color-blind friendly palette** (Okabe-Ito) for accessibility and clarity.

## Overview

The notebook [`interncircle_project2.ipynb`](interncircle_project2.ipynb) loads the Titanic dataset directly from Seaborn, performs basic data cleaning, and produces five visual analyses covering survival patterns and feature correlations.

## Dataset & Cleaning

- **Source:** Built-in `titanic` dataset loaded via `seaborn.load_dataset('titanic')` (no external upload required).
- **Preprocessing steps:**
  - Imputed missing `age` values with the median age.
  - Imputed missing `embarked` values with the mode.
  - Dropped the `deck` column due to excessive missing data.

## Key Visualizations & Takeaways

1. **Survival Rate by Passenger Class and Gender** *(Bar Plot)*
   - Female passengers in 1st and 2nd class had survival rates above 90%, while 3rd-class males had the lowest survival rate.
2. **Age Distribution of Passengers by Survival Status** *(Stacked Histogram with KDE)*
   - Young children survived at a noticeably higher rate than middle-aged adults, who make up the largest share of non-survivors.
3. **Passenger Age vs. Ticket Fare by Survival and Class** *(Scatter Plot)*
   - Higher ticket fares strongly cluster among 1st-class survivors across all age groups (trimmed extreme $512 outlier for readability).
4. **Ticket Fare Distribution Across Passenger Classes** *(Box Plot)*
   - 1st-class ticket fares have both the highest median and widest price spread, with several high-value outliers.
5. **Correlation Heatmap of Numerical Features** *(Masked Heatmap)*
   - Ticket fare correlates negatively with passenger class (`-0.55`) and positively with survival (`+0.26`).

## Tech Stack

- **Python**
- **Pandas & NumPy** (data manipulation and correlation analysis)
- **Matplotlib & Seaborn** (data visualization)
- **Google Colab** (execution environment)

## How to Run

1. Open [`interncircle_project2.ipynb`](interncircle_project2.ipynb) directly in **Google Colab** using the *Open in Colab* badge at the top of the notebook.
2. Or clone the repository and run it locally with Jupyter:
   ```bash
   git clone [https://github.com/pradeep250408/interncircle.project2.git](https://github.com/pradeep250408/interncircle.project2.git)
   cd interncircle.project2
   jupyter notebook interncircle_project2.ipynb
