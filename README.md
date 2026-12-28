# 📊 Enterprise Sales & Executive Profitability Intelligence System (Power BI)

[![Power BI](https://img.shields.io/badge/Power%20BI-Desktop-yellow?logo=powerbi)](https://powerbi.microsoft.com/)
[![DAX](https://img.shields.io/badge/DAX-Time%20Intelligence-blue)](#)
[![Star Schema](https://img.shields.io/badge/Data%20Modeling-Star%20Schema-green)](#)
[![Executive Pitch Deck](https://img.shields.io/badge/Executive%20Pitch%20Deck-8%20Slides-orange?logo=google-slides)](presentation/Executive_Pitch_Deck.md)

An enterprise-scale Power BI business intelligence system modeling 25,000+ multi-regional retail transactions to monitor net revenue, profit margins, and Year-over-Year (YoY) velocity without manual reporting overhead.

> **Sample data:** this is a portfolio project. All transactions, customers and results are simulated by `generate_bi_data.py`; no real company is involved.

---

## 🎯 Executive Case Study & Pitch Deck

> 💡 **Review the Full Business Case & Strategy:**
> - 📄 **[Read the 8-Slide Executive Pitch Deck (Markdown)](presentation/Executive_Pitch_Deck.md)**
> - 🖨️ **[Printable Corporate Pitch Deck (HTML / PDF)](presentation/Executive_Pitch_Deck.html)** *(Open in Chrome/Edge &rarr; Print to PDF)*

### The Business Discovery in 60 Seconds:
- **The Question:** In a simulated retailer with $8.70M in net revenue over 2022-2024, sales are flat (-2.4% in 2023, +2.8% in 2024). Where does margin go?
- **The Solution:** A Power BI star schema linking 25,000 transactions across 6 territories, with 11 DAX measures including time intelligence.
- **The Finding:** Discounts cost **$380K** over three years and cut profit margin from **47.0% to 44.6%**. Orders at 20% off earned 33.3%.
- **The Recommendation:** Capping discounts at 5% would have kept about **$198K** over the three years, assuming the same sales volume.

---

## 🏗️ Data Architecture & Star Schema

```mermaid
erDiagram
    DIM_DATE ||--o{ FACT_SALES : "DateKey -> OrderDateKey"
    DIM_CUSTOMER ||--o{ FACT_SALES : "CustomerKey -> CustomerKey"
    DIM_PRODUCT ||--o{ FACT_SALES : "ProductKey -> ProductKey"
    DIM_REGION ||--o{ FACT_SALES : "RegionKey -> RegionKey"

    FACT_SALES {
        int SalesKey PK
        date OrderDate
        int OrderDateKey FK
        int CustomerKey FK
        int ProductKey FK
        int RegionKey FK
        int Quantity
        decimal UnitPrice
        decimal UnitCost
        decimal Discount
        decimal Revenue
        decimal TotalCost
        decimal Profit
    }
```

---

## 📐 Key DAX Measures Implemented

| Measure Name | DAX Expression | Business Insight |
| :--- | :--- | :--- |
| **Total Revenue** | `SUM(Fact_Sales[Revenue])` | Aggregates gross net sales |
| **Total Profit** | `[Total Revenue] - [Total Cost]` | Realized gross margin |
| **Profit Margin %** | `DIVIDE([Total Profit], [Total Revenue], 0)` | Protected zero-division margin percentage |
| **Revenue LY** | `CALCULATE([Total Revenue], SAMEPERIODLASTYEAR(Dim_Date[FullDate]))` | Historical prior-year baseline comparison |
| **YoY Revenue Growth %** | `DIVIDE([Total Revenue] - [Revenue LY], [Revenue LY], 0)` | Growth rate tracking sales velocity |
| **YoY Status Flag** | `SWITCH(TRUE(), Growth >= 0.10, "🟢", Growth >= 0, "🟡", "🔴")` | Dynamic executive KPI indicator badge |

---

## 🚀 How to Run & Inspect Locally
1. Clone this repository:
   ```bash
   git clone https://github.com/Jeet908/automated-powerbi-sales-intelligence.git
   ```
2. Open `pbix/Enterprise_Sales_Intelligence.pbix` in **Power BI Desktop** (no Microsoft organizational login required).
3. Review the presentation: Open `presentation/Executive_Pitch_Deck.html` in your browser.

---

## 👤 Author
**Sourojit Kar**  
- [GitHub Profile](https://github.com/Jeet908)
- [LinkedIn Profile](https://linkedin.com/in/sourojitkar)
