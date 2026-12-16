# Label-Efficient Domain Adaptation for Cross-Population Pediatric Pneumonia Detection

## Project Overview

This repository supports a master's thesis investigating label-efficient domain adaptation for pediatric pneumonia detection using Chinese and Nigerian chest X-ray images.

The study examines whether limited labeled target-domain data can improve model generalization across different clinical populations.

## Datasets

| Dataset | Training | Validation | Testing | Total |
|---|---:|---:|---:|---:|
| Chinese (Kermany) | 4,425 | 781 | 618 | 5,824 |
| Nigerian | 106 | 27 | 57 | 190 |

- [Kermany Chest X-Ray Dataset](https://data.mendeley.com/datasets/rscbjbr9sj/3)
- [Nigerian Pediatric Chest X-Ray Dataset](https://zenodo.org/records/14185822)

## Experimental Framework

| Experiment | Approach |
|---|---|
| E1 | Source-only VGG19 baseline |
| E2 | Conventional supervised fine-tuning |
| E3 | L2-SP regularized adaptation |
| E4 | Medical-domain transfer learning using DenseNet-121 |

A supplementary label-efficiency analysis evaluates five target-domain training fractions (10%, 25%, 50%, 75%, and 100%) across three random seeds.

## Experimental Results

Performance on the independent Nigerian test partition:

| Experiment | Accuracy | Precision | Recall | F1-Score | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| E1 | 59.65% | 58.82% | 68.97% | 0.6349 | 0.6921 |
| E2 | 70.18% | 68.75% | 75.86% | 0.7213 | 0.7525 |
| E3 | 70.18% | 70.00% | 72.41% | 0.7119 | 0.7623 |
| E4 | 66.67% | 85.71% | 41.38% | 0.5581 | 0.8054 |

Conventional fine-tuning and L2-SP regularized adaptation improved target-domain accuracy by 10.53 percentage points compared with the source-only baseline.

## Implementation

- Python
- Google Colab
- TensorFlow and Keras
- PyTorch and TorchXRayVision
- Scikit-learn
- NumPy, Pandas, Matplotlib, and Seaborn

## Research Notebook

[`cross_population_pneumonia_detection.ipynb`](https://colab.research.google.com/drive/121rqNjiYyaHo9_SAE81NAZXpT3RvE7fS?usp=sharing)

## Disclaimer

This project is intended for academic research and has not been validated for clinical deployment.

## Author

Princess Deladem Dagadu

MSc. Data Science, AI & Digital Business

Gisma University of Applied Sciences, Berlin

2026
