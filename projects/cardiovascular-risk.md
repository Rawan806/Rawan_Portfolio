# Early Cardiovascular Disease Classification — Applied Machine Learning

[← Back to my portfolio](../README.md) · [Project repository](https://github.com/Rawan806/ML-early-risk-prediction)

## What I wanted to investigate

I used a structured dataset of approximately **70,000 patient records** to compare classical machine-learning methods for cardiovascular disease classification. My goal was to build a complete, reliable workflow—from data validation to feature engineering, hyperparameter tuning, and model evaluation.

## 1. Data preparation

Before modeling, I inspected the data for quality issues and worked through the preprocessing steps:

- Checked for **duplicates, invalid values, and outliers**, including unrealistic blood-pressure readings.
- Converted **age from days to years** to make the feature easier to interpret.
- Engineered **Body Mass Index (BMI)** from height and weight.
- Prepared and scaled features where appropriate for the algorithm.
- Created training and test datasets for consistent model comparisons.

I spent time on these steps because unreliable clinical measurements can easily distort the model more than changing the classifier would.

## 2. Training and comparing models

I evaluated three model families:

| Algorithm | Why I included it |
| --- | --- |
| **Logistic Regression** | A straightforward, interpretable classification baseline. |
| **Support Vector Machine (SVM)** | To test a margin-based approach on the engineered features. |
| **Random Forest** | To capture more complex feature interactions without requiring a linear relationship. |

I used **stratified cross-validation** and **GridSearchCV** to tune the candidates, then compared them using **accuracy, F1-score, and ROC-AUC**.

## 3. Results

The strongest final model was a **tuned Random Forest**.

| Metric | Final result |
| --- | ---: |
| Accuracy | **73.65%** |
| ROC-AUC | **0.8015** |
| Dataset size | **~70K records** |

The ROC-AUC was particularly useful for understanding how well the model separated the classes across decision thresholds, rather than judging it only on one accuracy value.

## What I learned

This project helped me build intuition for **data-quality checks, feature engineering, model selection, and evaluation trade-offs**. I learned more from comparing different approaches and checking how the metrics behaved than from training a single model in isolation.

## Tools

Python · Pandas · NumPy · scikit-learn · Stratified Cross-Validation · GridSearchCV · Matplotlib · Jupyter

[View the project repository](https://github.com/Rawan806/ML-early-risk-prediction)

[← Back to more projects](../README.md#more-projects)
