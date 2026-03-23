# Decision Trees & XGBoost — Multilabel Classification

## Overview
Multilabel classification using Decision Trees with cost-complexity pruning and XGBoost with L1 regularization. The Label Powerset strategy is applied to convert multilabel targets into a single multiclass problem, enabling standard classifier usage on complex label structures.

## Dataset
Multilabel classification dataset with missing values, requiring imputation before modeling.
- **Task:** Predict multiple binary labels simultaneously
- **Challenge:** Missing data, class imbalance across label combinations
- **Label encoding:** 4 distinct label combinations via Label Powerset

## Techniques Used

### Models
| Model | Description |
|-------|-------------|
| Decision Tree | Cost-complexity pruning (alpha parameter) |
| XGBoost | Gradient boosting with L1 regularization |

### Multilabel Strategy
- **Label Powerset** — converts each unique label combination into a single class, enabling standard multiclass classifiers on multilabel problems

### Preprocessing
- **SimpleImputer** — missing value imputation (mean, median, mode strategies)
- **StandardScaler** — feature normalization before and after scaling comparison
- Variance inspection to remove near-zero-variance features

### Hyperparameter Tuning
| Parameter | Method |
|-----------|--------|
| Pruning alpha (Decision Tree) | Cross-validation over alpha range |
| L1 lambda (XGBoost) | GridSearchCV |
| max_depth (XGBoost) | GridSearchCV |

### Methodology
1. Load dataset and inspect missing values
2. Impute missing data using SimpleImputer
3. Encode multilabel targets using Label Powerset
4. Train Decision Tree with varying cost-complexity alpha
5. Select optimal alpha via cross-validation
6. Train XGBoost with L1 regularization tuning
7. Evaluate and compare both models on standardized vs raw features

## Key Results
- Pruned Decision Tree generalized significantly better than unpruned version
- XGBoost with L1 regularization outperformed Decision Tree on complex label combinations
- Feature scaling had minimal impact on tree-based models, as expected
- Label Powerset successfully converted the multilabel problem into tractable 4-class classification

## Files
```
Decision_Trees_XGBoost_Multilabel_Classification/
├── data/            # Multilabel dataset
└── notebook/        # MalavalliVenkataraman_NirmalNarasimha_HW(5).ipynb
```

## Authors
Nirmal Narasimha · Malavalli Venkataraman
