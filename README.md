# Michelle Sadsad Luyenga

**Junior Data Analyst — Sales, Commerce, & Payments Analytics**

SQL-first analyst building a portfolio around commerce economics: merchant revenue, sales performance, conversion funnels, retention, pricing/margin, and data quality. I turn business questions into reproducible PostgreSQL analysis, document assumptions, and report the numbers that drive decisions.

---

## Core Stack

- **SQL:** PostgreSQL — CTEs, window functions, `FILTER`, conditional aggregation, cohort/RFM queries
- **Analytics:** revenue & take-rate analysis, churn, Pareto concentration, segmentation, funnel metrics
- **Data quality:** assertions, constraint design, reproducible seed data
- **Tools:** Git / GitHub, VS Code, Neon Postgres

---

## Featured Projects

### [Merchant Performance & Revenue Analytics](https://github.com/michelleluyenga/merchant-revenue-analytics)
Pure-SQL analytics project on a simulated payments platform (50 merchants, 571 transactions, $391k GPV).

- Built 9 query suites covering monthly GPV & net take rate, channel economics, event-based churn, top-merchant concentration, risk/leakage flags, cohort retention, and RFM segmentation.
- Added 10 data-quality assertions; all pass with 0 violations.
- Key findings: **9.89% volume leakage** from refunds/chargebacks; **64.3% of volume concentrated in top 20 merchants**; **$138k (35.3% GPV)** exposed across 21 flagged risk accounts.
- Tech: PostgreSQL, SQL, CTEs, window functions, `generate_series`, reproducible seed data.

**Currently building:** E-commerce Funnel & Conversion Analytics (SQL) — visit → product view → cart → checkout → purchase drop-off, channel conversion, discount impact.

---

## How I Work

1. Start from the business question, not the table.
2. Define metrics explicitly (e.g., GPV vs commission revenue; lifetime churn vs monthly churn).
3. Validate data before analysis — constraints and quality checks first.
4. Document assumptions and limitations in the README.
5. Export results as CSVs so reviewers can verify without running the database.

---

## Open To

Junior Data Analyst · Sales Analyst · Commerce Analyst · Reporting Analyst · Operations Analyst (remote)

- **Email:** michelle1engineer@gmail.com
- **LinkedIn:** [linkedin.com/in/michelleluyenga](https://linkedin.com/in/michelleluyenga)
