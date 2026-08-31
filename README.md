# 🛍️ Global Retail Performance & Customer Insights Dashboard

An interactive Power BI dashboard analyzing global retail transactions across five countries — covering revenue trends, category performance, regional distribution, payment behavior, and live transaction tracking, built on a ~300K-row retail dataset.

<img width="1918" height="1078" alt="Image" src="https://github.com/user-attachments/assets/8176e5eb-7241-47b0-b491-6fba65233693" />
---

## 🎯 Overview

This dashboard turns a raw, 300K-row global retail transaction dataset into a single, real-time view of business performance — designed to answer: *How much are we making? What's selling? Where? Through which channel? And how is each customer segment behaving?*

**Key metrics at a glance:**

| Metric | Value |
|---|---|
| Total Revenue | $408.45M |
| Total Transactions | 292K |
| Average Order Value | $1.40K |
| Average Rating | 3.16 |
| Revenue MoM Growth | 8.7% |

---

## ✨ Features

- **Live KPI Cards** — Total Revenue, Total Transactions, Average Order Value, Average Rating, and Revenue MoM Growth %, all updating in sync with slicer selections
- **Revenue Velocity Trend** — 365-day daily revenue line chart to spot volatility, spikes, and seasonal patterns at a glance
- **Category Revenue Allocation** — Donut chart breaking down revenue share across Electronics, Grocery, Clothing, Books, and Home Decor
- **Regional Revenue Density** — Horizontal bar chart ranking revenue by country (USA, UK, Germany, Australia, Canada)
- **Live Transaction Log** — Scrollable, sortable table showing individual transactions with category, amount, and order status
- **Payment Channel by Segment** — Clustered column chart comparing Credit Card, Debit Card, Cash, and PayPal usage across New, Premium, and Regular customer segments
- **Revenue by Brands** — Horizontal bar chart ranking top brands by revenue contribution
- **Global Filters** — Customer Segment and Date Range slicers control every visual on the page simultaneously
- **Custom Dark Theme** — Cyan/blue-on-navy color palette with consistent card styling across all visuals

---

## 🛠️ Tech Stack

| Tool | Purpose |
|---|---|
| **Power BI Desktop** | Report building, data modeling, visualization |
| **DAX** | KPI measures — Total Revenue, AOV, MoM Growth %, Average Rating |
| **Power Query (M)** | Data cleaning, type conversion, and transformation on import |

---

## 🗂️ Data

- **Raw source:** `new_retail_data.csv` — ~302,000 rows, unprocessed export (untyped IDs, raw date strings, no derived fields)
- **Cleaned dataset:** `retail_data_cleaned.csv` — ~300,000 rows after Power Query transformation (proper data types, plus derived fields: `Weekday`, `Age_Group`, `Order_Month_Year`)
- **Granularity:** one row per transaction
- **Fields include:** Customer demographics (Age, Gender, Income, Segment), transaction details (Date, Amount, Payment Method, Order Status), product info (Category, Brand, Type), and feedback/ratings
- **Note:** this is a synthetic/practice dataset generated for dashboard-building purposes. Names, emails, phone numbers, and addresses are fake/randomly generated — no real customer data is used.

---

## 🚀 How to Use

1. Clone or download this repository
2. Open the `.pbix` file in **Power BI Desktop**
3. If prompted, update the data source path to point to `retail_data_cleaned.csv` on your machine
4. Use the **Customer Segment** and **Date Range** slicers at the top to filter every visual dynamically

---

## 📈 Key Insights

- Electronics leads category revenue share at 23.62%, followed closely by Grocery at 22.11%
- USA is the top-performing region by a wide margin at $128M, more than 40% ahead of the UK
- Debit Card is the most-used payment method for New customers, while Credit Card leads for Premium and Regular segments
- Revenue grew 8.7% month-over-month, with daily revenue fluctuating between roughly $950K and $1.3M over the past year

---

## 📬 Connect

If you have feedback, suggestions, or just want to connect — I'd love to hear from you.

**[LinkedIn](www.linkedin.com/in/aayan-mansoori-a47a03362)**

---
**Author**
**Mohd Aayan**
