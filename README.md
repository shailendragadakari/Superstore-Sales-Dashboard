# :bar_chart: Sales Performance Dashboard - Superstore Sales Analysis

> **Where is the business making money - and where is it silently losing it?**\
> This project uses Power BI, Power Query and DAX to find out.

---

## :card_index_dividers: Table of Contents
- [Project Overview](#project-overview)
- [Tools & Technologies](#tools--technologies)
- [Dataset](#dataset)
- [Project Structure](#project-structure)
- [Key Findings](#key-findings)
- [Visualizations](#visualizations)
- [Business Recommendations](#business-recommendations)
- [How to Reproduce](#how-to-reproduce)
- [Author](#author)

---

## :mag_right: Project Overview

A four-page interactive Power BI dashboard built on the Superstore Sales Dataset (2014-2017). This project demonstrates end-to-end business intelligence delivery: data cleaning in Power Query, star schema modelling, 35 DAX measures and actionable visual storytelling across executive, product, consumer and operational dimensions.

The analysis is structured across four dashboard pages:
1. Executive Summary - KPIs, trends, targets and geographic view.
2. Product Performance - Category, sub-category and discount impact analysis.
3. Customer & Regional Analysis - Segment, regional and customer-level profitability.
4. Shipping & Operations - Delivery performance, ship mode analysis and delay patterns.

---

## :wrench: Tools & Technologies

| Tool | Purpose |
|------|---------|
| Power BI Desktop | Dashboard development, DAX, data modelling |
| Power Query (M) | Data cleaning, type correction, calculated columns |
| DAX | 35 measures across KPIs, time intelligence, targets, shipping |
| Kaggle | Dataset source |
| Git / Github | Version control and project hosting |

---

## :clipboard: Dataset

**Superstore Sales Dataset**\
Source: [Kaggle](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final)

| Property | Value |
|----------|-------|
| Rows | 9,994 Orders |
| Columns | 21 Variables |
| Date Range | January 2014 - December 2017 |
| Geography | United States of America |
| Categories | Furniture, Office Supplies, Technology |

**Key Variables Used:** Order Date, Ship Date, Ship Mode, Customer Name, Segment, Region, State, Category, Sub-Category, Product Name, Sales, Quantity, Discount, Profit

> **Note:** This is a publicly available retail dataset commonly used for BI desmonstrations. While the data reflects realistic sales patterns, findings should be treated as analytical exercises rather than direct business intelligence for any real organisation.

---

## :pushpin: Project Structure

```
superstore-sales-dashboard/
|
├── dashboard/
│   └── SuperstoreSalesPerformanceDashboard.pbix
|
├── data/
│   └── superstore_sales.csv
|
├── screenshots/
│   ├── 01_executive_summary.png
│   ├── 02_product_performance.png
│   ├── 03_customer_and_regional_analysis.png
│   └── 05_shipping_and_operations.png
|
├── README.md
```

**Data Model - Star Schema:**

| Table | Type | Distribution |
|-------|------|--------------|
| Orders | Fact | All 9,994 order rows with measures |
| DateTable | Dimension | DAX CALENDAR table, marked as Date Table |
| Years | Dimension | DISTINCT year values for year slicer |
| SalesTargets | Dimension | Manually created quaterly targets 2014-2017 |

**Relationships:**
- 'Orders[Order Date]' -> 'DateTable[Date]'
- 'SalesTargets[Year]' -> 'Years[Year]'
- 'Years[Year] -> 'DateTable[Year]'

**DAX Measures - 35 Total in '_Measures' Table:**

*Core:* Total Sales, Total Profit, Total Orders, Total Quantity, Profit Margin %, Average Order Value, Average Discount %

*Time Intelligence:* Sales LY, YoY Sales Growth, YoY Sales Growth Text, Profit LY, YoY Profit Growth, Running Total Sales, MTD Sales, QTD Sales, YTD Sales

*Targets:* Sales Target, Sales vs Target, Sales vs Target %

*Profitability:* Profitable Orders, Loss Making Orders, Loss Making Orders %, High Discount Orders, Average Profit per Order

*Shipping:* Average Days to Ship, Late Shipments, Late Shipment %, On Time Shipments

*Customer:* Unique Customers, Average Sales per Customer

> **Technical Note:** Power BI KPI cards do not respect measure format strings for percentage values. All percentage measures on cards use 'FORMAT()' with a manually concatenated '%' symbol. Raw numeric versions are retained separately for use in charts and matrices where native formatting applies correctly. This is a known Power BI limitation and is documented here for reproducibility.

> **Technical Note:** 'Fixed Decimal Number' was used for 'Sales', 'Profit' and 'Profit Margin %' columns in Power Qeury instead of the default 'Decimal Number' type. This prevents floating point rounding errors in the financial aggregations.

> **Technical Note:** The 'SalesTargets' table was manually created inside Power BI with quaterly targets set slightly above actual performance for each year to simulate realistic stretch goals. It does not depends on any external file.

---

## :closed_book: Key Findings

### 1. :red_circle: Over One in Four Orders is Loss-Making
**18.72%** of all orders generate negative profit. This is not isolated to one category or region - it is a cross-cutting structural problem driven primarily by discount behaviour. With 9,994 orders in the dataset, this represents approximately 1,871 loss-making transactions.

---

### 2. :red_circle: Discounts Above 40% Consistently Destroy Margin

| Discount Range | Typical Outcome |
|----------------|-----------------|
| 0% - 20% | Profitable |
| 20% - 40% | Margin Compression, near break-even |
| 40%+ | Loss-making in nearly all cases |

The scatter analysis of Discount Rate vs Profit Margin at sub-category level confirms a clear negative correlation. **Tables** sub-category is the most extreme case - high average discount combined with negative overall margin. Discount rate is the single most controllable driver of profitability in this dataset.

---

### 3. :red_circle: Furniture Generates Revenue but Almost No Profit

| Category | Total Sales | Total Profit | Profit Margin |
|----------|-------------|--------------|---------------|
| Technology | $0.84M | $0.15M | 17.40% |
| Office Supplies | $0.72M | $0.12M | 17.04% |
| Furniture | $0.74 | $0.02 | 2.49% |

Furniture is the second-highest revenue category but contributes almost nothing to profit. **Tables** (-8.56%) and **Bookcases** (-3.02%) are loss-making sub-categories within Furniture. The category is being sustained by volume while quietly undermining overall profitability.

---

### 4. :red_circle: Technology is the Profit Engine - Led by Copiers

Five sub-categories stand out as high-margin performers:

| Sub-Category | Profit Margin |
|--------------|---------------|
| Copiers | 37.20% |
| Accessories | 25.05% |
| Envelopes | 42.27% |
| Labels | 44.42% |
| Paper | 43.39% |

**Copiers** alone deliver a 37.20% margin at $1.49M in sales - the highest-value sub-category in the dataset. Envelopes, Labels and Paper are high-margin but low-volume. The business should be maximising Copier and Accessories revenue while protecting their discount discipline.

---

### 5. :red_circle: West Leads but Texas is a Hidden Loss Centre

| Region | Total Sales | Total Profit |
|--------|-------------|--------------|
| West | $0.73M | $0.11M |
| East | $0.68M | $0.09 |
| Central | $0.50M | $0.04M |
| South | $0.39M | $0.05M |

**West** leads on both revenue and profit. However, at state level, **Texas** emerges as the most prominent loss-making state with a profit margin of -15.12% - high revenue but discount-driven negative margin. This is a geographic anomaly that warrents a targeted discount audit in the Texas territory.

### 6. :red_circle: 16.99% of Shipments are Late

| Metric | Value|
|--------|------|
| Average Days to Ship | 3.96 Days |
| Late Shipments | 1,698 Orders |
| Late Shipment % | 16.99% |
| On Time Shipments | 8,296 Orders |
| On Time Shipment % | 83.01% |

Approximately 1 in 6 deliveries misses the expected window. Late shipment rates are consistent across all four regions - West 18.14%, Central 17.00%, East 16.36%, South 15.80% - a variation of less than 3 percentage points. This suggest a **systemic carrier or process issue** rather than a regional one. **Standard Class** carries 59.72% of all orders and averages 5.0 days to ship - the slowest mode by a significant margin and the primary driver of the overall late shipment rate.

## :chart_with_upwards_trend: Visualizations

### Page 1 - Executive Summary
![Executive Summary](screenshots/01_executive_summary.png)

### Page 2 - Product Performance
![Product Performance](screenshots/02_product_performance.png)

### Page 3 - Customer & Regional Analysis
![Customer & Regional Analysis](screenshots/03_customer_and_regional_analysis.png)

### Page 4 - Shipping & Operations
![Shipping & Operations](screenshots/04_shipping_and_operations.png)

---

## :bulb: Business Recommendations

### Recommendation 1 - Introduce a Discount Cap Policy *(Priority: Critical)*
Discounts above 40% are loss-making in nearly every case. A company-wide cap of 20% on standard discounts, with manager approval required above that threshold, would directly reduce the 18.72% loss-making order rate. This single policy change would have the highest immediate impact on profitability of any recommendation in this analysis.

### Recommendation 2 - Review the Furniture Category Strategy *(Priority: Critical)*
Furniture generates 32% of total revenue but only 2.7% profit margin. Bookcases and Tavles are actively loss-making. The business should consider renegotiating supplier costs for these sub-categories, eliminating discount tiers above 20% on Furniture entirely, or repositioning the category as premium (lower volume, higher margin). Continuing at current discount levels means Furniture is subsidised by Technology and Office Supplies profit.

### Recommendation 3 - Prioritise Technology Investment *(Priority: High)*
Technology has the strongest margin profile across the three categories. Copiers at 37.20% and Accessories at 25.05% should receive increased marketing spend and sales incentive focus. Revenue growth in Technology directly compounds overall company profitability in a way that equivalent growth in Furniture does not.

### Recommendation 4 - Conduct a Texas Territory Discount Audit *(Priority: High)*
Texas is the most prominent loss-making state on the regional map despite being a major revenue contributor. A targeted audit of discount approvals in the Texas sales territory should be conducted before the next annual planning cycle. The geographic concentration of losses in one state suggests a local process or approval breakdown rather than a nationwide problem.

### Recommendation 5 - Investigate Systemic Shipping Delays *(Priority: Medium)*
16.99% late shipments affects 1,698 orders and is a material operational and customer satisfaction risk. Critically, the late shipment rate is nearly uniform across all four regions (18.14%-15.80%), which rules out a regional carrier problem and instead points towards a systemic issue - likely Standard Class SLA definitions, carrier contracts or order processing times. Standard Class carries 59.71% of all orders and averages 5.0 days to ship. A review of Standard Class carrier SLAs and internal order processing workflows should be the first intervention.

### Recommendation 6 - Review High-Revenue Low-Profit Customers *(Priority: Medium)*
The revenue vs profit scatter on Page 3 identifies a subset of customers generating high revenue but near-zero or negative profit. These customers are likely receiving excessive discounts to maintain their order volume. A customer profitability review, feeding into the next contract renewal or account management cycle, would convert these accounts from margin-negative to margin-neutral at minimum.

---

## :computer: How to Reproduce

### Pre-requisites
- Power BI Desktop (free download from [Microsoft](https://www.microsoft.com/en-us/power-platform/products/power-bi/desktop))
- The Superstore Sales CSV from kaggle (link in the Dataset section above)

### Steps

**1. Clone the Repository:**
```bash
git clone https://github.com/shailendragadakari/Superstore-Sales-Dashboard.git
cd sales-performance-dashboard
```

**2. Open the Dashboard:**
- Open 'SalesPerformanceDashboard.pbix' in Power BI Desktop

**3. Update the Data Source Path (if prompted):**
- Home -> Transform Data -> Data Source Settings
- Change Source -> point to 'data/superstore_sales.csv'
- Click OK -> Close

**4. Refresh the Data:**
- Home -> Refresh
- All four dashboard pages, measures and formatting will load automatically

**5. Verify the Model:**
```
Total Sales should equal to $2,297,200.86
Total Orders should equal to 9,994
Date Range: 4 January 2014 - 30 December 2017
```

> **Note:** The 'SalesTargets' table is embedded inside the '.pbix' file and does not require any external file. It will load automatically on refresh.

---

## :bust_in_silhouette: Author

**Shailendra Gadakari**\
B.E. Computer Science - BITS Pilani\
IBM Data Science Professional Certificate\
Microsoft Power BI Data Analyst Professional Certificate\

:email: shailendragdk2701@gmail.com\
:link: [LinkedIn](https://www.linkedin.com/in/shailendra-gadakari-b0a465332/)\
:octopus: [GitHub](https://github.com/shailendragadakari)\
:round_pushpin: Doha, Qatar
