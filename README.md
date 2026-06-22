[README.md](https://github.com/user-attachments/files/29203339/README.md)
# Predicting 10-Year Coronary Heart Disease Risk

## Project Overview

This project analyzes cardiovascular health data and develops a Logistic Regression model to predict whether an individual will develop Coronary Heart Disease (CHD) within the next 10 years.

The project was completed as part of the Turing College Data Analytics program and focuses on data cleaning, exploratory data analysis, feature preparation, predictive modeling, and model evaluation.

## Objectives

* Analyze factors associated with CHD risk.
* Build a Logistic Regression classification model.
* Evaluate model performance using appropriate classification metrics.
* Select and justify the most suitable evaluation metric.
* Determine an optimal classification threshold.
* Interpret model coefficients and provide actionable insights.

## Dataset

The project uses the Cardiovascular Study Dataset provided for the graded task.

Target variable:

* **TenYearCHD**

  * 0 = No CHD
  * 1 = CHD

## Data Preparation

The following preprocessing steps were performed:

* Removed non-predictive ID column.
* Checked for duplicate records.
* Handled missing values:

  * Median imputation for numerical variables.
  * Mode imputation for categorical variables.
* Converted categorical variables into numerical format.
* Standardized features using StandardScaler.
* Split data into training and testing sets using stratified sampling.

## Exploratory Data Analysis

The analysis included:

* Target distribution analysis.
* CHD risk by age group.
* CHD risk by sex.
* Smoking and CHD relationship.
* Blood pressure analysis.
* BMI and glucose analysis.
* Correlation analysis.
* Correlation heatmap.

Key findings:

* Age was the strongest predictor of CHD risk.
* Males showed higher CHD prevalence than females.
* Higher systolic blood pressure was associated with increased CHD risk.
* Smoking and elevated glucose levels were associated with higher CHD risk.
* BMI showed limited predictive value after controlling for other variables.

## Model Development

Model used:

* Logistic Regression

Modeling workflow:

1. Train/Test Split (80/20)
2. Feature Scaling with StandardScaler
3. Logistic Regression training
4. Performance evaluation
5. Threshold optimization

## Evaluation

Initial model performance:

* Accuracy: 85.5%
* Recall: 6%

Because the dataset was imbalanced, accuracy alone was not considered an appropriate metric.

Selected metric:

* Recall

Reason:

* Missing high-risk patients (False Negatives) is more costly than incorrectly flagging low-risk patients (False Positives).

Threshold optimization:

* Default threshold: 0.50
* Optimal threshold: 0.151

After threshold optimization:

* Recall improved from 6% to 67%.
* F1 Score improved from 0.11 to 0.42.

ROC-AUC:

* 0.722

## Key Predictors

The most influential predictors identified by the Logistic Regression model were:

1. Age
2. Systolic Blood Pressure
3. Male Sex
4. Cigarettes Per Day
5. Glucose

## Files

* `CasriocascularStudy.ipynb` – Main notebook containing the full analysis.
* `Regression: Cardiovascular Disease Prediction` – Project presentation.
* `README.md` – Project documentation.

## Conclusions

The project demonstrated that demographic and clinical variables can be used to identify meaningful patterns associated with future CHD risk.

Although the model is not suitable as a standalone diagnostic tool, it provides useful risk assessment insights and highlights the importance of selecting evaluation metrics that align with the real-world problem being solved.
