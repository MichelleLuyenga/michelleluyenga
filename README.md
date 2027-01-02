# Hi, I'm Michelle Sadsad Luyenga — Business Intelligence Analyst

I build clean SQL data models and interactive dashboards focused on commerce, revenue, operations, and merchant analytics.

---

## Core Stack

- **SQL:** PostgreSQL, MySQL, BigQuery CTEs, window functions, `FILTER`, conditional aggregation, cohort/RFM queries
- **Analytics:** revenue & take-rate analysis, churn, Pareto concentration, segmentation, funnel metrics
- **Data quality:** assertions, constraint design, reproducible seed data
- **BI & Visualization** Power BI, Tableau, Looker Studio, Custom Dashboard
- **Tools:** Excel / Spreadsheet, Git / GitHub, VS Code, Neon Postgres

---

## Featured Projects

### [Sales Performance Analytics Olist E-Commerce](https://github.com/michelleluyenga/sales-performance-analytics)
Pure-SQL analytics on the real Olist Brazilian E-Commerce dataset (~99K orders,
~112K items, 2016–2018) in PostgreSQL.

- Modeled a 9-table schema, loaded via `psql \copy`, and ran 18 data-quality
  assertions (12 pass with 0 violations; 6 documented dataset quirks handled in SQL).
- 10 analyses covering monthly GMV/MoM, category Pareto, top-20 products, RFM on
  `customer_unique_id`, cohort retention, delivery-vs-review impact, seller
  scorecard, and payment mix.
- Key findings: **$15.42M GMV** across **96,470 delivered orders** ($159.83 AOV);
  **Nov 2017 peak $1.15M (+53.54% MoM)**; **3.00% repeat-customer rate**
  (2,801/93,358); **91.89% on-time delivery**; **4–7 day delays cut avg review
  score from 4.29 → 2.32** and raise ≤2★ reviews from **9.19% → 61.25%**.
- Tech: PostgreSQL, CTEs, window functions, `FILTER`, `generate_series`.
- Built a 5-visual Power BI dashboard (GMV trend, delivery-vs-review impact, category Pareto, payment mix, KPI cards) and hosted a public version via [Power BI/PDF].

### [Merchant Performance & Revenue Analytics](https://github.com/michelleluyenga/merchant-revenue-analytics)
Pure-SQL analytics project on a simulated payments platform (50 merchants, 571 transactions, $391k GPV).

- Built 9 query suites covering monthly GPV & net take rate, channel economics, event-based churn, top-merchant concentration, risk/leakage flags, cohort retention, and RFM segmentation.
- Added 10 data-quality assertions; all pass with 0 violations.
- Key findings: **9.89% volume leakage** from refunds/chargebacks; **64.3% of volume concentrated in top 20 merchants**; **$138k (35.3% GPV)** exposed across 21 flagged risk accounts.
- Tech: PostgreSQL, SQL, CTEs, window functions, `generate_series`, reproducible seed data.

---

## How I Work

1. Start from the business question, not the table.
2. Define metrics explicitly (e.g., GPV vs commission revenue; lifetime churn vs monthly churn).
3. Validate data before analysis constraints and quality checks first.
4. Document assumptions and limitations in the README.
5. Export results as CSVs so reviewers can verify without running the database.

---

## Open To

Remote Business Intelligence Analyst and Commercial Data Analyst roles globally.

- **Email:** michelle1engineer@gmail.com
- **LinkedIn:** [linkedin.com/in/michelleluyenga](https://linkedin.com/in/michelleluyenga)
