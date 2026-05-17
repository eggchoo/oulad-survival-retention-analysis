# OULAD: User Retention Survival Analysis & Conversion Analysis

A methodology demonstration of **survival analysis + logistic regression for user retention modeling**, applied to the Open University Learning Analytics Dataset (OULAD). The pipeline is directly transferable to consumer internet retention problems (subscription products, mobile apps, SaaS).

## Project highlights

- **Survival analysis**: Kaplan-Meier curves, log-rank tests, **Cox PH model with assumption checking**, switched to **Weibull AFT** when PH assumption violated
- **Logistic regression** for conversion (course completion) with demographic adjustment
- **Key finding**: Early activation (within 14 days) is associated with **4.82× longer retention** and significantly higher conversion odds
- **Recommendation framework**: Onboarding intervention, accessibility support, cohort monitoring, A/B experimentation

## Method stack

| Component | Tool |
|---|---|
| Kaplan-Meier estimator | `lifelines.KaplanMeierFitter` |
| Log-rank test | `lifelines.statistics.logrank_test` |
| Cox proportional hazards | `lifelines.CoxPHFitter` |
| PH assumption check | Schoenfeld residuals + `check_assumptions()` |
| Weibull AFT | `lifelines.WeibullAFTFitter` |
| Logistic regression | `statsmodels.api.Logit` |
| Model evaluation | ROC-AUC, McFadden pseudo-R² |

## Repository structure

```
.
├── OUTLAD_user_retention & conversion_analysis.ipynb   # Main notebook
├── figures/
│   └── database_schema.png
├── data/                                               # Not in repo (433MB), see below
└── README.md
```

## Getting the data

The OULAD dataset is publicly available but excluded from this repo due to file size (`studentVle.csv` is 433 MB).

Download from: https://analyse.kmi.open.ac.uk/open-dataset#description

Place CSV files in `./data/`:
```
data/
├── assessments.csv
├── courses.csv
├── studentAssessment.csv
├── studentInfo.csv
├── studentRegistration.csv
├── studentVle.csv
└── vle.csv
```

## Business translation

This methodology transfers directly to consumer internet retention problems:

| OULAD concept | Industry equivalent |
|---|---|
| Student | New user / player / subscriber |
| Module withdrawal | Churn / uninstall / unsubscribe |
| Early activation (14-day) | New-user activation / onboarding completion |
| Course completion | Successful conversion / first purchase / habit formation |

## Why survival analysis?

In user retention, time-to-event matters — "churned on day 5" vs "churned on day 100" are different events. Binary logistic regression on "churned y/n" throws away time information and mishandles censored users. Cox PH and Weibull AFT are standard tools used at Spotify, Netflix, Microsoft for subscriber retention modeling.

## Limitations

See **"Limitations & Future Work"** section in the notebook for full discussion. Key points:

- Data vintage 2013-2014; online education landscape has evolved
- Observational data — all effects are conditional correlations, not causal
- Self-selection bias on "early activation"
- 14-day threshold is convention-based; sensitivity analysis pending
- AUC = 0.71 is moderate (suitable for screening, not precision targeting)

## License

Notebook code: MIT. Underlying OULAD dataset: see [original terms](https://analyse.kmi.open.ac.uk/open-dataset).
