# Superstore Sales Performance & Customer Segmentation Analysis
### SQL Data Analytics Project | Python + SQLite + Matplotlib

---

## Project Overview

This project analyzes 9,994 sales transactions from a US-based retail superstore (2017–2020) to uncover business insights across revenue, profitability, customer behavior, and regional performance.

The goal is to answer key business questions using SQL — from simple KPIs to advanced window functions and RFM customer segmentation.

---

## Business Questions Answered

| # | Question | SQL Concept Used |
|---|----------|-----------------|
| 1 | What is the overall revenue, profit, and profit margin? | Aggregations |
| 2 | Which product category generates the most revenue? | GROUP BY, ORDER BY |
| 3 | Which region is most profitable? | GROUP BY, SUM |
| 4 | Who are the top 10 customers by spend? | ORDER BY, LIMIT |
| 5 | How has revenue trended month over month? | strftime, GROUP BY |
| 6 | What is the running cumulative revenue? | Window Function — SUM OVER |
| 7 | How do products rank within the catalog? | Window Function — RANK OVER |
| 8 | Which customers are Champions vs At Risk? | CTE, CASE WHEN, RFM Model |
| 9 | Do high discounts cause losses? | CASE bucketing, AVG profit |
| 10 | Which sub-categories are most profitable? | Profit margin calculation |

---

## Dataset

- **Source:** Sample Superstore Sales Data (Kaggle)
- **Records:** 9,994 transactions across 4 years (2017–2020)
- **Columns:** 21 fields including Order ID, Customer, Region, Category, Sales, Profit, Discount

---

## SQL & Python Skills Demonstrated

- `GROUP BY`, `HAVING`, `ORDER BY` — aggregation and filtering
- `ROUND`, `COUNT(DISTINCT)` — formatting and unique counts
- `CASE WHEN` — conditional logic and bucketing
- `strftime` — date formatting and time-series analysis
- `IS NULL`, `COUNT(DISTINCT)` — data quality checks
- `WITH` (CTEs) — readable multi-step queries
- `RANK() OVER`, `SUM() OVER` — window functions
- RFM Segmentation — customer analytics framework
- `matplotlib` — data visualization (bar, line, segment charts)
- `pandas` — data loading, manipulation, and qcut scoring

---

## Key Findings

1. **Total Revenue:** $2.3M across 4 years with a ~12% profit margin
2. **West region** leads in revenue; **South region** is underperforming relative to its customer base
3. **Technology** is the most profitable category; **Furniture** has a margin problem due to heavy discounting
4. **Discounts above 20% result in negative average profit** — a major business risk
5. **Top 10 customers** contribute a disproportionate share of total revenue
6. **Champion customers** (top RFM segment) drive ~40% of revenue despite being <15% of the base
7. **Q4 consistently shows the highest revenue** — clear seasonal demand pattern

---

## RFM Customer Segments

| Segment | Meaning | Strategy |
|---------|---------|----------|
| Champion | High spend, high frequency | Reward and retain |
| Loyal Customer | Regular buyers, good spend | Upsell opportunities |
| Potential Loyalist | Recent but low frequency | Nurture with offers |
| At Risk | Inactive high-value customers | Re-engagement campaigns |
| Lost Customer | Low recency, frequency, spend | Lowest priority |

---

## Project Structure

| File | Description |
|------|-------------|
| `Sales_Performance&Customer_Segmentation_Analysis_using_SQL.ipynb` | Complete analysis notebook with SQL queries, RFM model, charts and insights |
| `README.md` | Project documentation |

---

## How to Run

1. Download `Sample - Superstore.csv` from Kaggle
2. Open the `.ipynb` file in Jupyter Notebook or Google Colab
3. Place the CSV in the same folder as the notebook
4. Run all cells top to bottom

---

## Tools Used

- **Language:** Python 3
- **Libraries:** Pandas, SQLite3, Matplotlib
- **SQL dialect:** SQLite (in-memory database)
- **Environment:** Jupyter Notebook

---

*Project by D. Harshini Alice | Data Analytics Portfolio*
*Dataset: Sample Superstore | Source: Kaggle*
