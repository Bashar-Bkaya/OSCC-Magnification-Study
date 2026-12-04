
# OSCC Histopathological Image Classification: Magnification Study

## Project Overview

This project investigates the effect of microscopic magnification levels (100× and 400×) on deep learning performance in classifying Oral Squamous Cell Carcinoma (OSCC) and normal oral tissue using histopathological images.

The study focuses on comparing model performance across different magnification levels and evaluating the influence of image resolution and tissue detail on classification results.

## Research Questions

- RQ1: How does magnification level (100× vs. 400×) affect classification performance?
- RQ2: Does the effect of magnification vary between different CNN architectures?
- RQ3: Which experimental configuration provides the most balanced classification performance?

## Dataset

The study uses the following public dataset:

**Histopathological Imaging Database for Oral Cancer Analysis**

- Dataset: Mendeley Data, Version 2
- DOI: 10.17632/ftmp4cvtmb.2
- Total images: 1,224

### Dataset Distribution

| Magnification | Normal | OSCC | Total |
|---|---:|---:|---:|
| 100× | 89 | 439 | 528 |
| 400× | 201 | 495 | 696 |

Dataset source:
https://data.mendeley.com/datasets/ftmp4cvtmb/2

## Methodology

The planned experimental workflow includes:

1. Dataset inspection and integrity verification
2. Image preprocessing
3. Train, validation, and test split
4. Deep learning model training
5. Model evaluation and comparison

The exact experimental protocol will be documented as the study progresses.

## Models

The planned architectures include:

- ResNet50
- EfficientNetB0

## Evaluation Metrics

The models will be evaluated using:

- Accuracy
- Precision
- Recall (Sensitivity)
- Specificity
- Macro F1-score
- ROC-AUC

Confusion matrices and ROC curves will also be used for analysis.

## Repository Structure

```text
OSCC-Magnification-Study/
├── data/
│   └── raw/
├── notebooks/
├── outputs/
│   ├── dataset_audit/
│   ├── figures/
│   ├── metrics/
│   └── models/
├── paper/
├── requirements.txt
├── .gitignore
└── README.md
```

## Project Status

This repository is currently under development.

Code, experimental configurations, and results will be added progressively.

## Dataset Citation

Rahman, T. Y., Mahanta, L. B., Das, A. K., & Sarma, J. D. (2023).
Histopathological imaging database for Oral Cancer analysis.
Mendeley Data, Version 2.
https://doi.org/10.17632/ftmp4cvtmb.2

## License

The license for the source code and the terms of use for the dataset will be specified separately.
