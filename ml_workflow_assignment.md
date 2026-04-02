Task 1

Label (Target Column)

repeat_purchase_flag
This is the label because it directly represents the outcome we are trying to predict — whether the customer makes a repeat purchase within 30 days (1 or 0).

Data Leakage Column

discount_used_on_repeat_order
This column causes data leakage because it contains information that is only known after the repeat purchase happens, which would not be available at prediction time.


Task2

1. Exploratory Data Analysis (EDA)

This step helps us understand the data’s distribution, relationships, and potential issues (like outliers or skewness).

Why it matters:
Without EDA, we don’t know:

Which features are important
Whether the data is balanced or biased
If patterns even exist

A complex model without understanding data = blind modeling

2. Data Cleaning & Preprocessing

This includes handling missing values, removing data leakage columns, and scaling features if needed.

Why it matters:

Poor data quality → poor model performance
Leakage can give fake high accuracy
Models (especially boosting) still depend on clean, meaningful inputs