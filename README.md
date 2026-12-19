# 🏛️ SQL Data Warehouse: End-to-End E-Commerce Project

Welcome to the **Data Warehouse and Analytics Project** repository.
This project demonstrates an end-to-end, production-oriented SQL Data Warehouse built using SQL Server and the Medallion Architecture (Bronze → Silver → Gold).

The system ingests raw transactional data, applies structured data cleansing and validation logic, and models the data into a dimensional Star Schema optimized for analytical workloads.
The resulting warehouse provides a trusted analytical foundation that can power downstream BI tools such as Tableau.

----

## 🎯 Project Overview

### 🛠️ Building the Data Warehouse (Data Engineering)
**Objective:** Develop a modern data warehouse using **SQL Server** to consolidate e-commerce transactional data, enabling analytical reporting and informed decision-making.

* **Data Sources:** CSV flat files
* **Data Quality:** Systematic cleansing, validation, and anomaly handling
* **Modeling:**  Dimensional modeling using a Star Schema
* **Architecture:** Medallion (Bronze → Silver → Gold)
* **Governance:** Clear separation between raw, refined, and business-ready data
* **Outcome:** A centralized analytical foundation for reporting and business intelligence

### 📊 Analytical Use Cases Enabled by the Warehouse
This project answers critical business questions such as:

- Revenue and order trend analysis
- Customer growth and repeat purchase behaviour
- Delivery performance and delay impact on reviews
- Product category performance and seasonality
- Customer lifetime value (LTV) and retention analysis

👉 All analytical metrics are derived from Gold-layer SQL tables and visualized through Tableau dashboards.

----

## ⚙️ ETL Pipeline Workflow

The data warehouse is populated through a structured SQL-based ETL pipeline that transforms raw transactional datasets into analytics-ready dimensional tables.

### Pipeline Flow

1. **Source Data Extraction**
   - Raw CSV datasets from the Olist marketplace are collected as the source system.
   - The datasets contain transactional data such as orders, customers, products, sellers, and reviews.

2. **Raw Data Ingestion**
   - Data is loaded into the Bronze layer using BULK INSERT.
   - Bronze tables retain source-level data using SQL Server table definitions.
   - The Bronze layer follows a full-refresh loading approach, truncating and reloading data during execution.

3. **Data Transformation & Validation**
   - Silver layer transformations perform data cleansing and standardization.
   - Business logic is applied to validate timestamps, normalize categorical values, and correct inconsistencies.
   - Data quality checks assess data consistency and integrity before analytical modeling.

4. **Dimensional Modeling**
   - Cleaned data is modeled into a Star Schema in the Gold layer.
   - Fact tables capture transactional events at the order-item level.
   - Dimension tables provide descriptive business attributes.

5. **Analytics Consumption**
   - Gold-layer tables serve as the trusted source for analytical queries and BI tools.
   - Tableau dashboards demonstrate how the warehouse supports business reporting and analysis.
----

## 🏗️ Data Architecture
This project implements the **Medallion Architecture**, progressing through Bronze, Silver, and Gold layers to ensure data reliability.

![Medallion Architecture](./assets/data_flow.png)

**🥉 Bronze Layer – Raw Ingestion**
 * CSV source data loaded using BULK INSERT
 * Tables retain source-level data before downstream transformations
 * Full-refresh batch ingestion approach
 * Transaction control and error handling
 * Initial data loading and validation checks

**🥈 Silver Layer – Data Standardization & Quality**
 * Data cleansing and encoding normalization
 * NULL handling and anomaly correction
 * Temporal validation of order and delivery timestamps
 * Standardization of categorical values
 * Business rule enforcement and derived attribute creation
 * Data quality checks for consistency and integrity

**🥇 Gold Layer – Dimensional Modeling**
 * Star Schema designed for analytical workloads
 * Surrogate key generation for primary dimensional entitie
 * Natural identifiers used for selected reference dimensions
 * Fact tables modeled at their respective business grains
 * Referential integrity enforced through dimensional relationships
 * Analytics-ready tables optimized for BI consumption

----

## 📐 Data Warehouse Schema

The Gold layer uses dimensional modeling to organize transactional measures and descriptive attributes for analytical workloads.

![Star Schema](./assets/star_schema.png)

----

## Fact Table Granularity

The Gold layer contains fact tables with different levels of granualarity:
 * **fact_sales:** One row per order item, capturing product price, freight value, delivery metrics, and order-related attributes.
 * **fact_reviews:** One row per order, with review scores aggregated at the order level and the latest review timestamps retained together.

 ----

# 🛒 Olist E-Commerce Analytics Hub

## 📊 Dataset Overview
* **Source:** [Olist E-Commerce Public Dataset (Kaggle)](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)
* **Context:** Real commercial data from **100,000 orders** (2016–2018) in Brazil.
* **Structure:** 9 interconnected tables forming a robust relational schema.

## 🌎 Business Context

Olist is a Brazilian e-commerce platform that enables small and medium-sized sellers to reach customers across Brazil. Olist acts as an intermediary between sellers and marketplaces, helping them manage sales, logistics, and customer experience.

---

## 📊 Analytics Consumption Layer (Tableau)

The Gold-layer dimensional model is consumed by a suite of interactive Tableau dashboards, offering a broad view of business performance — from executive KPIs to operational and customer-retention analysis.

Tableau is used to visualize the warehouse data, explore business trends, and demonstrate how the SQL Data Warehouse supports downstream BI applications.

🔗 **Tableau Public:** [View Dashboard](https://public.tableau.com/app/profile/hruday.madanu/viz/Olist_Brazil_Dashboard/Olist-BusinessOverviewDashboard)

![Olist - Business Overview Dashboard](./assets/Olist-Business_Overview_Dashboard.png)

----

## 💡 Example Business Insights Enabled by the Warehouse

**1. Customer Retention is a Key Business Challenge**
 * Approximately 96.95% of customers have only one recorded order in the dataset.
 * The average number of orders per customer is close to one, highlighting limited repeat-purchase activity during the observation period.
 * Category-specific loyalty programs, particularly for Health & Beauty and Bed Bath Table, could be explored to encourage repeat purchases.

**2. Delivery Delays Are Associated with Lower Review Scores**
 * Review scores decline from approximately 4.3 to 1.6 as delivery delays exceed 14 days.
 * This relationship highlights the importance of delivery performance in customer satisfaction.
 * Stricter delivery SLAs and monitoring of high-risk sellers and product categories could help improve customer experience.

**3. Cross-Selling Opportunities Can Increase Average Order Value**
 * Frequently purchased-together product patterns indicate potential bundling opportunities.
 * Product combinations in home and lifestyle categories could be explored for cross-selling and bundle pricing strategies.

**4. Geography-Driven Operations Strategy**
 * São Paulo, Rio de Janeiro, and Minas Gerais represent important regions for operational analysis.
 * Regional delivery delays can help identify areas requiring improved logistics planning and localized fulfillment strategies.

---

## 🛠️ Tech Stack & Tools
The following tools were leveraged to build this end-to-end analytical solution:

* **💾 SQL Server 2022**: Primary Database Engine used for the Data Warehouse (Bronze, Silver, and Gold layers).
* **📊 Tableau**: Data Visualization & Business Intelligence.
* **📐 Draw.io**: Used for designing the **Data Architecture** and **Star Schema** ERD.
* **📓 Notion**: Utilized for project management, technical documentation, and tracking data mapping requirements.

---

## 📌 Data Engineering Skills Demonstrated
* Data Warehouse Architecture (Medallion: Bronze / Silver / Gold)
* Dimensional Modeling (Star Schema)
* ETL / ELT Pipeline Development using SQL Server
* Data Quality Frameworks and Validation Logic
* Advanced SQL (Joins, CTEs, Window Functions)
* Query Optimization and Indexing
* Analytical Data Modeling for BI consumption

---

## 📂 Repository Structure
```text
SQL-Data-Warehouse/
│
├── assets/
│   ├── data_flow.png
│   ├── star_schema.png
│   └── Olist-Business_Overview_Dashboard.png
│
├── datasets/
│   └── Raw CSV datasets
│
├── documents/
│   └── Data Catalog and project documentation
│
├── scripts/
│   ├── bronze/
│   │   └── DDL and Bulk Load scripts
│   │
│   ├── silver/
│   │   └── DDL and transformation procedures
│   │
│   └── gold/
│       └── DDL, loading procedures, and indexing scripts
│
└── tests/
    └── Silver and Gold quality-check scripts

```
---

## 🚀 Project Setup and Execution

### Prerequisites

- Microsoft SQL Server 2022
- SQL Server Management Studio (SSMS)
- Access to the Olist E-Commerce Public Dataset

### 1. Download the Dataset

- Download the [Olist E-Commerce Public Dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) from Kaggle.
- Extract the CSV files.
- Place the nine CSV files inside the repository's `datasets` directory.

### 2. Configure CSV File Paths

Before running the Bronze ingestion script:

1. Open `scripts/bronze/bulk_insert_bronze.sql`.
2. Update the CSV file paths in the `BULK INSERT` statements to match your local `datasets` directory.
3. Ensure that the SQL Server service account has permission to read the CSV files.

> **Note:** The Bronze ingestion script currently uses explicitly configured local file paths. These paths must be updated when running the project on another machine.

### 3. Execute the ETL Pipeline

Run the SQL scripts in the following order:

1. **Database Initialization**
   - Create and initialize the Data Warehouse database.

2. **Bronze Layer**
   - Create Bronze tables.
   - Execute the Bulk Load script to ingest the CSV datasets.

3. **Silver Layer**
   - Create Silver tables.
   - Execute the Silver transformation stored procedure.

4. **Gold Layer**
   - Create Gold dimensions and fact tables.
   - Execute the Gold loading procedure to populate the analytical model.
   - Create the required indexes.

5. **Data Quality Validation**
   - Execute the Silver quality-check scripts.
   - Execute the Gold quality-check scripts.
   - Review the results to verify data consistency and integrity.

### ⚠️ Important Execution Notes

- The database initialization script drops and recreates the database. Executing it will permanently remove existing data in that database.
- The Bronze ingestion process uses a full-refresh approach. Re-executing the loading process replaces the existing Bronze data rather than maintaining historical ingestion snapshots.
- Update the local CSV paths before running the ingestion process on a different machine.
- Execute the pipeline in the specified order to maintain the required dependencies between layers.

---

## 👨‍💻 About Me
**Hruday Bhaskar Madanu** - *Data Engineer | Former Operations Professional*

I am an Aspiring Data Engineer focused on building scalable, production-grade data platforms using SQL, Databricks, Azure. My expertise lies in designing Medallion architectures, optimizing performance, and implementing robust orchestration patterns.

* **LinkedIn:** [linkedin.com/in/hruday-bhaskar-madanu](https://www.linkedin.com/in/hruday-bhaskar-madanu)

---

## ⚖️ License
This project is licensed under the **MIT License**.
