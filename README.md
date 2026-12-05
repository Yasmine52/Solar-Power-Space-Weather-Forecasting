# Satellite Solar Power & Space Weather Analytics

### An End-to-End Data Analytics and Machine Learning Project for Satellite Power Forecasting

## Overview

How accurately can we predict a satellite's solar power generation using historical power measurements and space weather conditions?

This project explores satellite solar power behavior through data analysis, time-series feature engineering, and machine learning.

Using satellite power measurements alongside GOES space weather observations, the project investigates forecasting performance, evaluates the contribution of space weather variables, and analyzes prediction errors during sudden power transitions.

Rather than focusing solely on prediction accuracy, the project also examines model generalization, computational efficiency, and the practical limitations of forecasting satellite power generation.

## Project Objectives

- Analyze satellite solar power generation patterns.
- Integrate satellite power measurements with space weather observations.
- Clean and preprocess time-series datasets.
- Engineer temporal, lag, and rolling statistical features.
- Build and compare multiple regression models.
- Investigate the predictive contribution of space weather variables.
- Analyze model performance during stable and transition periods.

## Datasets

The project combines two datasets:

**1. Satellite Power Measurements**
- Panel 1 and Panel 2 power measurements.
- Voltage and current readings.
- Total solar power generation.
- Timestamp-based observations.

**2. GOES Space Weather Data**
- Proton flux measurements.
- Electron flux measurements.
- Solar wind speed.
- Geomagnetic activity indicators (SYM-H).

**Observation Period:** May 2024  
**Temporal Resolution:** 5 minutes  
**Total Observations:** 7,776 before feature engineering.

## Project Workflow

1. **Data Acquisition & Exploration**
   - Load and inspect both datasets.
   - Examine data types, missing values, and temporal coverage.
   - Investigate invalid sentinel values.

2. **Data Wrangling**
   - Convert timestamps to UTC.
   - Remove duplicate observations.
   - Align datasets on a common 5-minute timeline.
   - Handle missing values and remove completely invalid columns.

3. **Feature Engineering**
   - Cyclical time encoding using sine and cosine.
   - Lag features.
   - Rolling mean features.
   - Temporal dependencies.

4. **Machine Learning**
   - Chronological 80/20 train-test split.
   - Ridge Regression.
   - Random Forest Regressor.
   - HistGradientBoosting Regressor.

5. **Model Evaluation**
   - Mean Absolute Error (MAE).
   - Root Mean Squared Error (RMSE).
   - R² Score.
   - Training and execution time.

6. **Advanced Analysis**
   - Feature importance analysis.
   - Ablation study using TimeSeriesSplit.
   - Actual vs. predicted analysis.
   - Residual distribution analysis.
   - Error analysis during sharp power transitions.

## Model Performance

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Ridge Regression | 0.7888 | 1.1909 | 0.6960 |
| Random Forest | 0.0984 | 0.1793 | 0.9931 |
| HistGradientBoosting | 0.1160 | 0.2046 | 0.9910 |

**Best predictive performance:** Random Forest.

**Fastest among the two tree-based models:** HistGradientBoosting, with approximately 3.08 seconds compared to 39.90 seconds for Random Forest.

## Key Findings

### 1. Space Weather Contribution

The ablation study revealed an unexpected result:

| Feature Configuration | Mean R² |
|---|---:|
| Time + Target Lags/Rolling | 0.9777 |
| All Features (+ Space Weather) | 0.7613 |

Adding space weather variables did not improve generalization in the evaluated temporal folds.

This highlights the importance of feature selection and validating whether additional physical measurements provide meaningful predictive information.

### 2. Stable vs. Transition Periods

The error analysis revealed a significant difference between stable and rapidly changing power conditions.

- **Stable periods MAE:** 0.0643 W
- **Transition periods MAE:** 0.2413 W

Approximately 19.2% of the test observations were classified as transition points.

The model performs considerably better during stable periods, while sharp power changes remain more challenging.

## Visualizations

The notebook includes:
- Actual vs. Predicted Solar Power.
- Residual Analysis.
- Model Performance Comparison.
- Prediction Scatter Plot.
- Residual Distribution.
- Feature Importance.

## Technologies & Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## Repository Structure

```text
Satellite-Solar-SpaceWeather-Analytics/
│
├── satellite_solar_spaceweather_analytics.ipynb
├── data/
│   ├── satellite_power_data.csv
│   └── space_weather_data.xlsx
│
├── images/
│   └── visualizations/
│
└── README.md
```

*Note: The dataset files are illustrative placeholders in this structure. Actual dataset availability and paths should be configured before running the notebook.*

## Getting Started

1. Clone the repository.
2. Install the required libraries.
3. Obtain the two datasets and configure their paths.
4. Open the notebook using Jupyter Notebook or Google Colab.
5. Run the cells sequentially.

## Further Research

This project raises several interesting questions:

- How does forecasting error during satellite eclipses affect battery sizing and energy management?
- Can orbital position and eclipse-related features improve predictions during sharp transitions?
- Under what conditions do space weather measurements provide meaningful predictive value?
- How can forecasting systems become more reliable across different orbital environments?

## Author

**Yasmine Ibrahem Mohamed**

Computer Science Student | Data Science & AI

Interested in Data Science, Machine Learning, and intelligent systems.

---

*Exploring the intersection of satellite energy systems, space weather, and predictive analytics.*
