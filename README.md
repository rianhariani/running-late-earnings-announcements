# Running Late: Internal Control Weaknesses, Delayed Earnings Announcements, and the Market's Response

**Read the full report:** https://rianhariani7-debug.github.io/running-late-earnings-announcements/

Final project for ACCT 3112 Accounting Data Management and Analytics (HKU Business School, December 2026), by Hariani Rian and Tam Yik Yin Matt.

## Question

Most listed firms announce quarterly earnings on a predictable schedule. When a firm misses its own usual date, is something wrong with the company, and does the stock market notice? We test three links:

1. **H1:** Are firms with weak internal controls more likely to report late?
2. **H2:** Do late reports contain worse earnings news?
3. **H3:** Does the market react during the delay, or only once the news is released?

## Data

215,830 firm-quarters from 7,678 US exchange-listed firms, 2010–2022, accessed through WRDS:

- **Compustat Fundamentals Quarterly:** earnings announcement dates, total assets, net income and share price.
- **CRSP:** the trading-day calendar and daily stock and market returns.
- **Audit Analytics:** auditor opinions on internal control over financial reporting (SOX 404).
- **I/B/E/S:** consensus analyst forecasts and actual earnings per share.

These databases are licensed, so the data are **not** included in this repository. The `.Rmd` file contains the SQL queries that download them; anyone with WRDS access can run them.

## Methods

- **Lateness:** each firm is compared with its own history. A firm's usual date is its average reporting lag for the same fiscal quarter over the previous three years, in trading days. A report is late when it arrives more than five trading days after that date.
- **Regressions:** linear probability and OLS models with controls for firm size and a prior-quarter loss, plus year and industry fixed effects. Standard errors are clustered by firm and quarter.
- **H3:** cumulative abnormal returns (stock return minus market return) in the five trading days before the announcement and on the announcement days.
- **Alternative explanations:** firm fixed effects, a control for the change in earnings, and a control for the size of the earnings surprise.
- **Robustness:** other lateness cut-offs, excluding 2020, year-end versus interim quarters, and the prior year's control opinion.

## Main findings

1. **Weak controls and late reports:** firms with weak internal controls are 7.6 percentage points more likely to report late. At year end, 25.7% of their reports are late, against 8.5% for comparable firms with effective controls.
2. **Late reports and bad news:** late reports miss the analyst consensus 41.0% of the time, against 33.2% for on-time reports.
3. **The market's response:** returns in the five days before a late report are normal, but the stock falls about 0.6 percentage points more than for on-time reports once the results are released. This extra drop is explained by the worse news in late reports, not by the delay itself.

These are associations, not proof of cause. H1 and H2 still hold when each firm is compared only with itself (firm fixed effects).

## Files

| File | What it is |
|---|---|
| `index.html` | The knitted report (opens as the web page above) |
| `ACCT-final-project.Rmd` | R Markdown source: all data steps, tables and figures |

## Tools

R with tidyverse, lubridate, sandwich (clustered standard errors), stargazer and kableExtra (tables), and ggplot2 (figures).
