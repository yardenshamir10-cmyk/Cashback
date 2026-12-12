# Excel sales dashboard — sample case study

Custom Excel reporting for small businesses: sales, gross profit, monthly trends, and product performance. / שירותי אקסל לעסקים: דוחות מכירות, רווחיות ואוטומציה.

## Illustrative results (synthetic data, not client results)

| Month | Revenue | Cost of goods | Gross profit | Margin |
|---|---:|---:|---:|---:|
| January | 12000 | 7200 | 4800 | 40% |
| February | 15000 | 8250 | 6750 | 45% |
| March | 18000 | 9900 | 8100 | 45% |
| Total | 45000 | 25350 | 19650 | 43.67% |

## Reproduce in Excel

Paste the first three columns into A1:C4. In D2 use `=B2-C2`; in E2 use `=IFERROR(D2/B2,0)`. Fill down to row 4 and format E as percentage. In row 5 sum columns B through D and use `=IFERROR(D5/B5,0)` for weighted margin. Insert a clustered column chart from A1:D4. Convert source data to an Excel table for expandable reporting.

## Custom work inquiries

Available scope: cleaning sales exports, combining monthly reports, building KPI dashboards, and automating recurring calculations. For a quote, describe your source files, required KPIs and reporting frequency. Contact through the repository owner's GitHub profile where contact options are available. Please do not post confidential business data publicly.

This is an illustrative portfolio sample, not a downloadable paid product or a claim of past client work.
