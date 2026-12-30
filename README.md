# # 📊 RETAIL DATA ANALYTICS & AI DATA AGENT

<p align="center">
  <img src="https://img.shields.io/badge/DATABRICKS-Data%20Analytics-EA6B24?style=for-the-badge&logo=databricks&logoColor=white" />
  <img src="https://img.shields.io/badge/PYSPARK-Data%20Processing-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white" />
  <img src="https://img.shields.io/badge/DELTA%20LAKE-Data%20Storage-00A1E0?style=for-the-badge" />
  <img src="https://img.shields.io/badge/GITHUB-Documentation-181717?style=for-the-badge&logo=github" />
</p>

<p align="center">
  <b>Turning Retail Data Into Meaningful Business Insights</b>
  <br/>
  A practical data analytics project focused on data preparation, validation, business intelligence and AI-powered conversational analytics.
</p>

---

## 🚀 1. Project Overview

This project focuses on preparing and analysing retail business data using **Databricks, PySpark and Delta Lake**, with the ultimate objective of developing an AI-powered Databricks Data Agent.

The project brings together multiple retail datasets containing information about sales transactions, customers, products, stores, marketing campaigns, product costs and historical business reports.

The prepared data will provide a reliable foundation for a conversational Data Agent that allows business users to ask questions in natural language and obtain meaningful insights to support informed decision-making.

## 🎯 2. Project Objectives

- 🔍 Inspect and understand the available retail datasets.
- 🧹 Identify and investigate data quality issues.
- 🔗 Validate relationships between business datasets.
- ⚙️ Clean, transform and prepare analytical data.
- 📊 Create a combined retail sales dataset.
- 👥 Preserve historical customer membership information.
- 💾 Store prepared datasets as Delta tables.
- 🤖 Develop a Databricks Data Agent.
- 💡 Enable natural-language business analysis.

## 🛠️ 3. Technology Stack

| Technology | Application |
|---|---|
| 🧱 Databricks | Data processing and analytics environment |
| ⚡ PySpark | Data cleaning, transformation and preparation |
| 🗄️ SQL | Structured data management and querying |
| 💾 Delta Lake | Reliable analytical table storage |
| 🐍 Python | Data processing and workflow development |
| 🐙 GitHub | Source control and project documentation |
| 🤖 Databricks Genie Agent | Conversational analytics solution |

## 📂 4. Original Dataset Overview

The project uses nine original retail datasets.

| Dataset | Description |
|---|---|
| `dim_customer` | Customer details and historical membership tiers |
| `dim_date` | Calendar and financial date information |
| `dim_product` | Product information and categories |
| `fact_sales_line` | Individual retail sales transactions |
| `dim_stores` | Store information and locations |
| `fact_campaign_audience` | Campaign audience and customer groups |
| `legacy_report_figures` | Historical business report figures |
| `mkt_category_month` | Monthly marketing category sales |
| `product_cost_greg` | Product cost information |

## ⚙️ 5. Data Preparation Workflow

The project followed a structured data preparation process.

### Phase 1: Data Loading and Inspection
- Loaded the original datasets into Databricks.
- Reviewed table structures, columns and data types.
- Examined record counts and dataset relationships.

### Phase 2: Data Quality Assessment
- Checked for exact duplicate records.
- Investigated customer history and membership records.
- Validated customer, product, store and date relationships.
- Reviewed missing and unmatched information.

### Phase 3: Data Transformation
- Combined sales transactions with product information.
- Added store and date attributes.
- Connected customer membership information using historical date validity.
- Preserved sales records without linked customer information.

### Phase 4: Data Validation
- Compared original and combined sales record counts.
- Checked transaction counts.
- Compared financial totals before and after transformation.
- Confirmed that the joins did not multiply sales records.

### Phase 5: Delta Table Storage
- Saved the prepared analytical datasets in Databricks.
- Verified that all nine prepared tables were accessible.
- Confirmed row and column counts.

## 📊 6. Prepared Analytical Tables

All nine prepared analytical tables were successfully saved and verified in the Databricks schema:

`dataanalytics.default`

| Prepared Table | Records | Columns |
|---|---:|---:|
| `combined_sales` | 315,182 | 32 |
| `current_customers` | 6,240 | 10 |
| `prepared_products` | 798 | 7 |
| `prepared_stores` | 40 | 5 |
| `prepared_dates` | 547 | 12 |
| `prepared_campaigns` | 3,476 | 5 |
| `prepared_marketing` | 108 | 4 |
| `prepared_product_costs` | 621 | 5 |
| `prepared_legacy_reports` | 16 | 5 |

<p align="center">
  <img src="https://img.shields.io/badge/ANALYTICAL%20TABLES-9-success?style=for-the-badge" />
  <img src="https://img.shields.io/badge/SALES%20RECORDS-315%2C182-blue?style=for-the-badge" />
  <img src="https://img.shields.io/badge/DATA%20STORAGE-DELTA%20LAKE-orange?style=for-the-badge" />
</p>

## 🔎 7. Data Quality and Validation Results

The following checks were completed:

| Validation | Result |
|---|---|
| Exact duplicate records | None found in original datasets |
| Historical customer records | Preserved |
| Product relationships | Validated |
| Store relationships | Validated |
| Date relationships | Validated |
| Combined sales record count | 315,182 |
| Original sales record count | 315,182 |
| Prepared tables saved | 9 of 9 |
| Prepared tables verified | 9 of 9 |

**Important data handling decision:** Some sales transactions do not have a linked customer key. These records were retained rather than removed, ensuring that the combined dataset preserves the original sales information.

Historical customer membership tiers were also handled using their validity dates to ensure that transactions are associated with the appropriate customer tier at the time of the sale.

## 🤖 8. Databricks Data Agent

The central objective of this project is to develop a Databricks Data Agent using the prepared retail datasets.

The planned solution will allow business users to interact with the data using natural-language questions rather than needing to write SQL queries for every analysis.

### Planned Business Capabilities

| Business Area | Example Analysis |
|---|---|
| 💰 Sales Performance | Revenue, transaction volumes and sales trends |
| 👥 Customer Analytics | Customer membership and purchasing behaviour |
| 🛍️ Product Analytics | Product and category performance |
| 🏬 Store Analytics | Store comparisons and performance |
| 📢 Campaign Analytics | Campaign audience analysis |
| 📈 Marketing Analytics | Monthly category sales trends |
| 🧾 Cost Analytics | Product costs and profitability analysis |
| 📑 Historical Reporting | Comparisons with legacy business figures |

## 📁 9. Repository Structure

The repository is organised to keep the project files clear and easy to navigate.

```text
📁 Data Analytics Case Study - Data Agent
│
├── 📓 notebooks/
│   └── data_preparation.ipynb
│
├── 📄 README.md
│
└── 📁 images/
    └── project_screenshot.png
```

*The notebook and image filenames above are suggested names; use the actual names of the files you upload.*

## 🎓 10. Skills Demonstrated

This project demonstrates practical experience in:

- Data analytics and data preparation
- Python and PySpark
- Databricks development
- Data quality assessment
- Data transformation and integration
- Historical data management
- Data validation and reconciliation
- Delta Lake table management
- AI-powered conversational analytics

## 📌 11. Project Status

**Data preparation and validation have been completed. The Data Agent development and testing phase is the next stage.**

| Project Stage | Status |
|---|---|
| Dataset loading and inspection | Completed |
| Data quality assessment | Completed |
| Relationship validation | Completed |
| Sales data transformation | Completed |
| Supporting table preparation | Completed |
| Delta table storage | Completed |
| Table verification | Completed |
| Databricks Data Agent creation | Upcoming |
| Agent configuration and instructions | Upcoming |
| Business question testing | Upcoming |
| Final documentation | Upcoming |

## 🏁 12. Conclusion

This project establishes a structured foundation for retail data analytics and AI-powered business intelligence.

By using Databricks and PySpark, multiple retail datasets have been inspected, validated, transformed and prepared into nine analytical tables.

The next stage focuses on turning these prepared datasets into an intelligent conversational Data Agent that can make retail business information easier to access, understand and use.

---

<p align="center">
  <b>✨ FROM RAW DATA TO BUSINESS INTELLIGENCE ✨</b>
  <br/><br/>
  Built with ❤️ using Databricks | PySpark | Delta Lake
  <br/>
  <b>Data Analytics Case Study — Data Agent</b>
</p>
