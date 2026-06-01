# Decision Tree and Random Forest Loan Risk Classification

This is a course-based practice project completed as part of my Python for Data
Science and Machine Learning learning journey.

The goal is to compare Decision Tree and Random Forest classifiers on
LendingClub loan data. The target is whether a loan was not fully paid.

## Project Workflow

- Load and inspect the loan dataset
- Explore FICO score, interest rate, loan purpose, and repayment outcomes
- Convert the categorical `purpose` feature into dummy variables
- Use a stratified train-test split
- Train a Decision Tree classifier
- Train a Random Forest classifier with 600 estimators
- Compare confusion matrices and classification reports

## Model Evaluation

| Metric | Decision Tree | Random Forest |
| --- | ---: | ---: |
| Accuracy | 0.726 | 0.834 |
| Class 1 precision | 0.199 | 0.214 |
| Class 1 recall | 0.235 | 0.013 |
| Class 1 F1-score | 0.215 | 0.025 |

The Random Forest achieved higher overall accuracy, but its recall for the
minority class remained weak. This project reinforced that accuracy alone can
be misleading for imbalanced classification problems.

## Files

- `02-Decision Trees and Random Forest Project - LinkedIn Ready.ipynb`
- `loan_data.csv`
- `requirements.txt`

## Tools Used

- Python
- Pandas
- Matplotlib
- Seaborn
- Scikit-Learn
- Jupyter Notebook

## Note

This is a learning project based on a course exercise. I am sharing it to
document my progress and demonstrate my understanding of tree-based models and
classification evaluation.
