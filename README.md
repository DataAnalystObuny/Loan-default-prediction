**Problem Statement**

A bank’s consumer credit department aims to simplify and improve the approval process for home equity lines of credit. The goal is to build a statistically sound, interpretable machine learning model that predicts the likelihood of a loan applicant defaulting. This model will support loan officers in making consistent, data-driven decisions.

**Objective***

Build a classification model to predict which clients are likely to default on a loan.

Provide feature-level recommendations to help the bank make better lending decisions.

Ensure the solution is interpretable, avoiding hidden biases or black-box models.

**Dataset Information**

The project uses the Home Equity Loan (HMEQ) dataset from Kaggle. 

**Target Variable**

BAD:

1 → Client defaulted

0 → Client repaid

**Input Variables**

LOAN – Amount of loan approved

MORTDUE – Amount due on the current mortgage

VALUE – Property value

REASON – HomeImp (Home Improvement) / DebtCon (Debt Consolidation)

JOB – Type of job (Mgr, Self, etc.)

YOJ – Years at current job

DEROG – Number of major derogatory reports

DELINQ – Number of delinquent credit lines

CLAGE – Age of oldest credit line

NINQ – Number of recent credit inquiries

CLNO – Total number of credit lines

DEBTINC – Debt-to-income ratio

****Methodology****
**Models Built**

Logistic Regression

Decision Tree

Random Forest

Baseline

Hyperparameter-tuned

**Process**

Data cleaning & preprocessing

Exploratory data analysis (EDA)

Model training & evaluation

Hyperparameter tuning

Feature importance analysis

**Final Results**

The tuned Decision Tree model delivered the best overall performance:

Accuracy: 0.86

Recall: 0.74

Precision: 0.62

Why this model?

High interpretability, aligning with ECOA guidelines

Strong recall, meaning fewer defaulting clients are mistakenly approved — critical for reducing financial losses

Clear explanation pathways for adverse loan decisions
