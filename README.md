<div align="center">

# 🍓 E-Commerce Sales Funnel Analysis

**From Page View to Purchase · PostgreSQL × Looker Studio**

<p>
  <a href="https://github.com/lutviabdullah/SQL">
    <img src="https://img.shields.io/badge/Repo-lutviabdullah%2FSQL-FADADD?style=for-the-badge&logo=github&logoColor=433A4D" alt="GitHub SQL"/>
  </a>
  <img src="https://img.shields.io/badge/PostgreSQL-E6E0F8?style=for-the-badge&logo=postgresql&logoColor=433A4D" alt="PostgreSQL"/>
  <img src="https://img.shields.io/badge/Looker_Studio-FCEEF5?style=for-the-badge&logo=looker&logoColor=433A4D" alt="Looker Studio"/>
  <a href="https://lutviabdullah.github.io">
    <img src="https://img.shields.io/badge/Portfolio-D4ECFC?style=for-the-badge&logo=githubpages&logoColor=433A4D" alt="Portfolio"/>
  </a>
</p>

<img src="https://img.shields.io/badge/Visitors-5%2C000-FADADD?style=flat-square&labelColor=433A4D" alt="Visitors"/>
<img src="https://img.shields.io/badge/Conv._Rate-16.52%25-F7C6D9?style=flat-square&labelColor=433A4D" alt="Conversion Rate"/>
<img src="https://img.shields.io/badge/Revenue-%2488.0K-E57373?style=flat-square&labelColor=433A4D" alt="Revenue"/>
<img src="https://img.shields.io/badge/AOV-%24107-E6E0F8?style=flat-square&labelColor=433A4D" alt="AOV"/>

</div>

---

## 🌸 Dashboard Preview

<p align="center">
  <img src="./dashboard-preview.jpeg" alt="E-Commerce Sales Funnel Dashboard Preview" width="95%" />
</p>

> *Interactive pastel-pink dashboard built in Looker Studio using aggregated funnel outputs from PostgreSQL.*

---

## 🎀 Key Metrics Overview

| Metric | Value | Description |
| :--- | :---: | :--- |
| **Total Visitors** | `5,000` | Unique users at *Page View* stage |
| **Conversion Rate** | `16.52%` | Overall *View → Purchase* conversion |
| **Total Revenue** | `$88.0K` | Revenue generated across `826` purchases |
| **AOV** | `$107` | Average Order Value |
| **Avg. Journey** | `13.47` | Average time/journey metric to conversion |

---

## 🍓 Key Takeaways

1. **Funnel Bottleneck:** The biggest drop occurs at **View → Cart (~69%)**, while **Payment → Purchase** stays strong (**91.88%**).
2. **Channel Performance:**
   * **`email`** converts best (**33.91%** conversion rate).
   * **`organic`** leads volume (**343 orders** from **2,038 views**).
   * **`paid_ads`** closes carts best (**56.98%** cart-to-purchase).
3. **Growth Opportunity:** **`social`** (**6.93%** overall conversion) is not failing at checkout (**51.00% cart → buy**) — prioritize improving its **View → Cart (13.59%)** hook and landing page first.

---

## 📊 Channel Breakdown

| Traffic Source | Views | Carts | Purchases |
| :--- | :---: | :---: | :---: |
| **`organic`** | `2,038` | `669` | `343` |
| **`social`** | `1,472` | `200` | `102` |
| **`paid_ads`** | `968` | `358` | `204` |
| **`email`** | `522` | `326` | `177` |

---

## 🔄 Analysis Pipeline

```mermaid
flowchart LR
    A["📂 Raw Events<br/>user_events.csv"] --> B["🐘 SQL Queries<br/>e-commerce_funnel_analysis.sql"]
    B --> C["📄 Aggregated CSVs<br/>01 – 05 Funnel Exports"]
    C --> D["🌷 Dashboard<br/>Looker Studio Pastel Theme"]

    classDef blush fill:#FCEEF5,stroke:#F7C6D9,stroke-width:1.5px,color:#433A4D
    classDef lavender fill:#E6E0F8,stroke:#B8A8E8,stroke-width:1.5px,color:#433A4D
    classDef pink fill:#FADADD,stroke:#E57373,stroke-width:1.5px,color:#433A4D
    classDef mint fill:#C9F2E3,stroke:#76C7AC,stroke-width:1.5px,color:#433A4D

    class A blush
    class B lavender
    class C mint
    class D pink
```

---

## 🗂️ Repository Structure

```text
SQL/
├── e-commerce_funnel_analysis.sql                      # Main PostgreSQL funnel queries
├── user_events.csv                                     # Raw e-commerce event dataset
├── 01_funnel_unique_user.csv                           # Unique users per funnel stage
├── 02_conversion_rate.csv                              # Stage-to-stage conversion rates
├── 03_source_funnel.csv                                # Funnel performance by traffic source
├── 04_time_to_convrsion.csv                            # Time-to-conversion metrics
├── 05_revenue_metrics.csv                              # Revenue & AOV summary
├── Funnel E-Commerce Analysis - 05_Revenue_Metrics.csv # Exported revenue sheet
├── dashboard-preview.jpeg                              # Pastel pink dashboard preview
└── README.md                                           # Project documentation 🍓
```

---

## 🚀 How to Reproduce

1. Load `user_events.csv` into a PostgreSQL table named **`user_events`**.
2. Open and run `e-commerce_funnel_analysis.sql` in pgAdmin (or any SQL client).
3. Export each query result (`01` through `05`) as CSV.
4. Connect the CSVs to Looker Studio to recreate the dashboard shown in `dashboard-preview.jpeg`.

---

<div align="center">

<sub>Made with 🍓 & pastel pink vibes by <b><a href="https://github.com/lutviabdullah">Lutvi Abdullah</a></b></sub>

</div>
