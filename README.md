# ShopSphere – E-Commerce Data Integration

\<p align="center">   \<strong>Unified E-Commerce Order and Customer Data Platform\</strong> \</p>

## Project Overview

ShopSphere is an E-Commerce Data Integration project developed as part of the HCL Hackathon. The project focuses on integrating customer, product, order, payment, and delivery datasets from multiple sources into a centralized MySQL database.

The integrated data is used for SQL-based business analysis, revenue analysis, data reconciliation, and reporting.

## Project Objectives

- Integrate data from multiple e-commerce sources.
- Build a centralized MySQL database.
- Automate CSV data ingestion using Python.
- Perform SQL-based business analysis.
- Analyse sales, revenue, customers, products, and payments.
- Identify missing records and data inconsistencies.
- Prepare analytical outputs for Power BI reporting.

## Technology Stack

| Technology      | Purpose                                  |
| --------------- | ---------------------------------------- |
| Python          | CSV data ingestion and automation        |
| MySQL           | Centralized database                     |
| SQL             | Business analysis and reconciliation     |
| mysql.connector | Python-MySQL connectivity                |
| CSV             | Input datasets                           |
| MySQL Workbench | Database management and query execution  |
| Git & GitHub    | Version control and collaboration        |
| Power BI        | Planned downstream dashboard development |

## Project Architecture

The project follows this workflow:

```text
Multiple E-Commerce Data Sources
              |
              v
       Prepared CSV Files
              |
              v
     Python Data Ingestion
       (mysql.connector)
              |
              v
       MySQL Database
    ShopSphere_Ecommerce_DB
              |
       +------+------+
       |             |
       v             v
  SQL Business   SQL Data
    Analysis    Reconciliation
       |             |
       +------+------+
              |
              v
     Reports and Outputs
              |
              v
       Power BI Dashboard
```

## Database Design

Database Name: `ShopSphere_Ecommerce_DB`

Six tables were created:

| Table       | Description                                          |
| ----------- | ---------------------------------------------------- |
| Customers   | Customer details and registration information        |
| Products    | Product names, categories, brands, prices, and stock |
| Orders      | Unified order information from different channels    |
| Order_Items | Product-level order details                          |
| Payments    | Payment transactions and statuses                    |
| Deliveries  | Courier and delivery information                     |

## Dataset Summary

A total of **315 records** were successfully imported into the database.

| Dataset     | Records |
| ----------- | ------: |
| Customers   |      25 |
| Products    |      12 |
| Orders      |      70 |
| Order_Items |      70 |
| Payments    |      69 |
| Deliveries  |      69 |
| **Total**   | **315** |

## Python Data Ingestion

Python scripts using `mysql.connector` were developed to load the prepared CSV files into their corresponding MySQL tables.

### Import Scripts

```text
import_customers.py
import_products.py
import_orders.py
import_order_items.py
import_payments.py
import_deliveries.py
```

Each script connects to MySQL, reads its corresponding CSV dataset, and inserts records into the target table.

## SQL Business Analysis

15 business analysis areas were covered:

1. Website vs Mobile Order Analysis
2. Total Order Revenue
3. Order Status Summary
4. Category-wise Sales Analysis
5. Top 10 Best-Selling Products
6. Top 10 Customers by Purchase Value
7. Daily Revenue Analysis
8. Monthly Revenue Analysis
9. Payment Method Summary
10. Cancelled Orders Analysis
11. Pending or Missing Delivery Analysis
12. Delivered vs Returned Orders
13. City-wise Customer and Sales Analysis
14. Low-Stock but High-Selling Products
15. Repeat-Customer Analysis

## SQL Reconciliation

Six reconciliation checks were performed across Orders, Payments, and Deliveries.

| No. | Reconciliation Check                                 |
| --- | ---------------------------------------------------- |
| 1   | Orders without payment records                       |
| 2   | Payments without matching orders                     |
| 3   | Order and payment amount mismatches                  |
| 4   | Cancelled orders with successful payments            |
| 5   | Paid orders missing delivery records                 |
| 6   | Delivered shipments associated with cancelled orders |

### Key Data Quality Findings

- 2 orders without payment records.
- 1 unmatched payment record.
- Multiple payment amount differences requiring investigation.
- Multiple cancelled orders associated with successful payments.
- 1 paid order missing a delivery record.
- Multiple order and delivery status conflicts.

These findings were documented for further source-system verification.

## Revenue Analysis

Verified monthly order revenue results:

| Month         | Orders |       Revenue |
| ------------- | -----: | ------------: |
| January 2026  |     16 |     ₹2,07,363 |
| February 2026 |     16 |     ₹1,35,065 |
| March 2026    |     16 |     ₹1,64,766 |
| April 2026    |      1 |        ₹5,998 |
| **Total**     | **49** | **₹5,13,192** |

*Note: Revenue represents order value from the Orders table, excluding cancelled and returned orders. It is not independently verified collected payment revenue.*

## Project Structure

```text
ShopSphere-Ecommerce-Data-Integration/
│
├── Data/
│   ├── cleaned_customers.csv
│   ├── cleaned_products.csv
│   ├── unified_orders.csv
│   ├── cleaned_order_items.csv
│   ├── cleaned_payments.csv
│   └── cleaned_deliveries.csv
│
├── sql/
│   ├── analytics/
│   │   └── 01_business_analysis.sql
│   │
│   └── reconciliation/
│       └── 02_reconciliation_checks.sql
│
├── src/
│   ├── import_customers.py
│   ├── import_products.py
│   ├── import_orders.py
│   ├── import_order_items.py
│   ├── import_payments.py
│   └── import_deliveries.py
│
├── reports/
│   ├── Business_Analysis_Report.docx
│   └── SQL_Reconciliation_Report.docx
│
├── ShopSphere_Database_Setup.sql
└── README.md
```

*Folder structure represents the suggested organization of project deliverables.*

## My Contribution

**Role: SQL & Reconciliation Engineer**

My responsibilities included:

- Creating the centralized MySQL database.
- Designing six database tables.
- Importing six CSV datasets using Python.
- Verifying 315 imported records.
- Developing 15 SQL business analysis queries.
- Performing six reconciliation checks.
- Investigating missing records and data inconsistencies.
- Preparing SQL scripts and documentation.
- Organizing outputs for downstream Power BI reporting.

## Challenges and Solutions

| Challenge                           | Solution                                            |
| ----------------------------------- | --------------------------------------------------- |
| MySQL Workbench CSV import issues   | Used Python with mysql.connector                    |
| Different CSV dataset structures    | Created separate import scripts                     |
| Dates stored as VARCHAR             | Used STR_TO_DATE() for date analysis                |
| Missing payment records             | Applied SQL reconciliation queries                  |
| Payment amount mismatches           | Compared orders with aggregated successful payments |
| Order and delivery status conflicts | Used SQL joins to identify inconsistent records     |

## Future Enhancements

- Implement verified foreign key relationships.
- Improve automated data quality validation.
- Convert date columns to DATE or DATETIME.
- Automate reconciliation reports.
- Integrate the database with Power BI.
- Develop interactive management dashboards.
- Implement scheduled data ingestion.

## Learning Outcomes

- Practical MySQL database design and management.
- Python-based database connectivity and CSV ingestion.
- Advanced SQL querying and aggregation.
- Business intelligence and revenue analysis.
- Data reconciliation and quality investigation.
- Collaborative development using Git and GitHub.

## Project Information

| Detail                  | Information                            |
| ----------------------- | -------------------------------------- |
| Project                 | ShopSphere E-Commerce Data Integration |
| Hackathon               | HCL Hackathon                          |
| Contributor             | Yedoti Premchand                       |
| Role                    | SQL & Reconciliation Engineer          |
| Database                | MySQL                                  |
| Records Integrated      | 315                                    |
| Business Analysis Areas | 15                                     |
| Reconciliation Checks   | 6                                      |

---

**Developed as part of the HCL Hackathon – Day 03 E-Commerce Data Integration Challenge.**
