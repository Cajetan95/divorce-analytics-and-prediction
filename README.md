Divorce Analysis & Prediction
📌 Project Overview

This project explores the socio-economic factors associated with divorce and builds a predictive model to identify individuals at risk of divorce. Using a structured dataset containing demographic and economic attributes, the analysis combines exploratory data analysis (EDA), statistical testing, and machine learning to generate insights and predictions.

🎯 Objectives
Analyze demographic and socio-economic patterns related to divorce
Identify key factors influencing divorce status
Perform statistical tests to evaluate relationships between variables
Build a machine learning model to predict divorce risk
📊 Dataset Description

The dataset contains over 30,000 records with the following features:

Age
Work class
Education level
Marital status
Occupation
Race
Gender
Hours worked per week
Native country
Income level
Capital gain/loss
🔧 Feature Engineering

Additional variables were created to improve analysis:

Divorce Status: Divorced vs Not Divorced
Income Status: High vs Low income
Work Type: Full-time, Part-time, Overtime
🛠️ Methodology
1. Data Preprocessing
Removed missing values
Standardized categorical variables
Created derived features for analysis
2. Exploratory Data Analysis (EDA)
Distribution analysis of demographic variables
Cross-tabulations and comparative analysis
Visualization of trends and patterns
3. Statistical Analysis
Chi-square tests to determine associations
Cramér’s V to measure strength of relationships
Correlation analysis with divorce status
4. Machine Learning
Model: Logistic Regression
Evaluation Metrics:
Accuracy
Precision
Recall
AUC Score
📈 Key Findings
Income plays a significant role: Lower-income individuals have higher divorce rates
Education matters: Higher education levels are associated with lower divorce rates
Gender differences exist, but are weak predictors
Work class has minimal influence on divorce outcomes
Divorce is most common among middle-aged individuals
🤖 Model Performance
Accuracy: 70%
Recall (Divorced class): 0.61
Precision (Divorced class): 0.31
AUC Score: 0.725

📌 The model prioritizes recall over precision, making it useful for identifying potential divorce risk cases.

⚠️ Limitations
Lack of psychological and behavioral variables
Class imbalance affects prediction performance
Weak correlations indicate missing key influencing factors
Dataset may not generalize across different populations
🚀 Future Improvements
Implement advanced models (Random Forest, XGBoost)
Apply class balancing techniques (e.g., SMOTE)
Include behavioral and relationship data
Use longitudinal datasets for better insights
