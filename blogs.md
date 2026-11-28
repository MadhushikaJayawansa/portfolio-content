# Blogs

## How I Structure SQL Queries for 5M+ Row Churn Analysis | SQL | 2026-10-14 | 5 min read
Breaking down a real-world retention query using CTEs, window functions, and index-friendly date filters to cut execution time from 40 seconds to under 2 seconds.

First, avoid wrapping indexed timestamp columns in functions inside `WHERE` clauses. Instead, use half-open date ranges (`>=` and `<`) and pre-aggregate user events in a CTE before joining customer metadata.

## Designing Executive Power BI Dashboards People Actually Use | Power BI | 2026-09-28 | 4 min read
Why 5-KPI summary cards, consistent color restraint, and clear variance indicators outperform cluttered 20-chart reports every time.

Executives rarely need 15 filters on page one. Start with the 3–5 North Star metrics, show month-over-month delta clearly, and move granular slice-and-dice tables to drill-through pages.

## A/B Testing Pitfalls: Peeking & Sample Ratio Mismatch | Statistics | 2026-08-19 | 6 min read
A practical checklist I run before calling any product experiment a winner—covering SRM checks, power calculations, and novelty effects.

