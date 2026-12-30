# Data and analytics

**Specialties:** spreadsheets, business intelligence, statistics, data engineering, surveys, machine learning.

**Settle first:** the decision it supports, where the data is and what one row means, tool, one-off or recurring, who reads it.

| They say | Professionals say |
|---|---|
| clean it up | deduplicate, standardize types, handle missing values |
| put two sheets together | join on a key: left, inner; XLOOKUP |
| totals by group | aggregate, group by, pivot table |
| numbers that matter | KPI, metric definition, leading and lagging indicators |
| one screen with everything | dashboard, drill-down, filters |
| going up or down | trend, seasonality, year over year, moving average |
| does X cause Y | correlation versus causation, confounder, experiment |
| is it real or luck | statistical significance, confidence interval, sample size |
| weird numbers | outliers, anomaly detection |
| guess the future | forecast, prediction interval, backtest |
| sort into types | classification, clustering, segmentation |
| updates itself | pipeline, ETL or ELT, scheduled refresh |

**Best practice**
- Start from the question, then the metric, then the chart.
- Define every metric: formula, filters, time window, unit.
- Keep raw data untouched and make each step repeatable.
- Report uncertainty and data quality limits with the result.
- For models: hold out test data, beat a simple baseline, check for leakage.

**A strong prompt states:** the decision, data source with columns and types, row meaning, time range, metric definitions, cleaning rules, method, tool, output (table, chart, workbook), audience, checks such as totals that must match.

**Watch for:** personal data, averages hiding groups, truncated axes, conclusions from tiny samples.
