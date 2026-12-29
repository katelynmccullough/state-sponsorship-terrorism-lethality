# State Sponsorship and Terrorist Organization Lethality (1998–2005)

Econometrics research project examining the relationship between state sponsorship and recorded civilian fatalities among organizations in the Big Allied and Dangerous (BAAD I) dataset.

## Research question

What is the relationship between state sponsorship and the lethality of terrorist organizations from 1998 to 2005?

## Dataset and approach

The BAAD analytical sample includes **395 organizations** (**32 sponsored**, **363 nonsponsored**). Supplementary NAG active- and de facto-support records were linked for exploratory support-type comparisons; **17 of 32 sponsored organizations** were linked. Methods include descriptive analysis, log-OLS regression with HC3 robust standard errors, propensity-score matching, PPML, logistic regression, and sensitivity checks.

## Selected findings

- **75.0%** of sponsored organizations and **36.1%** of nonsponsored organizations recorded at least one fatality.
- Unadjusted log-OLS sponsorship coefficient: **1.645** (HC3 p < 0.001).
- Fully adjusted log-OLS sponsorship coefficient: **0.089** (HC3 p = 0.805).
- Primary matching: **30 pairs**, average recorded-fatality difference **+25.67** (p = 0.337).
- Capacity-adjusted matching: **26 pairs**, average recorded-fatality difference **−122.23** (p = 0.385).

These estimates are observational associations, not identified causal effects. Matching balance is imperfect and organizational-capacity controls could be post-treatment variables.

## Files

- [`analysis/ECO4422_Project.Rmd`](analysis/ECO4422_Project.Rmd): R Markdown analysis.
- [`analysis/ECO4422_Project.html`](analysis/ECO4422_Project.html): rendered analysis output.
- [`report/Part3_Report.pdf`](report/Part3_Report.pdf): Part 3 report.
- [`report/Part3_Report.tex`](report/Part3_Report.tex): editable LaTeX source.
- [`figures/figure1_raw_fatalities.pdf`](figures/figure1_raw_fatalities.pdf): raw fatality figure.

## Data

The source data is not included in this repository because its redistribution terms were not confirmed.

| Save as | Source |
|---|---|
| `data/source/BAAD_Database.sav` | [BAAD 1 lethality data, 1998-2005 (START)](https://www.start.umd.edu/data-tools/big-allied-and-dangerous-baad-database-1-lethality-data-1998-2005) |
| `data/source/Monadic_Rebel_Group_active_support.csv` | NAG dataset, Dangerous Companions Project (Belgin San-Akca) |
| `data/source/Monadic_Rebel_Group_defacto_support.csv` | NAG dataset, Dangerous Companions Project (Belgin San-Akca) |

## Reproducing the analysis

Save the three files under the names above, then knit `analysis/ECO4422_Project.Rmd`. It writes its tables, figures and models to `analysis/outputs/`. The included HTML is a rendered copy of the finished analysis.

## Authorship

Katelyn McCullough — ECO 4422 Econometrics, Florida Polytechnic University (2026).
