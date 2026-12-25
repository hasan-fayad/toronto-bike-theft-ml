# Predicting Monthly Bicycle Thefts in Toronto

**Course:** CST2109 Machine Learning, Algonquin College (Fall 2026)

**Group 2:** Hasan Fayad (Team Lead), Aboubekrine Sedigh Mohamed Saleh, Dogukan Tutak

**Tools:** Python, Jupyter Notebook, pandas, NumPy, Matplotlib, seaborn, scikit-learn

## Overview
Bicycle theft is a common problem in Toronto, and only about 1% of stolen bikes are recorded as recovered. Preventing thefts is more useful than finding bikes afterwards. This project predicts the number of bike thefts in each Toronto police division for the next month, so the police and the City can plan patrols and secure bike parking before busy months.

## Dataset
[Bicycle Thefts](https://open.toronto.ca/dataset/bicycle-thefts/) from the Toronto Police Service on the City of Toronto Open Data Portal: 40,583 records and 29 columns (2014–2026).

## Approach
1. **Cleaning:** kept full years 2014 to 2025, removed found bikes and records with no specific area.
2. **Transformation:** changed the data from one row per theft to one row per division per month (17 divisions × 144 months).
3. **Exploratory analysis:** thefts by year, month, division, bike type, premises and hour.
4. **Features:** month, year, division, thefts last month, and thefts in the same month last year.
5. **Models:** Linear Regression, Decision Tree, Random Forest and a Neural Network, compared with two simple baselines.
6. **Evaluation:** trained on 2015–2023 and tested on 2024–2025, using MAE, RMSE and R².

## Key results
| Model | MAE | RMSE | R² |
|---|---|---|---|
| Neural Network | 4.08 | 5.97 | 0.836 |
| Linear Regression | 4.13 | 6.18 | 0.824 |
| Random Forest | 4.42 | 6.63 | 0.797 |
| Decision Tree | 4.71 | 7.38 | 0.749 |
| Baseline: last month | 4.94 | 7.72 | 0.725 |
| Baseline: same month last year | 5.08 | 8.01 | 0.705 |

- All four models performed better than both baselines.
- Thefts in the same month of the previous year were the most important feature.
- July had about 6 times more thefts than February.
- The top three divisions (D52, D14 and D51) had 51% of all thefts.

## Files
| File | Description |
|---|---|
| `Bicycle_Thefts_Project.ipynb` | Notebook with all code and charts |
| `bicycle_thefts_raw.csv` | Original dataset |
| `bicycle_thefts_processed.csv` | Monthly counts per division |
| `Group2_Project_Report.pdf` | Project report (IEEE format) |
