# Customer Cohort & Churn Analytics

## Project Overview

This project focuses on analyzing customer churn and identifying customer segments that are more likely to leave a telecommunications service.

Using Python and data analysis techniques, the project explores customer behavior, tenure-based cohorts, contract types, payment methods, and internet services to identify important churn patterns and provide actionable business recommendations.

## Project Objectives

- Analyze overall customer churn and retention rates.
- Perform tenure-based customer cohort analysis.
- Identify high-risk customer segments.
- Examine churn patterns across different customer categories.
- Create visualizations to communicate key findings.
- Recommend strategies to improve customer retention.

## Dataset

The project uses the **Telco Customer Churn Dataset**, containing:

- 7,043 customer records.
- 21 original columns.
- Customer demographics, services, contract details, payment methods, tenure, charges, and churn status.

**Data Preparation:**
- Checked for missing values and duplicate records.
- Identified 11 blank values in the `TotalCharges` column.
- Converted `TotalCharges` into numeric format.
- Replaced the blank `TotalCharges` values with 0.
- Saved the cleaned dataset for further analysis.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Plotly
- Jupyter Notebook

## Project Files

```text
Customer_Cohort_Churn_Analytics/
│
├── Customer_Churn_Analysis.ipynb
├── telco_customer_churn.csv
├── cleaned_telco_customer_churn.csv
├── tenure_wise_churn_rate.png
├── high_risk_segment_heatmap.png
├── customer_retention_rate.png
└── README.md
```

## Analysis Performed

### 1. Customer Churn Analysis
- Overall churn and retention rates.
- Contract-wise churn analysis.
- Tenure-wise churn analysis.
- Payment method-wise churn analysis.
- Internet service-wise churn analysis.
- Senior citizen-wise churn analysis.

### 2. Customer Cohort Analysis
- Grouped customers according to tenure.
- Compared churn and retention rates across tenure groups.
- Identified customer groups with higher churn risk.

### 3. High-Risk Customer Segmentation
- Analyzed combinations of contract type and internet service.
- Identified customer segments with higher churn rates.

### 4. Data Visualization
Created charts to present the analysis and highlight important business patterns.

## Key Business Findings

| Metric | Result |
|---|---:|
| Total Customers | 7,043 |
| Churned Customers | 1,869 |
| Retained Customers | 5,174 |
| Overall Churn Rate | 26.54% |
| Overall Retention Rate | 73.46% |

### Important Insights

1. Month-to-month contract customers have a churn rate of **42.71%**.
2. Customers with 0–12 months of tenure have the highest tenure-group churn rate of **47.44%**.
3. Electronic check users have a churn rate of **45.29%**.
4. Fiber optic customers have a churn rate of **41.89%**.
5. The month-to-month and fiber optic customer segment has the highest combined churn rate of **54.61%**.
6. Customers with 61–72 months of tenure have a retention rate of **93.39%**.

## Visualizations

### Tenure-wise Churn Rate

![Tenure-wise Churn Rate](tenure_wise_churn_rate.png)

### High-Risk Customer Segment Heatmap

![High-Risk Segment Heatmap](high_risk_segment_heatmap.png)

### Customer Retention Rate

![Customer Retention Rate](customer_retention_rate.png)

## Business Recommendations

- Improve the onboarding experience for new customers.
- Encourage suitable long-term contracts through customer benefits.
- Investigate fiber optic service quality, pricing, and customer satisfaction.
- Review the electronic check payment experience and promote convenient automatic payment options.
- Provide personalized support to customers who may need additional assistance.
- Monitor high-risk customer segments and take early retention measures.

## Project Limitations

The available dataset is a customer-level snapshot containing tenure and churn status rather than monthly customer subscription records. Therefore, this project uses **tenure-based cohort analysis** instead of traditional month-by-month cohort retention analysis.

The observed relationships indicate associations with churn and do not independently establish causation.

## Conclusion

This project demonstrates how data analysis can help identify customer churn patterns and understand customer retention behavior. The findings highlight the importance of early customer engagement, contract selection, payment experience, and service quality. These insights can support businesses in developing better customer retention strategies.

---

**Project:** Customer Cohort & Churn Analytics  
**Tools:** Python, Pandas, NumPy, Matplotlib, Seaborn, Plotly  
**Notebook:** `Customer_Churn_Analysis.ipynb`
