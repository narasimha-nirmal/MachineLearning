# Linear Regression — Power Plant Energy Output Prediction

## Overview
Predicting the net hourly electrical energy output of a Combined Cycle Power Plant (CCPP) using various regression techniques. The study compares simple, multiple, polynomial, and interaction-based regression models to identify the best predictor of energy output.

## Dataset
**Combined Cycle Power Plant (CCPP) Dataset**
- **Source:** UCI Machine Learning Repository
- **Period:** 2006–2011
- **Instances:** 9,568
- **Target Variable:** Net Hourly Electrical Energy Output (PE) in MW

| Feature | Description |
|---------|-------------|
| AT | Ambient Temperature (°C) |
| V | Exhaust Vacuum (cm Hg) |
| AP | Ambient Pressure (millibar) |
| RH | Relative Humidity (%) |

## Techniques Used

### Models Explored
| Model | Description |
|-------|-------------|
| Simple Linear Regression | Single predictor models for each feature |
| Multiple Linear Regression | All 4 predictors combined |
| Polynomial Regression | Degree 2 and 3 polynomial terms |
| Interaction Terms | Pairwise and full cross-feature interactions |

### Methodology
1. **Exploratory Data Analysis** — scatterplots, pairwise correlation analysis
2. **Model Fitting** — OLS regression for each model variant
3. **Statistical Testing** — p-values and null hypothesis testing for predictor significance
4. **Train-Test Evaluation** — Residual Sum of Squares (RSS) on held-out test set
5. **Model Selection** — comparison of all variants based on test RSS

## Key Results
- Ambient Temperature (AT) was the single strongest predictor
- Multiple regression significantly outperformed simple regression
- Polynomial and interaction terms improved fit beyond linear models
- Statistical tests confirmed significance of all four predictors

## Files
```
Linear_Regression_Power_Plant_Energy/
├── data/
│   └── CCPP/        # Power plant dataset + Readme.txt
└── notebook/        # MalavalliVenkataraman_NirmalNarasimha_HW(2).ipynb
```

## Authors
Nirmal Narasimha · Malavalli Venkataraman
