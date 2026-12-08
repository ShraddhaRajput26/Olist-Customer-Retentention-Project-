# Olist Customer Retention and Revenue Analysis

An end-to-end analysis of **96,000+ delivered orders** from the Olist Brazilian e-commerce marketplace (Jan 2017 to Aug 2018). It asks one business question: **where is the revenue, and why don't customers come back?**

**Tools:** SQL (SQLite), Python (pandas, scikit-learn, matplotlib, seaborn), Power BI, interactive HTML dashboard

---

## Key findings

| Finding | Number |
|---|---|
| Customers who ordered more than once | **3.0%** (2,801 of 93,357) |
| Customers who ordered 3+ times | 0.24% |
| Typical monthly cohort return rate | about 0.28% (never above 0.72%) |
| Average review, on-time orders | **4.29** |
| Average review, late orders | **2.57** (8.1% of orders are late) |
| Share of revenue from São Paulo, Rio, Minas Gerais | 63% |
| One-time high-value segments (lapsed + new) | **30% of customers, about 56% of revenue** |
| Lapsed high-value customers | 13,778 customers, about R$308 average spend |

**What-if (illustrative, not a forecast):**
- Raising the repeat rate by 1 percentage point adds about **R$149K** revenue.
- Winning back 5% of lapsed high-value customers adds about **R$212K**.

## Recommendations

1. **Treat retention as the main growth gap.** 97% of customers never place a second order.
2. **Target lapsed high-value customers first.** They spent well once and went quiet, so a win-back offer has the best expected return.
3. **Reduce late deliveries.** Late orders score about 1.7 stars lower than on-time ones. Start with the slowest large states.
4. **Test a follow-up offer soon after the first order.** Month 1 is the strongest return month in the cohort data.

---

## Project structure

```
olist-retention-project/
├── data/
│   ├── raw/                  # 9 original Olist CSVs (not committed, see Data)
│   └── processed/            # rfm.csv, cohort_long.csv, scenarios.csv, winback.csv, dash_*.csv
├── olist.db                  # SQLite database built from the raw CSVs
├── step1.ipynb               # SQL + Python analysis notebook
├── dashboard/
│   ├── index.html   # interactive web dashboard
│   ├── olist_nude_theme.json         # Power BI theme
│   ├── olist_measures.dax            # all Power BI measures
│   └── olist_powerbi_build_guide.md  # 5-page Power BI build guide
└── README.md
```

## Data

- Source: [Olist Brazilian E-Commerce Public Dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) on Kaggle (CC BY-NC-SA 4.0).
- Download the CSVs into `data/raw/`. The raw files are not included in this repository.
- Only **delivered** orders are analysed.
- `customer_id` is created per order, so the real customer key is **`customer_unique_id`**.
- 2016 months are excluded from dashboards because they hold under 300 orders.

## Method

1. **Data model (SQL).** Loaded 9 CSVs into SQLite and built a joined `order_master` table with payments and reviews aggregated per order.
2. **Exploration (SQL + pandas).** Monthly revenue, state mix, delivery time against review score, late-delivery impact.
3. **RFM segmentation.** Recency, frequency and monetary quintiles, mapped to named segments (Champions, Loyal, Repeat Buyers, New High-Value, Lapsed High-Value (one-time), Needs Attention, New Customers, Lost / Dormant).
4. **Cohort retention.** Monthly cohorts by first order, retention for months 1 to 12.
5. **Repeat-purchase model.** Time-split design: features from before a cutoff (max date minus 180 days), outcome after it. Logistic regression and random forest, evaluated with ROC-AUC, PR-AUC and decile lift.
6. **Revenue what-if.** Extra revenue = new repeat customers x average order value, plus a win-back scenario for the lapsed high-value segment.
7. **Dashboards.** An interactive web dashboard and a 5-page Power BI report.

## Model results (honest summary)

- Base repeat rate in the test window: 1.17%.
- ROC-AUC about **0.60**, so the model is **weak**. Order history alone does not predict who returns.
- Only the top decile shows meaningful lift (about **2.4x**).
- The model is useful for ranking a short list of customers to target, not for forecasting.

## Dashboard

**Interactive web dashboard:** _ https://shraddharajput26.github.io/Olist-Customer-Retentention-Project-/_

Pages: Command center (KPIs, revenue timeline, Brazil tile map, top states, customer journey, state comparison), Customer segments (opportunity matrix, treemap), Retention heatmap, Delivery and reviews, What-if revenue.

Features: metric switcher, click-to-filter states, drag-to-select period, linked hover across charts, light and dark theme.

**Power BI:** follow `dashboard/olist_powerbi_build_guide.md`. It covers the data model, relationships, all DAX measures, theme, and layout for 5 pages with slicers, bookmarks, tooltips and drill-through.

## Limitations

- Customers and repeat rate are lifetime figures and do not follow the month filter.
- The dataset has no marketing, cost or margin data, so what-if figures ignore campaign cost and are scenarios, not forecasts.
- Late delivery and low reviews move together, but this data cannot prove that lateness alone causes the lower scores.
- Segment names and thresholds are my own definitions.
- About 97% of customers have one order, which limits any repeat-purchase model.

## How to run

```bash
# 1. Create environment
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install pandas numpy scikit-learn matplotlib seaborn jupyter

# 2. Put the Olist CSVs in data/raw/

# 3. Open and run step1.ipynb top to bottom
jupyter notebook step1.ipynb
```

If you see a NumPy 2.x / matplotlib error, run `pip install --upgrade matplotlib seaborn`, restart the kernel, and run all cells.

## Skills demonstrated

SQL joins and aggregation, data modelling, RFM and cohort analysis, supervised modelling with time-split validation, business-case sizing, dashboard design, DAX, storytelling with data.

## Author

_Shraddha Rajput_ · _https://www.linkedin.com/in/shraddha-rajput-730698290/_ · _shraddhuraj@gmail.com_
