# Predicting HDB Resale Prices

A regression analysis of Singapore HDB resale prices, completed for
ST3131 Regression Analysis at the National University of Singapore.

## Overview

This project uses 20,509 transactions from 2017 for model development
and 4,136 transactions from January–March 2018 for testing.

The analysis covers data inspection, feature engineering, exploratory
visualisation, model development, diagnostics and prediction.

## Methods

- Ordinary least squares with price and log-price responses
- Quadratic terms and town-specific area and lease interactions
- Feasible weighted least squares
- Ridge regression
- Chronological validation within the training period

## Results

The selected model was ridge regression with a penalty of 0.01.

| Test metric | Result |
|---|---:|
| RMSE | S$49,488.37 |
| R² | 0.904826 |

Ridge and the corresponding OLS model performed essentially equally
in validation. Most of the improvement came from the richer model
specification.

## Project files

- `src/hdb-resale-price-prediction.ipynb`: complete analysis
- `report/report.pdf`: written report
- `data/`: training and test datasets
- `requirements.txt`: Python dependencies

## Running the analysis

Open a terminal in the project folder and run:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
cd src
jupyter notebook hdb-resale-price-prediction.ipynb
```

Run the notebook from top to bottom.

## Data source

Contains HDB Resale Flat Prices data from
[data.gov.sg](https://data.gov.sg/collections/189/view),
made available under the
[Singapore Open Data Licence](https://data.gov.sg/open-data-licence).

The included CSV files contain the periods supplied for the assignment.
