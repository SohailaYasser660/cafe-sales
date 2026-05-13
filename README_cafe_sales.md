# ☕ Café Sales — Power BI Dashboard 2023

An interactive Power BI dashboard analysing café sales transactions throughout 2023, covering revenue trends, item performance, payment methods, and customer behaviour.

---

## 📋 Table of Contents

- [Project Overview](#project-overview)
- [Dataset](#dataset)
- [Dashboard Pages](#dashboard-pages)
- [Key Insights](#key-insights)
- [Tools Used](#tools-used)
- [How to Open](#how-to-open)
- [Screenshots](#screenshots)

---

## Project Overview

This Power BI report provides a comprehensive view of café sales performance across 2023. It answers key business questions such as:

- Which items sell the most?
- When are sales at their peak?
- How do customers prefer to pay?
- Where are items purchased — in-store or takeaway?

---

## Dataset

- **Total Transactions:** 9,926
- **Total Revenue:** ~89,000
- **Period Covered:** January – December 2023
- **Key Fields:**

| Field | Description |
|---|---|
| `Transaction ID` | Unique identifier per sale |
| `Item` | Product sold (Coffee, Tea, Cake, etc.) |
| `Quantity` | Number of units sold |
| `Total Spent` | Revenue per transaction |
| `Payment Method` | Cash, Credit Card, or Digital Wallet |
| `Location` | In-store or Takeaway |
| `Date` | Transaction date |

---

## Dashboard Pages

### Page 1 — Sales Overview
- **Best sales day** — bar chart of daily total revenue
- **Most selling item** — ranked by quantity sold
- **Most common payment method** — breakdown across Cash, Credit Card, and Digital Wallet
- **Sales trend over time** — monthly revenue from January to December
- **Location split** — Takeaway (3,002) vs. In-store (2,994)

### Page 2 — Item & Transaction Analysis
- **Total transactions in 2023** — 9,926K transactions
- **Highest revenue-generating items** — ranked by total spend
- **Distribution of total spent per item** — stacked by payment method

---

## Key Insights

- 💰 **Total revenue** reached approximately **£89,000** across the year.
- 🥗 **Salad** generated the highest total revenue (~£19,075), despite not being the top item by quantity.
- 🧃 **Juice** was the best-selling item by quantity (4,209 units).
- 💳 Payment methods are nearly equally split: **Digital Wallet (33.6%)**, **Credit Card (33.25%)**, **Cash (33.15%)**.
- 📍 Sales are almost evenly split between **Takeaway** and **In-store** locations.
- 📈 Monthly revenue trends reveal seasonal patterns throughout the year.

---

## Tools Used

- **Power BI Desktop** — dashboard development and visualisation
- **Microsoft Excel / CSV** — data source preparation

---

## How to Open

1. Download and install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free).
2. Clone or download this repository.
3. Open the `.pbix` file in Power BI Desktop.
4. Ensure the data source path points to your local copy of the dataset if prompted.

---

## Screenshots

> *(Add screenshots of your dashboard pages here)*

```
screenshots/
├── page1_sales_overview.png
└── page2_item_analysis.png
```

---

> **Dataset source:** Café sales transaction records — 2023.
