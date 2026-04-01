# Credit Union ETL Pipeline with PySpark

## 📊 Project Overview

Production-grade ETL pipeline demonstrating real-world credit union data workflows. 
Processes 5M+ transactions with comprehensive data quality validation and creates 4 business-focused analytical reports.

**Key Achievement:** Processed 5M+ transactions, identified and resolved 8K+ data quality issues, created actionable business reports.

---

## 📌 About This Project

**Real Experience:** Built similar ETL pipelines at Lake Trust Credit Union using Alteryx and SQL Server with real customer/account data.

**This GitHub Project:** Portfolio demonstration of the same ETL skills using PySpark with **SYNTHETIC data** (real data is confidential per data governance policies).

**Same processes, different tools, simulated data for public display.**

---

## 🎯 Business Problem

Credit unions need to:
- Identify inactive customers (churn risk)
- Segment customers for targeted marketing
- Flag at-risk accounts (overdrafts, frozen accounts)
- Identify high-value customers for retention programs

---

## 🔄 Data Pipeline Architecture
```
Raw Data (CSV - 5.3M records)
    ↓
Data Cleaning & Validation (PySpark)
    ├─ Remove duplicates (5,000)
    ├─ Handle nulls (1.1M)
    ├─ Fix invalid dates (1,000)
    ├─ Remove orphaned records (2,000)
    ↓
Warehouse Table (Merged)
    ↓
Business Reports (4 Tables)
    ├─→ Inactive Customers (90+ days)
    ├─→ High-Value Customers (Premium)
    ├─→ At-Risk Accounts (Overdrafts)
    └─→ Customer Segmentation
```

---

## 📁 Deliverables

### Output Business Reports

1. **Inactive Customers Report** 
   - Purpose: Churn risk identification
   - Action: Re-engagement campaigns

2. **High-Value Customers Report**
   - Purpose: Retention & VIP targeting
   - Criteria: Balance > $100K + 50+ transactions

3. **At-Risk Accounts Report**
   - Purpose: Compliance & risk management
   - Criteria: Negative balance OR frozen status

4. **Customer Segmentation Report**
   - Premium: High income (>$150K) + High credit (>750)
   - Standard: Medium income (>$75K) + Good credit (>650)
   - Basic: All others

---

## 📊 Data Quality Handled

| Issue | Count | Action |
|-------|-------|--------|
| Duplicates | 5,000 | Removed |
| Null Values | 1.1M | Filled/Removed |
| Invalid Dates | 1,000 | Removed |
| Orphaned Records | 2,000 | Removed |
| Bad Account IDs | 1,552 | Removed |
| Negative Balances | 5,959 | Corrected |

---

## 🛠 Technologies & Skills

- **PySpark** - Data transformations, aggregations, joins
- **Python** - Data processing logic
- **SQL Concepts** - Filtering, grouping, window functions
- **Data Quality** - Validation, anomaly detection
- **ETL Design** - Pipeline architecture

---

## 💼 What This Demonstrates

✅ Can design and build scalable ETL pipelines  
✅ Handle real data quality challenges  
✅ Create business-focused analytical outputs  
✅ Process large datasets efficiently (5M+ records)  
✅ Translate business requirements to technical solutions  
✅ Understand data warehousing best practices  

---

## 📈 Real-World Applications

This pipeline mirrors actual workflows at:
- **Credit Unions** - Member analytics & risk management
- **Banking** - Customer segmentation & fraud detection
- **FinTech** - Risk assessment & customer intelligence
- **Insurance** - Policy holder analysis & segmentation

---

## 🚀 Scalability & Performance

- Processes 5M+ records in minutes
- Handles data quality at scale
- Creates production-ready output tables
- Designed for enterprise data warehouses

---

## 🔮 Next Steps (Production Enhancement)

- [ ] Connect to live Oracle/SQL Server database
- [ ] Implement Airflow orchestration for daily scheduling
- [ ] Add Power BI/Tableau dashboards
- [ ] Implement automated data quality monitoring
- [ ] Add machine learning for churn prediction

