# 🛒 Superstore USA — Sales Analysis Dashboard | Power BI

An interactive business intelligence dashboard built in Power BI to analyze retail sales, profit, and order data across product categories and US regions. Designed to help business stakeholders identify revenue trends, profitability gaps, and high-performing segments through clear, executive-ready visual reporting.

---

## 📌 Problem Statement

Large retail chains like Superstore USA generate massive volumes of transactional data across hundreds of products, multiple categories, and geographies. Without structured reporting, identifying which products drive profit, which regions underperform, and where to focus business strategy becomes extremely difficult. This dashboard centralizes all that complexity into a single, interactive reporting solution.

---

## 🚀 Key Metrics Tracked

| KPI | Value |
|---|---|
| 💰 Total Sales | $1.57M |
| 📈 Total Profit | $175.3K |
| 📦 Total Quantity Sold | 22,000 units |
| 🧾 Total Orders | 6,000+ |

---

## 📊 Dashboard Views & Visualizations

### 🔹 Sales Analysis
- **Total Sales by Sub-Category** — Column chart ranking 17 sub-categories by revenue (Phones and Chairs lead)
- **Total Sales by State** — Ribbon chart showing top states: California, New York, Texas, Washington, Pennsylvania
- **Sales by Category** — Pie chart breakdown:
  - Technology: **$643.71K (41.11%)**
  - Furniture: **$470.59K (30.05%)**
  - Office Supplies: **$451.51K (28.84%)**

### 🔹 Profit Analysis
- **Profit by Category** — Donut chart revealing:
  - Technology: **$90.46K (51.61%)**
  - Office Supplies: **$74.8K (42.68%)**
  - Furniture: **$10.01K (5.71%)** ← key insight: high sales but low profit margin

### 🔹 Order Volume Analysis
- **Total Orders by Sub-Category** — Bar chart identifying Binders, Paper, and Furnishings as highest-order sub-categories
- **Total Order KPI Card** — 6K orders tracked across the dataset

### 🔹 Interactive Filters (Slicers)
- Filter by **Region** (East, West, Central, South)
- Filter by **State**
- Filter by **City**
- Filter by **Product ID**

---

## 💡 Key Business Insights

1. **Technology drives the most profit** despite not being the highest-selling category — indicating stronger margins vs Furniture
2. **Furniture has a profitability problem** — $470K in sales but only $10K in profit (2.1% margin) signals a pricing or cost issue worth investigating
3. **California and New York** are the top revenue-generating states — ideal targets for sales investment
4. **Phones and Chairs** lead sub-category sales while **Binders and Paper** lead in order volume — showing a split between high-value and high-frequency products
5. **Copiers and Machines** have low order volumes but likely high per-unit value — niche but important segment

---

## 🛠️ Tech Stack

| Category | Tools |
|---|---|
| BI & Visualization | Microsoft Power BI |
| Data Preparation | Microsoft Excel |
| Data Modeling | Power BI Data Model, DAX Measures |

---

## 📁 Project Structure

```
Superstore-USA-Analysis/
│
├── data/
│   └── Superstore_USA.xlsx
├── dashboard/
│   └── Superstore_usa_analysis.pbix
├── screenshots/
│   └── sales_dashboard.png
└── README.md
```

---

## 🔧 How to Use

1. Download and install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free)
2. Clone this repository:
```bash
git clone https://github.com/mittal-2004/Superstore-USA-Analysis.git
```
3. Open `dashboard/Superstore_usa_analysis.pbix` in Power BI Desktop
4. Use the slicers (Region, State, City, Product ID) to explore data interactively

---

## 🧠 Key Learnings

- Translating large retail datasets into executive-ready KPI dashboards
- Identifying profitability gaps between high-revenue and high-margin segments
- Building geography-based business insights using ribbon charts and state-level filtering
- Designing for non-technical stakeholders — ensuring the right insight reaches the right decision-maker
- Using DAX measures for custom KPI calculations and aggregations

---

## 📸 Screenshots

> *(Add a screenshot of your dashboard to the `/screenshots` folder and it will appear here)*

---

## 👤 Author

**Manav Mittal**
- LinkedIn: [linkedin.com/in/manav-mittal72](https://linkedin.com/in/manav-mittal72)
- Email: manavmittal1104@gmail.com
