# Sales & Demand Forecasting for Businesses

## Project Overview

This project was developed as part of the Machine Learning Internship at Future Interns.

The objective is to forecast future business sales using historical sales data. The project includes data cleaning, time-based feature engineering, machine learning model development, model evaluation, error analysis, 30-day future forecasting, visualization, and business insights.

## Problem Statement

Businesses need reliable demand forecasts to support inventory planning, staffing, logistics, and promotional decisions. This project uses historical sales patterns to predict future daily sales and generate actionable business recommendations.

### Dataset

The project uses historical store sales data containing:

- Date
- Store number
- Product family
- Sales
- Promotion information

The raw transaction-level data was aggregated into total daily sales for forecasting.

> **Note:** The original `train.csv` dataset is not included in this repository because its file size exceeds the standard GitHub upload limit. Download the dataset separately and place `train.csv` inside the `data/` folder before running the notebook.
## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Random Forest Regressor

## Project Workflow

1. Loaded and inspected historical sales data
2. Checked missing values and duplicate records
3. Converted the date column to datetime format
4. Aggregated sales into daily total sales
5. Created time-based features
6. Created lag features for 1, 7, 14, and 30 days
7. Split data chronologically into training and testing sets
8. Trained a baseline Random Forest Regressor
9. Evaluated the model using MAE, RMSE, and R²
10. Performed prediction error analysis
11. Tested rolling mean features
12. Compared baseline and improved models
13. Selected the better-performing model
14. Generated a recursive 30-day future sales forecast
15. Produced business-ready insights and recommendations

## Feature Engineering

The model uses:

- Previous day sales
- Sales from 7 days ago
- Sales from 14 days ago
- Sales from 30 days ago
- Year
- Month
- Day
- Day of week
- Week of year

An additional experiment used:

- 7-day rolling mean
- 14-day rolling mean
- 30-day rolling mean

## Model Evaluation

### Baseline Random Forest

- MAE: 77,269.05
- RMSE: 124,268.45
- R² Score: 0.5504

### Random Forest with Rolling Features

- MAE: 81,595.04
- RMSE: 128,742.36
- R² Score: 0.5147

The baseline Random Forest model was selected because it achieved lower MAE and RMSE and a higher R² score.

## Actual vs Predicted Sales

![Actual vs Predicted Sales](images/actual_vs_predicted.png)

## Model Performance Comparison

![Model Performance Comparison](images/model_comparison.png)

## 30-Day Future Sales Forecast

The selected model was used to recursively forecast the next 30 days of total sales.

![30-Day Future Sales Forecast](images/future_sales_forecast.png)

## Forecast Business Insights

- Total Forecasted Sales: 23,760,534.87
- Average Daily Sales: 792,017.83
- Highest Expected Sales: 1,136,044.26 on 2017-09-03
- Lowest Expected Sales: 661,555.00 on 2017-08-29

## Business Recommendations

1. Increase inventory availability before the forecasted peak-sales date.
2. Prepare staffing and logistics capacity for high-demand periods.
3. Consider targeted promotional campaigns around expected low-sales dates.
4. Plan operations around the forecasted average daily sales volume.
5. Compare actual sales with forecasts regularly and retrain the model when new data becomes available.

## Repository Structure

```text
FUTURE_ML_01/
├── data/
│   ├── future_sales_forecast.csv
│   └── model_comparison.csv
├── images/
│   ├── actual_vs_predicted.png
│   ├── future_sales_forecast.png
│   └── model_comparison.png
├── notebooks/
│   └── sales_forecasting.ipynb
├── requirements.txt
└── README.md
