# Customer Churn Analysis | Customer Retention & Churn Insights

## Project Overview

This project analyzes customer churn for a telecommunications company using the Telco Customer Churn dataset. The goal is to understand why customers leave, identify high-risk customer segments, and provide data-driven recommendations to improve customer retention.

The analysis uses Python for data cleaning, exploratory data analysis (EDA), customer segmentation, and visualization.

## Business Problem

Customer churn directly affects business revenue and long-term growth. Understanding which customers are more likely to leave helps businesses develop targeted retention strategies.

This project investigates:

- What percentage of customers leave the company?
- Which contract types have the highest churn rates?
- How do payment methods relate to customer churn?
- Does customer tenure influence churn?
- Are higher monthly charges associated with churn?
- Which customer groups have higher churn rates?

## Dataset

**Dataset:** Telco Customer Churn

The dataset contains 7,043 customer records and 21 original columns, including:

- Customer demographics
- Contract information
- Internet and phone services
- Payment methods
- Monthly and total charges
- Customer churn status

**Source:** [Kaggle – Telco Customer Churn Dataset](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)

## Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Project Structure

```text
customer-churn-analysis/
│
├── data/
│   ├── raw/
│   │   └── WA_Fn-UseC_-Telco-Customer-Churn.csv
│   └── processed/
│       └── customer_churn_cleaned.csv
│
├── notebooks/
│   └── 04_visualization.ipynb
│
├── visualizations/
│   ├── 01_customer_churn_distribution.png
│   ├── 02_churn_by_contract.png
│   ├── 03_churn_by_payment_method.png
│   ├── 04_churn_by_tenure.png
│   ├── 05_monthly_charges_by_churn.png
│   ├── 06_churn_by_internet_service.png
│   ├── 07_churn_by_technical_support.png
│   └── 08_top_high_risk_customer_segments.png
│
├── reports/
│   ├── eda_churn_summary.csv
│   ├── customer_risk_analysis.csv
│   └── business_insights_report.md
│
├── README.md
└── requirements.txt
```

## Project Workflow

### 1. Data Loading and Cleaning

- Loaded the Telco Customer Churn dataset.
- Checked missing values and duplicate records.
- Removed unnecessary whitespace.
- Converted `TotalCharges` into a numeric column.
- Handled 11 missing `TotalCharges` values by filling them with zero because they belonged to customers with zero tenure.
- Saved the cleaned dataset.

### 2. Exploratory Data Analysis (EDA)

Analyzed customer churn across several factors:

- Overall churn distribution
- Contract type
- Payment method
- Customer tenure
- Monthly charges
- Internet service
- Technical support

### 3. Customer Retention Analysis

Compared retained and churned customers based on:

- Customer count
- Average tenure
- Average monthly charges
- Average total charges

### 4. Customer Risk Analysis

Identified customer segments with higher churn rates using demographic and service-related characteristics.

### 5. Data Visualization

Created and saved eight visualizations to communicate the findings clearly.

## Key Findings

| Analysis | Finding |
|---|---:|
| Overall churn rate | 26.54% |
| Customer retention rate | 73.46% |
| Month-to-month contract churn | 42.71% |
| One-year contract churn | 11.27% |
| Two-year contract churn | 2.83% |
| Electronic check churn | 45.29% |
| First-year customer churn | 47.44% |
| Customers without technical support churn | 41.64% |

### Retained vs. Churned Customers

| Metric | Retained | Churned |
|---|---:|---:|
| Average tenure | 37.57 months | 17.98 months |
| Average monthly charges | $61.27 | $74.44 |
| Average total charges | $2,549.91 | $1,531.80 |

### Important Insights

1. Customers with month-to-month contracts have significantly higher churn rates.
2. Customers using electronic checks show the highest churn rate among payment methods.
3. New customers, particularly those within their first 12 months, are more likely to leave.
4. Customers without technical support have a substantially higher churn rate.
5. Churned customers have higher average monthly charges than retained customers.
6. Customers without online security and device protection also show elevated churn rates.

## Business Recommendations

Based on the analysis, the following strategies could help improve customer retention:

**1. Encourage Long-Term Contracts**

Offer incentives and discounts to encourage customers to move from month-to-month contracts to one-year or two-year contracts.

**2. Improve Early Customer Engagement**

Introduce onboarding programs, follow-up communication, and special offers during the first 12 months of service.

**3. Review Payment Experience**

Investigate customer experience with electronic check payments and encourage convenient automatic payment options where appropriate.

**4. Improve Technical Support**

Provide better technical assistance and proactively contact customers who do not subscribe to technical support.

**5. Review Pricing and Service Packages**

Evaluate whether higher monthly charges are contributing to dissatisfaction and offer packages that better match customer needs.

## How to Run the Project

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd customer-churn-analysis
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Open Jupyter Notebook

```bash
jupyter notebook
```

Open the notebook in the `notebooks/` directory and run the cells.

### 4. Dataset Setup

Download the Telco Customer Churn dataset from Kaggle and place the original CSV file inside:

```text
data/raw/
```

## Requirements

The project uses the following Python libraries:

```text
pandas
numpy
matplotlib
seaborn
jupyter
```

## Limitations

- This project focuses on descriptive analysis and customer retention insights.
- The observed relationships do not establish causation.
- The analysis uses a public telecommunications dataset and may not represent every real-world business.
- No predictive machine learning model has been developed in this project.

## Conclusion

This project demonstrates how Python-based data analysis can uncover important customer behavior patterns and support business decisions.

The findings highlight contract type, payment method, customer tenure, monthly charges, and technical support as important factors associated with customer churn.

The analysis provides actionable recommendations that a telecommunications company could investigate to improve customer satisfaction and retention.

---

**Project Category:** Data Science & Data Analytics  
**Focus:** Customer Retention and Churn Analysis  
**Tools:** Python, Pandas, NumPy, Matplotlib, Seaborn, Jupyter Notebook
