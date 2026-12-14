# Task 3: Used Car Price Prediction

## Objective
Build a regression workflow to estimate used car prices from vehicle listing attributes such as brand, model, manufacturing year, mileage, and fuel type.

## Steps Performed
1. **Data Ingestion & Deduplication:** Downloaded the used car dataset via `kagglehub`, cleaned column headers, and removed duplicate rows.
2. **Data Cleaning & Feature Engineering:** Converted formatted currency (`$`) and mileage text into numeric values, filtered out invalid fuel-type placeholders, calculated vehicle age from `model_year`, and grouped rare car trims into an `"Other"` category.
3. **Exploratory Data Analysis (EDA):** Built a correlation heatmap and Top-10 brand/model price box plots to examine how mileage, age, and vehicle tier affect listing prices.
4. **Preprocessing & Model Comparison:** Combined numeric scaling and categorical one-hot encoding inside a Scikit-Learn `ColumnTransformer` and `Pipeline` (fitted strictly after an 80/20 train-test split) to compare Linear Regression, Random Forest Regressor, and Gradient Boosting Regressor on $R^2$, MAE, and RMSE.
5. **Error Analysis:** Plotted actual versus predicted prices to inspect prediction alignment and upper-tail outliers.

## Tools Used
* **Language:** Python
* **Data Ingestion & Manipulation:** `kagglehub`, Pandas, NumPy
* **Visualization:** Matplotlib, Seaborn
* **Machine Learning:** Scikit-Learn

## Outcome
Exploratory analysis confirmed that higher mileage pulls prices down while newer model years and luxury brands command steep premiums. Tree-based ensemble models (Random Forest and Gradient Boosting) outperformed standard Linear Regression by capturing non-linear pricing effects more effectively.
