# 📊 Sales Dashboard — Power BI

A single-page, interactive Power BI report that tracks core sales KPIs, trends, and breakdowns across products, categories, sale types, and payment modes.

---

## 📸 Dashboard Overview

> **File:** `Sales_Dashboard.pbix`  
> **Tool:** Microsoft Power BI (Desktop / Service)  
> **Created from:** Power BI Cloud (`2026.01` release)  
> **Report dimensions:** 1280 × 720 px (16:9 widescreen)

---

## ✨ Features

| Visual | Type | Description |
|---|---|---|
| **Total Sales** | KPI Card | Displays the overall sales revenue figure |
| **Total Profit** | KPI Card | Shows net profit across all transactions |
| **Profit %** | KPI Card | Calculated profit margin percentage |
| **Sales Trend** | Area Chart | Monthly Total Sales trend over time (Date Hierarchy → Month) |
| **Sales by Sale Type** | Clustered Column Chart | Compares Total Sales across different sale types (e.g. online, in-store) |
| **Sales by Product** | Bar Chart | Ranks products by Total Sales (top products highlighted) |
| **Top 3 Categories** | Clustered Bar Chart | Displays the top 3 performing product categories by Total Sales |
| **Date Slicer** | Slicer | Filters all visuals by date range |
| **Payment Mode Slicer** | Slicer | Filters all visuals by payment method |

---

## 🗂️ Data Model

The report is powered by two tables:

### `InputData`
The primary fact/transaction table containing:
- `DATE` — transaction date (used in date hierarchy: Year → Quarter → Month → Day)
- `SALE TYPE` — channel or type of sale
- `PAYMENT MODE` — payment method used per transaction

**Measures defined in this table:**
- `Total Sales` — sum of sales revenue
- `Total Profit` — sum of profit values
- `Profit %` — profit as a percentage of sales
- `Top 3 Category` — dynamic filter measure to isolate the top 3 categories

### `MasterData`
A dimension/lookup table containing:
- `PRODUCT` — product names
- `CATEGORY` — product category groupings

---

## 🔗 Relationships

No auto-created relationships were detected in the metadata. Relationships between `InputData` and `MasterData` are expected to be defined manually (likely on a shared product/category key).

---

## 🚀 Getting Started

### Prerequisites

- [Microsoft Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free) **or**
- Access to [Power BI Service](https://app.powerbi.com) (online)

### Opening the Report

1. Clone or download this repository.
2. Open `Sales_Dashboard.pbix` in **Power BI Desktop**.
3. If prompted about data source credentials, update the connection settings under **Home → Transform Data → Data Source Settings**.

### Refreshing the Data

1. Go to **Home → Refresh** to pull the latest data from the connected source.
2. If using a local file (CSV/Excel) as the source, ensure the file path is correct under **Transform Data → Data Source Settings**.

---

## 🔧 Customization

| What to change | Where |
|---|---|
| Date range filter | Use the **Date slicer** on the left panel |
| Payment method filter | Use the **Payment Mode slicer** on the left panel |
| Color theme | **View → Themes** (currently using the CY25SU12 base theme) |
| Add new pages | Right-click the page tab bar → **New Page** |
| Edit measures | Open **Data view → right-click measure → Edit** |

---

## 📁 Project Structure

```
├── Sales_Dashboard.pbix   # Main Power BI report file
└── README.md              # This file
```

---

## 🛠️ Built With

- **Microsoft Power BI** (v2.150.405.0)
- **DAX** — for calculated measures (`Total Sales`, `Total Profit`, `Profit %`, `Top 3 Category`)
- **Power Query (M)** — for data transformation and loading

---

## 📄 License

This project is for internal/personal use. Update this section with your preferred license (e.g. MIT, Apache 2.0) if sharing publicly.

---

## 🙋 Contributing

1. Fork the repository.
2. Create a feature branch: `git checkout -b feature/new-visual`.
3. Commit your changes: `git commit -m "Add new visual"`.
4. Push and open a Pull Request.
