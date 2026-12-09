# Funding vs Burden: Is Women's Health Research Underfunded?

Portfolio analysis comparing US NIH research funding and clinical-trial activity with disease burden (DALYs, GBD 2023), with a focus on female-dominant conditions.

**Status:** work in progress. Notebooks 01–02 complete; notebook 03 (clinical trials) in progress.

## Notebooks
1. `01_data_loading_and_cleaning`: loads and matches NIH funding and GBD burden (55 conditions, 2008–2023)
2. `02_eda_funding_vs_burden`: funding vs burden regression, group comparisons, change over time
3. `03_clinical_trials`: trial counts from ClinicalTrials.gov vs burden

## Data
- Burden: Global Burden of Disease Study 2023 (GBD 2023), Institute for Health Metrics and Evaluation (IHME), https://vizhub.healthdata.org/gbd-results/
- Funding: NIH RCDC estimates of funding for various research, condition, and disease categories, https://report.nih.gov/funding/categorical-spending
- Clinical trials: ClinicalTrials.gov API v2, https://clinicaltrials.gov

Raw data files are not included; processed tables are in `data/processed/`. Full README coming soon.
