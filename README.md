# Retail Sales Performance Analysis (Python + Power BI)

---

## Project Overview

This project presents a complete end-to-end data analytics workflow applied to a retail sales dataset.

It covers data cleaning and exploratory data analysis using Python, followed by the development of an interactive, KPI-driven dashboard in Power BI. The goal is to analyze sales performance, profitability, payment behavior, and seasonality trends to derive actionable business insights.

---

## Tools & Technologies

- Python (pandas, matplotlib, seaborn,numpy)
- Jupyter Notebook (via VS Code)
- Power BI Desktop (Interactive Dashboard, DAX Measures)
- CSV — data storage & exchange format

---

## Project Structure

```text
├── sales_dashboard.csv          # Original retail sales dataset
├── sales_eda.ipynb              # Python exploratory data analysis notebook
├── sales_cleaned.csv            # Cleaned dataset exported for Power BI
├── sales_dashboard.pbix         # Power BI dashboard
├── images/                      # Dashboard screenshots & demos
└── README.md                    # Project documentation
```

---

## Data Source

The dataset is a retail sales transactional dataset containing order-level records, including:

- Order dates
- Product categories
- Payment modes
- Customer names
- States
- Revenue
- Profit

---

## Dataset Highlights
- Total Transactions: 1,194
- Categories: 3 (Furniture, Electronics, Office Supplies)
- Time Span: 61 months (2020–2025, with partial first and last years)
- Total Revenue: $6,182,639
- Total Profit: $1,610,697
- Overall Profit Margin: 26%

---

## Data Cleaning Steps
- Checked for null values (none found)
- Checked for duplicate records (none found)
- Verified data types across numeric, categorical and date columns
- Converted Order Date to datetime and extracted Year and Month
- Checked for negative profit entries (none found)
- Inspected outliers with boxplots (no extreme values requiring removal)
- Treated each row as an independent transaction, since Order ID is not unique per customer
- Exported the cleaned dataset with to_csv() for Power BI

---

## Exploratory Data Analysis (EDA)

- Analyzed categorical distributions across Category, Sub-Category, and Payment Mode
- Investigated negative profit transactions
- Built boxplots for revenue and profit outlier detection
- Calculated transaction-level profit margin
- Generated a correlation heatmap for numeric variables
- Conducted state-level revenue and profit analysis
- Built a Category × Payment Mode crosstab
- Aggregated data before visualization to avoid noisy row-level charts

---

## Dashboard

### Power BI Dashboard

An interactive dashboard featuring dynamic filtering and custom DAX measures.

---

## Features

- KPI Cards:
  - Total Orders
  - Top Sub-Category
  - Profit Margin %
  - Top Payment Mode
- Total Sales & Total Profit cards with YoY growth indicators
- Monthly Revenue Trend (Line Chart)
- Revenue by Category (Bar Chart)
- Payment Mode Distribution (Donut Chart)
- Top State by Revenue (Map)
- Top Sub-Category by Profit (Table)
- Year Slicer for dynamic filtering
- Overview and Insights/Recommendations pages

---

## Dashboard Preview

### Overview

![Overview](images/sales_overview.png)

### Insights & Recommendations

![Insights](images/insights&recommendations.png)

### Dashboard Demo

![Dashboard Demo](images/sales_dashboard_gif.gif)

---

## Key Insights
- Revenue is evenly split across categories (about $2.0–2.1M each).
- Profit margin is 26% overall and stable by category (25–27%); Phones are the main exception at 22.6%.
- New York leads revenue ($1.13M); Florida leads profit ($309K) with the highest margin (28.3%).
- Debit Card, Credit Card and UPI are almost tied in usage.
- Revenue peaks in October and December and dips in September and November.
- 37% of customers purchased more than once.

---

## Recommendations
1. Review Phones pricing and costs (22.6% margin vs 26% average, about $17K potential profit).
2. Run Black Friday and Cyber Monday campaigns to lift November, and keep October and December promotions.
3. Build loyalty programs to convert the 63% of one-time buyers.
4. Investigate low margins in Ohio and Illinois.
---

## Notes

1. The dataset does not include a continuous date table by default. Year-over-Year (YoY) measures were created using manual DAX calculations alongside a dedicated Date dimension table with `SAMEPERIODLASTYEAR()`.
2. Customers are identified by name, and the dataset appears synthetic: Order ID is not unique per customer

---

## Data Pipeline

```text
Raw Sales CSV
      │
      ▼
Data Cleaning & EDA (Python)
      │
      ▼
Cleaned CSV Export
      │
      ▼
Power BI Dashboard
```

---

## Author

**Hajar**

**Python | Power BI | Data Analytics**
