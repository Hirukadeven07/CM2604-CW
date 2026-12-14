# CM2604 Machine Learning Coursework – Telco Customer Churn

Predicts customer churn with KNN, Logistic Regression and Random Forest.

## Setup
1. Install Python 3.13.
2. Create and activate a virtual environment, then run:
   pip install -r requirements.txt
3. Download the dataset from https://www.kaggle.com/datasets/blastchar/telco-customer-churn
   and save it as data/WA_Fn-UseC_-Telco-Customer-Churn.csv

## Run order
1. notebooks/EDA.ipynb – data cleaning and exploratory analysis
2. notebooks/modelling.ipynb – trains and saves all models to models/
3. notebooks/evaluation.ipynb – evaluates the saved models and selects the best one

Note: KNN results can vary very slightly between computers.