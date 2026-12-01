# Credit Scorecard and Reject Inference in R

## Question
A bank only observes repayment for applicants it approved. How good is a scorecard built on approved loans when judged on everyone who applies, does reject inference help, and what approval rate maximises profit?

## Key findings
*(Fill in from your own run — see `reports/report.qmd`.)*

## What is in it
- Simulated 40,000 applications with known default probabilities and a selective historical approval rule (55% approved)
- Messy raw data: duplicates, missing incomes, impossible ages, utilisation keyed as %, label variants, with a cleaning log
- Weight of evidence / information value binning and logistic regression on WoE
- Points scorecard (600 points = 50:1 odds, 20 points to double)
- KS, Gini, AUC, decile calibration and population stability index (PSI)
- Evaluation on approved loans vs all applicants vs declined only
- Reject inference (fuzzy and hard cut-off augmentation) against an oracle trained on everyone
- Profit-based approval cutoff using the true default probabilities, with a bootstrap

## Tools
R, dplyr, tibble, tidyr, Quarto.

## Reproduce
```r
install.packages(c("dplyr", "tibble", "tidyr", "knitr"))
source("R/00_simulate_data.R"); source("R/01_clean_explore.R")
source("R/02_build_scorecard.R"); source("R/03_selection_bias_and_policy.R")
# then render reports/report.qmd
```

## Project structure
```
R/            functions and numbered scripts 00–03
data/raw/     simulated applications
data/clean/   cleaned data and results (.rds)
reports/      report.qmd
```

## Limitations
Simulated data, selection depends only on observed variables, and profit assumes fixed gain and loss per loan.
