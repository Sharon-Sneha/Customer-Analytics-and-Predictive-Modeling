# 🏦 Customer Churn Prediction & Customer Analytics

### Transforming Customer Data into Actionable Retention Insights

### Using Python, Statistical Analysis & Machine Learning

---

<p align="center">
  <img src="Images/Cover_Image.png"
       alt="Customer Churn Prediction Dashboard"
       width="100%">
</p>

---

## 📊 Dataset Overview

| Metric | Value |
|---------|------:|
| Records | 10,000 |
| Customers | 10,000 |
| Features | 14 |
| Target Variable | Exited (Churn) |
| Industry | Banking |

---

## 🎯 Business Problem

Banks lose customers every year due to changing financial needs, competition, and customer dissatisfaction. Without an effective analytics solution, it becomes difficult to identify customers likely to leave and understand the business factors influencing churn.

The goal of this analysis is to:

- Identify customer characteristics associated with churn.
- Analyze demographic and financial factors influencing customer retention.
- Evaluate relationships between customer attributes and churn behaviour.
- Build predictive machine learning models to identify customers likely to leave.
- Segment customers based on behavioural characteristics.
- Support proactive customer retention through data-driven insights.

---

## 🛠 Tools & Technologies

| Category | Tools |
|----------|-------|
| Programming | Python |
| Data Analysis | Pandas, NumPy |
| Data Visualization | Matplotlib, Seaborn |
| Statistical Analysis | SciPy, Statsmodels, Hypothesis Testing |
| Machine Learning | Scikit-Learn |
| Development | Jupyter Notebook |

---

## 🔄 Project Workflow

```text
Business Problem
        │
        ▼
Data Cleaning
        │
        ▼
Exploratory Data Analysis
        │
        ▼
Statistical Hypothesis Testing
        │
        ▼
Machine Learning
        │
        ▼
Business Recommendations
```

---

## 📈 Executive Summary

The analysis identified important factors influencing customer churn and demonstrated how machine learning can support proactive customer retention.

Key findings include:

- Customer age showed a significant relationship with churn behaviour.
- Customer balance differed between churned and retained customers.
- Gender demonstrated a statistically significant association with churn.
- Logistic Regression successfully predicted customer churn.
- Customer segmentation identified distinct behavioural groups for targeted retention strategies.

---

# 🔍 Key Business Insights

## 👥 Customer Behaviour

| Customer | Key Insights |
|-----------|--------------|
| Age | Older customers showed a higher tendency to churn. |
| Active Membership | Active customers demonstrated stronger retention. |
| Product Usage | Customers with fewer banking products showed greater churn risk. |
| Geography | Churn behaviour varied across different geographic regions. |

---

## 💰 Financial Behaviour

| Financial Metric | Key Insights |
|------------------|--------------|
| Account Balance | Balance differed significantly between churned and retained customers. |
| Credit Score | Credit score showed moderate influence on customer churn. |
| Estimated Salary | Salary alone was not a strong predictor of churn. |
| Tenure | Customer tenure contributed to long-term retention behaviour. |

---

## 📊 Statistical Findings

| Business Question | Statistical Test | Result | Business Impact |
|-------------------|------------------|--------|-----------------|
| Do churned customers have different average balances? | Z-Test | ✅ Significant | Customer balance influences churn behaviour. |
| Does average age differ between churned and retained customers? | Independent T-Test | ✅ Significant | Age is an important factor affecting customer retention. |
| Is customer churn associated with gender? | Chi-Square Test | ✅ Significant | Gender showed a statistical association with churn. |
| Does the sampling distribution approach normality? | Central Limit Theorem | ✅ Validated | Supports reliable statistical inference. |

---

# 🤖 Machine Learning

| Analysis | Business Value |
|-----------|----------------|
| Logistic Regression | Predicted customer churn probability. |
| K-Nearest Neighbours | Classified customers based on behavioural similarity. |
| K-Means Clustering | Segmented customers for personalized retention strategies. |

### Key Results

- 📈 Logistic Regression successfully predicted customer churn.
- 🎯 KNN classified customers into churn and non-churn groups.
- 👥 K-Means identified **3 customer segments** for targeted marketing.
- 📊 ROC Curve demonstrated the classification capability of the predictive model.

---

# 💡 Strategic Recommendations

| Business Area | Recommendation | Expected Business Impact |
|---------------|---------------|--------------------------|
| Customer Retention | Target high-risk customers with personalized retention campaigns. | Reduce customer churn. |
| Product Strategy | Encourage customers to adopt additional banking products. | Increase customer loyalty. |
| Customer Engagement | Improve engagement among inactive customers. | Increase retention rates. |
| Predictive Analytics | Continuously monitor customers using churn prediction models. | Enable proactive customer retention. |
| Business Intelligence | Track churn KPIs through interactive dashboards. | Improve data-driven decision making. |

---

# 📂 Repository Structure

```text
Customer-Churn-Prediction/
│
├── Churn_Modelling_dataset.csv
├── SHARON_ML374_CUSTOMER_CHURN_PROJECT.ipynb
│
├── Images/
│   ├── Cover_Image.png
│   ├── ROC_Curve.png
│   ├── Confusion_Matrix.png
│   ├── Feature_Importance.png
│   └── Customer_Segments.png
│
└── README.md
```
