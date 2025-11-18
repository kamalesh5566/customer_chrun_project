Interpretable Machine Learning: SHAP Analysis of Customer Churn Prediction

This project focuses on building a high-performance customer churn prediction model using advanced machine-learning algorithms and applying SHAP (SHapley Additive exPlanations) to understand the reasoning behind model predictions.

The objective is to move beyond predictive accuracy and include model interpretability through global and local SHAP analyses. This allows us to identify the driving factors of churn for the overall population and for specific customer profiles.

Project Overview

Subscription-based organizations experience revenue loss when customers discontinue services. Predicting churn early and understanding its drivers helps reduce customer turnover.

In this project, the following steps were carried out:

Preprocessed a telecom customer dataset.

Trained multiple advanced ML models, such as XGBoost and LightGBM.

Selected the best-performing model using AUC and F1-score metrics.

Generated global SHAP feature importance plots to identify key churn drivers.

Performed local SHAP analysis for three selected customer profiles.

Prepared an executive summary with insights and recommendations based on model interpretability.

Tasks Completed
1. Data Preprocessing

Handled missing values.

Encoded categorical variables using One-Hot, Label Encoding, or Target Encoding.

Performed optional feature engineering.

Conducted train-test split.

2. Model Training

Trained at least two advanced classification algorithms:

XGBoost

LightGBM
(Optional alternatives: Random Forest, Gradient Boosting, Neural Networks)

Models were tuned and evaluated primarily on:

AUC

F1-score

3. Global Interpretability (SHAP)

Selected the best-performing model.

Generated global SHAP summary plots.

Identified the top global churn drivers.

Produced SHAP dependence plots for detailed variable-level insights.

4. Local Interpretability (SHAP for Specific Customers)

Created SHAP force or waterfall plots for:

One high-risk predicted churner

One low-risk customer

One borderline customer

Explained the specific features influencing each prediction.

5. Executive Summary

Presented:

Top global churn drivers

Insights from customer-level SHAP analysis

Actionable recommendations for reducing churn

Technologies and Libraries

Languages: Python
Libraries:

Data Processing: Pandas, NumPy

Visualization: Matplotlib, Seaborn

Machine Learning: Scikit-learn, XGBoost, LightGBM

Explainability: SHAP
Environment: Jupyter Notebook / Google Colab

Repository Structure
Customer-Churn-SHAP-Analysis/
│
├── customer_churn_project.ipynb      # Main notebook
├── data/                             # Dataset (optional)
├── images/                           # Exported graphs and SHAP plots
├── README.md                         # Project documentation
└── requirements.txt                  # Dependencies

Methodology
1. Data Preprocessing

Identified missing values and applied appropriate handling.

Encoded categorical features.

Scaled or normalized numerical features where necessary.

Split data into training and testing subsets.

2. Model Training and Evaluation

Trained multiple advanced ML models.

Used techniques such as GridSearchCV or RandomizedSearchCV for tuning.

Evaluated using AUC and F1-score.

Selected the highest-performing model.

3. SHAP Explainability
Global SHAP Analysis

SHAP Summary Plot

SHAP Bar Plot

SHAP Dependence Plots
These plots reveal the most influential global predictors of churn.

Local SHAP Analysis

Generated local SHAP force/waterfall plots for three individual customers.
Each analysis describes how specific feature values drive the prediction either toward churn or retention.

Key Findings
Global SHAP Insights (Example)

Replace with your actual SHAP results.

MonthlyCharges

Tenure

Contract Type

Internet Service Type

Tech Support

Shorter tenure, higher monthly charges, and month-to-month contracts were the strongest global indicators of churn.

Local SHAP Insights

For each selected customer:

Identified major features increasing churn probability.

Identified features lowering churn probability.

Compared differences between high-risk, low-risk, and borderline cases.

Model Performance Summary

Replace with your actual numbers after evaluation.

Model	AUC	F1-score
XGBoost	0.90	0.82
LightGBM	0.91	0.84
Random Forest	0.88	0.78

Best Model (Example): LightGBM

Conclusion

This project demonstrates the integration of advanced machine learning models with SHAP explainability to gain a deeper understanding of customer churn. The combination of predictive performance and interpretable insights enables businesses to make informed decisions and develop effective churn-reduction strategies.