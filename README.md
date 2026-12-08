# Bank-Customer-Churn-Analysis
Bank Customer Churn Analysis using Python, Pandas, NumPy, Matplotlib, and Seaborn. Analyzed 10,000 customer records to identify churn patterns, customer segments, financial balance exposure, and customer retention opportunities.
# Project Background
The banking industry operates in a competitive environment where customer retention, account activity, and customer relationships play an important role in business performance.

For this project, I worked from the perspective of a Data Analyst at a retail banking institution. My responsibility was to analyze customer demographics and account information to identify customer churn patterns, understand customer behaviour, and evaluate the financial exposure associated with customer exits.

The analysis uses 10,000 customer records containing demographic details, credit scores, geographical information, account balances, banking products, account activity, and customer exit status.

The bank's business model is based on providing banking services and products to individual customers and maintaining customer relationships through account services and financial products.

# Insights and Recommendations
Category 1: Customer Churn Analysis

● Analyze overall customer churn and retention rates.

● Compare churn across age groups, gender, and geographical regions.

● Identify customer segments with higher churn rates.

Category 2: Customer Behaviour and Product Analysis

● Analyze active and inactive customer behaviour.

● Evaluate churn based on the number of banking products.

● Identify customer segments that may need improved engagement.

Category 3: Financial Impact and Account Balance Analysis

● Measure account balance exposure associated with churned customers.

● Compare average and median balances of churned and retained customers.

● Identify higher-balance customer segments with elevated churn rates.

Category 4: Customer Retention Opportunities

● Identify inactive customers who have churned.

● Evaluate a hypothetical 10% customer retention scenario.

● Recommend targeted customer engagement and retention initiatives.

# Data Structure & Initial Checks
The bank's customer database consists of two datasets: customer_info and account_info, containing a total of 20,000 records across both datasets (10,000 records in each dataset).

The two datasets share a common identifier, CustomerId, which was used to combine customer demographic information with banking account details for the analysis.

A description of each dataset is provided below:

Table 1: customer_info

Total Records: 10,000

Total Columns: 8

Table 2: account_info

Total Records: 10,000

Total Columns: 7

Primary Identifier: CustomerId

This dataset contains customer banking and account related information.

# Initial Data Checks
The following checks were performed before analysis:

● Examined dataset dimensions, column names, and data types.

● Inspected sample records and descriptive statistics.

● Checked for missing values and duplicate records.

● Verified duplicate customer identifiers.

● Compared the Tenure columns in both datasets.

● Combined the two datasets using CustomerId through an inner join.

Final Dataset: The merged dataset contains 10,000 customer records and 13 columns, combining demographic, financial, and account-related information.

# Executive Summary
Overview of Findings

# Executive Summary

Overview of Findings

Analyzed 10,000 banking customer records to identify churn patterns, evaluate customer behaviour, and assess financial exposure associated with customer attrition.
The analysis identified 3,124 churned customers, representing a 31.24% churn rate. Single-product customers had the highest churn rate at 36.70%, while inactive churned customers held approximately 102.67 million in account balances.
The findings highlight key retention opportunities, emphasizing improved customer engagement, targeted retention strategies, and monitoring of high-risk customer segments.

Overall Analysis and Visualizations here:
 
[Bank Customer Churn Analysis.ipynb](https://github.com/user-attachments/files/36015160/Bank.Customer.Churn.Analysis.ipynb)

# Insights Deep Dive
Category 1: Customer Churn and Demographic Analysis
● Overall Customer Churn: Out of 10,000 customers, 3,124 exited the bank, resulting in a churn rate of 31.24%. The remaining 6,876 customers represented a retention rate of 68.76%.

● Geography Based Churn: France recorded the highest number of churned customers at 1,561, with a churn rate of 31.71%. Spain followed at 31.49%, while Germany recorded 30.09%.

● Age Based Churn: Customers aged 31-40 had the highest churn rate at 31.63%, with 1,094 customers leaving the bank.

● Age Group Distribution: The 31-40 age group represented the largest customer segment, with 3,459 customers, followed by the 41-50 age group with 3,049 customers.

Category 2: Customer Behaviour and Product Analysis

● Inactive Customer Churn: Inactive customers accounted for 1,986 of the 3,124 churned customers, indicating that customer inactivity is an important segment to investigate.

● Single Product Customers: Customers holding one banking product recorded a churn rate of 36.70%, with 1,902 customers exiting the bank.

● Two Product Customers: Customers holding two products had a lower churn rate of 25.03%, compared with single-product customers.

● Four Product Customers: This segment recorded the highest churn rate at 42.86%. However, it included only 42 customers, so the result should be interpreted cautiously.

Category 3: Financial Impact and Account Balance Analysis

● Churned Balance Exposure: Churned customers held approximately 160.63 million in account balances, representing 32.24% of the total customer account balance of 498.15 million.

● Average Account Balance: Churned customers had an average balance of 51,417.26, compared with 49,087.52 for retained customers.

● Balance Segmentation: Customers with balances above 150K recorded the highest segment churn rate at 34.56%, followed by customers in the 100K-150K segment at 33.33%.

● Age Based Financial Exposure: Customers aged 31-40 accounted for approximately 53.19 million in churned account balances, the highest among all age groups.

Category 4: Customer Retention Opportunities

● Inactive Customer Opportunity: The bank could prioritize engagement initiatives for 1,986 inactive customers who churned, representing approximately 102.67 million in associated account balances.

● Product Engagement: Single product customers accounted for 1,902 churned customers and approximately 98.31 million in churned account balances, making this an important segment for retention analysis.

● Geographical Financial Exposure: France recorded the highest churned account balance at approximately 81.20 million, while Spain had the highest balance exposure percentage at 32.45%.

● Hypothetical Retention Scenario: Under an illustrative 10% retention scenario, retaining approximately 312 customers could represent around 16.04 million in associated account balances. This is an estimate, not a guaranteed financial recovery.

# Recommendations:

● Strengthen Customer Engagement: Target inactive customers through focused engagement initiatives.

● Improve Product Retention: Address the 36.70% churn rate among single product customers through personalized offers.

● Focus on Key Age Groups: Prioritize retention efforts for customers aged 31-40, who recorded the highest churn rate.

● Monitor Geographical Performance: Track churn and balance exposure across France, Germany, and Spain.

● Protect High-Balance Customers: Monitor higher-balance accounts and identify potential retention risks.

● Measure Retention Effectiveness: Evaluate campaigns using churn rate, retention rate, and customer engagement metrics.
