# Task 1: Iris Flower Classification 🌸

## 📌 Project Overview
This project performs multi-class classification on the classic Iris dataset using exploratory data analysis (EDA) and machine learning classifiers to accurately identify flower species based on sepal and petal measurements.

## 📊 Feature Checklist & Implementation
- [x] **Dataset Loading:** Loaded the Iris dataset directly from `sklearn.datasets`.
- [x] **Exploratory Data Analysis (EDA):** Checked shape, data types, null values, and summary statistics.
- [x] **Visualizations:** Generated pairplots and feature box plots to visualize species distributions.
- [x] **Feature Selection:** Analyzed discriminative features (Petal Length & Width show the clearest separation).
- [x] **Train/Test Split:** Performed an 80/20 stratified train-test split.
- [x] **Model Training:** Trained multiple classifiers (Logistic Regression, KNN, Decision Tree, Random Forest).
- [x] **Model Evaluation:** Evaluated using Accuracy, Confusion Matrices, and Classification Reports (Precision, Recall, F1).

## Steps Performed
1. **Data Loading & Inspection:** Loaded the Iris dataset and verified its shape, data types, and summary statistics, confirming zero missing values.
2. **Exploratory Data Analysis (EDA):** Created pairplots and box plots across species to examine feature distributions and class separation.
3. **Train-Test Split:** Split the dataset into 80% training and 20% testing subsets using stratification so every species is represented proportionally.
4. **Model Training & Comparison:** Trained and evaluated four classifiers—Logistic Regression, K-Nearest Neighbors (KNN), Decision Tree, and Random Forest—using accuracy, confusion matrices, precision, recall, and F1-scores.

## Tools Used
- **Language:** Python
- **Data Manipulation:** Pandas, NumPy
- **Visualization:** Matplotlib, Seaborn
- **Machine Learning:** Scikit-Learn

## Outcome
Visual exploration confirmed that petal length and petal width provide the clearest separation between species. Comparing multiple classifiers on unseen test data demonstrated strong, reliable multi-class classification performance across all three species.
