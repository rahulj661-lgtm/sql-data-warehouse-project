# Data Warehouse and Analytics Project

Welcome to the **Data Warehouse and Analytics Project** repository! 🚀  
This project demonstrates an end-to-end data warehousing and analytics solution, from ingesting raw ERP and CRM files into a structured warehouse to modeling analytical views for business insights.

---

## 🏗️ Data Architecture

The data architecture follows **Medallion Architecture** across **Bronze**, **Silver**, and **Gold** layers:

<img width="891" height="532" alt="Architecture drawio" src="https://github.com/user-attachments/assets/955c0f76-e22b-4f0b-9aa9-4d48ae1fda1f" />

* **Bronze Layer:** Stores raw data as-is from source systems, ingested from CSV files into SQL Server via automated `BULK INSERT` stored procedures.
* **Silver Layer:** Performs data cleansing, standardization, normalization, and quality checks to prepare reliable datasets.
* **Gold Layer:** Houses business-ready data modeled into a **Star Schema** (`dim_customers`, `dim_products`, `fact_sales`) for reporting and analytics.

---

## 📖 Project Overview

This project covers four core stages:
1. **Data Architecture:** Designing a modern SQL Server Data Warehouse using Medallion Architecture.
2. **ETL Pipelines:** Extracting, transforming, and loading batch CSV data from CRM and ERP systems.
3. **Data Modeling:** Building fact and dimension views optimized for analytical queries.
4. **Data Quality & Validation:** Running automated test scripts to verify data integrity across layers.

---

## 🚀 Project Requirements & Scope

* **Data Sources:** Consolidated sales, customer, and product data from two source systems (ERP and CRM) provided as CSV files.
* **Data Quality:** Identified and resolved missing values, duplicates, and formatting inconsistencies prior to Gold-layer modeling.
* **Integration:** Combined both sources into a single, query-friendly Star Schema model.
* **Analytics Focus:** Structured to support reporting across **Customer Behavior**, **Product Performance**, and **Sales Trends**.

---

## 📂 Repository Structure

```text
sql-data-warehouse-project/
│
├── datasets/                           # Raw ERP and CRM CSV datasets
├── docs/                               # Architecture diagrams, data catalog, and naming conventions
├── scripts/
│   ├── bronze/                         # DDL and stored procedures for raw data ingestion
│   ├── silver/                         # Data cleansing and transformation scripts
│   └── gold/                           # Star Schema analytical views (dimensions & facts)
├── tests/                              # Data quality and validation scripts
├── LICENSE                             # License information for the repository
└── README.md                           # Project overview and instructions
```
## 🛡️ License
This project is licensed under the MIT License. You are free to use, modify, and share this project with proper attribution.

## 👨‍💻 About Me
Hi! I'm Rahul Jaswal, transitioning from Mechanical Engineering into Data Analytics. Over time, I realized I enjoy digging into data, spotting patterns, and building clear analytical stories more than traditional mechanical workflows. Currently, I'm sharpening my skills in SQL, Python, and Tableau through hands-on projects and looking for Data Analyst opportunities where I can add practical value from day one.

Email: rahulj661@gmail.com
Kaggle: rahuljaswal02

