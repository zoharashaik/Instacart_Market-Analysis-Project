# Instacart Market Analysis

A four-page Power BI report, a MySQL analysis and an Excel results workbook built on 1,048,575 grocery orders from 63,100 customers. It answers 20 business questions on ordering habits and product performance, and turns them into marketing recommendations.

**Tools:** MySQL | SQL (joins, CTEs, aggregations) | Power BI | Excel | Data quality audit
**Data:** Instacart orders database (5 tables: aisles, departments, products, orders, order_products_train). Brief: DataMites project CDACL-006.

![Summary](05_screenshots/01_summary.png)

---

## Business questions

1. When do customers order, and which days and hours are busiest?
2. How often do customers come back, and when should a reminder be sent?
3. Which customers drive most of the orders?
4. Which products and aisles are reordered the most?
5. What do customers buy together?

The brief lists 20 specific questions (top aisles, reorder rates, peak hours, order size and so on). All 20 are answered in SQL and in the Excel workbook.

---

## Key findings

**Ordering patterns**
- **57% of orders are placed between 10:00 and 16:59.** The peak hour is 10:00 with 88,228 orders.
- **Days 0 and 1 carry 35% of all orders** (183,939 and 180,025). Instacart does not publish which number is which weekday, so the report keeps the numbers.
- Baskets are biggest on day 0 (11.7 items) and smallest on day 3 (9.7). The average order has 10.53 products.

**Customers**
- The overall reorder rate is **59.9%**.
- **Customers with 21 or more orders are 25% of customers but place 59% of orders.** The 41+ group is 8.8% of customers and 31.7% of orders.
- **73% of repeat orders come within 14 days** of the last order, and 50% within 7 days. Only 11.4% wait 30 days or more. The average gap is at least 11.1 days (the data stops at 30, so this is a floor).

**Products**
- **Banana is the most ordered product** (14,136 orders). Fresh produce fills the top 10.
- Staples are reordered most: Banana 88.2%, Bag of Organic Bananas 86.4%, Organic Whole Milk 84.8%. **Milk is the highest reorder aisle at 79.2%.**
- Customers who buy Banana most often also buy **Organic Avocado** (in 12% of Banana orders, lift 2.13, so they are bought together about twice as often as chance).
- Produce and dairy eggs reach the most customers. Pantry has high volume but a low reorder rate.

**Recommendations**
- Schedule promotions and delivery capacity for 10 AM to 5 PM and for days 0 and 1.
- Send reorder reminders 7 to 14 days after an order, and a win-back offer near 30 days.
- Reward customers with 21+ orders with loyalty perks.
- Keep staples (milk, bananas, avocados) always in stock, and bundle Banana with Avocado.

---

## Report pages

| Page | What it shows |
|---|---|
| Summary | Total orders, unique customers, reorder rate, average days between orders, orders by hour, top reordered products, with Department, Aisle, Day and Hour slicers |
| Customer Behaviour | Customers by department, orders by day of week, order size by day, share of customers against share of orders by loyalty group |
| Products and Departments | Reorder rate against items purchased by department, top 10 most ordered products, reorder rate by aisle |
| Reorder Timing | Share of repeat orders by days since the previous order (0-7, 8-14, 15-29, 30+) |

![Customer Behaviour](05_screenshots/02_customer_behaviour.png)
![Products and Departments](05_screenshots/03_products_departments.png)
![Reorder Timing](05_screenshots/04_reorder_timing.png)

---

## SQL analysis (MySQL 8)

| File | What it does |
|---|---|
| `02_SQL/market_analysis_data_audit.sql` | Data quality audit (A1 to A7): row counts, duplicate keys, blanks, rows that do not link between tables, value ranges and placeholders |
| `02_SQL/market_analysis_queries.sql` | Answers to the 20 business questions (Q1 to Q20) and 3 extra analyses: loyalty groups, reorder timing, and items bought with Banana |

**SQL techniques used:** multi-table joins (orders, products, aisles, departments), `GROUP BY` with `HAVING`, subqueries, conditional aggregation with `CASE`, `CAST` on a text column, `GROUP_CONCAT` with `SUBSTRING_INDEX` for the top 3 products per department, and a lift calculation for products bought together.

![SQL result](05_screenshots/Q4.png)

---

## Data quality audit

I ran the audit before any analysis. Results are in `04_Excel/Market_analysis_results.xlsx` (Data_Quality tab).

| # | Problem found | What I did | Why it matters |
|---|---|---|---|
| 1 | **Only 30,252 orders (2.9%) have line items.** Orders and line items both hold exactly 1,048,575 rows, which looks like an export cut-off | Used all orders for order-level questions (hour, day, customers, gaps). Used the 2.9% subset for product and basket questions | Product-and-order metrics cover a small sample, so I say this on the dashboard and here |
| 2 | **730,524 line items (69.7%) belong to orders that are not in the orders table**, and 6,825 line items have no matching product | Excluded unmatched rows from joins and showed them as (Blank) in product charts | Joining without checking would have silently dropped rows |
| 3 | `days_since_prior_order` is stored as **text**, with an empty string on each customer's first order | Skipped first orders (`order_number > 1`) and converted the rest with `CAST` | The 63,100 blanks match the 63,100 first orders, so they are not errors |
| 4 | **1,254 products sit in a placeholder "missing" aisle and department** | Excluded "missing" from the top-aisle question, so Q2 reports 20 real departments (21 rows in the table) | Placeholders would show as a real category |
| 5 | One corrupted product name (`#NAME?`, an Excel formula error) | Shown as "Unknown product" in Power BI | Keeps the product in the totals |
| 6 | Days between orders stop at 30 (112,498 orders), and order counts stop at 100 per customer (431 customers) | Described the average gap as "at least 11.1 days" and kept the 30+ group separate | The true gap is longer than the figure, so the average is a floor |
| 7 | No duplicate keys in any table and no duplicate (order, product) lines | None needed | Joins do not multiply rows |

---

## Data model

![Data model](05_screenshots/05_data_model.png)

Five tables loaded into Power BI: Orders, Order_Products, Products, Aisles and Departments. Orders and Order_Products join on `order_id`, Products on `product_id`, and Aisles and Departments on their own IDs.

---

## Limitations

- **Only 2.9% of orders have line items**, so product-and-order metrics (most ordered products, reorder rates, basket size) describe that subset, not all 1.05M orders.
- **The average gap between orders is a floor**, because the data stops at 30 days.
- **Day numbers 0 to 6 are not mapped to weekday names**, because Instacart does not publish the mapping.
- **Findings show patterns, not causes.** The data cannot say why customers reorder or leave.
- There is no price or revenue data, so the analysis measures orders and items, not sales value.

---

## Files

```
instacart-market-analysis/
├── README.md
├── 01_Project_requirements/
│   └── CDACL-006_Market_Analysis.docx
├── 02_SQL/
│   ├── market_analysis_data_audit.sql
│   └── market_analysis_queries.sql
├── 03_PowerBI/
│   ├── Market Analysis_v2.pbix
│   └── Market Analysis_Dashboard.pdf
├── 04_Excel/
│   └── Market_analysis_results.xlsx
└── 05_screenshots/
    └── (dashboard pages, data model and SQL result images)
```

## How to open it

Download the `.pbix` file and open it in **Power BI Desktop** (free). The PDF shows all four pages without installing anything. The Excel workbook has one tab per question, a KPI tab, a data quality tab and an insights tab.

---

*Built by S.Zohara | [LinkedIn](https://www.linkedin.com/in/shaik-zohara-25995231b/)*
