# Whom to Call for a Deposit

A Portuguese bank phoned clients from May 2008 through November 2010 and offered a term deposit. This repository estimates who subscribes, and separates what is known **before the call** from what is known only **after the call ends**.

**Before dialing, call prior subscribers first.** On the client-level file, a previous subscription multiplies the odds of another subscription by **8.39** (95% Wald CI 7.35 to 9.57) and lifts the reference client from **7.7%** to **41.3%**. A housing loan and another redial both lower the odds. A €1,000 balance difference is detectable and too small to change the list.

**After the call, rank finished contacts with a PCA lasso.** On the held-out macroeconomic file that score reaches **AUROC 0.941** (DeLong 95% CI 0.932 to 0.950). At the training Youden cutoff of 0.114 it captures **418 of 451** subscribers (sensitivity 0.927) and converts **41.7%** of the names it lists, against a **10.9%** base rate.

Call duration is the strongest single separator in the file (median 423.5 seconds among subscribers, 163.5 among everyone else) and is unknown until the call is over. It is used only in completed-call models. Adding it to a two-term baseline moves validation AUROC from **0.653** to **0.871**.

| | |
|---|---|
| Course | MSDS 6372, Applied Statistics: Inference and Modeling, SMU, Fall 2026 |
| Authors | Aaron Powell (`PowellOnPoint`), Isabella Westlauer (`Iwestlauer`) |
| Instructor | Dr. Jacob Turner |
| Read the analysis | [HTML](Whom_to_call.html) · [PDF](Whom_to_call_print.pdf) · [Slides](Whom%20to%20Call%20for%20a%20Deposit.pptx) |
| Rerun from | [`Review/Whom_to_call.rmd`](Review/Whom_to_call.rmd) |

## Results

Odds ratios are from the training fit. Predictive metrics are on `bank-additional.csv`. Each cutoff was chosen on the training ROC and then frozen.

### Whom to dial

Additive logistic regression on the `bank-full.csv` training complement (n = 40,690). Age enters as a quadratic and the curve bottoms at 44.0. Probability changes are for the reference client: married, blue-collar, age 39, secondary education, €449 balance, a housing loan, no personal loan, cellular, May, second call of the campaign, no prior contact.

| Signal | Contrast | Odds ratio (95% CI) | At the reference client |
|---|---|---:|---|
| Prior campaign success | `success` vs `unknown` | 8.39 (7.35, 9.57) | 7.7% → 41.3% |
| Housing loan | yes vs no | 0.578 (0.534, 0.626) | 42.2% lower odds |
| Another contact this campaign | +1 call | 0.917 (0.901, 0.934) | 8.3% lower odds |
| Account balance | +€1,000 | 1.020 (1.011, 1.030) | 7.7% → 7.9% |
| Call duration (completed-call equation only) | +60 seconds | 1.286 (1.275, 1.296) | — |

### How to score a finished contact

Validation n = 4,119, prevalence 0.109. The first row omits call duration. The other rows include it.

| Model | Youden cutoff | Sensitivity | Specificity | PPV | AUROC (DeLong 95% CI) |
|---|---:|---:|---:|---:|---|
| Baseline, `campaign + poutcome` | 0.105 | 0.353 | 0.885 | 0.273 | 0.653 (0.625, 0.681) |
| Baseline + duration | 0.089 | 0.798 | 0.785 | 0.314 | 0.871 (0.854, 0.888) |
| Lasso | 0.127 | 0.909 | 0.853 | 0.431 | 0.941 (0.932, 0.950) |
| **PCA lasso (deployed)** | **0.114** | **0.927** | **0.841** | **0.417** | **0.941 (0.932, 0.950)** |
| QDA | 0.033 | 0.874 | 0.811 | 0.363 | 0.901 (0.889, 0.914) |
| Tree | 0.091 | 0.938 | 0.790 | 0.355 | 0.924 (0.914, 0.934) |

The paired DeLong test does not separate the PCA lasso from the raw-indicator lasso. The deployed score uses the same penalty, with the five macro series replaced by three training principal components (99.3% of their standardized variance).

## Method

[`Review/Whom_to_call.rmd`](Review/Whom_to_call.rmd) is the canonical script. [`Review/Whom_to_call_print.rmd`](Review/Whom_to_call_print.rmd) is the same analysis for the PDF. Notebooks in `Dev/` are drafts.

1. **Two files.** Interpretation uses `bank-full.csv` (client, balance, campaign history). Prediction uses `bank-additional-full.csv`, which adds five Banco de Portugal indicators. Those indicators stay out of the dial-list equation.
2. **Holdout.** The publisher's 10% file is removed by exact row match. `bank.csv` (4,521) leaves 40,690 training rows. On the macro file, 12 exact copies are dropped (41,188 → 41,176), then `bank-additional.csv` (4,119) leaves 37,057 training rows. Subscription rates are 11.72% vs 11.52%, and 11.30% vs 10.95%.
3. **Duration.** It enters completed-call models only.
4. **Cutoff.** Youden's J is maximized on the training ROC and applied unchanged to validation probabilities. The file has no call cost, so a false positive and a false negative count equally.

## Reproduce

From the repository root:

```r
install.packages(c(
  "tidyverse", "rmarkdown", "knitr", "glmnet", "Matrix",
  "pROC", "caret", "MASS", "tree"
))
rmarkdown::render("Review/Whom_to_call.rmd")
rmarkdown::render("Review/Whom_to_call_print.rmd")  # needs xelatex
```

Or open `msds-6372-project2-bank.Rproj` and knit those two files. The project is UTF-8 and does not save the workspace. `set.seed(6372)` is set immediately before each `cv.glmnet`. There is no `renv` lockfile. The script checks the split sizes, the rates, the headline odds ratios, and the PCA count. A failed check means the rerun did not match this repository.

## Data

UCI Bank Marketing, Moro, Rita, and Cortez (2014), [doi:10.24432/C5K306](https://doi.org/10.24432/C5K306). Files are semicolon-separated. `"unknown"` is a recorded level. Column definitions are in `Data/bank-names.txt` and `Data/bank-additional-names.txt`.

| File | Rows used | Role |
|---|---:|---|
| `Data/bank-full.csv` | 45,211 | Objective 1 parent file. 17 columns. |
| `Data/bank.csv` | 4,521 | Objective 1 validation. |
| `Data/bank-additional-full.csv` | 41,176 after 12 exact copies are removed (41,188 as shipped) | Objective 2 parent file. 21 columns. |
| `Data/bank-additional.csv` | 4,119 | Objective 2 validation. |

## Scope

The fits describe Portuguese retail clients contacted in conditions like 2008–2010, inside the training range of quarterly employment (4,963.6 to 5,228.1).

- Neither file has a client id, so one person can appear on both sides of the split.
- On `bank-full.csv`, month mixes season with the crisis, because that file has no year and no macro covariates.
- The Youden cutoff is cost-blind. Replace it when a call cost and a deposit margin exist.
- The holdout is the publisher's random 10% file. A deployment check should be a later time window.

## Citation

Moro, S., Rita, P., & Cortez, P. (2014). Bank Marketing [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5K306

Moro, S., Cortez, P., & Rita, P. (2014). A data-driven approach to predict the success of bank telemarketing. *Decision Support Systems*. https://doi.org/10.1016/j.dss.2014.03.001

Moro, S., Laureano, R., & Cortez, P. (2011). Using data mining for bank direct marketing: An application of the CRISP-DM methodology. In P. Novais et al. (Eds.), *Proceedings of the European Simulation and Modelling Conference — ESM'2011* (pp. 117–121). EUROSIS.

Literature review for the course: https://bank-marketing-literature-review-msds-rypg.pages.grok.bot/

Source: https://github.com/PowellOnPoint/msds-6372-project2-bank-marketing
