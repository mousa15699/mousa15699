# Loan Default Prediction

A Correlation One capstone by Mousa Mohammad. This project explores historical loan data and tests how well a classification model identifies loans that actually defaulted.

| Resource | What it shows |
| --- | --- |
| [Google Colab notebook](https://colab.research.google.com/drive/165yaW6hFRFzk7c3CevyUlB9BCz8IjPOt?usp=sharing) | Python analysis, model training, and evaluation |
| [Looker Studio dashboard](https://lookerstudio.google.com/reporting/b52d10e6-5304-431c-ba4d-6e37d7bd94bf) | Interactive exploration of historical loan data |
| [Loan Default dataset on Kaggle](https://www.kaggle.com/datasets/nikhil1e9/loan-default/data) | Dataset source |

## Approach

1. Cleaned and explored historical loan records using Python and pandas.
2. Examined how default rates varied across borrower and loan characteristics, including credit score, interest rate, and employment type.
3. Trained a Random Forest classifier with scikit-learn and used a confusion matrix to inspect false positives and missed defaults.
4. Used Looker Studio to communicate patterns in the historical data. The dashboard is exploratory and does not generate live predictions.

## Key takeaway

Defaults were less common than non-defaults, so overall accuracy did not show how often the model caught actual defaults. Default-class recall and the confusion matrix made that limitation visible. Associations in the historical data do not establish causation.

This is a portfolio project, not a production lending or credit decision tool. The raw dataset is not included in this repository.
