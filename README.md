# Credit Risk Prediction - Using Kaggle's Give me some credit dataset


## Project Overview

This project is a machine learning project that predicts credit worthiness and assesses loan default risk using the "Give Me Some Credit" dataset from Kaggle. The project employs a Random Forest classifier to identify high-risk loan candidates based on financial and personal attributes.

## What it does
This project builds an end-to-end predictive analytics pipeline that:

1. **Analyzes credit risk factors** - Evaluates which features most strongly indicate default risk
2. **Cleans and prepares data** - Handles missing values, outliers, and data quality issues
3. **Engineers features** - Creates meaningful features from raw data to improve model performance
4. **Trains predictive models** - Uses Random Forest to classify borrowers as credit-worthy or at-risk
5. **Evaluates performance** - Measures model accuracy and generates classification reports

### Key focus areas:
- Number of days past deadlines
- Age
- Number of Dependents(not including the person asking for the credit)
- Revolving Utilization of Unsecured Lines

## Project Pipeline

### **1. Data Cleaning and Preparation**
- Identify missing values and duplicates
- Handle outliers intelligently
- Fill invalid data with appropriate values
- Save cleaned dataset for downstream processing
### **2. Feature Engineering**
- Transform raw features into meaningful predictors
- Create derived features from existing data
- Handle class imbalance and skewness
- Generate multiple feature sets for comparison (all_features, lean_features, etc.)
### **3. Data Analysis**
- Perform exploratory data analysis (EDA)
- Visualize distributions and relationships
- Identify patterns and correlations
- Generate statistical summaries
### **4. Predictive Modeling**
- Train Random Forest classifier
- Split data into training and testing sets
- Evaluate model performance with multiple metrics
- Generate classification reports and predictions

## Key Insights

This project demonstrates:
- Complete ML pipeline from raw data to predictions
- Importance of data cleaning and feature engineering
- Practical application of ensemble methods (Random Forest)
- Credit risk assessment and classification modeling
- Handling of imbalanced financial datasets

## Tech  Stack
- **Languages:** Python 3.11+
- **Libraries:** Numpy, Pnadas, Scikitlearn, Matplotlib, Seaborn
- **Tools:** Jupyter Notebook
- **Dataset:** [Inside Give Me Some Credit :: 2011 Competition Data](https://www.kaggle.com/datasets/brycecf/give-me-some-credit-dataset)

## Author
- Name: Kidist Hayalu Miruts
- Role: Computer Science Student @ Addis Ababa University
- Focus: Machine Learning
- Socials: [LinkedIn](https://www.linkedin.com/in/kidist-hayalu-m) and (Github)[https://github.com/kidist-hayalu]
