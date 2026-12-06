
<div align="center">

# E-Commerce Revenue & Customer Intelligence

### End-to-End Data Analytics & Business Intelligence

*Transforming Raw Transactional Data into Actionable Business Insights*

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-2563EB?style=for-the-badge)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-172B4D?style=for-the-badge)

[Power BI Dashboard](dashboards/Ecommerce_Revenue_Profit_Intelligence.pbix) • [SQL Analytics](sql/) • [Python Pipeline](src/)

</div>

---

## 01. Project Overview

An end-to-end e-commerce analytics project designed to evaluate revenue performance, analyze customer purchasing behavior, identify high-value customer segments, and support data-driven business decisions.

The project integrates Python-based data processing, PostgreSQL database management, advanced SQL analytics, and interactive Power BI dashboards to transform raw transactional data into meaningful business intelligence.

### Business Objectives

- Monitor overall sales performance and revenue trends.
- Identify top-performing products and geographical markets.
- Analyze customer purchasing patterns and engagement.
- Segment customers using Recency, Frequency, and Monetary (RFM) analysis.
- Identify high-value customers and potential retention opportunities.
- Develop interactive dashboards for business decision-making.

---

## 02. Key Performance Indicators

### Revenue Intelligence

| Metric | Value |
|---|---:|
| Total Revenue | 20.48M |
| Total Orders | Approximately 40K |
| Total Units Sold | Approximately 11M |
| Average Order Value | 510.92 |

### Customer Intelligence

| Metric | Value |
|---|---:|
| Total Customers | 5,878 |
| Customer Segments | 6 |
| Champions Percentage | 25.09% |
| Champions Customers | 1,475 |
| Champions Revenue | Approximately 12M |

> Values reflect the current dashboard outputs. Abbreviated values are rounded for presentation. Currency and KPI calculations require final source-level validation.

---

## 03. Interactive Power BI Dashboards

### Dashboard 1 — Revenue Intelligence

**Executive Sales Performance Dashboard**

![Revenue Overview Dashboard](images/revenue_dashboard.png)

The Revenue Intelligence dashboard provides an executive-level overview of e-commerce sales performance.

**Key Features**

- Total revenue, orders, units sold, and average order value.
- Monthly revenue trend analysis.
- Top 10 countries by revenue.
- Top 10 transaction descriptions by revenue.
- Interactive visual exploration.
- Consistent KPI presentation and business-focused visualization.

**Business Applications**

- Monitor sales performance over time.
- Identify seasonal revenue patterns.
- Evaluate geographical market performance.
- Identify high-revenue transaction categories.

---

### Dashboard 2 — Customer Intelligence

**Customer Segmentation & RFM Analysis**

![Customer Segmentation Dashboard](images/customer_dashboard.png)

The Customer Intelligence dashboard analyzes customer behavior and revenue contribution through RFM-based segmentation.

**Key Features**

- Total customer count.
- Champions customer percentage.
- Number of customer segments.
- Customer distribution across RFM segments.
- Average customer monetary value by segment.
- Revenue contribution by customer segment.
- Interactive customer segment filtering.

**Business Applications**

- Identify high-value and loyal customers.
- Understand customer purchasing behavior.
- Support targeted marketing campaigns.
- Identify customer retention and reactivation opportunities.

[Download Power BI Dashboard (.pbix)](dashboards/Ecommerce_Revenue_Profit_Intelligence.pbix)

---

## 04. Technical Architecture

The project follows a structured analytics workflow, separating data preparation, storage, analysis, and visualization.

```mermaid
flowchart TD
    A[Raw E-Commerce Transaction Data] --> B[Python and Pandas]
    B --> C[Data Cleaning and Transformation]
    C --> D[PostgreSQL Database]
    D --> E[SQL Business Analytics]
    D --> F[Customer RFM Analysis]
    E --> G[Power BI and DAX]
    F --> G
    G --> H[Revenue Intelligence Dashboard]
    G --> I[Customer Intelligence Dashboard]
    H --> J[Business Insights]
    I --> J
```

### Technology Stack

| Technology | Application |
|---|---|
| Python | Data processing and automation |
| Pandas | Data cleaning and transformation |
| PostgreSQL | Relational data storage |
| SQL | Business analytics and aggregations |
| Power BI | Interactive dashboards and reporting |
| DAX | KPI calculations and analytical measures |
| Git & GitHub | Version control and documentation |

---

## 05. Data Processing & Analytics

### 5.1 Data Preparation

Python and Pandas are used to prepare transactional data for downstream analysis.

The data preparation workflow includes:

- Data inspection and exploratory analysis.
- Identification of missing and invalid values.
- Duplicate transaction handling.
- Cancellation analysis.
- Data type standardization.
- Transaction-level revenue calculations.
- Preparation of analytical datasets.

### 5.2 Database Management

PostgreSQL serves as the relational database layer for storing and analyzing processed transactional and customer-level data.

The database supports:

- Structured transaction storage.
- Customer-level analytical datasets.
- Revenue aggregations.
- Product and geographical analysis.
- Customer purchasing behavior analysis.
- Integration with Power BI.

### 5.3 SQL Business Analytics

SQL queries are organized into dedicated scripts for revenue analysis, customer analysis, and advanced analytics.

| Analysis Area | Business Purpose |
|---|---|
| Revenue Analysis | Evaluate overall sales performance |
| Monthly Sales | Identify trends and seasonal patterns |
| Product Analysis | Identify high-revenue items and descriptions |
| Country Analysis | Evaluate geographical market performance |
| Customer Analysis | Understand purchasing behavior |
| RFM Segmentation | Identify customer value and engagement |
| Advanced Analytics | Explore additional business performance patterns |

### 5.4 Power BI & DAX

Power BI provides the visualization and reporting layer, supported by analytical measures for business KPIs.

Key measures include:

- Total Revenue
- Total Orders
- Units Sold
- Average Order Value
- Total Customers
- Total Segments
- Champions Percentage
- Average Customer Monetary Value
- RFM Customer Revenue

---

## 06. Customer Segmentation — RFM Analysis

RFM analysis is a customer segmentation technique used to evaluate customer purchasing behavior across three dimensions.

| Dimension | Description |
|---|---|
| Recency (R) | How recently a customer made a purchase |
| Frequency (F) | How frequently a customer makes purchases |
| Monetary (M) | How much a customer spends |

Customers are categorized into six distinct segments based on their purchasing behavior and RFM scores.

### Customer Segment Distribution

| Customer Segment | Customers | Business Interpretation |
|---|---:|---|
| Potential Loyalists | 1,841 | Customers with potential for stronger engagement |
| Hibernating | 1,526 | Customers with relatively low recent engagement |
| Champions | 1,475 | High-value and highly engaged customers |
| Loyal Customers | 787 | Customers demonstrating consistent purchasing behavior |
| New Customers | 160 | Recently acquired customers |
| At Risk | 89 | Customers requiring targeted retention attention |
| **Total** | **5,878** | |

### Revenue Contribution by Segment

| Customer Segment | Approximate Revenue |
|---|---:|
| Champions | 12.0M |
| Loyal Customers | 2.5M |
| Potential Loyalists | 1.7M |
| Hibernating | 0.7M |
| At Risk | 0.3M |
| New Customers | 0.3M |

---

## 07. Key Business Insights & Recommendations

### Revenue Performance

- The United Kingdom represents the dominant geographical market by revenue.
- Monthly revenue trends demonstrate recurring peaks toward the end of the year, suggesting potential seasonal purchasing patterns.
- Revenue is concentrated across a subset of high-performing transaction descriptions.
- International markets provide opportunities for further geographical performance analysis.

### Customer Intelligence

- Champions represent approximately 25% of the customer base and contribute approximately 12M in customer-segment revenue.
- Potential Loyalists form the largest customer segment, presenting opportunities for loyalty development.
- Hibernating customers represent a substantial customer group that could benefit from reactivation campaigns.
- At Risk customers may require targeted retention initiatives.
- Champions demonstrate the highest average monetary value among the identified customer segments.

### Recommended Business Actions

| Customer Segment | Recommended Strategy |
|---|---|
| Champions | Premium rewards and exclusive loyalty benefits |
| Loyal Customers | Personalized offers and cross-selling campaigns |
| Potential Loyalists | Loyalty incentives and repeat-purchase campaigns |
| New Customers | Welcome offers and onboarding campaigns |
| At Risk | Personalized retention and win-back offers |
| Hibernating | Targeted reactivation campaigns |

These recommendations represent potential business actions derived from the dashboard findings rather than measured campaign outcomes.

---

## 08. Repository Structure

```text
ecommerce-revenue-profit-intelligence/
│
├── dashboards/
│   └── Ecommerce_Revenue_Profit_Intelligence.pbix
│
├── data/
│   ├── raw/
│   └── processed/
│
├── images/
│   ├── revenue_dashboard.png
│   └── customer_dashboard.png
│
├── notebooks/
├── reports/
│
├── sql/
│   ├── schema.sql
│   ├── revenue_analysis.sql
│   ├── customer_analysis.sql
│   └── advanced_analytics.sql
│
├── src/
│   ├── inspect_data.py
│   ├── data_cleaning.py
│   ├── db_connection.py
│   ├── import_data.py
│   ├── kpi_analysis.py
│   └── rfm_segmentation.py
│
├── tests/
├── .gitignore
├── requirements.txt
└── README.md
```

The structure represents the local project organization. Empty directories and excluded datasets may not appear in the public repository.

---

## 09. Getting Started

### Prerequisites

- Python 3
- PostgreSQL
- Power BI Desktop
- Git
- Visual Studio Code or another code editor

### Clone the Repository

```bash
git clone https://github.com/SanjivaniChavan/ecommerce-revenue-profit-intelligence.git
cd ecommerce-revenue-profit-intelligence
```

### Create a Virtual Environment

```bash
python -m venv .venv
```

Activate the virtual environment on Windows:

```powershell
.\.venv\Scripts\Activate.ps1
```

For macOS or Linux:

```bash
source .venv/bin/activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Configure the Environment

1. Prepare the source e-commerce transaction dataset.
2. Configure PostgreSQL and database connection settings.
3. Review the Python scripts for dataset paths and processing requirements.
4. Create the required database tables using the SQL schema.
5. Execute the data processing and analytical workflows.
6. Open the Power BI dashboard in Power BI Desktop.
7. Update the data-source connection before refreshing the report.

**Data Availability:** Raw and processed datasets are excluded from the public repository. Reproducing the analysis requires the appropriate source dataset and database configuration.

---

## 10. Project Highlights

- End-to-end data analytics workflow.
- Python-based data cleaning and transformation.
- PostgreSQL relational database integration.
- SQL-driven business intelligence and analytical reporting.
- Customer segmentation using RFM methodology.
- DAX-based business KPI calculations.
- Two interactive Power BI dashboards.
- Revenue, product, market, and customer-level analytics.
- Business-focused insights and actionable recommendations.
- Structured project documentation and Git version control.

---

## 11. Project Status & Future Roadmap

### Completed Milestones

- [x] Data cleaning and preprocessing using Python and Pandas.
- [x] PostgreSQL database integration and data modeling.
- [x] SQL-based revenue and customer analytics.
- [x] DAX-based business KPI development.
- [x] RFM-based customer segmentation.
- [x] Interactive Revenue Intelligence Dashboard.
- [x] Interactive Customer Intelligence Dashboard.
- [x] Dashboard screenshots and project documentation.
- [x] GitHub repository publication and version control.

### Future Roadmap

- Advanced KPI validation and automated data-quality testing.
- Reproducible sample dataset for independent analysis.
- Profitability and margin analysis with reliable cost data.
- Predictive customer churn and lifetime value modeling.
- Automated data refresh and reporting workflows.

---

**Project Status:** Completed — Core Implementation

The project demonstrates an end-to-end data analytics
workflow, transforming raw e-commerce transactions into
actionable business insights through Python, SQL,
PostgreSQL, Power BI, and DAX.

## 12. Author

Sanjivani Chavan

Software Engineer | Artificial Intelligence & Data Science

Experienced in backend development, data analytics, business intelligence, and AI-driven solutions, with a focus on building scalable applications and transforming complex data into actionable business insights.

[![GitHub](https://img.shields.io/badge/GitHub-SanjivaniChavan-181717?style=for-the-badge&logo=github)](https://github.com/SanjivaniChavan)

---

<div align="center">

### From Data to Insights. From Insights to Decisions.

*An end-to-end analytics portfolio project demonstrating technical implementation, analytical thinking, and business intelligence.*

If you find this project useful, consider giving the repository a star.

</div>
