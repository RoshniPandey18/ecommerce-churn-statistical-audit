# 📊 E-commerce Customer Churn: A Statistical Deep Dive

## 📝 Project Overview
This project performs an end-to-end statistical analysis of customer behavior for a retail e-commerce platform. The goal is to move beyond simple observations and use **inferential statistics** to prove which factors—such as customer complaints and financial incentives—statistically drive churn. 

Instead of relying on black-box modeling, this audit focuses on the **mathematical "why"** behind customer attrition to provide stakeholders with concrete, data-backed evidence for decision-making.

---

## 🛠 Key Statistical Concepts Applied

* **Data Cleaning & Imputation:** Identified missing values in skewed features (`Tenure`, `DaySinceLastOrder`) and handled them using **Median Imputation** to maintain data integrity without introducing mean-bias.
* **Outlier Detection:** Utilized both **IQR (Interquartile Range)** and **Z-Scores** ($|Z| > 3$) to identify and analyze extreme customer behaviors that could skew business insights.
* **Hypothesis Testing:**
    * **Z-Test for Proportions:** Performed to determine if customer complaints significantly impact churn rates.
    * **Two-Sample Z-Test for Means:** Used to evaluate the financial difference in cashback rewards between loyal and churned customers.
* **Confidence Intervals:** Calculated **95% CI** to establish a range of certainty for churn observations, ensuring recommendations are statistically robust.

---

## 🔍 Core Findings

### 1. The "Complaint" Red Flag 🚩
A **One-Tail Z-Test** confirmed that customers who file complaints are significantly more likely to leave the platform.
* **Complainers Churn Rate:** 32.79%
* **Non-Complainers Churn Rate:** 10.93%
* **Statistical Significance:** $p < 0.05$ (Successfully **Rejected the Null Hypothesis**).
* **Confidence Interval:** We are 95% confident the true churn rate for complainers lies between **30.04% and 35.55%**.

### 2. The Cashback Loyalty Gap 💸
Financial rewards serve as a primary lever for retention. A **Two-Sample Z-Test** revealed a significant "loyalty gap" in cashback amounts.
* **Average Cashback (Stayed):** $180.29
* **Average Cashback (Churned):** $159.36
* **Result:** The ~$21 difference is statistically significant ($Z = -10.27$).
* **The Threshold:** Data suggests a minimum threshold of **$170** is required to maintain customer loyalty.

---

## 💡 Business Recommendations

* **Prioritize Complaint Resolution:** Implement a high-priority "Save Desk" for any customer who logs a complaint. Since they are **3x more likely to churn**, immediate intervention is required to stabilize the relationship.
* **Incentive Optimization:** Proactively increase cashback rewards for at-risk customers (those with low tenure or high complaint frequency) to ensure they remain above the **$170 "Loyalty Threshold."**
* **Data-Driven Monitoring:** Use the calculated **95% Confidence Intervals** as a baseline. If the churn rate of a specific segment exceeds the upper bound (35.55%), it should trigger an automatic operational audit.

---

## 📂 Repository Structure
* `data_ecommerce_customer_churn.csv`: Raw dataset.
* `Ecommerce_Churn_Statistical_Analysis.ipynb`: Complete Python code and statistical audit.
* `README.md`: Project summary and business insights.
* `logo_shopwise.png`: Project branding.
