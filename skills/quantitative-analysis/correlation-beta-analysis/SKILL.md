---
name: correlation-beta-analysis
description: Measures co-movement between return series - covariance, Pearson and rank (Spearman) correlation, rolling correlation, beta and alpha against a benchmark by regression, with standard errors and R-squared - using properly aligned, synchronous returns and a stated benchmark, frequency, window and risk-free rate. Use when a user asks how correlated two assets are, for a beta, alpha, a correlation matrix, diversification between holdings, or whether a relationship is stable. Not for portfolio risk contributions (portfolio-risk-decomposition), multi-factor exposure models (factor-exposure-analysis) or pairs-trading rules (strategy-research).
license: MIT
metadata:
  version: "0.2.1"
---

# Correlation and Beta Analysis

Produces **correlation, covariance, beta and alpha estimates with their
uncertainty and stability**. These numbers drive diversification and hedging
judgements, but they are noisy, unstable over time and easily distorted by
misaligned data: correlations between markets that close at different times
are systematically understated, and correlations often rise in market
stress, exactly when diversification is needed.

**Never broken:** every estimate states its sample, frequency and window,
and is accompanied by an uncertainty measure; a beta is not reported
without its benchmark.

## When to use

- "How correlated are A and B?", "What's the beta of X?", "Alpha vs the
  index?"
- Correlation matrices for a set of holdings.
- Checking whether a relationship is stable over time.

## When not to use

- How much each holding contributes to portfolio risk →
  `portfolio-risk-decomposition`.
- Multi-factor exposures → `factor-exposure-analysis`.
- Cointegration and spread trading → strategy-research skills.

## Inputs

### Required

| Input | If missing |
|---|---|
| Two or more return series (or prices) | Stop and ask |
| Benchmark (for beta/alpha) | Ask; never assume one silently |
| Frequency and period | Use the overlapping period of the data |

### Optional

| Input | What it improves |
|---|---|
| Risk-free rate series | Excess-return regression (Jensen's alpha) |
| Exchange close times | Detects asynchronous data |

### Data requirements and alternatives

- Returns aligned on the same dates and, ideally, the same close times.
- At least 36 monthly or about 100 daily observations for usable
  estimates; report n always.
- **Code or spreadsheet:** spreadsheet forms in
  `references/correlation-beta-formulas.md`.
- **Neither:** feasible by hand only for very short series; state it.
- **No file access:** the user pastes dated returns for both series.
- **No browsing:** not needed; benchmark returns and the risk-free rate come
  from the user.

## Workflow

1. **Align returns** on common dates (intersection); report n and dropped
   dates. Check close-time asynchrony (`market-calendar-sessions`); for
   markets closing hours apart, prefer weekly returns or add a lagged term.
2. **Compute** covariance and correlation (Pearson; add Spearman when
   outliers are present).
3. **Beta and alpha** by regression of asset excess returns on benchmark
   excess returns; report standard errors, t-statistics and R².
4. **Stability:** rolling estimates (e.g. 36-month or 252-day windows) and
   the estimate in stressed sub-periods (e.g. the worst 10% of benchmark
   returns).
5. **Interpret** with uncertainty (Methods).
6. **Report** (Output).

**Stop and ask the user when:** fewer than 30 overlapping observations remain
after alignment; the two series close hours apart and the purpose needs
same-period correlation; or the benchmark for beta is not stated.

## Methods and decision criteria

- Correlation's approximate standard error near zero is 1/√n; values
  within ±2/√n of zero are not distinguishable from zero. For non-zero
  values use the Fisher transform interval (reference).
- Beta's 95% interval ≈ β ± 2 × SE(β).
- A beta near 1 with low R² is weak evidence of anything.
- Alpha is usually small relative to its standard error; report the
  t-statistic and avoid calling an insignificant alpha "outperformance".

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- State benchmark, frequency, window, n, risk-free rate.
- Watch asynchronous closes, stale prices and smoothed valuations (illiquid
  assets): all bias correlation and beta toward zero.
- Correlations estimated in calm periods understate stress co-movement.

## Output

1. **Estimates table:** pair or asset, correlation (and Spearman), beta, SE,
   alpha (per period and annualized), t-stat, R², n, period.
2. **Stability:** rolling range, stressed-period values.
3. **Data notes:** alignment, asynchrony, dropped dates.
4. **Interpretation** with uncertainty, and **limitations**.

## Limitations and failure conditions

- Correlation captures linear co-movement only.
- Estimates change with window and frequency; there is no single "true"
  correlation.
- Beta depends on the benchmark chosen.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `return-calculation`, `portfolio-risk-decomposition`,
  `market-calendar-sessions`, `risk-adjusted-performance`,
  `correlation-risk`
- Worked example: `examples/quantitative-analysis/performance-risk-synthetic.md`
