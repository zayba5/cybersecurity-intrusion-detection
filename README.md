# Cybersecurity Intrusion Detection System

Machine learning-based intrusion detection system

## Authors

- Zayba Syed
- Lucas Stevenson

## Overview

This project detects malicious and normal network traffic using supervised machine learning.

Three machine learning models were trained and compared:

- Multi-Layer Perceptron (MLP)
- Random Forest
- Support Vector Machine (SVM)

The project includes data preprocessing, feature selection using correlation analysis, hyperparameter tuning with GridSearchCV, and evaluation using multiple classification metrics.

---

## Features

- Network traffic preprocessing
- Feature reduction using correlation analysis
- Standardization with StandardScaler
- Hyperparameter tuning
- Model comparison
- Confusion matrices
- Accuracy, Precision, Recall, and F1-score evaluation

---

## Technologies

- Python
- Google Colab
- pandas
- NumPy
- scikit-learn
- matplotlib
- seaborn

---

## Dataset

This project uses the CTU13 Botnet Dataset.

Dataset:
https://github.com/imfaisalmalik/CTU13-CSV-Dataset

---

## Results

| Model | Performance |
|--------|-------------|
| Random Forest | ~99.7% Accuracy |
| MLP | ~99% Accuracy |
| SVM | ~99% Accuracy |

Random Forest achieved the highest accuracy while maintaining the lowest number of false negatives.

---

## Repository Contents

```
Cybersecurity_Intrusion_Detection.ipynb
Cybersecurity_Intrusion_Detection_Report.pdf
README.md
requirements.txt
```

---
