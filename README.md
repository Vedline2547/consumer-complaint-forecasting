# Consumer Complaint Trends and Response Intelligence Platform

### Monthly Consumer Complaint Volume Forecasting Using Machine Learning

A time-series machine learning project that analyses historical consumer financial complaints and forecasts monthly complaint volumes using statistical baselines and tree-based regression models.

---

## Project Overview

The **Consumer Complaint Trends and Response Intelligence Platform** explores historical consumer complaint patterns and evaluates machine learning approaches for forecasting monthly complaint volumes.

Using historical CFPB consumer complaint records, the project develops a reproducible forecasting workflow involving data preparation, exploratory analysis, feature engineering, model development, chronological validation, and performance evaluation.

The project also investigates forecasting performance across five major financial product categories to understand how complaint patterns and model accuracy differ between products.

## Objectives

- Analyse historical consumer complaint volumes.
- Aggregate complaint records into monthly time series.
- Investigate missing reporting periods and partial months.
- Identify historical complaint trends and potential calendar effects.
- Develop time-based and lag-based predictive features.
- Establish a naive forecasting baseline.
- Compare Random Forest and Gradient Boosting regression models.
- Evaluate forecasting performance using MAE, RMSE, and WAPE.
- Investigate forecasting performance across selected financial products.

## Dataset

The project uses the Consumer Financial Protection Bureau (CFPB) Consumer Complaints dataset supplied for the internship assignment.

**Dataset characteristics:**

| Attribute | Description |
|---|---|
| Original records | 62,516 |
| Original features | 12 |
| Reporting period | May 2017 – August 2023 |
| Monthly observations | 76 |
| Complete months used | 74 |
| Final modelling observations | 71 |

The dataset includes complaint dates, financial products, complaint issues, submission channels, company responses, and other complaint-related information.

The `Date submitted` field was used for monthly aggregation.

**Data availability:** Raw input files are not included in this repository. Place the supplied source files in `data/raw/` before running the notebook.

Required files:

- `Consumer_Complaints.xlsx`
- `ConsumerComplaints_DataDictionary.csv`

## Project Structure

```text
consumer-complaint-forecasting/
│
├── data/
│   ├── raw/
│   │   └── (Source datasets - excluded from Git)
│   │
│   └── processed/
│       └── monthly_modeling_dataset.csv
│
├── models/
│   ├── random_forest_model.joblib
│   └── gradient_boosting_model.joblib
│
├── notebooks/
│   └── 01_dataset_inspection.ipynb
│
├── reports/
│   ├── Consumer_Complaint_Forecasting_Final_Report.pdf
│   ├── validation_metrics.csv
│   ├── test_metrics.csv
│   ├── test_predictions.csv
│   ├── random_forest_feature_importance.csv
│   ├── gradient_boosting_feature_importance.csv
│   ├── product_validation_metrics.csv
│   ├── product_test_metrics.csv
│   ├── product_test_predictions.csv
│   └── product_error_analysis.csv
│
├── .gitignore
└── README.md
```

## Methodology

### 1. Data Inspection and Preparation

The initial dataset was inspected for:

- Missing values.
- Duplicate records.
- Duplicate complaint identifiers.
- Date consistency.
- Reporting-period completeness.

Missing values in descriptive fields were retained because they did not prevent the records from contributing to monthly complaint-volume aggregation.

The first and last reporting months were excluded from the main modelling analysis to avoid using partial monthly totals.

### 2. Exploratory Data Analysis

Monthly complaint volumes were analysed using:

- Historical time-series visualisations.
- Descriptive statistics.
- Three-month moving averages.
- Calendar-month averages.
- Trend and fluctuation analysis.

### 3. Feature Engineering

The prediction target was **Monthly Complaint Count**.

The following features were developed:

| Feature | Description |
|---|---|
| Year | Calendar year |
| Month | Calendar month |
| Time_Index | Sequential monthly index |
| Month_Sin | Cyclical month transformation |
| Month_Cos | Cyclical month transformation |
| Lag_1 | Previous month's complaint count |
| Lag_2 | Complaint count from two months earlier |
| Lag_3 | Complaint count from three months earlier |
| Rolling_Mean_3 | Previous three-month average |

Lagged features and rolling statistics were constructed using historical observations to avoid using the target month's complaint count as an input.

### 4. Model Development

Three forecasting approaches were evaluated.

**Naive Baseline**

Uses the previous month's actual complaint count as the forecast for the current month.

**Random Forest Regression**

An ensemble learning model configured with:

- 300 estimators.
- Maximum depth: 4.
- Minimum samples per leaf: 2.
- Random state: 42.

**Gradient Boosting Regression**

A boosting-based regression model configured with:

- 100 estimators.
- Learning rate: 0.03.
- Maximum depth: 2.
- Random state: 42.

### 5. Chronological Validation and Testing

The 71 modelling observations were divided chronologically:

| Dataset | Observations | Period |
|---|---:|---|
| Training | 49 | Sep 2017 – Sep 2021 |
| Validation | 11 | Oct 2021 – Aug 2022 |
| Testing | 11 | Sep 2022 – Jul 2023 |

Validation data was used for model comparison and selection. The test dataset was retained for final evaluation.

## Model Performance

### Overall Validation Results

| Model | MAE | RMSE | WAPE |
|---|---:|---:|---:|
| Naive Baseline | 92.73 | 112.95 | 9.20% |
| Random Forest | 92.79 | 133.07 | 9.21% |
| Gradient Boosting | 102.42 | 143.84 | 10.16% |

The naive baseline achieved the best validation performance across the three evaluation metrics.

### Overall Test Results

| Model | MAE | RMSE | WAPE |
|---|---:|---:|---:|
| Naive Baseline | 129.64 | 235.26 | 10.95% |
| Random Forest | 130.42 | 225.09 | 11.02% |
| Gradient Boosting | 104.15 | 190.75 | 8.80% |

Gradient Boosting achieved the lowest test MAE, RMSE, and WAPE.

The difference between validation and test performance highlights the importance of evaluating time-series models across different chronological periods.

## Product-Level Analysis

Five major financial product categories were selected for additional forecasting investigation:

1. Checking or savings account.
2. Credit card or prepaid card.
3. Credit reporting, credit repair services, or other personal consumer reports.
4. Mortgage.
5. Money transfer, virtual currency, or money service.

Models were selected independently for each category using validation WAPE.

### Product-Level Test Results

| Product | Selected Model | MAE | RMSE | WAPE |
|---|---|---:|---:|---:|
| Checking or savings account | Naive Baseline | 68.36 | 142.31 | 13.15% |
| Credit card or prepaid card | Naive Baseline | 47.36 | 73.26 | 15.14% |
| Credit reporting | Gradient Boosting | 18.34 | 23.22 | 11.05% |
| Mortgage | Gradient Boosting | 29.83 | 31.87 | 62.27% |
| Money transfer | Naive Baseline | 9.36 | 12.52 | 10.66% |

The results demonstrate that forecasting performance varies across financial product categories.

The mortgage model showed substantial overprediction during the test period, while the other four categories achieved lower WAPE values.

## Key Findings

- Monthly complaint volumes varied considerably throughout the reporting period.
- The naive baseline was difficult to outperform during validation.
- Gradient Boosting achieved the strongest overall held-out test performance.
- Previous-month complaint counts and the sequential time index were the most influential features in the tree-based models.
- Product-level forecasting performance differed across categories.
- Mortgage complaint forecasts showed a notable tendency toward overprediction.
- All three overall models underpredicted the unusually high complaint volume recorded in July 2023.

## Evaluation Metrics

The project uses three standard forecasting metrics:

- **MAE (Mean Absolute Error):** Average absolute difference between actual and predicted complaint counts.
- **RMSE (Root Mean Squared Error):** Penalises larger forecasting errors more heavily.
- **WAPE (Weighted Absolute Percentage Error):** Total absolute forecasting error relative to total actual complaint volume.

Lower values indicate better forecasting performance.

## Limitations

- The monthly modelling dataset contains only 71 usable observations.
- The first and last reporting months were excluded because they were partial periods.
- Sudden changes in complaint volumes may not be captured by historical lag-based features.
- Product-level forecasting performance varies considerably.
- The evaluation uses rolling one-month-ahead forecasts, where previous actual monthly complaint counts are available when making the next prediction.
- The models do not incorporate external economic, regulatory, or operational variables.
- The results should not be interpreted as evidence of misconduct, regulatory violations, or future company performance.

## Running the Project

### Requirements

- Python 3.10 or later.
- Jupyter Notebook.
- pandas.
- NumPy.
- Matplotlib.
- Seaborn.
- scikit-learn.
- openpyxl.
- joblib.

### Installation

Clone the repository:

```bash
git clone https://github.com/Vedline2547/consumer-complaint-forecasting.git
```

Navigate into the project:

```bash
cd consumer-complaint-forecasting
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

Install dependencies:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn openpyxl joblib jupyter
```

Place the two original dataset files inside:

```text
data/raw/
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open:

```text
notebooks/01_dataset_inspection.ipynb
```

Run the notebook cells sequentially.

## Saved Models and Outputs

The repository includes:

- Trained Random Forest model.
- Trained Gradient Boosting model.
- Processed monthly modelling dataset.
- Validation and test metrics.
- Overall test predictions.
- Product-level predictions and metrics.
- Feature-importance analysis.
- Final technical report in PDF format.

## Future Improvements

Potential future improvements include:

- Incorporating economic and financial indicators.
- Exploring additional forecasting algorithms.
- Investigating longer historical datasets.
- Evaluating rolling-origin validation across multiple forecasting windows.
- Developing recursive multi-month forecasting.
- Improving category-specific forecasting performance.
- Building an interactive complaint intelligence dashboard.

## Author

**Vedline Ochieng Odhiambo**

Machine Learning & AI Enthusiast | Python Developer | Civil Engineering × AI

- GitHub: [@Vedline2547](https://github.com/Vedline2547)
- LinkedIn: [Vedline Ochieng](https://www.linkedin.com/in/vedline-ochieng-025146290/)

---

*Developed as part of the AnalystLab Africa Experience Lab Internship Programme – Week 4, Machine Learning Track.*
