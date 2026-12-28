# 📊 Executive Pitch Deck: Enterprise Sales & Profitability Intelligence
**How Discounts Cost $380,000 in Margin Across 25,000 Simulated Transactions**

> **Sample data:** a portfolio case study on simulated transactions. No real company is involved.

* **Lead Analyst:** Sourojit Kar  
* **Target Audience:** C-Suite Leadership, VP of Sales, Head of Business Operations  
* **Tech Stack:** Power BI, DAX, Star Schema Modeling, Power Query, PostgreSQL, Python  
* **Repository:** [github.com/Jeet908/automated-powerbi-sales-intelligence](https://github.com/Jeet908/automated-powerbi-sales-intelligence)

---

## 📑 Slide 1: Brief & Scope
- **Net Revenue Modeled:** $8,698,370 across 3 years (2022–2024).
- **Transaction Volume:** 25,000 simulated retail records, 500 accounts and 11 SKUs.
- **Geographic Footprint:** 6 territories (US-East, US-West, Central Europe, UK & Ireland, South Asia, East Asia).
- **Core Question:** Sales are flat, so what is moving profit margin?

---

## 📉 Slide 2: The Question — Flat Sales, Thinner Margin
- **Sales are flat:** Net revenue changed by **-2.4%** in 2023 and **+2.8%** in 2024.
- **Margin is below its potential:** The blended margin is **44.6%**. At full price it would be **47.0%**.
- **Discounting is common:** 10,035 of 25,000 orders (40%) carried a discount of 5% to 20%.
- **Totals hide it:** A blended margin does not show which discount levels do the damage.

---

## 🏗️ Slide 3: Enterprise Data Architecture (Star Schema)
To ensure sub-second query performance and eliminate circular dependency errors, the system was modeled into a strict **Star Schema**:

```mermaid
erDiagram
    DIM_DATE ||--o{ FACT_SALES : "DateKey -> OrderDateKey"
    DIM_CUSTOMER ||--o{ FACT_SALES : "CustomerKey -> CustomerKey"
    DIM_PRODUCT ||--o{ FACT_SALES : "ProductKey -> ProductKey"
    DIM_REGION ||--o{ FACT_SALES : "RegionKey -> RegionKey"
```

- **Fact_Sales:** 25,000 transactional rows with gross sales, net revenue, unit costs, and profit.
- **Dim_Date:** Custom 1,096-day calendar dimension with sequential sorting to prevent alphabetical month errors.
- **1-to-Many Cardinality:** Single-direction relationships ensuring optimal VertiPaq compression.

---

## 📈 Slide 4: Performance Overview & Key Metrics
- **Total Net Revenue:** $8,698,370
- **Total Profit:** $3,883,101
- **Blended Profit Margin:** 44.6%
- **Average Order Value (AOV):** $347.93
- **Time-Intelligence Takeaways:**
  - **No strong seasonality:** Each quarter brings in 24% to 26% of revenue.
  - **Stable margin:** 44.7% in 2022 and 2023, and 44.5% in 2024.

---

## 🔍 Slide 5: The Finding — Discounts Are the Leak
| Discount | Orders | Net Revenue | Profit Margin |
| :--- | ---: | ---: | ---: |
| None | 14,965 | $5,450,719 | **47.0%** |
| 5% | 3,763 | $1,270,153 | 44.2% |
| 10% | 3,016 | $978,991 | 41.3% |
| 15% | 1,973 | $617,267 | 37.2% |
| 20% | 1,283 | $381,240 | **33.3%** |

1. **Total cost:** Discounts gave away **$379,867** over three years.
2. **Concentration:** The 3,256 orders at 15% or 20% off (13% of orders) account for **$204,240** of it, or 54%.
3. **Most exposed product:** The 27" Smart Monitor has the lowest margin (**30.4%**) but brings in 22% of revenue.

---

## 🌍 Slide 6: Region & Customer Segment
- **Regions are even:** Margins run from **44.4% to 44.9%** across all six territories.
- **Segments are even too:**
  - **Consumer (270 accounts):** 53.4% of revenue, 44.7% margin.
  - **Corporate (153 accounts):** 31.3% of revenue, 44.6% margin, highest AOV ($353).
  - **Small Business (77 accounts):** 15.3% of revenue, 44.4% margin.
- **What it means:** Discount level and product mix explain margin here. Region and segment do not.

---

## 💡 Slide 7: Recommendations & Estimated Impact

| Recommendation | Action | Estimated Impact |
| :--- | :--- | :--- |
| **1. Cap discounts at 5%** | Require approval above 5%. | **About $198,000** over three years (about $66,000 a year) |
| **2. Or cap at 10%** | A softer version of the same rule. | **About $84,000** over three years |
| **3. Track margin by discount level** | Add the view to the monthly review. | Not estimated |

**Assumption:** sales volume stays the same after the cap. Options 1 and 2 are alternatives, so do not add them together.

---

## 🛠️ Slide 8: Technical Audit & Reproducibility
The entire business intelligence pipeline is version-controlled and reproducible:
- **Data:** Simulated by `generate_bi_data.py` with a fixed random seed.
- **DAX Master Dictionary:** Contains 11 measures (`CALCULATE`, `SAMEPERIODLASTYEAR`, `TOTALYTD`, `SWITCH`).
- **Live Code & Schemas:** [github.com/Jeet908/automated-powerbi-sales-intelligence](https://github.com/Jeet908/automated-powerbi-sales-intelligence)

---

### Author Contact:
**Sourojit Kar**  
*Aspiring Data Analyst | Open to 100% Remote Opportunities*  
- **Email:** [karsouro@gmail.com](mailto:karsouro@gmail.com)  
- **LinkedIn:** [linkedin.com/in/sourojitkar](https://linkedin.com/in/sourojitkar)  
- **GitHub:** [github.com/Jeet908](https://github.com/Jeet908)
