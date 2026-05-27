# Lung Cancer Histopathological Image Classification

Academic deep learning research project for lung cancer histopathological image classification using CNN-based models.

## Overview

This project explores automated lung cancer histopathological image classification using the LC25000 dataset. The goal was to compare multiple deep learning architectures for classifying lung tissue images into three lung tissue classes:

- Lung Adenocarcinoma
- Lung Benign Tissue
- Lung Squamous Cell Carcinoma

This work was completed as an academic research / capstone project at North South University.

## Models Compared

The study compared four deep learning models:

- Modified CNN
- Modified AlexNet
- EfficientNetB4
- DenseNet-121

Among the evaluated models, Modified AlexNet reported the strongest result in the project evaluation with **99.8% accuracy**.

## Dataset

Dataset: **LC25000 Lung and Colon Histopathological Image Dataset**

For this project, the lung tissue subset was used:

- 5,000 Lung Adenocarcinoma images
- 5,000 Lung Benign Tissue images
- 5,000 Lung Squamous Cell Carcinoma images

The dataset is not included in this repository due to size and licensing considerations. Please download the dataset from its original public source before running the notebook.

## Methodology

The workflow included:

- Dataset preparation
- Image resizing and preprocessing
- Data normalization
- Data augmentation
- Train / validation / test split
- CNN model training
- Model comparison
- Evaluation using accuracy, precision, recall, F1-score, confusion matrix, ROC curve, and precision-recall curve

## Results Summary

| Model | Reported Accuracy |
|---|---:|
| Modified CNN | 96.7% |
| Modified AlexNet | 99.8% |
| EfficientNetB4 | 99.7% |
| DenseNet-121 | 99.6% |

## Repository Structure

```text
.
├── notebooks/
│   └── Lung_cancer.ipynb
├── reports/
│   ├── conference-paper.pdf
│   ├── final-report.pdf
│   └── poster.pdf
├── requirements.txt
├── .gitignore
└── README.md
```

## How to Run

1. Clone the repository:

```bash
git clone https://github.com/rkRashik/Lung-Cancer-Classification.git
cd Lung-Cancer-Classification
```

2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Download the LC25000 dataset from its original source.

4. Update the dataset path inside the notebook if needed.

5. Run the notebook:

```text
notebooks/Lung_cancer.ipynb
```

The notebook was originally developed in Google Colab, so minor path adjustments may be required for local execution.

## Project Artifacts

The `reports/` folder includes:

- `final-report.pdf`
- `conference-paper.pdf`
- `poster.pdf`

## Notes

- The dataset is intentionally excluded from GitHub.
- Model checkpoints and generated outputs are excluded from GitHub.
- The notebook may require path updates depending on whether it is run locally or in Google Colab.

## Disclaimer

This is an academic research project. It is not a clinical diagnostic tool and should not be used for medical diagnosis or treatment decisions.
