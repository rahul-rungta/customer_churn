# customer_churn

# 📉 Customer Churn Prediction – End-to-End Analytics Project

## 🔍 Project Overview

Customer churn is one of the most critical challenges for subscription-based businesses. This project focuses on building a **data-driven churn prediction system** using statistical analysis, feature engineering, and machine learning to identify customers who are likely to leave.

The goal is not just prediction accuracy, but **business interpretability and actionability** — enabling retention teams to intervene at the right time.

---

## 🎯 Business Objective

* Identify customers at high risk of churn
* Understand **key drivers of churn**
* Build an interpretable baseline model
* Translate model insights into **actionable business rules**

---

## 📊 Dataset Summary

* **Rows:** ~440,000 customers
* **Target Variable:** `Churn` (1 = Churned, 0 = Retained)
* **Class Distribution:**

  * Churned: ~56.7%
  * Retained: ~43.3%

### Feature Types

* **Demographics:** Age, Gender
* **Behavioral:** Usage Frequency, Support Calls, Last Interaction
* **Financial:** Payment Delay, Total Spend, Avg Monthly Spend
* **Subscription:** Subscription Type, Tenure

---

## 🧹 Data Cleaning & Preprocessing

* Removed identifier and leakage-prone features
* Detected **perfect leakage** in `Contract Length` (Monthly = 100% churn)
* Dropped Monthly contract rows to preserve feature integrity
* Handled missing values in derived features

---

## 🔎 Exploratory Data Analysis (EDA)

### Univariate Analysis

* Churn rate higher among:

  * Older customers
  * Customers with frequent support calls
  * Customers with payment delays

### Bivariate Analysis

* **Categorical vs Churn:**

  * Gender, Subscription Type, Contract Length showed statistically significant relationships (Chi-square p < 0.001)

* **Numerical vs Churn:**

  * Clear separation observed for Support Calls, Payment Delay, Total Spend

---

## 📐 Statistical Validation

### Hypothesis Testing

Two-sample t-tests conducted between churned and retained customers:

| Variable      | Mean Diff | p-value |
| ------------- | --------- | ------- |
| Age           | +5.48     | < 0.001 |
| Support Calls | +3.56     | < 0.001 |
| Payment Delay | +5.20     | < 0.001 |
| Total Spend   | -208.7    | < 0.001 |

### Effect Size (Cohen’s d)

| Feature       | Cohen’s d | Interpretation |
| ------------- | --------- | -------------- |
| Support Calls | 1.42      | Very Large     |
| Total Spend   | -0.96     | Large          |
| Payment Delay | 0.66      | Medium–Large   |

📌 These results validated **feature relevance before modeling**.

---

## 🛠️ Feature Engineering

Created interpretable features to capture behavioral risk:

* `usage_tenure_ratio`
* `avg_monthly_spend`

Binary risk flags (used for business rules & tree models):

* `high_support_calls`
* `late_payment_flag`
* `inactivity_flag`

📌 Flags were intentionally excluded from Logistic Regression to avoid redundancy and multicollinearity.

---

## 🤖 Modeling Approach

### Baseline Model: Logistic Regression

**Why Logistic Regression?**

* High interpretability
* Strong baseline for churn problems
* Clear coefficient-based insights

### Modeling Choices

* One-hot encoding for categorical variables
* Feature scaling using StandardScaler
* Stratified train-test split
* Class imbalance handled via `class_weight='balanced'`

---

## 📈 Model Performance

**Test Set Results:**

```
Accuracy : 85%
ROC-AUC  : 0.93
```

### Classification Report

* **Churn Recall:** 83%
* **Churn Precision:** 90%

📌 The model successfully identifies the majority of churners while keeping false positives low.

---

## 🔑 Key Churn Drivers (Model Insights)

Top factors increasing churn probability:

* High number of support calls
* Longer payment delays
* Long time since last interaction

Factors reducing churn:

* Higher total spend
* Higher average monthly spend
* Longer tenure

These insights align strongly with statistical tests and EDA findings.

---

## 💡 Business Impact

Using this model, a business can:

* Proactively target ~83% of churn-prone customers
* Prioritize customers with service or payment issues
* Design rule-based alerts using engineered flags

Example:

> Customers with high support calls + payment delays can be flagged for immediate retention outreach.

---

## 🚀 Future Improvements

* Threshold tuning for recall optimization
* Tree-based models (Random Forest / XGBoost)
* SHAP-based explainability
* Cost-sensitive evaluation
* Deployment as churn risk scoring API

---

## 🧠 Key Learnings

* Statistical validation strengthens model trust
* Leakage detection is critical in churn modeling
* Interpretability is as important as accuracy
* Logistic Regression can be highly effective with proper feature design

---

## 📌 Author

**Rahul Rungta**
Aspiring Data Analyst / ML Engineer

🔗 GitHub: [https://github.com/rahul-rungta](https://github.com/rahul-rungta)
