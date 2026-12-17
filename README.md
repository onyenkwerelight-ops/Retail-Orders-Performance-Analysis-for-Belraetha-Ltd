# Belraetha Ltd: Sales Performance & Customer Behavior Analysis

A SQL Server analysis of historical order data to understand sales performance, profitability, regional results, and customer purchasing behavior, ending with data-backed recommendations for management.

| | |
|---|---|
| **Company** | Belraetha Ltd |
| **Prepared by** | Onyenkwere Light, Data Analytics |
| **Report date** | 3 November 2026 |
| **Tool** | Microsoft SQL Server (queries written and run in SQL Server Management Studio) |
| **Dataset** | `Orders.csv`, imported into SQL Server as the table `ORDERS_3` (database: `BelraethaDB`) |

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Business Objectives](#business-objectives)
3. [Dataset](#dataset)
4. [Methodology](#methodology)
5. [Repository Structure](#repository-structure)
6. [How to Reproduce the Analysis](#how-to-reproduce-the-analysis)
7. [Analysis, Queries & Results](#analysis-queries--results)
8. [Key Findings at a Glance](#key-findings-at-a-glance)
9. [Recommendations](#recommendations)
10. [Limitations & Notes](#limitations--notes)
11. [Possible Next Steps](#possible-next-steps)
12. [Author](#author)

---

## Project Overview

Belraetha Ltd's management wants a clearer picture of how the business is performing: what sells, where, to whom, and how profitably. As a Junior Data Analyst, the task was to take the company's transactional `Orders` dataset (orders, products, sales, profit, shipping, and geography) and use SQL Server to answer a set of focused business questions.

The analysis covers eight areas:

1. Data overview and structure check
2. Overall sales and profit
3. Regional performance
4. Product category performance
5. Customer segment behavior
6. High-value orders
7. Most profitable product sub-categories
8. Category profitability against a threshold

## Business Objectives

The analysis was designed to help management:

- Understand overall business performance
- Measure sales and profitability
- Evaluate regional performance
- Identify profitable products
- Understand customer purchasing behavior
- Discover high-value transactions
- Act on recommendations supported by data

## Dataset

**Source:** `Orders.csv`, supplied by Belraetha Ltd. Each row is a line in a customer order.

**Columns confirmed in the report's data preview:**

| Column | Example value |
|---|---|
| `Row_ID` | 1 |
| `Order_ID` | CA-2016-152156 |
| `Order_Date` | 2016-11-08 |
| `Ship_Date` | 2016-11-11 |
| `Ship_Mode` | Second Class |
| `Customer_ID` | CG-12520 |
| `Customer_Name` | Claire Gute |
| `Segment` | Consumer |
| `Country` | United States |
| `City` | Henderson |
| `State` | Kentucky |
| `Postal_Code` | 42420 |
| `Region` | South |

The queries also use `Category`, `Sub_Category`, `Sales`, and `Profit`. The report notes that all columns were imported with appropriate data types and verified as accurate and complete.

**Business dimensions in the data:**

- **Regions:** West, East, Central, South
- **Categories:** Technology, Furniture, Office Supplies
- **Customer segments:** Consumer, Corporate, Home Office

## Methodology

### Data preparation

1. The `Orders.csv` file was examined to understand its structure.
2. It was imported into SQL Server with an appropriate data type assigned to each column.
3. A validation pass found the columns accurate and complete, so **no further cleaning was needed** before analysis.

### SQL techniques used

`SELECT`, `FROM`, `WHERE`, `GROUP BY`, `ORDER BY`, `HAVING`, `SUM()`, plus `AVG()`, `ROUND()`, and `TOP` in the queries themselves.

## Repository Structure

The report shows queries saved as separate `.sql` files with numbered names (for example `07_PRODUCT_PROFITABILITY.sql`). A matching layout for this project:

```
belraetha-sql-analysis/
├── README.md
├── data/
│   └── Orders.csv                      # source dataset
├── sql/
│   ├── 01_data_overview.sql
│   ├── 02_overall_performance.sql
│   ├── 03_regional_performance.sql
│   ├── 04_product_category_performance.sql
│   ├── 05_customer_segment_analysis.sql
│   ├── 06_high_value_orders.sql
│   ├── 07_product_profitability.sql
│   └── 08_profitability_threshold.sql
├── docs/
│   └── SQL_REPORT.docx                 # full written report with screenshots
└── screenshots/                        # query result images (optional)
```

> File names above follow the numbering pattern visible in the report; rename them to match your own files.

## How to Reproduce the Analysis

**Prerequisites:** Microsoft SQL Server and SQL Server Management Studio (SSMS).

1. **Create a database** (the report used `BelraethaDB`):
   ```sql
   CREATE DATABASE BelraethaDB;
   GO
   USE BelraethaDB;
   ```
2. **Import `Orders.csv`:** in SSMS, right-click the database, choose **Tasks → Import Flat File**, and name the new table **`ORDERS_3`**. Review the detected data types: dates as `DATE`, `Sales` and `Profit` as numeric, and the text fields as `VARCHAR`.
3. **Run the queries** in the next section, in order, against `ORDERS_3`.
4. **Check the output** against the results shown below.

## Analysis, Queries & Results

All queries run against the `ORDERS_3` table.

### 1. Data overview

Retrieve the first 10 records to understand the dataset structure.

```sql
SELECT TOP 10 *
FROM ORDERS_3
```

**Result:** all data types were correct and accurate.

### 2. Overall business performance

Calculate total sales and total profit.

```sql
SELECT ROUND(SUM(SALES),2) AS TOTAL_SALES
FROM ORDERS_3

SELECT ROUND(SUM(PROFIT),2) AS TOTAL_PROFIT
FROM ORDERS_3
```

| Total Sales | Total Profit |
|---:|---:|
| 2,297,201.07 | 286,397.79 |

**Insight:** the business generates revenue from its sales activity, but operating costs should keep being monitored to improve profitability.

### 3. Regional performance

Which region generates the highest total sales?

```sql
SELECT Region,
ROUND(SUM(SALES),2) AS TOTAL_SALES
FROM ORDERS_3
GROUP BY Region
ORDER BY TOTAL_SALES DESC
```

| Rank | Region | Total Sales |
|:---:|---|---:|
| 1 | West | 725,457.93 |
| 2 | East | 678,781.36 |
| 3 | Central | 501,239.88 |
| 4 | South | 391,721.90 |

**Insight:** the West contributes the most sales and should be strengthened further, while the South is the weakest region and needs attention.

### 4. Product category performance

Total sales and total profit for each product category.

```sql
SELECT CATEGORY,
ROUND(SUM(SALES),2) AS TOTAL_SALES,
ROUND(SUM(Profit),2) AS TOTAL_PROFIT
FROM ORDERS_3
GROUP BY Category
ORDER BY TOTAL_SALES DESC
```

| Category | Total Sales | Total Profit |
|---|---:|---:|
| Technology | 836,154.10 | 145,455.66 |
| Furniture | 741,999.98 | 18,451.25 |
| Office Supplies | 719,046.99 | 122,490.88 |

**Insight:** Technology is the strongest category on both sales and profit. Furniture and Office Supplies also contribute.

### 5. Customer segment analysis

Average sales per order for each customer segment.

```sql
SELECT SEGMENT,
ROUND(AVG(SALES),2) AS AVG_SALES
FROM ORDERS_3
GROUP BY Segment
ORDER BY AVG_SALES DESC
```

| Segment | Average Sales |
|---|---:|
| Home Office | 240.97 |
| Corporate | 233.82 |
| Consumer | 223.73 |

**Insight:** Home Office customers make the highest-value purchases on average.

### 6. High-value orders

Identify all orders with sales greater than $1,000.

```sql
SELECT Sales
FROM ORDERS_3
WHERE SALES>1000
```

**Result:** a list of all sales values above $1,000 (the first rows include 1,706.18, 1,044.63, 3,083.43, and 8,159.95). This highlights the transactions that contribute most to revenue.

### 7. Product profitability

Top 5 most profitable product sub-categories.

```sql
SELECT TOP 5
Sub_Category,
ROUND(SUM(PROFIT),2) AS TOTAL_PROFIT
FROM ORDERS_3
GROUP BY Sub_Category
ORDER BY TOTAL_PROFIT DESC
```

| Rank | Sub-Category | Total Profit |
|:---:|---|---:|
| 1 | Copiers | 55,617.90 |
| 2 | Phones | 44,516.25 |
| 3 | Accessories | 41,936.78 |
| 4 | Paper | 34,053.34 |
| 5 | Binders | 30,221.64 |

**Insight:** these sub-categories are the company's most profitable product areas and are natural targets for promotion and inventory planning.

### 8. Profitability threshold

Which product categories generated more than $10,000 in total profit?

```sql
SELECT Category,
ROUND(SUM(PROFIT),2) AS TOTAL_PROFIT
FROM ORDERS_3
GROUP BY CATEGORY
HAVING SUM(PROFIT)>10000
ORDER BY TOTAL_PROFIT DESC
```

| Category | Total Profit |
|---|---:|
| Technology | 145,455.66 |
| Office Supplies | 122,490.88 |
| Furniture | 18,451.25 |

**Insight:** all three categories clear the $10,000 profit threshold.

## Key Findings at a Glance

| Area | Finding |
|---|---|
| Overall | Total sales of **2,297,201.07** and total profit of **286,397.79** |
| Best region | **West** (725,457.93 in sales) |
| Weakest region | **South** (391,721.90 in sales) |
| Best category | **Technology** (highest sales and highest profit) |
| Top segment by average sale | **Home Office** (240.97 per order line) |
| Top sub-category by profit | **Copiers** (55,617.90) |
| Profit threshold | All three categories exceed $10,000 profit |

**Profit margin by category (calculated from the results above):**

| Category | Profit ÷ Sales |
|---|---:|
| Technology | ~17.4% |
| Office Supplies | ~17.0% |
| Furniture | ~2.5% |
| **Overall** | **~12.5%** |

Furniture earns almost as much in sales as Technology but turns far less of it into profit. This is worth investigating.

## Recommendations

1. **Research and strengthen marketing in the South.** Investigate customer preferences, purchasing behavior, and market demand. Use targeted advertising, promotions, and discounts to attract more customers.
2. **Keep investing in all three product categories** while identifying which delivers the highest profit for further growth.
3. **Prioritize the Home Office segment and improve retention.** Use personalized service, loyalty programs, and consistent follow-ups to keep high-value customers.
4. **Focus on top-performing sub-categories and review pricing.** Support them with targeted promotions and better product visibility, and test whether prices on the most profitable products can rise without hurting demand.
5. **Build data-driven habits.** Keep using sales reports and analysis to guide planning and resource allocation.

## Limitations & Notes

- **"Average sales per order" is per record.** `Order_ID` repeats across rows, so the segment average is calculated over order lines, not whole orders. For a true per-order average, sum sales by `Order_ID` first, then average.
- **High-value query shows values only.** It returns `Sales` without `Order_ID` or a count. Adding `COUNT(*)` and the order identifiers would make it more useful.
- **Time period not analysed.** The data spans multiple years (the preview shows orders from 2014 to 2016), but the analysis does not break results down by year or month, so trends and seasonality are not covered.
- **Profit margins vary widely.** Furniture's low margin (see above) is not discussed in the original findings.
- **Table naming.** The report refers to the table as both `Orders` and `ORDERS_3`. The queries use `ORDERS_3`.

## Possible Next Steps

- Add **time-based analysis** (sales and profit by year, quarter, and month)
- Compare **profit margin** (not just totals) by category, sub-category, and region
- Check the effect of **discounts** on profit, if a discount column is available
- Identify the **sub-categories with losses**, not only the top five
- Find **top customers** by sales and profit, and analyse repeat purchasing
- Analyse **shipping mode** and delivery time against customer segments
- Build a **Power BI or Excel dashboard** on top of the same queries

## Author

**Onyenkwere Light**, Data Analytics, Belraetha Ltd
Report dated 3 November 2026
