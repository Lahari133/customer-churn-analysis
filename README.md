# Customer Churn Analysis

## Project Overview

Customer churn analysis is a data analytics project focused on identifying customers who are likely to leave a telecom service provider.

The project analyzes customer demographics, service usage patterns, contract details, payment methods, and billing information to understand factors influencing customer churn.

The goal is to generate actionable business insights that can help reduce customer attrition and improve retention strategies.

---

# Business Problem

Telecom companies face significant revenue loss due to customer churn.

The objective of this project is to:

- Analyze customer churn patterns
- Identify key factors affecting customer retention
- Understand customer segments with high churn probability
- Provide business recommendations to reduce churn

---

# Dataset Information

Dataset: Telecom Customer Churn Dataset

The dataset contains customer information including:

### Customer Information
- Customer ID
- Gender
- Senior Citizen status
- Partner status
- Dependents

### Service Information
- Phone Service
- Multiple Lines
- Internet Service
- Online Security
- Online Backup
- Device Protection
- Tech Support
- Streaming Services

### Account Information
- Contract Type
- Payment Method
- Monthly Charges
- Total Charges
- Tenure

### Target Variable

- Churn (Yes/No)

---

# Project Workflow

## 1. Data Loading

- Imported telecom churn dataset using Pandas
- Reviewed dataset structure and data types

## 2. Data Cleaning

Performed:

- Missing value handling
- Data type conversion
- Duplicate checking
- Feature formatting
- Handling inconsistent values

## 3. Exploratory Data Analysis (EDA)

Analyzed:

- Overall churn distribution
- Churn based on contract type
- Customer tenure patterns
- Monthly charges impact
- Payment method analysis
- Internet service comparison
- Technical support impact

## 4. Data Visualization

Created visualizations to identify important churn patterns.

---

# Key Insights

## Customer Contract

- Customers with month-to-month contracts show higher churn rates compared to long-term contracts.

## Tenure

- New customers have a higher probability of leaving compared to customers with longer relationships.

## Monthly Charges

- Customers with higher monthly charges show increased churn tendency.

## Support Services

- Customers without technical support have higher churn rates.

## Payment Methods

- Certain payment methods are associated with higher customer churn.

---

# Business Recommendations

Based on analysis:

- Encourage customers to move from monthly contracts to yearly contracts using discounts.
- Provide better onboarding experience for new customers.
- Offer personalized retention plans for high-value customers.
- Improve technical support availability.
- Identify customers with high monthly charges for proactive engagement.

---

# Technologies Used

## Programming Language

- Python

## Libraries

- Pandas
- NumPy
- Matplotlib
- Seaborn

## Tools

- Jupyter Notebook
- GitHub

---

# Project Structure

Customer-Churn-Analysis/

│
├── Customer_Churn_Analysis.ipynb
├── telecom_churn.csv
├── telecom_churn_cleaned.csv
├── README.md
├── requirements.txt
├── .gitignore
│
├── images/
│ ├── churn_distribution.png
│ ├── contract_vs_churn.png
│ ├── tenure_distribution.png
│ ├── monthly_charges_churn.png
│ ├── payment_method_churn.png
│ ├── tech_support_churn.png
│ ├── internet_service_churn.png
│ └── top_churn_reasons.png


---

# Sample Visualizations

## Churn Distribution

![Churn Distribution](images/churn_distribution.png)


## Contract vs Churn

![Contract vs Churn](images/contract_vs_churn.png)


## Monthly Charges vs Churn

![Monthly Charges](images/monthly_charges_churn.png)

---

# Future Improvements

Future enhancements:

- Build a machine learning churn prediction model
- Apply feature engineering techniques
- Compare classification algorithms
- Deploy churn prediction dashboard
- Automate customer risk scoring

---

# Author

Lahari

Data Analytics Portfolio Project

