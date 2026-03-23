# Random Forest & Ensemble Methods — APS Truck Failure Detection

## Overview
Cost-sensitive binary classification to detect Air Pressure System (APS) failures in Scania trucks before they occur. The dataset is severely imbalanced (1:59 ratio), making imputation strategy and class-imbalance handling critical. Multiple ensemble methods and imputation approaches are compared under a custom cost metric.

## Dataset
**APS Failure and Operational Data for Scania Trucks**
- **Source:** UCI Machine Learning Repository
- **Training set:** 60,000 samples (59,000 negative, 1,000 positive)
- **Test set:** 16,000 samples
- **Features:** 171 anonymized operational attributes
- **Class imbalance ratio:** ~1:59 (positive:negative)

### Cost-Sensitive Evaluation
| Prediction | Cost |
|------------|------|
| False Positive (unnecessary maintenance) | 10 |
| False Negative (missed failure → breakdown) | 500 |

## Techniques Used

### Models
| Model | Variant |
|-------|---------|
| Random Forest | Standard (unbalanced) |
| Random Forest | Class-weight balanced |
| XGBoost | Gradient boosting classifier |

### Missing Data Imputation Strategies Compared
| Strategy | Description |
|----------|-------------|
| Mean Imputation | Replace missing with column mean |
| Median Imputation | Replace missing with column median |
| Mode Imputation | Replace missing with most frequent value |
| KNN Imputation | Use k-nearest neighbors to infer missing values |
| MICE | Multiple Imputation by Chained Equations |

### Class Imbalance Handling
- **SMOTE** (Synthetic Minority Over-sampling Technique) — generates synthetic minority class samples
- **Class weights** — penalize majority class during training
- Comparison of balanced vs unbalanced model performance

### Model Evaluation
- Confusion matrix
- ROC-AUC score
- Accuracy, Precision, Recall
- **Custom cost metric** = 10 × FP + 500 × FN

## Key Results
- MICE imputation generally outperformed simpler strategies
- Balanced Random Forest significantly reduced false negatives (critical for this domain)
- SMOTE combined with balanced weights achieved the lowest total cost
- XGBoost was competitive but Random Forest showed more consistent results
- Feature importance analysis highlighted top operational predictors of failure

## Files
```
Random_Forest_APS_Truck_Failure_Detection/
├── data/
│   ├── aps_failure_training_set.csv
│   ├── aps_failure_test_set.csv
│   └── aps_failure_description.txt
└── notebook/        # MalavalliVenkataraman_NirmalNarasimha_HW6.ipynb
```

## Authors
Nirmal Narasimha · Malavalli Venkataraman
