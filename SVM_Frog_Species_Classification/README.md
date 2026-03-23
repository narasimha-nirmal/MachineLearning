# Support Vector Machine (SVM) — Frog Species Classification

## Overview
Multilabel classification of frog species from audio recordings using Support Vector Machines. Each audio syllable is represented by 22 MFCC (Mel-Frequency Cepstral Coefficients) features. The task involves simultaneously predicting three biological taxonomy labels (Family, Genus, Species) using SVM with RBF and Linear kernels.

## Dataset
**Anuran Calls (MFCCs) Dataset**
- **Source:** UCI Machine Learning Repository
- **Instances:** 7,195 syllables from frog audio recordings
- **Features:** 22 MFCC coefficients per syllable
- **Recording conditions:** Real-world noise, 44.1 kHz, 32-bit resolution
- **Source recordings:** 60 audio files

### Multilabel Target Structure
| Label | Classes |
|-------|---------|
| Family | 4 (Bufonidae, Dendrobatidae, Hylidae, Leptodactylidae) |
| Genus | 8 |
| Species | 10 |

## Techniques Used

### Models
| Model | Kernel | Regularization |
|-------|--------|----------------|
| SVM | RBF (Radial Basis Function) | C parameter |
| SVM | Linear | L1 regularization |

### Multilabel Strategy
- **One-vs-rest per label** — separate SVM trained for each of the three taxonomy labels (Family, Genus, Species)

### Hyperparameter Tuning
| Parameter | Search Range |
|-----------|-------------|
| C (regularization) | 0.001 to 10^6 |
| Gamma (RBF kernel width) | 0.01 to 100 |

Grid search with cross-validation used to find optimal (C, gamma) combination per label.

### Class Imbalance Handling
- **SMOTE** — synthetic oversampling of minority classes
- Investigation of class distribution across all three label hierarchies

### Evaluation Metrics
| Metric | Description |
|--------|-------------|
| Exact Match | Strict — all three labels must match |
| Hamming Score | Lenient — ratio of correct labels per sample |
| Hamming Loss | Fraction of incorrectly predicted labels |
| Silhouette Score | Cluster separation quality |

### Additional Analysis
- **Monte Carlo Simulation** — repeated random train-test splits for robustness testing
- Cross-validation cutoff: only models with ≥75% CV accuracy retained

## Key Results
- RBF kernel SVM outperformed Linear SVM across all three label types
- Species classification was hardest (10 classes, greatest imbalance)
- Family classification achieved highest accuracy (fewer classes, clearer separation)
- SMOTE improved recall on minority species with minimal precision trade-off
- Hamming Score provided more informative evaluation than Exact Match for this problem

## Files
```
SVM_Frog_Species_Classification/
├── data/
│   └── Anuran Calls (MFCCs)/
│       ├── Frogs_MFCCs.csv
│       └── Readme.txt
└── notebook/        # MalavalliVenkataraman_NirmalNarasimha_HW7.ipynb
```

## Authors
Nirmal Narasimha · Malavalli Venkataraman
