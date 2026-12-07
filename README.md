# nhs-prescribing-forecast
Predicting NHS prescription demand using machine learning and interactive dashboards

## Project Overview
The aim of this project is to predict prescription demands for medicines in the UK for sufficient budget allocation in the future years. Our primary target should be the monthly number of prescription items, with expenditure analysis as a secondary feature. The initial geographical scope will be in England. 

## Data Source
The project uses publicly available prescribing data from the NHS Business Services Authority (NHSBSA) English Prescribing Dataset, accessed through the NHSBSA Open Data Portal API.

## Current Status

The first end-to-end version is working: data is collected from the NHSBSA API, four models are compared in backtests, a six-month forecast is produced, and the results are shown in a Streamlit dashboard.

- **Data:** monthly prescription items for metformin (BNF chemical substance `0601022B0`) in England, January 2023 to July 2026 (43 months), from the NHSBSA English Prescribing Dataset.
- **Forecast:** August 2026 to January 2027, from a linear regression with a time trend, month indicators and the number of weekdays in each month.
- **Limits:** these are point forecasts; prediction intervals have not been estimated yet. The forecast covers one medicine and does not count patients.

## Results

Each model was evaluated in rolling backtests: trained on the first 24, 30 and 36 months, then tested on the following 7 months. The table shows mean absolute error (MAE) averaged across the three splits.

| Model | MAE (prescription items) |
|:---|---:|
| Regression + weekday count (selected) | 22,941 |
| PyTorch neural network | 29,101 |
| Random forest + weekday count | 48,744 |
| Regression (trend + month) | 52,090 |

Adding the number of weekdays per month reduced MAE by 56% compared with the original regression. Monthly item totals are around 2 to 2.5 million, so the selected model's average error is about 1% of a typical month.

## Project Roadmap

| Issue | Phase | Key Objectives | Status |
|:---|:---|:---|:---|
| NHS-001 | Project Planning | Define the research question, scope, target variable, and success criteria | Complete |
| NHS-002 | GitHub Setup | Establish repository structure, version control, and development workflow | Complete |
| NHS-003 | Python Environment | Configure dependencies, testing, linting, and GitHub Actions CI | Complete |
| NHS-004 | API Integration | Integrate NHSBSA prescribing API, implement pagination, and develop automated tests | Complete |
| NHS-005 | Data Collection & EDA | Collect historical data, clean and aggregate prescribing volumes, and visualise trends | Complete |
| NHS-006 | Baseline Forecasting | Develop naive and seasonal naive forecasting baselines | Complete |
| NHS-007 | Advanced Forecasting | Compare regression, random forest and a PyTorch neural network; SARIMA and XGBoost still to try | Partly complete |
| NHS-008 | Model Evaluation | Evaluate forecasting accuracy using rolling time-series backtests and MAE | Complete |
| NHS-009 | Dashboard Development | Interactive Streamlit dashboard for historical trends, forecasts and model comparison | Complete |
| NHS-010 | Deployment & Documentation | Deploy the dashboard, add prediction intervals, and document the methodology | Planned |

## Repository Structure

| Path | Contents |
|:---|:---|
| `src/nhs_forecast/api.py` | NHSBSA API client with pagination |
| `scripts/explore_sql.py` | Collects monthly metformin totals through the NHSBSA SQL endpoint |
| `scripts/forecast_baseline.py` | Naive and seasonal naive baselines |
| `scripts/backtest_regression.py` | Rolling backtests for the regression and random forest models |
| `scripts/train_pytorch.py` | Rolling backtests for the PyTorch neural network |
| `scripts/forecast_future.py` | Fits the selected model and writes the six-month forecast |
| `app.py` | Streamlit dashboard |
| `data/processed/` | Monthly totals (CSV and Parquet) |
| `outputs/` | Forecast table and chart |
| `tests/` | Unit tests for the API client and utilities |

## How to Run

```bash
python -m pip install -e ".[dev]"
python -m pip install -r requirements-dashboard.txt
python -m pytest            # run the tests
python scripts/forecast_future.py
streamlit run app.py        # open the dashboard
```

## Technology Stack

| Category | Technologies |
|:---|:---|
| Programming | Python |
| Data Processing | pandas, NumPy, PyArrow |
| Data Source | NHSBSA Open Data Portal (API and SQL endpoint) |
| Modelling | scikit-learn (linear regression, random forest), PyTorch |
| Visualisation | Matplotlib, Streamlit charts |
| Dashboard | Streamlit |
| Testing & Quality | pytest, Ruff |
| Version Control & CI | Git, GitHub Actions |
