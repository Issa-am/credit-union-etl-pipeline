# Credit Union ETL Pipeline with PySpark

## 📊 Project Overview
This project demonstrates a **production-grade ETL (Extract, Transform, Load) pipeline** using PySpark, simulating real-world credit union data workflows similar to those used at Lake Trust Credit Union.

**Key Achievement:** Processed 5M+ transactions and created 4 business-focused analytical reports.

---

## 🎯 Business Problem
Credit unions need to:
- Identify inactive customers (risk of churn)
- Segment customers for targeted marketing
- Flag at-risk accounts (overdrafts, frozen)
- Identify high-value customers for retention

---

## 🔄 Data Pipeline Architecture
```
Raw Data (CSV)
    ↓
Data Cleaning (PySpark)
    ├─ Remove duplicates
    ├─ Handle nulls
    ├─ Fix invalid dates
    ├─ Remove orphaned records
    ↓
Warehouse Table (Merged)
    ↓
Business Reports (4 Tables)
    ├─→ Inactive Customers Report
    ├─→ High-Value Customers Report
    ├─→ At-Risk Accounts Report
    └─→ Customer Segmentation Report
```

---

## 📁 Files Included

### Input Data (Raw - Messy)
- `customers_raw.csv` - 300K customer records
- `accounts_raw.csv` - 300K account records
- `transactions_raw.csv` - 5M+ transaction records (with quality issues)

### Output Data (Cleaned - Ready for Analysis)
- `inactive_customers_report/` - Customers inactive 90+ days
- `high_value_customers_report/` - High balance + frequent activity
- `at_risk_accounts_report/` - Overdrafts & frozen accounts
- `customer_segmentation_report/` - Customer tiers (Premium/Standard/Basic)

---

## 🛠 Technologies Used
- **PySpark** - Distributed data processing
- **Python** - Data transformation logic
- **Google Colab** - Cloud-based environment

---

## 📊 Data Quality Issues Handled

| Issue | Count | Resolution |
|-------|-------|-----------|
| Duplicate Transactions | 5,000 | Removed with `.dropDuplicates()` |
| Null Merchant Values | 1.1M | Filled with "Unknown" |
| Invalid Dates (before 2010) | 1,000 | Removed |
| Orphaned Transactions | 2,000 | Removed (invalid AccountID) |
| Null CustomerID in Accounts | 1,552 | Removed |
| Extreme Negative Balance | 5,959 | Corrected to 0 |

---

## 🎯 Business Reports Summary

### 1. Inactive Customers (90+ days)
**Purpose:** Identify at-risk customers for re-engagement campaigns
- Count: Customers inactive for 90+ days
- Action: Target with promotional offers

### 2. High-Value Customers
**Purpose:** Identify profitable customers for VIP programs
- Criteria: Balance > $100K + 50+ transactions
- Action: Premium service offerings

### 3. At-Risk Accounts
**Purpose:** Flag problematic accounts for compliance review
- Criteria: Negative balance OR frozen status
- Action: Immediate account review

### 4. Customer Segmentation
**Purpose:** Segment customers for targeted strategies
- Premium: High income (>$150K) + High credit (>750)
- Standard: Medium income (>$75K) + Good credit (>650)
- Basic: All others

---

## 💡 Key Skills Demonstrated

✅ **ETL Pipeline Design** - How to structure data flows  
✅ **Data Quality** - Handling duplicates, nulls, mismatches  
✅ **PySpark** - Filtering, grouping, aggregations, joins  
✅ **Business Analytics** - Creating reports for decision-making  
✅ **Scalability** - Handling millions of records efficiently  

---

## 🚀 How to Run

1. Open Google Colab
2. Run notebook cells in order
3. Download CSV reports
4. Analyze in Power BI or Tableau

---

## 📈 Real-World Applications

This pipeline mirrors actual workflows at:
- **Lake Trust Credit Union** - Member analytics
- **Banking institutions** - Risk management
- **FinTech companies** - Customer intelligence
- **Insurance firms** - Policy holder segmentation

---

## 🔮 Future Enhancements

- [ ] Connect to live SQL Server databases
- [ ] Add Airflow orchestration for scheduling
- [ ] Build Power BI dashboards
- [ ] Implement data quality monitoring
- [ ] Add machine learning for churn prediction

---

## 👨‍💼 Skills for Resume

*Built ETL pipeline processing 5M+ financial transactions using PySpark. Designed business-focused reports (customer segmentation, risk detection, retention analysis) similar to production systems at Lake Trust Credit Union.*

---