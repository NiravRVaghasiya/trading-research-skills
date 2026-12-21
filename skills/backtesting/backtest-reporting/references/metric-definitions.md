# Backtest metric definitions

| Field | Value |
|---|---|
| Scope | Definition, formula, reading and minimum sample for common backtest metrics |
| Used by | `backtest-reporting` |
| Version | 0.1.0 |
| Last reviewed | 2026-12-20 |

Notation: E equity; R(t) net period return; P periods per year; n periods; y =
n / P years; R_f risk-free return per period. All figures are net of costs.

## Return and risk

| Metric | Formula | Reading | Needs |
|---|---|---|---|
| Total return | E(end) / E(start) − 1 | Whole period | Any |
| CAGR | (E(end) / E(start))^(1/y) − 1 | Steady rate with the same end value | ≥ 1 year |
| Annualized volatility | stdev(R) × √P | Size of variation | ≥ 60 periods |
| Maximum drawdown | min(E(t) / max E(s ≤ t) − 1) | Worst fall from a peak; grows with sample length | Any |
| Sharpe | mean(R − R_f) / stdev(R − R_f) × √P | Excess return per unit of variation | ≥ 1 year; standard error ≈ 1 / √y for modest values |
| Sortino | (mean(R) − MAR) × P / (√(Σ min(0, R − MAR)² / n) × √P) | As Sharpe, downside only; state MAR, the minimum acceptable return | As Sharpe |
| Calmar | CAGR / \|maximum drawdown\| | Return per unit of worst fall | ≥ 3 years |

CAGR check (*Synthetic*): 10,000 → 13,310 in 3 years: 1.331^(1/3) − 1 = 10.0%.
Annualizing a quarter's 8% gives 1.08⁴ − 1 = 36%, which is arithmetic, not
evidence. Withhold it.

## Trade statistics

```text
Win rate      = winning trades / closed trades
Profit factor = Σ profits / |Σ losses|
Average win W, average loss L (as a positive number)
Expectancy    = win rate × W − (1 − win rate) × L  = average profit per trade
```

*Synthetic* ten trades: +120, −60, −45, +210, −80, +30, −55, +95, −70, −40.

| Metric | Value |
|---|---|
| Win rate | 4 / 10 = 40% |
| Average win / loss | 113.75 / 58.33 |
| Profit factor | 455 / 350 = 1.30 |
| Expectancy | 0.4 × 113.75 − 0.6 × 58.33 = 10.50 |
| Total without the best trade | 105 − 210 = −105 |

A profit factor of 1.30 looks acceptable, yet one trade provides more than the
whole profit.

Spreadsheet, profits in B2:B11: `=COUNTIF(B2:B11,">0")/COUNT(B2:B11)`,
`=SUMIF(B2:B11,">0")/-SUMIF(B2:B11,"<0")`, `=AVERAGE(B2:B11)`.

Conventions to state: are open trades excluded, how are break-even trades
counted, are profits in currency or % of equity? Currency figures from a
growing account give later trades more weight.

## Activity

| Metric | Formula | Reading |
|---|---|---|
| Exposure, time | Periods with a position / all periods | Share of time at risk |
| Exposure, average | Mean of gross weight | Amount at risk; use it for the equal-exposure benchmark |
| Turnover (traded value) | (buys + sells) over a year / average equity | Multiply by cost per side for annual drag |
| Trade count | Closed round trips | Independent count is lower if trades overlap |

Some sources halve turnover (one-way). State the version.

## Relative to a benchmark

| Metric | Formula |
|---|---|
| Excess return | CAGR − benchmark CAGR, same dates |
| Beta, alpha | Regression of excess returns on the benchmark's excess returns |
| Tracking error | stdev(R − R_b) × √P |
| Information ratio | mean(R − R_b) × P / tracking error |

## Common mistakes

- √252 applied to weekly or monthly returns.
- Sharpe on days in the market only, which drops the flat days.
- Maximum drawdown from closed trades, hiding losses on open positions.
- Comparing drawdowns of periods of different length.
