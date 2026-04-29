Customer Retention & Churn Analysis Dashboard
This repository contains a comprehensive Power BI dashboard designed to analyze customer retention and churn patterns. The analysis provides actionable insights into customer behavior based on tenure, spending habits, and contract types.

Dashboard Overview
The dashboard serves as a strategic tool for identifying high-risk segments and understanding the profile of retained versus churned customers. It utilizes a dataset of 5,174 total customers to visualize key performance indicators (KPIs) and demographic breakdowns.

Key Metrics
Total Customers: 5,174K
Churn Rate: Current view filtered to 0.00% (Non-churned focus)
Segmentations: Internet Service (DSL, Fiber optic, None), Spend Category, and Contract Type.

Visualizations & Insights
1. Tenure Group Analysis
Chart: Count of customerID by Tenure_Group and Churn
Description: A bar chart showing the distribution of customers across different time periods (0-1yr to 5+yrs).
Insight: The data shows a strong presence of long-term customers (5+ years) and new acquisitions (0-1 year), highlighting a "U-shaped" tenure distribution where the middle years (1-2 and 4-5) show lower customer density.

2. Spending Profiles
Chart: Total MonthlyCharges by Spend_Category
Description: A donut chart breaking down monthly revenue contribution by customer spend levels.
Insight: Revenue is heavily driven by High (37.87%) and Very High (37.51%) spenders, totaling over 75% of the monthly charges. Maintaining satisfaction in these two categories is critical for revenue stability.

3. Contractual Loyalty
Chart: Churn Impact by Contract Type
Description: A horizontal bar chart displaying customer counts by contract duration.
Insight: The majority of customers are on Month-to-month contracts (2.2K). While this offers flexibility for the user, it represents a higher churn risk compared to the more stable Two-year (1.6K) and One-year (1.3K) commitments.

Tools Used
Power BI: Data visualization and dashboard creation.
Data Modeling: Categorization of customers into tenure groups and spend tiers.
DAX: Used for calculating Churn Rates and Total Customer counts.

How to Use the Analysis
Filters: Use the "InternetService" and "Churn" slicers at the top right to drill down into specific customer segments.
Churn Comparison: Toggle the "Churn" slicer to "Yes" to compare the profiles of lost customers against those who remained ("No").
Strategy Focus: Identify the high-value/high-risk customers (Month-to-month, High spenders) to design targeted retention campaigns.

DATASET USED: https://www.kaggle.com/code/mufidpanhalkar/customer-churn-analysis-feature-engineering
