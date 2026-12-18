
# E-Commerce Customer Churn Analysis

### SQL Data Cleaning, Transformation & Business Analysis

An end-to-end **MySQL data analysis project** focused on understanding customer churn, customer behavior, purchasing patterns, payment preferences, satisfaction, complaints, and customer returns in an e-commerce environment.

---

## 📌 Project Overview

Customer churn is an important challenge for e-commerce businesses. Understanding customer behavior and identifying patterns associated with churn can help businesses improve customer retention and customer experience.

This project uses **MySQL and SQL** to clean, transform, explore, and analyze historical e-commerce customer data.

The analysis covers customer tenure, churn status, satisfaction scores, complaints, payment preferences, order categories, coupon usage, purchasing behavior, warehouse-to-home distance, and customer returns.

---

## 💼 Business Problem

The project focuses on understanding customer churn patterns and identifying customer characteristics associated with customer attrition.

The analysis investigates:

- Churned and active customers
- Customer tenure and cashback
- Customer complaints and satisfaction
- Payment preferences
- Preferred order categories
- Coupon usage
- Purchasing behavior
- Warehouse-to-home distance
- Customer returns and refunds

---

## 🎯 Objectives

- Analyze churned and active customers.
- Identify customer behavior patterns.
- Analyze customer tenure and cashback.
- Examine complaints in relation to churn.
- Analyze payment and order preferences.
- Explore customer satisfaction.
- Analyze coupon usage and order behavior.
- Segment customers based on warehouse-to-home distance.
- Analyze customer return and refund information.
- Generate business insights from customer data.

---

## 🛠️ Tools & Technologies

- **MySQL**
- **MySQL Workbench**
- **SQL**

---

## 📊 Dataset

The project uses the e-commerce customer churn dataset provided with the module-end assignment.

The dataset contains customer information related to:

| Category | Examples |
|---|---|
| Customer | Customer ID, Tenure, Gender, Marital Status |
| Location | City Tier, Warehouse-to-Home Distance |
| Engagement | Hours Spent on App, Number of Devices Registered |
| Purchasing | Order Count, Preferred Order Category |
| Payments | Preferred Payment Mode |
| Customer Experience | Satisfaction Score, Complaints |
| Offers | Coupon Used |
| Churn | Churn Status |
| Value | Cashback Amount |

---

## 🧹 Data Cleaning

SQL was used to prepare the customer data for analysis.

### Missing Value Treatment

Mean imputation was applied to:

- `WarehouseToHome`
- `HourSpendOnApp`
- `OrderAmountHikeFromlastYear`
- `DaySinceLastOrder`

Missing values were replaced with selected values for:

- `Tenure`
- `CouponUsed`
- `OrderCount`

### Outlier Handling

Records where:

```sql
WarehouseToHome > 100
```

were removed from the dataset.

---

## 🔄 Data Standardization & Transformation

- Standardized inconsistent values in login devices, order categories, and payment methods.
- Renamed columns for better readability.
- Created `ComplaintReceived` to represent complaint status as Yes or No.
- Created `ChurnStatus` to represent customers as Churned or Active.
- Removed the original binary columns after creating descriptive status columns.

---

## 📈 SQL Analysis

The project includes the following analysis areas:

1. Customer Churn Analysis
2. Complaint Analysis
3. Customer Behaviour Analysis
4. Product and Payment Analysis
5. JOIN Analysis
6. Subquery Analysis

### SQL Concepts Demonstrated

- SELECT, WHERE and ORDER BY
- Aggregate Functions: COUNT, SUM, AVG, MAX
- GROUP BY and HAVING
- CASE WHEN statements
- UPDATE and DELETE
- ALTER TABLE
- JOIN operations
- Subqueries
- Data cleaning and transformation

---

## 💡 Key Findings

- Out of 5,628 customers after data cleaning, 948 customers were churned and 4,680 remained active.
- Churned customers had an average tenure of approximately 3.18 months.
- Approximately 53.59% of churned customers had raised complaints.
- Customers who raised complaints had a higher churn rate (31.67%) than customers who did not (10.93%).
- City Tier 1 had the highest customer count, with 3,666 customers.
- Debit Card was the most preferred payment mode among active customers, with 1,956 customers.

---

## 🔗 JOIN Analysis

A separate `customer_returns` table was created with eight sample return records to demonstrate JOIN operations.

The JOIN analysis identifies matching customers who had product returns, raised complaints, and churned.

**Note:** The return records were created for SQL demonstration purposes and are not original records from the provided dataset.

---

## 👩‍💻 Author

**Akshaya S**

B.Sc. Computer Science Graduate  
Entry-Level Data Analyst

---

Thank you for visiting this project!

