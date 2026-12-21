# Backtest audit checklist

| Field | Value |
|---|---|
| Scope | The eleven audit areas: what to request, how to test it, what counts as a concern or a failure |
| Used by | `backtest-audit` |
| Version | 0.1.0 |
| Last reviewed | 2026-12-20 |

Use the statuses *Pass*, *Concern*, *Fail*, *Not verifiable*, *N/A*. Numeric limits
are defaults and can be changed with a reason.

| # | Area | Request | Test | Concern | Fail |
|---|---|---|---|---|---|
| 1 | Data provenance and quality | Source, download date, adjustment type, gaps | Compare ten prices with a second source; list missing sessions and large jumps | Second source not available; gaps explained but not repaired | Unexplained splits or jumps that create trades |
| 2 | Sample size | Trade list, dates | Count independent trades (same-day entries in similar names count together) and distinct market conditions | 30-100 trades, or one market condition | Conclusion drawn from under 30 independent trades |
| 3 | Signal timing | Rules, code, time stamps | Trace five trades: when was each input known, when was the order possible? | Time stamp convention unclear | Any input known only after the decision |
| 4 | Execution assumptions | Fill rule, order type, volume | Fill prices inside the bar; order size against volume; stop fills at gaps | Fills at the close that produced the signal | Fills outside the bar's range or at untradable size |
| 5 | Fees and slippage | Cost model, turnover | Break-even cost per side = gross yearly excess ÷ traded value; compare with a realistic cost | Break-even under 2× the assumed cost | Costs omitted, or break-even below a realistic cost |
| 6 | Survivorship and look-ahead bias | Universe rule, membership by date | Count names that leave during the test; delay all signals by one bar | Universe chosen by hand, reason given | No name ever leaves a large universe; result vanishes with a one-bar delay without a reason in the hypothesis |
| 7 | Parameter selection | Grid, versions, dates | Where does the chosen cell lie? What do its neighbours show? | Chosen at the edge, or best of its grid | Trial count denied although tuning is visible |
| 8 | Out-of-sample integrity | Freeze date, number of looks | Were rules changed after the reserved data was seen? | Short reserved period | Reserved data reused, or used for choosing |
| 9 | Benchmark choice | Benchmark and when it was chosen | Same dates, currency, dividends, exposure | Chosen after the result | Price index against a total-return strategy, presented as outperformance |
| 10 | Statistical uncertainty | Returns, trial count | Interval for the main figure; adjustment for trials; result without the best trades | Interval includes trivial values | Significance claimed without any test |
| 11 | Reproducibility | Code, data version, seed, settings | Rerun, or recompute headline figures from trades | Small differences, explained | Headline figure cannot be reproduced from the author's own files |

A *Fail* in areas 3, 4, 5 or 6 is normally **voiding**. A *Fail* in area 1 is
voiding if affected trades matter to the result; in area 11, if no version of the
figures can be reproduced.

## Trade trace

One row for each of at least five trades (best, worst, three drawn at random):

| Trade | Signal time | Latest input used, time known | Earliest possible fill | Claimed fill | Bar low-high | Inside? |
|---|---|---|---|---|---|---|

## Warning signs that justify a deeper look

| Sign | Often caused by |
|---|---|
| Annualized Sharpe ratio above about 3 at daily or slower frequency | Look-ahead, missing costs, smoothed prices |
| Almost no losing months | Stale prices, unrealised losses left out |
| Profit concentrated at open or close | Fill at the price that made the signal |
| Short side earns most in small companies | Borrowing cost and availability ignored |
| Result begins at a market low | Start date chosen |
| Round numbers, no trade count | Summary written from memory |

These are reasons to look, not findings.

## Requesting missing evidence

Ask for the item, say which area it decides, and what the status will be without
it. Example: "Please send the dates on which you first looked at 2023-2025
returns. Without them, out-of-sample integrity is *not verifiable* and the
disposition stays at *Exploratory result* or lower."
