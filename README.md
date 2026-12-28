
<div align="center">

# 🍓 E-Commerce Sales Funnel Analysis

*From Page View to Purchase — turning raw event data into actionable growth insights with PostgreSQL, Google Sheets & Looker Studio.*

<p>
  <img src="https://img.shields.io/badge/PostgreSQL-Analysis-D7C4F3?style=for-the-badge&logo=postgresql&logoColor=4A3F55" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Google_Sheets-Data_Staging-B8EBD0?style=for-the-badge&logo=googlesheets&logoColor=4A3F55" alt="Google Sheets" />
  <img src="https://img.shields.io/badge/Looker_Studio-Interactive_Dashboard-F7B2CC?style=for-the-badge&logo=looker&logoColor=4A3F55" alt="Looker Studio" />
  <img src="https://img.shields.io/badge/Visitors-5%2C000-B5D8FA?style=for-the-badge" alt="Visitors" />
  <img src="https://img.shields.io/badge/Conversion-16.52%25-FFE2A8?style=for-the-badge" alt="Conversion" />
</p>

<p>
  <a href="https://lookerstudio.google.com/reporting/15f93cb3-831e-4421-878b-ae1414df0bf8/page/HZ6FG">
    <img src="https://img.shields.io/badge/%E2%9C%A8_Open_Live_Dashboard-Looker_Studio-F7B2CC?style=for-the-badge" alt="Live Dashboard" />
  </a>
</p>

</div>

---

## Dashboard Preview

<p align="center">
  <img src="dashboard_preview.png" alt="E-Commerce Sales Funnel Looker Studio Dashboard" width="100%" />
</p>

> Interactive pastel dashboard built in Looker Studio featuring KPI scorecards, funnel drop-off bar visualization, dual-axis channel performance combo chart, heatmap summary table, channel efficiency matrix, and cross-filtering by traffic source.

---

## Funnel Flow Overview

```mermaid
flowchart LR
    A["Page View<br/>5,000 users"] --> B["Add to Cart<br/>~1.6K users"]
    B --> C["Checkout Start<br/>~1.1K users"]
    C --> D["Payment Info<br/>899 users"]
    D --> E["Purchase<br/>826 users"]

    style A fill:#D7C4F3,stroke:#B89EE3,color:#4A3F55
    style B fill:#B5D8FA,stroke:#8EC1F2,color:#4A3F55
    style C fill:#B8EBD0,stroke:#8ED8B2,color:#4A3F55
    style D fill:#FFE2A8,stroke:#F2C775,color:#4A3F55
    style E fill:#F7B2CC,stroke:#E88BAE,color:#4A3F55
```

*(Note: `Add to Cart` and `Checkout Start` display Looker Studio compact labels from `funnel_long`; sum of channel-level carts in `03_source` is `1,553`.)*

---

## Executive KPI Snapshot

| Metric | Value | Note |
| :--- | :---: | :--- |
| **Total Visitors** | **5,000** | Unique users entering at Page View |
| **Total Purchases** | **826** | Completed orders |
| **Overall Conversion Rate** | **16.52%** | Visitors who completed a purchase |
| **Total Revenue** | **$87,975.11** | Gross revenue (~$17.60 revenue per visitor) |
| **Average Order Value (AOV)** | **$106.51** | Average spend per completed order |
| **Avg. Journey Time** | **13.47 min** | Average time from first view to purchase |
| **Payment → Purchase Rate** | **91.88%** | 826 out of 899 users completed payment |

---

## Channel Performance Breakdown

| Traffic Source | Views | Traffic Share | Carts | Purchases | Order Share | Cart Rate (%) | Conv. Rate (%) | Cart → Buy (%) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`organic`** | 2,038 | 40.8% | 669 | 343 | 41.5% | 32.83% | 16.83% | 51.27% |
| **`paid_ads`** | 968 | 19.4% | 358 | 204 | 24.7% | 36.98% | 21.07% | **56.98%** |
| **`email`** | 522 | 10.4% | 326 | 177 | 21.4% | **62.45%** | **33.91%** | 54.29% |
| **`social`** | 1,472 | 29.4% | 200 | 102 | 12.3% | 13.59% | 6.93% | 51.00% |
| **Total (summed)** | **5,000** | **100%** | **1,553** | **826** | **100%** | **31.06%** | **16.52%** | **53.19%** |

---

## Key Takeaways & Recommendations

1. **Fix the Early Bottleneck (`Page View → Add to Cart`):** The steepest drop occurs right after landing (~68.9% drop based on channel-level cart counts), whereas checkout and payment flow smoothly (**91.88%** conversion from `Payment Info` to `Purchase`). Focus UX experiments on product page clarity, trust signals, and CTA placement.
2. **Double Down on High-Intent Channels:** **`email`** converts nearly **4.9×** better than **`social`** (**33.91%** vs **6.93%**) with a **62.45%** cart rate — growing email capture and lifecycle campaigns offers high ROI. **`organic`** remains the primary volume engine (**343** orders, **41.5%** share), while **`paid_ads`** excels at closing carts (**56.98%**).
3. **Optimize `social` Top-of-Funnel, Not Checkout:** Once **`social`** visitors add an item to cart, they buy at **51.00%** — virtually identical to **`organic`** (**51.27%**). The bottleneck is low view-to-cart intent (**13.59%**). Improving audience targeting and ad-to-landing-page alignment to match `organic`'s **16.83%** conversion rate could add roughly **~146 orders** (~**$15.5K** in revenue at the same **$106.51** AOV).

---

## Data Pipeline & Datasets

Data outputs from PostgreSQL funnel queries are staged as separate tabs inside Google Sheets (`funnel_data`) and connected cleanly to Looker Studio:

* `funnel_long` — Long-format funnel stages (`stage_names`, `stage_order`, `users`) for sequential charting
* `01_funnel` — Aggregated user counts per funnel stage
* `02_conversion` — Stage-to-stage and overall conversion rates
* `03_source` — Views, carts, purchases, and conversion metrics segmented by `traffic_source`
* `04_time` — Time-to-conversion metrics (including average total journey duration)
* `05_revenue` — Executive KPIs: total visitors, buyers, total revenue, revenue per visitor, and AOV

---

## Author

**Lutvi Abdullah**
* GitHub: [@lutviabdullah](https://github.com/lutviabdullah)
* Repository: [lutviabdullah/SQL](https://github.com/lutviabdullah/SQL)
