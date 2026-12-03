# Student Churn Prediction and Analytics

## Project Overview
This project analyzes student engagement data and predicts student dropout risk using Machine Learning.

## Objective
To identify students who may be at risk of dropping out based on their academic performance and learning activities.

## Dataset
The project uses a simulated dataset containing 500 student records.

Features:
- Attendance Percentage
- Login Days in Last 30 Days
- Assignment Completion Percentage
- Quiz Average Percentage
- Weekly Study Hours
- Support Requests

Target variable:
- 0 = Active
- 1 = Dropout

## Tools and Technologies
- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- SciPy
- Scikit-learn
- Power BI

## Methodology
1. Data Cleaning
2. Exploratory Data Analysis (EDA)
3. Correlation Analysis
4. Statistical Analysis using Independent Samples T-test
5. Logistic Regression
6. Model Evaluation
7. Power BI Dashboard

## Model Results
- Accuracy: 70%
- Dropout Recall: 79%
- ROC-AUC: 0.786

## Key Findings
- Dropout students had lower average attendance.
- Login activity and assignment completion were also lower among dropout students.
- Attendance, login days, assignment completion, and weekly study hours showed statistically significant group differences.

## Dashboard
A Power BI dashboard was created to visualize student status, dropout rate, attendance, assignment completion, login activity, quiz performance, study hours, and support requests.

## Conclusion
The Logistic Regression model helps identify potential student dropout risks. The analysis can support early intervention and student engagement monitoring.

## Note
This project uses simulated practice data and is not based on real student records.
