# Label-Efficient Domain Adaptation for Cross-Population Pediatric Pneumonia Detection

## Project Overview

This repository supports a master's thesis investigating label-efficient domain adaptation for pediatric pneumonia detection using Chinese and Nigerian chest X-ray images.

The study examines whether limited labeled target-domain data can improve model generalization across different clinical populations.

## Datasets

| Dataset | Training | Validation | Testing | Total |
|---|---:|---:|---:|---:|
| Chinese (Kermany) | 4,425 | 781 | 618 | 5,824 |
| Nigerian | 106 | 27 | 57 | 190 |
| **Total** | **4,531** | **808** | **675** | **6,014** |

- [Kermany Chest X-Ray Dataset](https://data.mendeley.com/datasets/rscbjbr9sj/3)
- [Nigerian Pediatric Chest X-Ray Dataset](https://zenodo.org/records/14185822)

## Experimental Framework

| Experiment | Approach |
|---|---|
| Baseline Model (E1) | Source-only VGG19 |
| Proposed Approach 1 (E2) | Conventional supervised fine-tuning |
| Proposed Approach 2 (E3) | L2-SP regularized adaptation |
| Proposed Approach 3 (E4) | Medical-domain transfer learning using DenseNet-121 |

E1 is an independently implemented source-only VGG19 baseline inspired by the methodology of Togunwa et al. (2025).

The three proposed approaches are evaluated against the baseline model using the same Nigerian test partition.

## Experimental Results

Classification performance on the common Nigerian test partition comprising 57 chest radiographs:

| Experiment | Accuracy | Precision | Recall | F1-Score | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Baseline Model (E1) | 59.65% | 58.82% | 68.97% | 0.6349 | 0.6921 |
| Proposed Approach 1 (E2) | **70.18%** | 68.75% | **75.86%** | **0.7213** | 0.7525 |
| Proposed Approach 2 (E3) | **70.18%** | 70.00% | 72.41% | 0.7119 | 0.7623 |
| Proposed Approach 3 (E4) | 66.67% | **85.71%** | 41.38% | 0.5581 | **0.8054** |

Proposed Approaches 1 and 2 improved target-domain accuracy by 10.53 percentage points compared with the baseline model.

Proposed Approach 3 achieved the highest ROC-AUC but demonstrated lower recall at the selected classification threshold.

## Label-Efficiency Analysis

The supporting label-efficiency analysis was conducted using Proposed Approach 1 (E2) across five training fractions and three random seeds (42, 123, and 456).

| Training Fraction | Images | Mean Validation Accuracy |
|---|---:|---:|
| 10% | 10 | 70.37% |
| 25% | 26 | 71.60% |
| 50% | 53 | 74.07% |
| 75% | 79 | 71.60% |
| 100% | 106 | **75.31%** |

The findings provide preliminary evidence that comparable validation performance may be achieved using reduced amounts of labeled target-domain data. However, optimal annotation requirements remain inconclusive.

## Implementation

- Python
- Google Colab
- TensorFlow and Keras
- PyTorch and TorchXRayVision
- Scikit-learn
- NumPy
- Pandas
- Matplotlib
- Seaborn

## Research Notebook

- [Google Colab Notebook](https://colab.research.google.com/drive/121rqNjiYyaHo9_SAE81NAZXpT3RvE7fS?usp=sharing)

## Disclaimer

This project is intended for academic research and has not been validated for clinical deployment.

## Author

**Princess Deladem Dagadu**

MSc. Data Science, AI & Digital Business

Gisma University of Applied Sciences, Berlin

2026
