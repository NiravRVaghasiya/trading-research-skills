---
name: backtest-reporting
description: Writes a complete, honest backtest report - assumptions, data, costs, total return, CAGR, volatility, drawdown, Sharpe, Sortino, Calmar, win rate, profit factor, expectancy, exposure, turnover, benchmark comparison, uncertainty, bias status and limitations - with each metric defined and unsuitable ones withheld. Use when a user asks to write up, summarise or interpret backtest results, what a profit factor or expectancy means, or wants a results table checked for missing context. Not for running the simulation (event-driven-backtest, vectorized-backtest), an independent audit (backtest-audit) or live account statements.
license: MIT
metadata:
  version: "0.1.4"
---

# Backtest Reporting

Produces a **backtest report** that lets a reader judge the result without
asking the author anything. The numbers are the easy part. What makes them
usable is the sample size, costs, number of variants tried and what was not
checked.

**Never broken:** every page, table and headline figure is labelled
*historical simulation*. It is not live performance and not an expectation of
future returns.

## When to use

- A backtest is finished and reconciled.
- Interpreting someone's results table.
- Deciding which metrics a sample can support.

## When not to use

- No run exists → `backtest-design`.
- The ledger has not been checked → `backtest-accounting-review` first.
- Choosing between strategies → `strategy-comparison`.

## Inputs

### Required

| Input | If missing |
|---|---|
| Net returns or equity curve with dates | Stop and ask |
| Test assumptions: timing, costs, sizing, universe | Ask; list gaps at the top of the report |

### Optional

| Input | What it improves |
|---|---|
| Trade list | Trade statistics |
| Benchmark and cash series | Relative results, Sharpe |
| Number of variants tried; development and reserved dates | Correct weight of evidence |

### Data requirements and alternatives

- Formulas, spreadsheet versions and minimum samples are in
  `references/metric-definitions.md`.
- **Code or spreadsheet:** compute there. **Neither:** compute trade
  statistics for a short list by hand; mark the rest *Unavailable*.
- **No file access:** the user pastes trades or periodic returns.
- **No browsing:** not needed; fees, calendars and benchmark data come from
  the user or are labelled *Estimated*.

## Workflow

1. **Confirm status:** plan followed? ledger reconciled? Note deviations.
2. **Collect context first:** strategy version, data, period, costs, fills,
   variants tried.
3. **Decide which metrics the sample supports** (Methods) before computing.
4. **Compute** net figures; show gross next to net once.
5. **Show development and reserved periods separately.** Never merge them into
   one headline.
6. **Add uncertainty:** Sharpe interval, win-rate interval, result without the
   best trades.
7. **Compare** with the benchmarks chosen in advance.
8. **State bias status** and unmodelled effects.
9. **Interpret:** what drives the result, where it fails, what would change
   the view.
10. **Write the headline last,** with its main weakness in the same paragraph.

**Stop and ask the user when:** they want a figure removed because it is
unflattering, or simulated results presented as a track record.

## Methods and decision criteria

| Sample | Report | Withhold or mark unreliable |
|---|---|---|
| Under 1 year | Total return, drawdown, trade list | CAGR, annualized ratios |
| Under 30 trades | Each trade; counts | Win rate, profit factor and expectancy as evidence |
| 1-3 years | All, with wide intervals shown | Any claim about skill |
| Over 3 years and 100+ trades | All | Regimes absent from the sample |

**Reading metrics together**

| Pattern | Likely meaning |
|---|---|
| High win rate, low profit factor | Small gains, large losses |
| High Sharpe, low exposure, few trades | A handful of lucky periods possible |
| High return, high turnover | Depends on the cost model: show break-even |
| Good total, poor without the top 3 trades | Result rests on few events |
| Smooth curve, very high Sharpe | Look for look-ahead, stale prices or omitted costs before celebrating |

**Why an attractive result can be invalid:** few independent trades make luck
likely; unrealistic fills add a gain to every trade; weak data (survivors only,
missing delistings, bad prints) creates profits that never existed. Discuss
each explicitly.

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- Biases reported by name: look-ahead, survivorship, data snooping, selection,
  overfitting; each clean, found or not checked.
- State frequency, periods per year, risk-free rate and formula variant.
- Give the trial count beside the best result.
- Charts: start the axis honestly, use a log scale for long periods, mark the
  development and reserved parts.
- Never write "proven", "will return" or "expected return" for a simulated
  average.

## Output

**Backtest report**

1. **Headline:** result, benchmark, main weakness, status, "historical
   simulation".
2. **Strategy and version;** hypothesis.
3. **Data:** source, period, universe, quality, freshness.
4. **Assumptions:** timing, fills, costs, sizing, cash, leverage.
5. **Results table:** strategy and benchmarks; development and reserved
   periods; gross and net.
6. **Trade statistics.**
7. **Drawdowns:** depth, length, recovery.
8. **Uncertainty and sensitivity** completed.
9. **Bias status table.**
10. **Interpretation,** kept apart from facts.
11. **Not tested, missing information, limitations, risks.**
12. **Reproduction details:** files, versions, dates, trial count.

## Limitations and failure conditions

- A complete report can describe a worthless strategy; completeness is not
  quality of the idea.
- If inputs cannot be verified, say "as supplied, not verified" in the
  headline.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `risk-adjusted-performance`, `return-calculation`,
  `benchmark-selection`, `strategy-robustness-assessment`,
  `research-report-writing`
- Worked example: `examples/backtesting/breakout-ledger-synthetic.md`
- Template: `templates/backtest-report.md`
