# ITS8080 – Energy Data Science Project

## Home Energy Management System (HEMS)

Semester project for the ITS8080 Energy Data Science course.

**Student:** Mihhail Korasteljov  
**Student ID:** 266050IV  
**University:** Tallinn University of Technology (TalTech)  
**Course:** ITS8080 Energy Data Science  
**Semester:** Autumn 2026  

## Project Description

The objective of this project is to develop a Home Energy Management System (HEMS) using historical household electricity demand, photovoltaic (PV) generation, electricity prices and weather data.

The project covers the complete energy data science workflow, from exploratory data analysis and data preparation to electricity demand forecasting and optimal battery control.

## Project Structure

### Jupyter Notebooks

| Task | Description |
|---|---|
| Tasks 1–4 | Exploratory data analysis, statistical analysis, consumption patterns and time series decomposition |
| Task 5 | Data cleaning, missing value analysis and PV reconstruction |
| Task 6 | Feature engineering, transformations, scaling and feature ranking |
| Task 7 | Chronological data splitting, baseline forecasting and evaluation metrics |
| Task 8 | Statistical forecasting using AR(1) and ARMA(1,1) models |
| Task 9 | Machine learning forecasting, hyperparameter selection and feature evaluation |
| Task 10 | Seven-day forecasting pipeline, forecast horizon analysis and prediction intervals |
| Task 11 | Optimal battery control, economic evaluation and forecast error analysis |

### Datasets

| File | Description |
|---|---|
| `266050_training.csv` | Historical hourly data from July 2013 to June 2014 |
| `266050_forecast.csv` | Seven-day forecasting dataset, 1–7 July 2014 |
| `266050_optimization.csv` | Battery optimisation dataset, 8 July 2014 |

### Project Documentation

- Final semester project report covering Tasks 1–11.
- Final project presentation.
- Jupyter notebooks containing Python implementations, visualisations, experimental results and conclusions.
- `requirements.txt` – required Python packages.

## Methods and Technologies

- Exploratory data analysis and time series decomposition
- Hourly median and Random Forest imputation
- Feature engineering and cyclical encoding
- Chronological training, validation and test splitting
- Naive and seasonal forecasting baselines
- AR(1) and ARMA(1,1)
- Linear Regression and Ridge Regression
- Support Vector Regression (SVR)
- Random Forest Regression
- Prediction intervals and uncertainty analysis
- Mixed-Integer Linear Programming (MILP)
- Battery optimisation using Pyomo and HiGHS

## Main Results

| Experiment | Result |
|---|---|
| PV reconstruction | Random Forest reduced MAE by approximately 29–37% compared with hourly median imputation |
| Model validation | Random Forest achieved an nRMSE of 56.301% |
| June test week | Random Forest achieved an nRMSE of 61.808% |
| July forecast week | Random Forest achieved an nRMSE of 50.002% |
| Best July baseline | Moving average achieved an nRMSE of 52.909% |
| Optimisation day | Demand forecast RMSE of 0.232 kW |
| Planned battery savings | Approximately EUR 0.69–0.70 per day |
| Economic gap with grid reserve | EUR 0.08713 for low PV and EUR 0.08512 for high PV |

The economic gaps include both forecasting errors and the conservative scheduling strategy.

The optimisation experiments demonstrated that forecasting errors can cause physical grid constraint violations and that lower RMSE does not necessarily lead to lower electricity costs.

## Setup

Install the required Python packages:

```bash
pip install -r requirements.txt
```

For battery optimisation, ensure that Pyomo and the HiGHS solver are installed:

```bash
pip install pyomo highspy
```

## Execution

1. Clone or download the repository.
2. Install the required Python packages.
3. Open the Jupyter notebooks in VS Code or JupyterLab.
4. Execute the notebooks in task order.
5. Keep the CSV datasets in the project directory.

## Technologies

Python, Jupyter Notebook, NumPy, Pandas, Matplotlib, Seaborn, SciPy, Statsmodels, Scikit-learn, Pyomo and HiGHS.

## Conclusion

The project demonstrates how data science, machine learning and mathematical optimisation can support household energy management.

The main conclusion is that forecasting models should be evaluated not only by statistical accuracy but also by economic performance and operational feasibility.

## Author

Mihhail Korasteljov  
Tallinn University of Technology  
December 2026

