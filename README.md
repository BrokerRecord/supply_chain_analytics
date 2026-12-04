# Supply Chain Analytics & Demand Forecasting

![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![statsmodels](https://img.shields.io/badge/statsmodels-4051B5?style=for-the-badge)

## 1. Project Overview

This project delivers an end-to-end data analytics solution for a **simulated** retail supply chain: data cleaning, SQL modelling and KPIs, demand forecasting in Python, interactive Power BI dashboards and a written operational report.

It reproduces the workflow of a data analyst who is asked to:

- clean and prepare raw supply chain data;
- engineer key performance indicators (KPIs) to monitor business health;
- analyse supplier and warehouse performance to identify risks;
- forecast demand for each product category;
- communicate findings to stakeholders through dashboards and an executive report.

> **About the data:** the dataset is synthetic. Totals are very evenly distributed across regions, brands and categories, so the project should be read as a **demonstration of method** rather than as real business findings.

## 2. Business Problem & Objectives

Retail supply chains face supplier delays, demand uncertainty and inventory risk, which lead to stockouts, excess stock and lost revenue. The objective is to build an analytics framework that answers:

- What is the overall financial and operational health of the supply chain?
- Which warehouses have the most records below their reorder level?
- Which suppliers underperform, and how much revenue is exposed to high-risk suppliers?
- Which product categories need the most replenishment?
- What is the projected demand per category for Q1 2026?

## 3. Dashboard Preview

- **Executive Overview:** total sales, profit margin, units sold, on-time delivery rate, revenue by brand and region, and a 3-month forecast.
  ![Executive Overview](powerBI/Dashboard_Screenshots/executive_overview.png)

- **Supplier Performance:** on-time delivery rate by supplier, lead time vs supplier rating, revenue exposed to high-risk suppliers.
  ![Supplier Performance](powerBI/Dashboard_Screenshots/supplier_performance.png)

- **Demand Forecasting:** historical demand vs Q1 2026 forecast, winning model per category, replenishment priority.
  ![Demand Forecasting](powerBI/Dashboard_Screenshots/forecast_2026_Q1.png)

## 4. Key Findings & Business Recommendations

### 4.1 Operational insights (SQL & Power BI)

- **Headline figures:** $50.0bn in sales, 500M units sold, an 18% weighted profit margin.
- **Supplier reliability:** the average **on-time delivery rate** is **49.97%**, a clear area for improvement. This figure is an on-time delivery rate: it should not be read as a full OTIF (On-Time, In-Full) measure unless the in-full condition is also checked.
- **Exposure to risk:** high-risk suppliers are defined as the top 10% by average supply-disruption risk score (averaged over all their orders). They represent **500 suppliers** and **$4.8bn** of revenue (9.6% of total sales), slightly below their 10% share: the risk is real but not concentrated on the largest suppliers.
- **Best performers:** the top suppliers by on-time delivery rate (e.g. `SUP4654` at 66.15%, `SUP2378` at 64.72%) can serve as benchmarks; suppliers at the bottom of the ranking should be reviewed first.
- **Inventory:** the SQL queries flag the share of records below their reorder level per warehouse, and the products whose stock is below safety stock.

### 4.2 Demand forecasting insights (Python)

- **Models compared:** Naive, Seasonal Naive, Holt's Linear Trend and Holt-Winters, evaluated with a **rolling-origin backtest over 10 origins** and checked on a final holdout period.
- **Best model per category (lowest backtest WAPE):**

  | Category | Selected model | Mean backtest WAPE | Holdout WAPE |
  |---|---|---|---|
  | Electronics | Holt trend | 2.88% | 3.10% |
  | Fashion | Holt trend | 2.54% | 2.41% |
  | Food | Holt trend | 2.70% | 3.98% |
  | Health | Seasonal naive | 2.39% | 2.40% |
  | Home | Seasonal naive | 2.70% | 3.11% |

  All selected models have a **mean backtest WAPE under 3%**. The holdout errors stay close (2.4% to 4.0%), which suggests the models generalise reasonably well.
- **Q1 2026 forecast:** about **41.5 million units** in total. Fashion comes slightly ahead (≈ 8.61M units), followed by Food (≈ 8.46M), Health (≈ 8.33M), Electronics (≈ 8.17M) and Home (≈ 7.93M).
- **Business action:** Fashion should be first in the replenishment plan for Q1 2026. The gap between categories is small, so replenishment should stay balanced and be updated as new data arrives.

## 5. Project Architecture & Workflow

```mermaid
graph TD
    A[Raw Data CSV] --> B{1. Data Cleaning & EDA}
    B --> C[Processed Data CSV]

    subgraph "Data Storage & Analysis"
        C --> D[2. SQL Database]
        D --> E[3. KPI & Supplier Queries]
    end

    subgraph "Forecasting"
        C --> F[4. Demand Forecasting Models]
        F --> G[5. Q1 2026 Forecast]
    end

    subgraph "Visualization & Reporting"
        E --> H[6. Power BI Dashboard]
        G --> H
        H --> I[7. Executive Report]
    end
```

## 6. Technical Stack & Methodology

- **Data cleaning & feature engineering (Python):** `pandas`, `numpy`. No duplicates or missing values were found. Engineered features include `Profit_Margin`, `OTIF_Flag`, `Inventory_Status` and `Delivery_Delay_Days`.
- **Data modelling & KPIs (MySQL):** a `supply_chain` view provides an analytics-ready layer. `02_kpi_queries.sql` and `03_supplier_perf.sql` compute the executive summary, records below reorder level, critical products, supplier rankings and a Pareto analysis of supplier revenue.
- **Demand forecasting (Python, `statsmodels`):** four models compared per category; selection based on the lowest mean WAPE (and MAE) across a rolling-origin backtest, then confirmed on a holdout period.
- **Visualisation (Power BI):** `Supply_Chain_Dashboard.pbix` with three pages: executive overview, supplier performance and demand forecast.
- **Reporting:** a written operational report in `reports/Operational_Report.pdf`.

## 7. How to Use This Repository

1. **Clone the repository:**

    ```bash
    git clone https://github.com/BrokerRecord/supply_chain_analytics.git
    cd supply_chain_analytics
    ```

2. **Set up the environment:**

    ```bash
    python -m venv .venv
    source .venv/bin/activate  # On Windows: .venv\Scripts\activate
    pip install -r requirements.txt
    pip install statsmodels
    ```

3. **Run the notebooks:**
    - `notebooks/01_data_cleaning.ipynb` to process the raw data;
    - `notebooks/02_demand_forecasting.ipynb` to evaluate the models and generate the forecasts.

4. **Set up the database:** run the scripts in `sql/` on a MySQL instance, after updating the CSV path in `01_create_tables.sql`.

5. **Open the dashboard:** open `powerBI/Supply_Chain_Dashboard.pbix` in Power BI Desktop and refresh the data connections.

## 8. Folder Structure

```
supply_chain_analytics/
├── data/
│   ├── raw/          # Original dataset (CSV)
│   └── processed/    # Cleaned, feature-engineered data
├── sql/
│   ├── 01_create_tables.sql
│   ├── 02_kpi_queries.sql
│   └── 03_supplier_perf.sql
├── notebooks/
│   ├── 01_data_cleaning.ipynb
│   └── 02_demand_forecasting.ipynb
├── powerBI/
│   ├── Supply_Chain_Dashboard.pbix
│   └── Dashboard_Screenshots/
├── reports/          # Operational report, backtest results, figures
└── README.md
```

## 9. Limitations & Future Work

- **Synthetic data:** the evenly distributed totals limit the business conclusions; the same pipeline could be applied to real data.
- **On-time vs OTIF:** the dashboards report an on-time delivery rate; a full OTIF measure would also check that orders are delivered in full.
- **Forecast granularity:** forecasts are made per category; SKU-level forecasting would be needed for operational decisions. External factors (promotions, holidays) could improve accuracy.
- **Dashboard:** forecast confidence intervals and inventory optimisation recommendations could be added.
- **History:** the dataset covers 3 years; a longer history would give more robust seasonal estimates.

---

## Author

**Awa MBAYE**
- LinkedIn: [Awa Mbaye](https://www.linkedin.com/in/awa-mbaye-4930a328b/)
- GitHub: [@BrokerRecord](https://github.com/BrokerRecord)
