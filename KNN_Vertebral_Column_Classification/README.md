# K-Nearest Neighbors — Vertebral Column Classification

## Overview
Classification of patients into normal vs. abnormal vertebral column conditions using the K-Nearest Neighbors (KNN) algorithm. The goal is to identify the optimal distance metric and value of k that maximizes classification accuracy.

## Dataset
**Vertebral Column Dataset**
- **Source:** UCI Machine Learning Repository
- **Task:** Binary classification (Normal vs. Abnormal)
- **Features:** 6 biomechanical attributes derived from the shape and orientation of the pelvis and lumbar spine
  - Pelvic incidence, pelvic tilt, lumbar lordosis angle, sacral slope, pelvic radius, grade of spondylolisthesis

## Techniques Used

### Algorithm
- **K-Nearest Neighbors (KNN)** — non-parametric lazy learning classifier

### Distance Metrics Explored
| Metric | Description |
|--------|-------------|
| Euclidean | Standard straight-line distance |
| Manhattan | Sum of absolute differences |
| Minkowski | Generalization with varying p parameter |

### Methodology
1. **Exploratory Data Analysis** — scatterplots, boxplots, class distributions
2. **Train-Test Split** — stratified splitting for balanced evaluation
3. **Hyperparameter Tuning** — cross-validation over a range of k values
4. **Weighted Voting** — distance-weighted KNN for improved predictions
5. **Model Evaluation** — confusion matrix, accuracy, precision, recall

## Key Results
- Identified the optimal k value via cross-validation
- Compared performance across all three distance metrics
- Weighted polling improved classification over uniform voting
- Euclidean distance achieved best overall accuracy

## Files
```
KNN_Vertebral_Column_Classification/
├── data/            # Vertebral column dataset
└── notebook/        # MalavalliVenkataraman_NirmalNarasimha_HW(1).ipynb
```

## Authors
Nirmal Narasimha · Malavalli Venkataraman
