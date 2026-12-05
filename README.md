[olist_power_bi_dashboard_readme.md](https://github.com/user-attachments/files/35924440/olist_power_bi_dashboard_readme.md)
# Olist E-Commerce Sales & Delivery Analytics Dashboard (Power BI)

An end-to-end interactive Power BI dashboard analyzing over **96,000+ e-commerce orders** from the Brazilian Olist marketplace (2016–2018). This project explores sales performance, regional revenue distribution, top product categories, and the direct impact of logistics delays on customer satisfaction.

---

## Dashboard Preview

### 1. Sales Overview
![Sales Overview Dashboard](sales_overview.png)

### 2. Delivery & Reviews Analysis
![Delivery & Reviews Dashboard](delivery_reviews.png)

---

## Key Business Insights

* **Strong Revenue Growth & Seasonality:** Total GMV reached **$15.42M** across **96K orders** with an Average Order Value (AOV) of **$159.83**. Sales peaked sharply in **November 2017**, driven by Black Friday promotions.
* **Category Concentration:** `health_beauty` is the highest-grossing product category, followed closely by `watches_gifts` and `bed_bath_table`.
* **Regional Dominance:** São Paulo (**SP**) dominates marketplace revenue by a wide margin, followed by Rio de Janeiro (**RJ**) and Minas Gerais (**MG**).
* **Logistics Directly Drives Customer Satisfaction:** While the overall average review score is **4.16 / 5.0** (with an average delivery time of **12.09 days**), delivery delays severely hurt ratings—orders arriving **8+ days late** plummet to an average score of **1.7**.
* **Regional Delivery Bottlenecks:** The overall late delivery rate is **6.8%**, but northeastern states experience disproportionately higher delays—led by Sergipe (**SE**) at **15.2%**, more than double the national average.

---

## Data Model & Technical Architecture

The dashboard is built on a clean **Star Schema** data model:
* **Fact Tables:** `fact_orders`, `fact_order_items`
* **Dimension Tables:** `Dim_Date` (custom calendar table), `dim_products`, `dim_sellers`

### Data Cleaning & Transformation (Power Query)
* Standardized regional numeric and decimal locales (`en-US`) for pricing, freight, and review metrics.
* Parsed timestamps and created clean date keys to establish active one-to-many relationships with `Dim_Date`.
* Handled blank keys and data type mismatches to ensure referential integrity.

### Core DAX Measures
```dax
Total GMV = SUM(fact_orders[total_order_value])

Total Orders = COUNTROWS(fact_orders)

AOV = DIVIDE([Total GMV], [Total Orders])

Product Revenue = SUM(fact_order_items[price])

Avg Review Score = AVERAGE(fact_orders[review_score])

Avg Delivery Days = AVERAGE(fact_orders[delivery_days])

Late Delivery Rate = 
DIVIDE(
    CALCULATE([Total Orders], fact_orders[is_late] = "True"),
    [Total Orders]
)
```

---

## Tools & Skills Used
* **Power BI Desktop** (Data Modeling, Interactive Visualizations, Custom Formatting)
* **Power Query** (ETL, Locale Handling, Data Cleaning)
* **DAX** (`CALCULATE`, `DIVIDE`, `SUM`, `AVERAGE`, `COUNTROWS`)

---

## How to Use
1. Clone this repository or download the `Olist_Dashboard.pbix` file.
2. Open the file using **Power BI Desktop**.
3. Use the **Year Slicer** and cross-filtering visuals across both pages (`Sales Overview` and `Delivery & Reviews`) to explore the data interactively.
