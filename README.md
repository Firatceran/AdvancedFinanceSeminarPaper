# AdvancedFinanceSeminarPaper
# Credit Risk and Credit Derivatives — Empirical Analysis

This repository contains the Python code used for the empirical analysis in my Advanced Finance seminar paper at the University of Copenhagen.

The paper investigates the following research question:

To what extent do credit default swap (CDS) spreads reflect corporate default risk, and how effectively can credit default swaps be used to manage this risk?

## Data

The analysis uses the publicly available **Credit Default Swap (CDS) Prices** dataset from Kaggle.

Dataset: https://www.kaggle.com/datasets/debashish311601/credit-default-swap-cds-prices

The dataset covers January 2015 to September 2021 and contains CDS quotations for multiple maturities. The analysis uses the five-year series (`PX5`).

**Note:** The original dataset is provided by a third party. The CDS-implied probabilities are risk-neutral quantities based on model assumptions, not predictions of actual default frequencies.

## Requirements

- Python 3
- pandas
- numpy
- matplotlib

Install the required packages:

```bash
pip install pandas numpy matplotlib
```

## How to Run

1. Download `cds.csv` from the Kaggle dataset linked above.
2. Place `cds.csv` in the same directory as `main.py`.
3. Install the required Python packages.
4. Run:

```bash
python main.py
```

The script generates the empirical results, including the comparison of corporate CDS spreads, implied default probabilities, recovery-rate sensitivity, and illustrative hedging costs.


## Author

Firat Ceran  
University of Copenhagen  
Advanced Finance Seminar, December 2026
