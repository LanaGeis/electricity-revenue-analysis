# electricity-revenue-analysis
# Electricity Revenue Analytics

An analysis of U.S. state electricity revenue, sales, customers, and
realized prices using EIA Form 861M data. The main case study examines
Illinois commercial electricity revenue in 2025.

## Key findings

- Illinois commercial revenue rose 13.7% to $6.08 billion in 2025.
- Higher realized prices accounted for approximately $585 million, or
  80%, of the increase.
- On the 2025 test period, linear regression reduced mean absolute
  error by 63% compared with the same-month-last-year baseline.

## Data

The analysis uses the `Monthly-States` worksheet from the
[EIA-861M Sales and Revenue workbook](https://www.eia.gov/electricity/data/eia861m/).
The included snapshot was downloaded on September 30, 2026.

Analysis covers 2015–2025, 50 states and DC, and residential,
commercial, and industrial sectors. EIA data are estimates and may be
revised; a current download may not reproduce these results.

## Run the notebook

Create and activate a Python 3.12 environment, then install dependencies:

    python -m pip install jupyterlab pandas numpy scipy scikit-learn matplotlib seaborn python-dotenv openpyxl

From the repository root, start Jupyter in the notebooks directory:

    cd notebooks
    jupyter lab

Open `final_project_geissinger.ipynb` and run the cells in order. The
notebook expects the included workbook at `data/raw/sales_revenue.xlsx`.

## Limitations

The forecast covers Illinois commercial electricity only and uses
revised data while assuming the prior month's figures were available.
Actual publication delays may affect forecast performance. Revenue is
nominal, and the data do not include weather or individual customer details.

## Author

Lana Geissinger
