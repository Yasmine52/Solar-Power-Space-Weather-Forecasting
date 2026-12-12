# Satellite Solar Power & Space Weather Analytics

### Satellite Telemetry Analysis, Orbital Power Forecasting, and Space Weather Impact Assessment

## Overview

This project investigates satellite solar-array power generation using satellite telemetry and space weather observations collected during May 2024.

The study combines data analysis, signal and orbital pattern discovery, feature engineering, machine learning, time-series forecasting, and statistical hypothesis testing to understand the behavior of a satellite's two photovoltaic panels.

The main objective is to forecast total solar-array power at multiple future horizons and investigate whether geomagnetic disturbances and solar-proton events are associated with measurable changes in solar-panel output.

Rather than assuming that advanced machine learning models will outperform simpler approaches, the project follows an evidence-based evaluation strategy using chronological validation, statistical significance tests, and practical effect-size assessment.

---

## Project Objectives

- Analyze and assess the quality of satellite solar-panel telemetry.
- Integrate satellite power measurements with space weather observations.
- Discover the satellite's orbital periodicity and characterize illumination cycles.
- Investigate solar-panel behavior during sunlight and eclipse phases.
- Engineer time-dependent, orbital, electrical, and environmental features.
- Develop and compare multiple forecasting algorithms.
- Predict total solar-array power at different forecasting horizons.
- Evaluate model performance using time-aware validation strategies.
- Investigate potential relationships between space weather conditions and solar-array power generation.
- Assess statistical significance and practical importance of observed differences.

---

## Datasets

The project uses two datasets covering May 2024.

### 1. Satellite Solar Power Telemetry

**File:** `RAW_Satellite_Power_Panel1_Panel2_May2024.csv`

Contains one-minute satellite solar-panel telemetry for two photovoltaic panels.

The dataset includes measurements such as:

- Panel voltage.
- Panel current.
- Individual panel power.
- Total solar-array power.
- Raw ADC-style measurements and engineering-unit measurements.

**Sampling frequency:** 1 minute.

### 2. Space Weather Observations

**File:** `All_spaceweather_5M.xlsx`

Contains five-minute space weather observations from the GOES-related dataset.

The analysis uses the worksheet:

`goess_part_flux_P5M`

The dataset includes:

- Solar energetic particle flux measurements.
- Solar wind parameters.
- Interplanetary magnetic field (IMF) components.
- Geomagnetic indices.

**Sampling frequency:** 5 minutes.

### Data Integration

The two datasets have different sampling frequencies. To integrate them without artificially interpolating the space weather observations, the analysis uses a common five-minute UTC timeline.

The satellite power telemetry is resampled to five-minute intervals, while invalid measurements and documented fill values are handled during preprocessing.

---

## Project Methodology

### 1. Environment Setup and Data Preparation

- Configure the Python environment and data locations.
- Load the satellite telemetry and space weather datasets.
- Inspect data structures, variables, units, and sampling frequencies.
- Identify missing values, duplicate records, invalid timestamps, and fill values.
- Validate the relationships between voltage, current, and power.
- Resample and integrate the datasets on a common five-minute timeline.
- Apply causal forward filling to selected space weather measurements.

### 2. Exploratory Data Analysis (EDA)

The exploratory analysis investigates:

- Solar-panel power generation patterns.
- Voltage and current behavior.
- Differences between the two photovoltaic panels.
- Power distribution and variable relationships.
- Orbital periodicity.
- Sunlight and eclipse behavior.
- Space weather conditions during the observation period.

### 3. Orbital Structure Discovery

A major part of the project is identifying the satellite's orbital power-generation pattern.

The analysis investigates the approximately 90-minute orbital cycle and its relationship with solar-array output.

It examines:

- Orbital periodicity.
- Power variations throughout an orbit.
- Sunlit and eclipse phases.
- Phase-folded power patterns.
- Illumination-related transitions.

The discovered orbital structure is subsequently used in feature engineering and forecasting.

### 4. Feature Engineering

Features are constructed using information available at or before the forecasting origin to prevent future information leakage.

The feature groups include:

| Feature Group | Description |
|---|---|
| Orbital Features | Orbital phase, phase harmonics, and phase indicators. |
| Autoregressive Features | Historical power measurements and lagged observations. |
| Electrical Features | Solar-panel electrical measurements and derived variables. |
| Space Weather Features | Environmental and space weather indicators. |

The analysis also investigates feature relevance, redundancy, and computational complexity.

### 5. Machine Learning and Forecasting

The project compares reference forecasting methods with several machine learning algorithms.

**Reference Models**

- Persistence.
- Seasonal Naive.
- Phase Climatology.

**Machine Learning Models**

- Ridge Regression.
- HistGradientBoosting Regressor.
- Multi-Layer Perceptron (MLP).
- Random Forest Regressor (alternative model).

The evaluation also compares feature configurations:

- BASE: non-space-weather forecasting features.
- BASE+SW: forecasting features augmented with space weather information.
- Orbit-only: orbital features used by the HistGradientBoosting model.

### 6. Forecasting Horizons

The target is future total solar-array power at four prediction horizons:

| Horizon | Forecasting Interval |
|---|---:|
| Short-term | 5 minutes |
| Short-term | 15 minutes |
| Medium-term | 30 minutes |
| Longer-term | 60 minutes |

The models are evaluated to understand how prediction errors change as the forecasting horizon increases.

### 7. Model Validation and Evaluation

To preserve the temporal structure of the observations and avoid data leakage, the project uses chronological validation.

**Rolling-Origin Cross-Validation**

- Expanding training windows.
- Five chronological validation blocks.
- Three-day test blocks.
- A one-hour embargo plus the forecast horizon between training and validation data.
- Evaluation includes the geomagnetic storm period.

**Final Hold-out Evaluation**

- May 23–27, 2024.
- Kept separate from feature selection and model development.
- Used for final model evaluation.

**Evaluation Metrics**

- Mean Absolute Error (MAE).
- Root Mean Squared Error (RMSE).
- Coefficient of Determination (R²).
- Model fitting time.
- Orbit-energy error.

### 8. Statistical Validation and Significance Analysis

The project uses statistical testing to determine whether observed differences in forecasting performance are meaningful.

The analysis includes:

- Paired model comparisons.
- Moving-orbit block bootstrap.
- Confidence intervals.
- Practical significance thresholds.
- Multiple-testing correction.
- MLP training-seed variability analysis.

Eight pre-specified model comparisons are investigated to evaluate differences between reference and machine learning approaches.

### 9. Space Weather Impact Analysis

A separate analysis investigates whether extreme space weather conditions are associated with changes in solar-array power.

The study considers:

- The May 2024 geomagnetic storm.
- Solar-proton event conditions.
- Quiet versus disturbed space weather periods.
- Solar-panel behavior during fully sunlit intervals.
- Differences between the two panels.
- Potential delayed relationships between environmental drivers and power output.

**Statistical Methods**

- Mann–Whitney U test.
- Hodges–Lehmann shift estimation.
- Cliff's delta effect size.
- Bootstrap confidence intervals.
- Equivalence testing.
- Spearman correlation.
- Permutation testing.
- Holm multiple-testing correction.

The lag analysis investigates possible relationships across 0–16 orbital periods, corresponding to approximately 0–24 hours.

---

## Technical Considerations

The project emphasizes reliable experimental design and computational reasoning.

Key considerations include:

- Chronological data splitting.
- Prevention of temporal leakage.
- Causal feature construction.
- Time-aware cross-validation.
- Model complexity and computational cost.
- Feature redundancy.
- Statistical versus practical significance.
- Robustness to training randomness.
- Limitations caused by measurement noise and eclipse-edge timing uncertainty.

A technical decision log is included in the notebook to document important engineering and analytical decisions.

---

## Technologies and Libraries

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Jupyter Notebook | Interactive analysis and experimentation |
| NumPy | Numerical computation |
| Pandas | Data manipulation and preprocessing |
| SciPy | Statistical analysis |
| Scikit-learn | Machine learning and model evaluation |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| OpenPyXL | Excel data loading |

---

## Repository Structure

```text
Satellite-Solar-Spaceweather-Analytics/
│
├── data/
│   ├── All_spaceweather_5M.xlsx
│   └── RAW_Satellite_Power_Panel1_Panel2_May2024.csv
│
├── figures/
│   └── Generated analysis and model evaluation plots
│
├── satellite_solar_spaceweather_analytics_FINAL.ipynb
│
├── README.md
├── requirements.txt
└── .gitignore
```

The notebook automatically creates the `figures/` and `outputs/` directories when executed.

The `outputs/` directory contains generated result tables and the cleaned dataset. These files are not required to be committed because they can be regenerated by running the notebook.

---

## Installation and Execution

### 1. Clone the Repository

```bash
git clone <YOUR_REPOSITORY_URL>
cd Satellite-Solar-Spaceweather-Analytics
```

### 2. Create a Virtual Environment

```bash
python -m venv .venv
```

Activate the environment:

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
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Prepare the Datasets

Ensure that both input files are available in either:

- The repository root directory.
- The `data/` directory.

The notebook automatically searches its configured data locations.

### 5. Run the Notebook

```bash
jupyter lab
```

Open:

` satellite_solar_spaceweather_analytics_FINAL.ipynb `

Run the notebook cells sequentially from beginning to end.

---

## Google Colab Support

The notebook also supports Google Colab execution.

1. Create a Google Drive folder named:

   `MyDrive/Power_Space_Weather_Forecasting`

2. Upload both datasets into that folder.
3. Open the notebook in Google Colab.
4. Run all cells.

Google Drive mounting and result export are handled by the notebook.

Generated figures, result tables, and the cleaned dataset are copied into the Drive folder's `results/` directory.

---

## Reproducibility

The notebook uses the following experimental settings:

| Setting | Value |
|---|---:|
| Random Seed | 42 |
| Bootstrap Resamples | 2,000 |
| Lag Analysis Permutations | 2,000 |
| Orbital Period | Approximately 90 minutes |
| Common Analysis Frequency | 5 minutes |
| Final Hold-out Period | May 23–27, 2024 |

Package versions and runtime information are also recorded in the notebook.

---

## Limitations

- The analysis covers a limited observation period in May 2024.
- Forecasting performance is influenced by the highly periodic orbital illumination pattern.
- Measurement noise and eclipse-edge timing uncertainty limit achievable prediction accuracy.
- The final hold-out period does not contain the same disturbed space weather conditions as the development-period storm observations.
- Statistical association does not establish a causal relationship between space weather and solar-array performance.
- Findings should not automatically be generalized to other satellites, orbital configurations, or longer observation periods.

---

## Conclusion

This project presents an integrated analytical workflow for satellite solar-array telemetry and space weather observations.

It combines data preprocessing, orbital pattern discovery, feature engineering, machine learning, multi-horizon forecasting, and rigorous statistical validation.

An important aspect of the study is evaluating whether additional model complexity and environmental information provide measurable improvements over simpler orbital reference methods.

The project emphasizes evidence-based model selection, reproducibility, and the distinction between statistical significance and practical engineering importance.

---

**Project Domain:** Data Science · Machine Learning · Time-Series Forecasting · Statistical Analysis · Space Weather Analytics

**Primary Tools:** Python · Pandas · NumPy · SciPy · Scikit-learn · Jupyter Notebook
## Created by:
Yasmine Ibrahem Mohamed, Salah Ahmed Abdelsabour


**Project:** Satellite Solar Power & Space Weather Analytics

**Focus:** Data Science, Machine Learning, Time-Series Forecasting, and Space Weather Analytics.
