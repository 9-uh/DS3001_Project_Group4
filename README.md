# DS 3001 Semester Project

## Project Information

- **Project title:** Predicting NYC Airbnb Nightly Rates from Historical Pricing Windows
- **Team members:** Nina Breen, Marin Marcillac, Claire McGinn, Roney Nguyen
- **Repository URL:** https://github.com/9-uh/DS3001_Project_Group4

## Project Overview

This project evaluates whether historical monthly pricing windows (1-, 3-, and 6-month averages) combined with static property features can accurately predict next-month listed nightly rates (`rate_avg`) for New York City Airbnb listings. We compare Ordinary Linear Regression, LASSO, k-Nearest Neighbors (kNN), and Random Forest regression against a Historical Average Baseline using time-based cross-validation (February–June 2026) and a July 2026 holdout test set.

## Repository Structure

```text
.
├── README.md
├── notebook.ipynb
├── final_report.docx
└── data/
    ├── README.md
    ├── listing_data.csv
    └── past_calendar_rates.csv
```

- **notebook.ipynb** is the primary notebook. It runs end-to-end using relative paths and reproduces all exploratory summaries, models, tables, and figures reported in final_report.docx.

- **final_report.docx** contains the completed semester project final report.

- **data/** contains the raw CSV datasets and provenance/reproducibility documentation in data/README.md.

## Reproducing the Analysis
Clone this repository.

Ensure Python 3.10+ is installed with pandas, numpy, matplotlib, seaborn, and scikit-learn.

Open notebook.ipynb, restart the kernel, and run all cells from beginning to end.