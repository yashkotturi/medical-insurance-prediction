\# Medical Insurance Cost Prediction



\## Overview

This project focuses on predicting medical insurance charges using machine learning techniques. The workflow includes data preprocessing, outlier removal, feature engineering, and training a regression model to estimate insurance costs based on individual attributes.



\---



\## Dataset

The dataset contains information about individuals such as:

\- Age

\- Gender

\- BMI (Body Mass Index)

\- Number of children

\- Smoking status

\- Region

\- Insurance charges (target variable)



\---



\## Project Structure

.

├── MedicalInsurance.ipynb   # Main notebook containing analysis and model  

├── Medical\_insurance.csv   # Dataset  

├── requirements.txt        # Python dependencies  

└── README.md               # Project documentation  



\---



\## Methodology



\### 1. Data Preprocessing

\- Checked for missing values  

\- Handled categorical variables using one-hot encoding  

\- Applied feature scaling using MinMaxScaler  



\### 2. Outlier Removal

\- Used Interquartile Range (IQR) method to remove extreme values in the target variable  



\### 3. Feature Engineering

\- Converted categorical variables into numerical format  

\- Normalized numerical features  



\### 4. Target Transformation

\- Applied log transformation to the target variable (charges) to reduce skewness  



\### 5. Model Training

\- Split dataset into training and testing sets  

\- Trained a Linear Regression model  



\### 6. Evaluation Metrics

\- Mean Absolute Error (MAE)  

\- Mean Squared Error (MSE)  

\- Root Mean Squared Error (RMSE)  

\- Mean Absolute Percentage Error (MAPE)  



\---



\## Installation



1\. Clone the repository:

git clone https://github.com/your-username/medical-insurance-prediction.git  

cd medical-insurance-prediction  



2\. Install dependencies:

pip install -r requirements.txt  



3\. Run the notebook:

jupyter notebook  



\---



\## Results

The model provides a baseline prediction for insurance charges using linear regression. Log transformation helps improve model stability and performance.



\---



