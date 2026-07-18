# SQL Data Analysis — E-Commerce Orders

**Project 3 · DecodeLabs Data Analytics Internship · Batch 2026**

Querying a 1,200-row e-commerce order dataset with SQL to extract business insights — no pandas, pure relational logic.

📄 Full written report: [`SQL_Report_Project3.docx`](SQL_Report_Project3.docx)

---

## 🎯 Goal

Use SQL queries to extract insights from a real dataset, demonstrating:
- `SELECT` statements
- `WHERE`, `LIKE`, `ORDER BY`
- `GROUP BY` with `COUNT`, `SUM`, `AVG`
- `HAVING` (filtering on aggregated values)

## 🗂️ Dataset

- **1,200 orders**, 14 fields (`Quantity`, `UnitPrice`, `TotalPrice`, `Product`, `PaymentMethod`, `OrderStatus`, `CouponCode`, `ReferralSource`, etc.)
- Loaded into a **SQLite** database (`orders.db`) for real query execution — every result below is genuine query output, not simulated.
- Date range: Jan 2023 – Jun 2025

## 🛠️ Methodology

Queries are grouped by SQL concept, following the engine's logical execution order:
`FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY`

---

## 📊 Sample Query & Result — Revenue by Product

```sql
SELECT Product,
       COUNT(*) AS num_orders,
       SUM(TotalPrice) AS total_revenue,
       ROUND(AVG(TotalPrice),2) AS avg_order_value
FROM orders
GROUP BY Product
ORDER BY total_revenue DESC;
```

| Product | num_orders | total_revenue | avg_order_value |
|---|---|---|---|
| Chair | 178 | 195,620.11 | 1,098.99 |
| Printer | 181 | 195,612.61 | 1,080.73 |
| Laptop | 173 | 192,126.56 | 1,110.56 |
| Tablet | 179 | 186,568.95 | 1,042.28 |
| Monitor | 163 | 175,651.41 | 1,077.62 |
| Desk | 170 | 167,459.93 | 985.06 |
| Phone | 156 | 151,722.39 | 972.58 |

![Revenue by Product](charts/revenue_by_product.png)

## 📊 Order Status Breakdown

```sql
SELECT OrderStatus,
       COUNT(*) AS num_orders,
       ROUND(100.0 * COUNT(*) / (SELECT COUNT(*) FROM orders), 2) AS pct_of_total
FROM orders
GROUP BY OrderStatus
ORDER BY num_orders DESC;
```

![Order Status Breakdown](charts/order_status.png)

## 📊 Monthly Revenue Trend

```sql
SELECT strftime('%Y-%m', Date) AS month,
       COUNT(*) AS num_orders,
       SUM(TotalPrice) AS revenue
FROM orders
GROUP BY month
ORDER BY month;
```

![Monthly Revenue Trend](charts/monthly_revenue.png)

---

## 💡 Key Findings

- **Cancelled + Returned = 41.4% of all orders** — the single largest fulfilment risk in the dataset.
- **`HAVING AVG(TotalPrice) > 1000`** isolates Laptop, Chair, Printer, Monitor, and Tablet as the above-$1,000-average products — Desk and Phone fall short. This distinction is only possible with `HAVING`, since `WHERE` cannot filter on an aggregated value.
- **Repeat customers are rare** — almost every customer across the 1,200 orders appears only once (`GROUP BY CustomerID HAVING COUNT(*) > 1`).
- **Coupons barely move average order value** — orders with vs. without a coupon code sit within a narrow $1,035–$1,070 band.
- Monthly revenue is **flat**, with no clear growth trend or seasonality across the 30-month window.

## 📁 Repo Structure

```
├── README.md
├── SQL_Report_Project3.docx
├── data/
│   └── Cleaned_Dataset_In_Excel.xlsx
└── charts/
    ├── revenue_by_product.png
    ├── order_status.png
    └── monthly_revenue.png
```

## 🧰 Tools Used

SQL · SQLite · Python (for loading data into the database)

---

*Part of a Data Analytics Internship portfolio — DecodeLabs, Batch 2026.*
