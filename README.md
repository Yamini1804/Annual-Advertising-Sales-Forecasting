# Annual Sales Forecasting Using ARIMA Models

## Project Overview

This project performs time series analysis and forecasting on annual sales data using ARIMA models. The objective is to analyze sales trends, identify suitable ARIMA parameters, evaluate model performance, and forecast future sales values.

## Dataset

The dataset contains annual observations of:

- Year
- Advertising Expenditure (in $1000)
- Sales (in $1000)

Period Covered: 1907–1960

## Methodology

1. Data Loading and Preprocessing
2. Exploratory Data Analysis
3. Stationarity Testing using Augmented Dickey-Fuller (ADF) Test
4. ACF and PACF Analysis
5. ARIMA Model Selection
6. Model Fitting and Parameter Estimation
7. Residual Diagnostic Checking
8. Sales Forecasting
9. Forecast Accuracy Evaluation

## Model Comparison

The following ARIMA models were evaluated using AIC and BIC:

| Model | AIC | BIC |
|---------|---------|---------|
| ARIMA(1,1,0) | 578.87 | 582.34 |
| ARIMA(1,1,1) | 580.49 | 585.71 |
| ARIMA(1,0,1) | 596.26 | 603.31 |

### Selected Model

**ARIMA(1,1,0)**

## Forecast Performance

| Metric | Value |
|----------|----------|
| MAE | 399.98 |
| RMSE | 441.02 |
| MAPE | 23.59% |

The model achieved acceptable forecasting performance for the given annual sales dataset.

## Results

### Annual Sales Trend

![Sales Trend](images/sales_trend.png)

### ACF Plot

![ACF Plot](images/acf_plot.png)

### PACF Plot

![PACF Plot](images/pacf_plot.png)

### Forecast Results

![Forecast](images/forecast_plot.png)

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Statsmodels
- Scikit-learn
- Jupyter Notebook

## Project Structure

```text
Annual-Advertising-Sales-Forecasting
│
├── data
│   └── Annual Advertising and Sales.xlsx
│
├── notebooks
│   └── Advertising_Sales_ARIMA_Analysis.ipynb
│
├── images
│   ├── sales_trend.png
│   ├── acf_plot.png
│   ├── pacf_plot.png
│   └── forecast_plot.png
│
├── README.md
└── requirements.txt
```

## Conclusion

ARIMA(1,1,0) was identified as the optimal forecasting model based on AIC and BIC values. The model successfully captured the temporal behavior of annual sales data and generated future forecasts with acceptable accuracy.
