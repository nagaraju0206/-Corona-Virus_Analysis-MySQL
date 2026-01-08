# 🦠 COVID-19 Data Analysis | MySQL

![SQL Analysis Output](https://github.com/user-attachments/assets/e6bac246-a892-44ae-897e-24e32b865586)
![SQL Analysis Output](https://github.com/user-attachments/assets/364f7c67-780a-4af9-9b6a-edd4cdf35011)

---

## 📌 Project Overview

This project analyzes global COVID-19 data using **MySQL** to understand the **spread, impact, and trends** of the pandemic across countries and time.

The analysis focuses on identifying:
- Growth patterns in confirmed cases  
- Regional differences in deaths and recoveries  
- Monthly and yearly trends  
- Countries most and least affected  

This project was completed as part of a **Data Analyst Internship at Mentorness**, simulating real-world SQL-based analysis.

---

## 🎯 Business Objective

- Analyze COVID-19 case progression over time  
- Compare impact across countries and regions  
- Identify peak periods and extreme values  
- Support data-driven understanding of pandemic trends  

---

## 📊 Dataset Information

- **Total Rows:** ~78,000  
- **Date Range:** 22 Jan 2020 – 13 Jun 2021  
- **Coverage:** Global (Country & Province level)

### Dataset Fields
- Province / State  
- Country / Region  
- Latitude & Longitude  
- Date  
- Confirmed Cases  
- Deaths  
- Recovered Cases  

---

## 🛠 Tools & Technologies

- **MySQL**
- SQL Aggregations & Joins
- Date Functions
- Subqueries & CTEs
- Statistical Functions

---

## 🧹 Data Cleaning & Preparation

- Identified missing values in critical columns  
- Replaced NULL values using `COALESCE()`  
- Standardized date formats using `STR_TO_DATE()`  
- Ensured data consistency for aggregations  

---

## 🔍 Key Analysis Performed

- Total record count and dataset validation  
- Time range analysis (min/max dates)  
- Monthly and yearly trend analysis  
- Country-wise aggregation of cases, deaths, and recoveries  
- Identification of peak and minimum values  
- Variance and standard deviation analysis  
- Ranking countries by confirmed, recovered, and death counts  

---

## 📈 Key Insights

### 🌍 Global Trends
- COVID-19 data spans **multiple waves** of the pandemic  
- Significant spikes observed during peak months across regions  

### 🇺🇸 Highest Impact
- **United States** recorded the highest number of confirmed cases overall  

### ⚰️ Lowest Death Counts
- Countries such as **Dominica, Kiribati, Marshall Islands, and Samoa** reported minimal deaths, likely due to smaller populations and early containment measures  

### 💊 Highest Recoveries
- Countries with the highest recoveries include:
  - **India**
  - **Brazil**
  - **United States**
  - **Turkey**
  - **Russia**

---

## 📊 SQL Query Snapshots

![Monthly Averages](https://github.com/user-attachments/assets/69534dec-32b7-49a8-bb16-cba951a5a77a)
![Yearly Maximums](https://github.com/user-attachments/assets/1d657952-5e9f-47bc-a33a-dcea7ec005a3)
![Country Rankings](https://github.com/user-attachments/assets/cdc316e7-786f-4058-909d-1abff3857157)

*(Full query list available in the project files)*

---

## 📌 Summary

- The dataset captures **critical phases** of the COVID-19 pandemic  
- Time-series analysis highlights major outbreak waves  
- Country-level analysis reveals stark regional differences  
- SQL proved effective for large-scale trend analysis and comparisons  

This project demonstrates how **SQL alone** can be used to extract meaningful insights from complex, real-world datasets.

---

## 🚀 Key Learnings

- Writing optimized SQL queries for large datasets  
- Using date functions for time-series analysis  
- Applying aggregations, rankings, and statistical measures  
- Thinking analytically without relying on visualization tools  

---

## 🧠 Skills Demonstrated

**MySQL | SQL Aggregations | Data Cleaning | Time-Series Analysis | CTEs | Business Analytics | Data Interpretation**

---
