# Satellite Solar Power & Space Weather Analytics

A data analysis and forecasting project that investigates satellite solar-array power generation in relation to space weather conditions.

The project integrates satellite telemetry and space weather observations to analyze orbital power patterns, develop forecasting models, and investigate the potential impact of geomagnetic and solar-proton activity on solar-array output.

## Project Objectives

- Analyze and clean satellite solar-panel telemetry data.
- Integrate satellite power measurements with space weather observations.
- Identify the satellite's approximately 90-minute orbital cycle.
- Analyze sunlit, eclipse, and orbital transition phases.
- Develop machine learning models to forecast solar-array power generation.
- Compare forecasting models across multiple prediction horizons.
- Investigate relationships between space weather conditions and satellite power output.
- Evaluate model performance using time-aware validation and statistical testing.

## Datasets

The project uses two main datasets:

| Dataset | Description | Sampling Interval |
|---|---|---|
| Satellite Power Dataset | Solar Panel 1 and Panel 2 telemetry, including voltage, current, and power measurements. | 1 minute |
| Space Weather Dataset | GOES particle flux, solar wind, interplanetary magnetic field, and geomagnetic indices. | 5 minutes |

### Input Files

- `RAW_Satellite_Power_Panel1_Panel2_May2024.csv`
- `All_spaceweather_5M.xlsx`

The space weather data is loaded from the `goess_part_flux_P5M` worksheet.

## Project Workflow

### 1. Data Understanding and Preprocessing
- Dataset inspection and quality assessment.
- Missing values and duplicate detection.
- Invalid measurements and fill-value handling.
- Timestamp processing and temporal alignment.
- Resampling satellite telemetry to a common 5-minute frequency.

### 2. Exploratory Data Analysis
- Solar-panel power generation analysis.
- Voltage and current behavior.
- Orbital periodicity investigation.
- Sunlight and eclipse pattern analysis.
- Space weather parameter exploration.

### 3. Feature Engineering
- Orbital phase features.
- Solar-panel electrical features.
- Historical power measurements.
- Space weather indicators.
- Time-dependent forecasting features.

### 4. Machine Learning Models

The project compares several forecasting approaches:

- Persistence Baseline
- Ridge Regression
- HistGradientBoosting
- Multi-Layer Perceptron (MLP)

### 5. Forecasting Horizons

The models predict total solar-array power at four different horizons:

- 5 minutes
- 15 minutes
- 30 minutes
- 60 minutes

### 6. Model Evaluation

Model performance is assessed using:

- Rolling-origin cross-validation.
- Chronological train/validation/test splitting.
- An untouched hold-out period.
- Forecasting error metrics.
- Statistical significance testing.
- Confidence intervals and permutation tests.

The final hold-out period is May 23–27, 2024.

### 7. Statistical Analysis

The project investigates the relationship between space weather conditions and solar-array power generation using statistical analysis, effect sizes, confidence intervals, and multiple-testing corrections.

## Technologies Used

- Python
- Jupyter Notebook
- NumPy
- Pandas
- SciPy
- Scikit-learn
- Matplotlib
- Seaborn
- OpenPyXL

## Repository Structure

```text
Satellite-Solar-Spaceweather-Analytics/
│
├── satellite_solar_spaceweather_analytics_FINAL.ipynb
├── README.md
├── requirements.txt
├── .gitignore
│
├── figures/
│
└── outputs/
```

The `figures/` and `outputs/` directories are generated automatically when the notebook runs.

## Installation and Setup

### 1. Clone the Repository

```bash
git clone <YOUR_REPOSITORY_URL>
cd Satellite-Solar-Spaceweather-Analytics
```

### 2. Create a Virtual Environment

```bash
python -m venv .venv
```

Activate it:

**Windows:**

```bash
.venv\Scripts\activate
```

**macOS / Linux:**

```bash
source .venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Prepare the Datasets

Place the two required input files in the project directory or in the supported `data/` directory.

### 5. Run the Notebook

```bash
jupyter lab
```

Open `satellite_solar_spaceweather_analytics_FINAL.ipynb` and run the cells sequentially.

## Reproducibility

The project uses:

- Random seed: 42
- Bootstrap resamples: 2,000
- Lag-analysis permutations: 2,000
- Time-aware validation to prevent temporal data leakage.

The notebook also records runtime and package versions.

## Notes

The original datasets are not included in this repository and must be obtained separately.

All analysis outputs, including plots and result tables, are generated during notebook execution.

---
## Created by:
Yasmine Ibrahem Mohamed, Salah Ahmed Abdelsabour


**Project:** Satellite Solar Power & Space Weather Analytics

**Focus:** Data Science, Machine Learning, Time-Series Forecasting, and Space Weather Analytics.
