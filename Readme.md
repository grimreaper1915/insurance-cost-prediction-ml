## Insurance Cost Prediction using Machine Learning

This project focuses on predicting medical insurance costs based on individual attributes such as age, BMI, smoking status, and region. The objective is to understand the key factors affecting insurance charges and build a predictive model using machine learning.

---

## Problem Statement

Insurance companies need to estimate medical costs accurately based on customer information. This project aims to build a model that can predict insurance charges using historical data.

---

## Dataset

The dataset includes the following features:

- age: Age of the individual  
- sex: Gender of the individual  
- bmi: Body Mass Index  
- children: Number of dependents  
- smoker: Smoking status  
- region: Residential area  
- charges: Medical insurance cost (target variable)

---

## Steps Performed

### 1. Data Exploration
- Checked data types and structure  
- Analyzed distribution using histograms and boxplots  
- Identified patterns and outliers  

### 2. Data Cleaning
- Verified missing values  
- Removed duplicates  
- Ensured consistency in data  

### 3. Feature Engineering
- Converted categorical variables using encoding  
- Created BMI categories (underweight, normal, overweight, obese)  
- Applied one-hot encoding for region  

### 4. Feature Scaling
- Standardized numerical features using StandardScaler  

### 5. Feature Selection
- Applied Pearson correlation for numerical features  
- Used Chi-square test for categorical features  
- Selected most relevant features for model building  

### 6. Model Building
- Used Linear Regression model  
- Split dataset into training and testing sets  

### 7. Model Evaluation
- Evaluated model using R² score  
- Calculated Adjusted R² score  

---

## Results

- The model achieved a good R² score, indicating strong predictive capability  
- Smoking status was the most significant factor affecting insurance charges  
- BMI and age also showed a positive correlation with charges  
- Region had relatively less impact compared to other variables  

---

## Tech Stack

- Python  
- Pandas, NumPy  
- Matplotlib, Seaborn  
- Scikit-learn  

---

## Key Learnings

- Importance of feature engineering in improving model performance  
- Role of statistical methods (Pearson correlation, Chi-square) in feature selection  
- End-to-end machine learning workflow  
- Data preprocessing and transformation techniques  

---

## How to Run

1. Install required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn