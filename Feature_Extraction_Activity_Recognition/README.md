# Feature Extraction & Bootstrap Confidence Intervals — Activity Recognition

## Overview
Time-domain feature extraction from wireless sensor data to characterize human physical activities. Bootstrap resampling is used to compute confidence intervals for each feature, enabling data-driven identification of the most informative features for activity recognition.

## Dataset
**AReM (Activity Recognition system based on Multisensor data fusion)**
- **Source:** UCI Machine Learning Repository
- **Activities:** 7 classes — bending1, bending2, cycling, lying, sitting, standing, walking
- **Files:** 88 CSV time-series files across all activity categories
- **Sensors:** 6 RSS (Received Signal Strength) channels
  - avg_rss12, var_rss12, avg_rss13, var_rss13, avg_rss23, var_rss23

## Techniques Used

### Feature Extraction (Time-Domain)
| Feature | Description |
|---------|-------------|
| Min / Max | Range boundaries |
| Mean / Median | Central tendency |
| Standard Deviation / Variance | Spread |
| Q1 / Q3 / IQR | Quartile-based spread |
| Skewness / Kurtosis | Distribution shape |
| Zero Crossing Rate | Signal oscillation frequency |
| Peak-to-peak Amplitude | Signal dynamic range |
| Cross-correlation | Inter-sensor relationships |
| ARIMA components | AR, MA, integration-order estimates |

### Statistical Analysis
- **Bootstrap Confidence Intervals** — 90% CIs for feature standard deviations via resampling
- **Feature Importance Ranking** — based on CI width (narrower CI = more stable/reliable feature)

### Methodology
1. Load all 88 CSV sensor time-series files
2. Extract 13+ time-domain features per channel per file
3. Apply bootstrap resampling (1000 iterations) to estimate CIs
4. Rank features by CI width to identify most discriminative ones
5. Validate findings against ISLR bias-variance tradeoff concepts

## Key Results
- **Mean, Standard Deviation, and Median** identified as the most stable and informative features
- Bootstrap analysis revealed features with narrow CIs are more reliable across activity samples
- Cross-correlation between sensor pairs provided useful inter-channel information

## Files
```
Feature_Extraction_Activity_Recognition/
├── data/
│   └── AReM/        # 88 CSV files across 7 activity folders
└── notebook/        # MalavalliVenkataraman_NirmalNarasimha_HW(3).ipynb
```

## Authors
Nirmal Narasimha · Malavalli Venkataraman
