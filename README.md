# 📊 Executive Sales & Profitability Dashboard — Excel & Power Pivot

![alt text](/Images/Dashboard.png)

> A fully interactive, professional-grade business intelligence dashboard built entirely in **Microsoft Excel** using **Power Query**, **Power Pivot**, **DAX measures**, **Pivot Tables**, **Pivot Charts**, and **Slicers** — no external BI tools required.

---

## 📌 Table of Contents

- [Project Overview](#project-overview)
- [Tools & Skills Used](#tools--skills-used)
- [Dataset](#dataset)
- [Project Screenshots](#project-screenshots)
- [Phase 1 — Data Import & Cleaning with Power Query](#phase-1--data-import--cleaning-with-power-query)
- [Phase 2 — Data Modeling with Power Pivot](#phase-2--data-modeling-with-power-pivot)
- [Phase 3 — DAX Measures](#phase-3--dax-measures)
- [Phase 4 — Time Intelligence](#phase-4--time-intelligence)
- [Phase 5 — Pivot Tables](#phase-5--pivot-tables)
- [Phase 6 — Dashboard Design](#phase-6--dashboard-design)
- [Key Insights](#key-insights)
- [Challenges & How I Solved Them](#challenges--how-i-solved-them)
- [How to Use This File](#how-to-use-this-file)
- [Author](#author)

---

## Project Overview

This project demonstrates end-to-end business intelligence development in Microsoft Excel. Starting from a raw transactional dataset of **9,994 sales records**, I built a fully interactive **Executive Sales & Profitability Dashboard** that enables stakeholders to:

- Monitor revenue, profit, and margin trends over time
- Compare performance year-over-year (YoY) and month-over-month (MoM)
- Identify top-performing products, regions, and customer segments
- Filter all visuals dynamically using slicers for Ship Mode, Category, Segment, Sub-Category, and Region

---

## Tools & Skills Used

| Tool / Skill | Purpose |
|---|---|
| **Power Query** | Data import, cleaning, and transformation |
| **Power Pivot** | Data modeling and relationship management |
| **DAX (Data Analysis Expressions)** | Calculated measures and KPIs |
| **Pivot Tables** | Data aggregation and summarization |
| **Pivot Charts** | Interactive data visualizations |
| **Slicers** | Dashboard interactivity and filtering |
| **Conditional Formatting** | Visual cues for positive/negative values |
| **Excel Shapes & Text Boxes** | KPI card design |
| **Sparklines** | Mini trend charts inside KPI cards |

---

## Dataset

**Source:** Sample — Superstore (commonly used BI training dataset)
**Records:** 9,994 sales transactions
**Date Range:** January 2014 — December 2017

### Key Fields:
| Field | Description |
|---|---|
| Order ID | Unique transaction identifier |
| Order Date | Date of purchase |
| Ship Date | Date of shipment |
| Customer ID | Unique customer identifier |
| Segment | Consumer, Corporate, Home Office |
| Region | East, West, Central, South |
| Category | Furniture, Office Supplies, Technology |
| Sub-Category | 17 product sub-categories |
| Sales | Revenue per line item |
| Quantity | Units sold |
| Discount | Discount applied |
| Profit | Profit per line item |

---

## Project Screenshots

### 1. Raw Data
![alt text](/Images/Raw%20Data.png)

> The raw transactional dataset loaded in Excel containing 9,994 rows across 21 columns including Order ID, Order Date, Ship Date, Customer information, Region, Product hierarchy, Sales, Quantity, Discount, and Profit. This is the foundation of the entire project. Notable observations include multiple rows per order (each representing a line item), date columns requiring proper formatting, and financial columns (Sales, Profit, Discount) requiring decimal number data types. The dataset spans January 2014 through December 2017 across four US regions.

---

### 2. Power Pivot Data Model & DAX Measures
![alt text](/Images/PowerPivot(Data%20&%20Measures).png)

> The Power Pivot window showing the Sample-Superstore data table alongside all calculated DAX measures visible in the calculation area at the bottom. Key measures visible include: Total Revenue, Revenue PY, Revenue PM, YoY Growth, MoM Growth, Profit Margin, Returning Customers, Retention Rate, Total Customers, Total Orders, Average Order Value, and all their respective YoY variants. The data model includes a separate Date table linked to the main data table via the Order Date field, enabling all time intelligence functions. This relational model is what powers every KPI and chart on the dashboard.

---

### 3. Pivot Table — Revenue by Year-Month
![alt text](/Images/Pivot%20Revenue%20Year-Month.png)

> A pivot table showing Total Revenue broken down by Year-Month (e.g. 2014-01, 2014-02 through 2017-12), producing 48 monthly data points. This pivot table is the data source for the Revenue Trend line chart on the dashboard. The Year-Month column was created in Power Query using a custom column formula combining year and month into a sortable text format. This ensures the trend chart displays chronologically rather than alphabetically.

---

### 4. Pivot Table — Revenue MoM (Month-over-Month)
![alt text](/Images/Pivot%20Revenue%20MoM.png)

> A pivot table filtered to a single year (2017) showing Total Revenue, Revenue PM (Previous Month), and MoM Growth percentage for each month. The Year filter is applied using a PivotTable filter set to a single year — this is critical because MoM calculations require a single-year context to work correctly. The Revenue PM measure uses a custom DAX formula built with FILTER and ALL functions rather than PREVIOUSMONTH, due to the older Power Pivot version's limitation with contiguous date requirements. MoM Growth correctly shows month-to-month percentage changes, with January showing blank (no prior month in the selected year).

---

### 5. Pivot Table — Revenue YoY (Year-over-Year)
![alt text](/Images/Pivot%20Revenue%20YoY.png)

> A pivot table showing Total Revenue, Revenue PY (Previous Year), and YoY Growth percentage by year from 2014 to 2017. Revenue PY uses SAMEPERIODLASTYEAR to pull the prior year's revenue into context. YoY Growth is calculated as (Revenue - Revenue PY) / Revenue PY using the DIVIDE function with blank handling. The Grand Total row correctly shows the overall revenue and prior period totals. 2014 shows no YoY Growth (blank) since there is no prior year data, which is the correct behavior.

---

### 6. Pivot Table — Profit by Product (Top 10)
![alt text](/Images/Pivot%20Profit%20by%20Product.png)

> A pivot table showing Total Profit by Product Name, sorted in ascending order to display the top 10 most profitable products. The Canon imageCLASS 2200 Advanced Copier leads significantly at $25,200 profit, followed by Fellowes PB500 at $7,753 and Cisco TelePresence at $7,000+. This pivot table powers the Top 10 Products horizontal bar chart on the dashboard. The table is filtered to show only the top 10 products using the Value Filter option in PivotTable → Filter → Top 10.

---

### 7. Final Dashboard
![alt text](/Images/Dashboard.png)

> The completed Executive Sales & Profitability Dashboard presenting a full business intelligence view for stakeholders. The dashboard is organized into three distinct sections:
>
> **Top KPI Row:** Seven KPI cards displaying Revenue ($2.30M), Profit ($286.40K), Profit Margin (12.47%), Customers (793), Customer Retention (71.14%), Orders (5,009), and Average Order Value ($459.00). Each card includes a sparkline trend line at the bottom.
>
> **Second Row:** Two growth KPI cards showing YoY Growth Revenue (20.36%) and MoM Growth Revenue (-29.23%), both with directional indicators.
>
> **Chart Section:** Four interactive charts — Revenue Trend (line chart by Year-Month), Profit by Region (horizontal bar chart), Profit by Category (treemap), Revenue by Segment (doughnut chart), Profit Margin by Sub-Category (horizontal bar chart), and Top 10 Products by Profit (horizontal bar chart).
>
> **Left Panel:** Five interactive slicers — Ship Mode, Category, Segment, Sub-Category, and Region — all styled in dark navy blue with white text, connected to all pivot charts simultaneously.

---

## Phase 1 — Data Import & Cleaning with Power Query

### Steps:
1. **Data → Get Data → From Workbook** → selected Sample-Superstore.xlsx
2. Opened **Power Query Editor**
3. Set correct **data types** for all columns:
   - Order Date, Ship Date → Date
   - Sales, Profit, Discount → Decimal Number
   - Quantity → Whole Number
4. **Removed unnecessary columns:** Row ID, Postal Code
5. **Created custom columns:**
   - `Order Year` = `Date.Year([Order Date])`
   - `Order Month` = `Date.Month([Order Date])`
   - `Year-Month` = `Date.ToText([Order Date], "yyyy-MM")`
6. Loaded with **"Only Create Connection"** and checked **"Add this data to the Data Model"**

---

## Phase 2 — Data Modeling with Power Pivot

### Date Table Creation
Created a dedicated Date table in Power Pivot:

```dax
Date = CALENDAR(MIN('Sample - Superstore'[Order Date]), MAX('Sample - Superstore'[Order Date]))
```

### Date Table Columns

```dax
Year = YEAR('Date'[Date])
Month = FORMAT('Date'[Date], "MMMM")
Month Number = MONTH('Date'[Date])
MMM-YYYY = FORMAT('Date'[Date], "MMM-YYYY")
Day Of Week Number = WEEKDAY('Date'[Date])
Day Of Week = FORMAT('Date'[Date], "dddd")
```

### Relationship
Connected `Date[Date]` → `Sample-Superstore[Order Date]` as a **One-to-Many** relationship in Diagram View.

---

## Phase 3 — DAX Measures

### Core KPI Measures

```dax
Total Revenue := SUM('Sample - Superstore'[Sales])

Total Profit := SUM('Sample - Superstore'[Profit])

Profit Margin% := DIVIDE([Total Profit], [Total Revenue])

Total Orders := DISTINCTCOUNT('Sample - Superstore'[Order ID])

Total Customers := DISTINCTCOUNT('Sample - Superstore'[Customer ID])

Average Order Value := DIVIDE([Total Revenue], [Total Orders])

Total Quantity := SUM('Sample - Superstore'[Quantity])
```

### Customer Retention Measures

```dax
Returning Customers :=
CALCULATE(
    DISTINCTCOUNT('Sample - Superstore'[Customer ID]),
    FILTER(
        VALUES('Sample - Superstore'[Customer ID]),
        CALCULATE(DISTINCTCOUNT('Sample - Superstore'[Order ID])) > 1
    )
)

Retention Rate :=
DIVIDE([Returning Customers], [Total Customers])
```

### Revenue % by Segment

```dax
Revenue % by Segment :=
DIVIDE(
    [Total Revenue],
    CALCULATE(
        [Total Revenue],
        ALL('Sample - Superstore'[Segment])
    )
)
```

---

## Phase 4 — Time Intelligence

### Year-over-Year Measures

```dax
Revenue PY :=
CALCULATE(
    [Total Revenue],
    SAMEPERIODLASTYEAR('Date'[Date])
)

YoY Growth :=
IF(
    ISBLANK([Revenue PY]) || [Revenue PY] = 0,
    BLANK(),
    DIVIDE([Total Revenue] - [Revenue PY], [Revenue PY])
)
```

### Month-over-Month Measures

> **Note:** Standard time intelligence functions (PREVIOUSMONTH, DATEADD) failed in this Power Pivot version due to non-contiguous date selection errors. The following custom approach was used instead:

```dax
Revenue PM :=
CALCULATE(
    [Total Revenue],
    FILTER(
        ALL('Date'),
        'Date'[Year] * 100 + 'Date'[Month Number] =
        CALCULATE(MAX('Date'[Year])) * 100 +
        CALCULATE(MAX('Date'[Month Number])) - 1 +
        IF(CALCULATE(MAX('Date'[Month Number])) = 1, -100 + 12, 0)
    )
)

MoM Growth :=
IF(
    ISBLANK([Revenue PM]) || [Revenue PM] = 0,
    BLANK(),
    DIVIDE([Total Revenue] - [Revenue PM], [Revenue PM])
)
```

### Profit Margin YoY (Correct Approach)

> Since Profit Margin is already a ratio, YoY change is calculated as **simple subtraction** (percentage point change), not division:

```dax
Profit Margin PY :=
CALCULATE(
    [Profit Margin%],
    SAMEPERIODLASTYEAR('Date'[Date])
)

YoY Growth Profit Margin :=
IF(
    HASONEVALUE('Date'[Year]),
    [Profit Margin%] - [Profit Margin PY],
    BLANK()
)
```

---

## Phase 5 — Pivot Tables

| Pivot Table | Rows | Values | Purpose |
|---|---|---|---|
| Revenue by Year-Month | Year-Month | Total Revenue | Revenue Trend chart |
| Revenue MoM | Month (filtered by Year) | Revenue, Revenue PM, MoM Growth | MoM KPI & analysis |
| Revenue YoY | Year | Revenue, Revenue PY, YoY Growth | YoY KPI & analysis |
| Profit by Product | Product | Total Profit | Top 10 Products chart |
| Profit by Region | Region | Total Profit | Region bar chart |
| Profit by Category | Category | Total Profit, Revenue %, Profit % | Category treemap |
| Profit by Segment | Segment | Revenue, Profit, Profit Margin% | Segment donut chart |
| Profit Margin by Sub-Category | Sub-Category | Profit Margin% | Sub-category bar chart |
| KPI Summary | (Grand Total only) | All measures | KPI cards |

---

## Phase 6 — Dashboard Design

### KPI Cards
- Built using **Excel Shapes** (rounded rectangles) overlaid on cells
- Text boxes linked to PivotTable cells using `=SheetName!$CellRef`
- Conditional color indicators stored in hidden cells with **Conditional Formatting**
- Transparent shape overlay technique used to allow cell-based conditional formatting to show through freely moveable shapes
- **Sparklines** (Insert → Sparklines → Line) added inside each card using monthly data as source

### Slicers
- Styled using custom **Slicer Style** with dark navy fill (`#1F3864`), white font
- All slicers connected to all pivot charts via **Report Connections**
- Multi-select and clear filter buttons managed through slicer sizing

### Charts
| Chart | Type | Data Source |
|---|---|---|
| Revenue Trend | Line Chart | Year-Month Pivot |
| Profit by Region | Horizontal Bar | Region Pivot |
| Profit by Category | Treemap | Category Pivot |
| Revenue by Segment | Doughnut Chart | Segment Pivot |
| Profit Margin by Sub-Category | Horizontal Bar | Sub-Category Pivot |
| Top 10 Products by Profit | Horizontal Bar | Product Pivot (Top 10 filter) |

---

## Key Insights

- 💰 **Total Revenue** of $2.30M with **$286K Profit** over 4 years
- 📈 **YoY Revenue Growth** of 20.36% in 2017 vs 2016
- 🌍 **West region** generated the highest profit at $108K
- 👥 **Consumer segment** contributed 50.56% of total revenue
- 🖨️ **Technology category** achieved the highest profit margin
- 🪑 **Tables sub-category** had a negative profit margin of -8.56%
- 🔄 **Customer Retention Rate** of 71.14% (returning customers)
- 🏆 **Canon imageCLASS 2200 Copier** was the most profitable single product at $25.2K

---

## Challenges & How I Solved Them

| Challenge | Solution |
|---|---|
| `PREVIOUSMONTH` causing inflated MoM% when all years selected | Built custom FILTER-based Revenue PM formula using Year × 100 + Month Number logic |
| `DATEADD` error: "only works with contiguous date selections" | Replaced with manual month arithmetic in FILTER |
| `SELECTEDVALUE` not available in older Power Pivot | Used `MAX()` within CALCULATE context instead |
| Profit Margin YoY showing wrong % (% of a %) | Changed from DIVIDE to simple subtraction for percentage point change |
| Slicer font size not changeable directly | Edited font through custom Slicer Style → element formatting |
| Conditional formatting not working in Text Boxes | Used transparent shape overlay on conditionally formatted cells |
| Grand Total showing meaningless growth % | Used `HASONEVALUE` guard to return BLANK() for totals |

---

## How to Use This File

1. **Download** the Excel file and open it in Excel 2016 or later
2. If prompted, click **Enable Content** to allow Power Pivot
3. Use the **slicers on the left panel** to filter by Ship Mode, Category, Segment, Sub-Category, or Region
4. All KPI cards, charts, and tables update **simultaneously**
5. To view underlying data, navigate to the sheet tabs at the bottom:
   - `Sample - Superstore` — Raw data
   - `Pivot Tables` — Core pivot tables
   - `Pivot Tables 2` — Additional pivots
   - `KPI's signals` — KPI measure pivots
   - `Pivot Revenue MoM` — MoM analysis
   - `Pivot Revenue YoY` — YoY analysis
   - `Dashboard` — Final interactive dashboard

---

## Author

**Ibrahim Mahmud Kambari**
Data Analyst | Business Intelligence | Excel, Python, SQL & Power BI

📧 IbrahimmahmudKambari@gmail.com

🔗 [LinkedIn] https://www.linkedin.com/in/ibrahimkambari/

🐙 [GitHub] https://github.com/elkamz-ui

---

> ⭐ If you found this project useful or inspiring, please consider giving it a star on GitHub!
