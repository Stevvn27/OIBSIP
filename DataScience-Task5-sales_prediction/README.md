# Task 5: Sales Prediction

## Objective
Develop a predictive regression model to estimate product sales based on advertising expenditure across channels and identify which drivers have the strongest impact on revenue.

## Steps Performed
1. **Data Ingestion & Cleaning:** Downloaded the advertising sales dataset via `kagglehub`, stripped whitespace from headers, dropped unnamed index columns, and removed duplicate records.
2. **Exploratory Data Analysis (EDA):** Checked summary statistics and missing values, and created regression scatter plots alongside a correlation heatmap to measure how each advertising channel relates to sales.
3. **Model Training & Evaluation:** Trained and evaluated Linear Regression, Random Forest Regressor, and Gradient Boosting Regressor on an 80/20 train-test split using $R^2$, MAE, and RMSE.
4. **Driver & Error Analysis:** Plotted actual versus predicted sales and extracted feature importances/coefficients to rank channel impact.

## Tools Used
* **Language:** Python
* **Data Ingestion & Manipulation:** `kagglehub`, Pandas, NumPy
* **Visualization:** Matplotlib, Seaborn
* **Machine Learning:** Scikit-Learn

## Outcome
Correlation and regression plots revealed strong positive relationships between key advertising budgets and product sales, alongside diminishing returns at higher spend levels. Comparing linear and tree-based models quantified prediction accuracy and highlighted the primary budget drivers behind sales growth.
