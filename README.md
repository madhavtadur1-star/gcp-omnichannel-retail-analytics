# Omnichannel Retail — Automated GCP Data Pipeline & Executive Customer 360

An end-to-end, fully scheduled cloud ELT pipeline and executive BI solution built on **Google Cloud Platform (GCS, Storage Transfer Service, BigQuery Data Transfer Service, Dataform, BigQuery, and Looker Studio)**.

![Executive Customer 360 Dashboard](dashboard.png)

## Architecture & Automated Orchestration

```text
[Raw CSV Drops: GCS /incoming]
       │
       ├──► Domino 1: Storage Transfer Service (Daily Scheduled) ──► Archives to GCS /processed
       │
       ▼
Domino 2: BigQuery Data Transfer Service (Scheduled)
       ├──► retail_dw.customers_master (MIRROR snapshot)
       └──► retail_dw.raw_orders (APPEND incremental load)
       │
       ▼
Domino 3: Dataform Scheduled Workflow (SQLX + Assertions)
       ├──► retail_dw.stg_orders (Deduplicated, Partitioned by order_date, Clustered by city/category)
       ├──► Data Quality Assertions (uniqueKey & nonNull checks)
       └──► retail_dw.mart_customer_360 (LTV, AOV, Rank & Churn Risk Segmentation)
       │
       ▼
[Looker Studio Live Executive Dashboard]
```

## Key Data Engineering & Analytics Highlights
* **Automated Ingestion & Archiving:** Configured chained daily schedules across **Storage Transfer Service** (`incoming/` → `processed/`) and **BigQuery Data Transfer Service** (`MIRROR` for dimension snapshots, `APPEND` for transactional batches).
* **Data Quality & Standardization (`stg_orders.sqlx`):**
  * Deduplicated records using `QUALIFY ROW_NUMBER()`.
  * Standardized mixed date formats (`YYYY-MM-DD` and `DD/MM/YYYY`), normalized city aliases (`Blr`, `bengaluru`, `BENGALURU` → `Bengaluru`), imputed missing cities, and filtered invalid negative test amounts.
  * Configured BigQuery **Date Partitioning** (`order_date`) and **Multi-Column Clustering** (`city`, `category`) with automated Dataform `uniqueKey` and `nonNull` assertions.
* **Customer 360 & Retention Modeling (`mart_customer_360.sqlx`):**
  * Calculated customer Lifetime Value (LTV), Average Order Value (AOV), `RANK()` leaderboard position, and recency-based churn segmentation (`Active VIP`, `Medium Risk`, `High Churn Risk`).
* **Executive BI (`Looker Studio`):** Built a live-connected executive dashboard with cross-filtering slicers (`Home City`, `Loyalty Tier`, `Retention Segment`), KPI scorecards (`₹3.19M` delivered revenue across `57` orders), channel attribution, and a ranked customer leaderboard.

## Repository Structure
```text
├── dataform/
│   ├── workflow_settings.yaml
│   └── definitions/
│       ├── stg_orders.sqlx
│       └── mart_customer_360.sqlx
├── dashboard.png
└── README.md
```
![Executive Customer 360 Dashboard](./dashboard.png.png)
![Dataform Lineage Graph](./dataform_lineage.png.png)

