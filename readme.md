# 📊 Insurance Policy Analysis

🔗 Live Preview : https://app.powerbi.com/reportEmbed?reportId=359db828-59d1-4629-baa4-c6206644525a&autoAuth=true&ctid=d1244466-1f7c-462f-810c-84815a170943

## 1. Overview
The **Insurance Policy Analysis** project aims to analyze insurance business performance using policy, customer, claims, and feedback data.  
This analysis provides actionable insights for business stakeholders to understand **premium revenue drivers, claim behavior, customer demographics, policy lifecycle status, and customer satisfaction levels**.

The project leverages **Power BI** to transform raw insurance data into interactive dashboards that support **strategic decision-making, risk assessment, and customer experience improvement**.

---

## 2. Business Problem
Insurance companies manage large volumes of policies and claims, but often struggle to answer critical business questions such as:

- Which **policy types generate the highest premium revenue**?
- What is the **claim distribution by age group, gender, and policy type**?
- How many policies are **active vs inactive**, and where is potential revenue leakage?
- Which **claims are settled, pending, or rejected**, and why?
- How satisfied are customers with the **claims and service process**?

This project addresses these challenges by converting raw operational data into **clear insights for executives, operations teams, and customer service teams**.

---

## 3. Dataset Overview
The **Insurance_Policy dataset** provides valuable information for analyzing insurance operations and customer behavior.

- 📌 **Total Records:** 10,000+ rows  
- 📌 **Data Type:** Structured CSV dataset (sourced from Kaggle)

### Key Columns
| Column Name | Description |
|------------|------------|
| PolicyNumber | Unique identifier for each policy |
| CustomerID | Unique identifier for customers |
| Gender | Customer gender |
| Age | Customer age |
| PolicyType | Type of insurance (Auto, Health, Life, Home, Travel) |
| PolicyStartDate | Policy start date |
| PolicyEndDate | Policy end date |
| PremiumAmount | Premium paid by the customer |
| CoverageAmount | Total coverage provided |
| ClaimNumber | Claim identifier |
| ClaimDate | Date of claim |
| ClaimAmount | Amount claimed |
| ClaimStatus | Claim outcome (Settled, Pending, Rejected) |

---

## 4. Tools and Technologies
- **Data Source:** Kaggle
- **Data Cleaning & Initial Exploration:** Microsoft Excel
- **Data Visualization & Modeling:** Power BI Desktop
- **Sentiment Analysis:** Power BI AI (Pre-trained sentiment scoring)
- **Deployment & Sharing:** Power BI Service
- **Security:** Row Level Security (RLS)

---

## 5. Approach

### 📍 Data Collection & Cleaning (Excel)
- Imported raw CSV data into Excel
- Removed duplicates and handled missing claim values
- Standardized date formats and numeric fields
- Validated policy start/end date logic
- Created age groups (Young Adult, Adult, Elder)

### 📍 Data Modeling & Analysis (Power BI)
- Loaded cleaned data into Power BI
- Created calculated columns and measures using DAX
- Built relationships between policy, customer, and claims data
- Designed interactive dashboards with slicers and drill-throughs

### 📍 Sentiment Analysis
- Used **Power BI AI Sentiment Scoring** on customer feedback descriptions
- Generated a **Sentiment Score** column
- Created a derived **Feedback Category**:
  - Excellent
  - Good
  - Need Improvement

### 📍 Power BI Service Deployment
- Published reports to Power BI Service
- Configured **scheduled data refresh**
- Implemented **role-based access and Row Level Security (RLS)**
- Enabled drill-through filters for detailed user analysis

---

## 6. Dashboard Insights

### Policy & Revenue Overview
**Key Metrics**
- 💰 **Total Premium Amount:** 5.98M
- 🛡️ **Total Coverage Amount:** 600.55M
- 📉 **Total Claim Amount:** 16.91M

**Insights**
- Travel and Health policies generate the **highest premium revenue**
- Coverage amount significantly exceeds claim amount, indicating **strong risk management**
- Gender distribution is balanced, showing **diverse customer adoption**

---

### Claims Analysis
**Key Observations**
- **Settled claims** are higher than pending and rejected claims
- **Adults and Young Adults** account for the majority of claim amounts
- Travel insurance has the **highest claim exposure**

**Insights**
- Elder customers generate fewer claims but with **higher average value**
- High rejection rates in certain policy types indicate **process improvement opportunities**
- Claims concentration helps identify **risk-heavy segments**

---

### Policy Status & Customer Feedback
**Policy Lifecycle**
- 🟢 **Active Policies:** 58.13%
- 🔴 **Inactive Policies:** 41.87%

**Customer Sentiment**
- Majority feedback falls under **Excellent and Good**
- Small but critical segment marked as **Need Improvement**

**Insights**
- High inactive policy percentage suggests **renewal and retention gaps**
- Negative feedback highlights issues in **claims turnaround time and service responsiveness**
- Positive sentiment correlates strongly with **faster claim settlements**

---

## 7. Final Conclusion
The **Insurance Policy Analysis** project delivers a comprehensive view of insurance operations by integrating **financial performance, customer behavior, claims analysis, and sentiment insights**.

### 🔑 Key Takeaways
- Travel and Health policies are the **primary revenue drivers**
- Claims are largely manageable, but **process inefficiencies exist**
- Customer satisfaction is generally high, yet **service improvement is required for claim handling**
- Inactive policies represent a **major opportunity for retention strategies**

### 🚀 Business Impact
This analysis empowers leadership to:
- Optimize policy offerings
- Reduce claim processing delays
- Improve customer experience
- Strengthen revenue forecasting and retention planning

