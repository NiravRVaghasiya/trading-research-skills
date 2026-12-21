---
name: return-calculation
description: Computes returns correctly from prices or values - simple and logarithmic returns, total returns with dividends, cumulative returns, annualized returns (CAGR and arithmetic), multi-asset portfolio returns, and rolling-window statistics - with explicit frequency, periods-per-year, missing-observation and compounding conventions, and shows formulas, inputs and units. Use whenever returns are needed for any analysis, when a user asks for performance over a period, annualized return, log vs simple returns, rolling returns, or to check a return figure. Not for risk-adjusted ratios (risk-adjusted-performance), volatility (volatility-estimation) or backtest construction (backtesting skills).
license: MIT
metadata:
  version: "0.2.1"
---

# Return Calculation

Produces **returns with their conventions stated**: which price series,
which formula, which frequency, how gaps and dividends were handled, and
how results were annualized. Almost every quantitative statistic starts
from returns, and many published errors come from mixing log and simple
returns, annualizing with the wrong periods per year, or ignoring
dividends and gaps.

**Never broken:** no return is reported without its period, frequency and
formula, and no result is stated that was not calculated.

## When to use

- Any analysis that needs returns as input.
- "What was the return over X?", "Annualize this", "Log or simple?"
- Checking a return figure someone else produced.

## When not to use

- Sharpe, Sortino, drawdown etc. → `risk-adjusted-performance`.
- Volatility → `volatility-estimation`.
- Simulated strategy returns → backtesting skills.

## Inputs

### Required

| Input | If missing |
|---|---|
| Price or value series with dates | Stop and ask |
| Whether prices are adjusted, and dividend data if total return is wanted | Ask; otherwise label as price return |

### Optional

| Input | What it improves |
|---|---|
| Periods-per-year convention | Annualization matches the user's practice |
| Weights and rebalancing rule | Portfolio returns |
| Cash flows into/out of an account | Separates investor flows from performance |

### Data requirements and alternatives

- **Code or spreadsheet:** compute there; formulas and spreadsheet forms in
  `references/return-formulas.md`.
- **Neither:** compute by hand for short series and show every step; for
  long series give spreadsheet steps and do not state results.
- Gaps: see `references/return-formulas.md` (returns across gaps).
- **No file access:** the user pastes dated prices or values, and dividends if
  total return is needed.
- **No browsing:** not needed; dividends and corporate actions come from the
  user.

## Workflow

1. **Confirm the price basis:** split-adjusted; dividend-adjusted or total
   return (with dividends), or price-only. State it.
2. **Choose the return type** (Methods). Default: simple returns for
   reporting and portfolio aggregation; log returns for time aggregation
   and some statistical work.
3. **Compute period returns.** Note any return that spans a gap (k
   sessions) and keep it flagged.
4. **Aggregate over time:** cumulative return by compounding simple returns
   or summing log returns.
5. **Annualize** only when the period is long enough to mean something
   (usually at least one year); for shorter periods report the period
   return and say why it is not annualized.
6. **Portfolio returns** (if needed): weighted simple returns with the
   stated rebalancing rule; weights drift between rebalances.
7. **Rolling statistics** (if needed): window length, step, and minimum
   observations stated; windows ending at t use data up to t only.
8. **Verify:** cumulative return from compounding equals end value ÷ start
   value − 1 (for a series without flows).
9. **Report** (Output).

**Stop and ask the user when:** the price basis (price-only or total return,
split-adjusted or not) cannot be determined; the series includes deposits or
withdrawals and the user wants performance (time-weighted or money-weighted
must be chosen first); or dates are irregular and the frequency is unclear.

## Methods and decision criteria

| Need | Use |
|---|---|
| Report performance; combine assets in a portfolio | Simple returns |
| Add returns over time; symmetric up/down treatment | Log returns |
| Long-run growth rate | CAGR (geometric) |
| Expected one-period return estimate | Arithmetic mean |
| Accounts with deposits and withdrawals | Time-weighted return (performance) or money-weighted / IRR (investor experience); say which |

The arithmetic mean exceeds the geometric mean when returns vary;
approximately, geometric ≈ arithmetic − variance / 2.

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- State: price basis, return type, frequency, periods per year, period
  start and end, gap handling.
- Do not annualize a few weeks of returns into a headline figure.
- Do not mix log and simple returns in one calculation.

## Output

1. **Return table:** period, start and end values, return, type, label.
2. **Cumulative and annualized** figures with formulas used.
3. **Conventions** (bullet list) and **gaps or flows** handled.
4. **Verification** result and **limitations**.

## Limitations and failure conditions

- Price-only returns understate total return for dividend payers.
- Annualized figures from short or unusual periods are not representative.
- Survivorship in the input universe biases average returns upward.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `volatility-estimation`, `risk-adjusted-performance`,
  `corporate-action-adjustments`, `missing-data-analysis`
- Worked example: `examples/quantitative-analysis/performance-risk-synthetic.md`
