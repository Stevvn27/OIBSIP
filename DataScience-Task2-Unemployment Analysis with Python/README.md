# Task 2: Unemployment Analysis with Python

## Objective
Analyze unemployment data to uncover trends over time, measure the impact of the 2020 lockdown period, and compare unemployment rates across regions and urban/rural areas.

## Steps Performed
1. **Data Ingestion & Cleaning:** Downloaded the dataset via `kagglehub`, stripped trailing whitespace from column headers, removed blank/missing rows, and standardized column names.
2. **Date Parsing & Sorting:** Converted raw date strings into proper datetime objects and sorted records chronologically.
3. **Time-Series & Shock Analysis:** Plotted unemployment rate trends over time—comparing urban and rural segments—and highlighted the early-to-mid 2020 lockdown window.
4. **Regional Comparison:** Aggregated average unemployment rates by region and visualized the highest and lowest regional averages side by side.

## Tools Used
* **Language:** Python
* **Data Ingestion & Manipulation:** `kagglehub`, Pandas, NumPy
* **Visualization:** Matplotlib, Seaborn

## Outcome
Standardizing column headers and date formats revealed clear patterns: a sharp spike in unemployment during the 2020 lockdown period, distinct recovery trajectories between urban and rural areas, and notable disparities in baseline unemployment across regions.
