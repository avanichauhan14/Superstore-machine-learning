# Week 4 - Machine Learning Model Development and Evaluation

## Project Overview
This project focuses on developing and evaluating a machine learning model using the Superstore dataset. The objective is to predict whether an order will be profitable based on selected order characteristics.

A binary classification approach was used, where each order was classified as either:
- 1 - Profitable
- 0 - Not Profitable

## Dataset
The analysis uses the Superstore dataset containing 9,994 orders.

Selected features:
- Sales
- Quantity
- Discount
- Category
- Region

Target variable:
- Profitable

## Models Used
Two main classification algorithms were evaluated:
1. Logistic Regression
2. Decision Tree Classifier

A balanced Logistic Regression model using class weights was also tested to address class imbalance.

## Evaluation
The models were evaluated using:
- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- Confusion Matrix

Visualizations include:
- Confusion Matrix
- ROC Curve
- Model Performance Comparison

## Key Result
The Logistic Regression model achieved approximately:
- Accuracy: 94.00%
- Precision: 93.27%
- Recall: 99.75%
- F1-score: 96.40%
- ROC-AUC: 95.10%

The analysis also examined model errors, class imbalance, overfitting, and possible improvements.

## Project Structure
```text
data/
visualizations/
Week4.ipynb
final_model_metrics.csv
model_comparison.csv
Week4_Report.docx