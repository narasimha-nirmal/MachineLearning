# Logistic Regression & Naïve Bayes — Activity Recognition

## Overview
Classification of human physical activities from wireless sensor time-series data using Logistic Regression (with L1/L2 regularization) and Naïve Bayes. Feature selection via RFECV and regularization tuning are central to achieving high classification performance on the AReM dataset.

## Dataset
**AReM (Activity Recognition system based on Multisensor data fusion)**
- **Source:** UCI Machine Learning Repository
- **Activities:** 7 classes — bending1, bending2, cycling, lying, sitting, standing, walking
- **Files:** 88 CSV time-series files
- **Features used:** Mean, Median, Standard Deviation extracted per RSS sensor channel

## Techniques Used

### Models
| Model | Variant |
|-------|---------|
| Logistic Regression | L1 regularization (Lasso) |
| Logistic Regression | L2 regularization (Ridge) |
| Naïve Bayes | Gaussian variant |
| Naïve Bayes | Multinomial variant |

### Feature Selection
- **RFECV (Recursive Feature Elimination with Cross-Validation)** — automatically selects the optimal feature subset
- Pairwise feature comparison to assess individual predictive power
- Statistical significance testing via p-values

### Hyperparameter Tuning
- Cross-validation over regularization strength λ (C parameter)
- StratifiedKFold to handle class imbalance
- GridSearchCV for exhaustive parameter search

### Model Evaluation
- Confusion matrix analysis
- ROC-AUC scoring
- Cross-validation accuracy
- Comparison of Logistic Regression vs. Naïve Bayes on all activity classes

## Key Results
- L1 regularization provided automatic feature selection with competitive accuracy
- RFECV reduced feature dimensionality while maintaining performance
- Logistic Regression outperformed Naïve Bayes on this dataset
- Class imbalance analysis revealed some activity classes underrepresented

## Files
```
Logistic_Regression_Naive_Bayes_Activity_Recognition/
├── data/
│   └── AReM/        # 88 CSV files across 7 activity folders
└── notebook/        # MalavalliVenkataraman_NirmalNarasimha_HW(4).ipynb
```

## Authors
Nirmal Narasimha · Malavalli Venkataraman
