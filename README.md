# Funding vs Burden: Is Women's Health Research Underfunded?

A portfolio analysis of whether US medical research activity is proportional to disease burden, with a focus on conditions that mainly affect women.

**Questions**

1. Is US NIH research funding proportional to disease burden (DALYs), and are female-dominant conditions funded less than other conditions of similar burden?
2. Does clinical-trial activity follow disease burden, and does it differ by group?
3. Do NIH funding and trial activity agree?

## Key findings

**1. Funding and trials grow much more slowly than burden.** A 10× larger burden typically comes with only ≈2.3× more NIH funding (slope 0.36) and ≈2.2× more trials (slope 0.34), across 50–51 conditions.

![Funding vs burden](figures/scatter_with_lines.png)

**2. Female-dominant conditions receive about typical NIH funding for their burden, below the other groups, but the difference is not statistically significant.** Median funding relative to burden: female-dominant ≈1.0×, balanced ≈1.5×, male-dominant ≈1.6× (female vs others: Mann-Whitney p = 0.74).

**3. The female-dominant group had the lowest median in every year from 2008 to 2023,** and its gap to the male-dominant group did not narrow. (The same conditions are measured each year, so this shows a stable pattern, not statistical significance.)

![Funding relative to burden by group over time](figures/gap_by_year.png)

**4. Several conditions are far below typical funding for their burden,** including neck pain (≈2%), gallbladder disease (≈14%), PCOS (≈17%), psoriasis (≈17%), migraine (≈18%) and endometriosis (≈38%).

![Funding residuals by condition](figures/residuals_bar.png)

**5. Trials: female-dominant conditions are not studied less overall, but the group is split.** Median trial activity relative to burden: female-dominant ≈1.5×, balanced ≈1.1×, male-dominant ≈1.0× (p = 0.24). Female-dominant cancers and depression have many trials; endometriosis (≈29% of typical), PCOS (≈39%), migraine (≈47%) and uterine fibroids (≈76%) have fewer than typical.

![Trials vs burden](figures/trials_vs_burden.png)

**6. Low NIH funding and low trial activity tend to go together** (Spearman ρ ≈ 0.39, p ≈ 0.005). For PCOS, endometriosis and migraine, below-typical NIH funding is not offset by more trials.

![Funding vs trial residuals](figures/funding_vs_trials_residuals.png)

**7. The share of industry-led trials does not differ by group** (≈36% in each; p = 0.89), but it differs strongly by type of condition (exploratory): ≈12% for mental health and substance use vs ≈70% for autoimmune/inflammatory conditions.

**Context:** a previous analysis of NIH funding by Mirin (2021) found that funding favoured diseases affecting mainly men. This analysis, with a different set of 51 conditions and newer data, finds a difference in the same direction for funding but cannot confirm it statistically.

## Method

- **Burden:** DALYs (disability-adjusted life years) from GBD 2023, US, all ages, 2008–2023, by sex.
- **Groups:** female share of DALYs ≥ 0.6 = female-dominant, ≤ 0.4 = male-dominant, otherwise balanced (2020–2023 average).
- **Funding relative to burden:** least-squares line through log10(DALYs) and log10(funding); the residual is each condition's distance from the line (10^residual = share of typical funding). "Typical" describes the average pattern of these conditions, not a correct amount.
- **Trials:** US interventional trials started 2008–2023 per condition from the ClinicalTrials.gov API; same regression on trial counts; industry-led vs all other lead sponsors.
- **Tests:** rank-based (Mann-Whitney U, Kruskal-Wallis, Spearman), two-sided, because groups are small and data contain outliers.

## Notebooks

| Notebook                                                                     | Contents                                                                         |
| ---------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| [01_data_loading_and_cleaning](notebooks/01_data_loading_and_cleaning.ipynb) | loads NIH funding and GBD burden, matches 55 conditions, assigns groups          |
| [02_eda_funding_vs_burden](notebooks/02_eda_funding_vs_burden.ipynb)         | regression, funding residuals, group tests, sensitivity checks, change over time |
| [03_clinical_trials](notebooks/03_clinical_trials.ipynb)                     | trial counts via API, industry share, trial residuals, correlation with funding  |

Processed tables are in `data/processed/`; all charts are in `figures/`.

## Limitations

- **Small groups** (e.g. 17 / 23 / 11 funded conditions): only fairly large differences can be detected; non-significant results do not show equal funding.
- **Condition selection** affects results (adding conditions changed the group comparison from v1 to v2).
- **Name matching** between NIH categories and GBD causes involves judgment calls (e.g. infertility is a partial match).
- **NIH only:** other funders (industry, foundations, other agencies) are not included in the funding analysis; amounts are nominal (not inflation-adjusted).
- **Trial counts** depend on search terms, count multi-condition trials once per condition, and ignore trial size and phase.
- **Several tests** were run on the same conditions; borderline p-values should be treated with caution.
- **Correlation only:** the analysis shows patterns, not their causes.

## Data sources

- **Burden:** Global Burden of Disease Study 2023 (GBD 2023), Institute for Health Metrics and Evaluation (IHME). https://vizhub.healthdata.org/gbd-results/
- **Funding:** NIH Research, Condition, and Disease Categorization (RCDC) estimates, FY2008–2023. https://report.nih.gov/funding/categorical-spending
- **Clinical trials:** ClinicalTrials.gov API v2 (downloaded Dec 6, 2026). https://clinicaltrials.gov

Raw data files are not included in this repository; please download them from the sources above.

## References

- Mirin AA. Gender Disparity in the Funding of Diseases by the U.S. National Institutes of Health. _Journal of Women's Health_. 2021. doi:10.1089/jwh.2020.8682
- Steinberg JR, et al. Analysis of Female Enrollment and Participant Sex by Burden of Disease in US Clinical Trials Between 2000 and 2020. _JAMA Network Open_. 2021;4(6):e2113749. doi:10.1001/jamanetworkopen.2021.13749

## Next

- Notebook 04: share of women among trial participants compared with their share of disease burden.

## Tools

Python (pandas, NumPy, SciPy, matplotlib, seaborn, requests), Kaggle Notebooks, Git/GitHub.
