---
name: volatility-estimation
description: Estimates the volatility of returns - sample standard deviation, rolling and exponentially weighted (EWMA) volatility, range-based estimators (Parkinson, Garman-Klass) - and annualizes it with stated assumptions, showing window, frequency, demeaning choice and the uncertainty of the estimate. Use when a user asks for historical or realized volatility, annualized volatility, rolling or EWMA volatility, or a volatility input for risk, sizing or Sharpe ratios. Not for chart-based volatility indicators like ATR and Bollinger Bands (volatility-analysis), option implied volatility, or volatility forecasting models beyond EWMA.
license: MIT
metadata:
  version: "0.2.1"
---

# Volatility Estimation

Produces a **volatility estimate with its specification and uncertainty**:
which returns, which estimator, which window, which annualization, and how
much the number could move with a different reasonable choice. Volatility
is an input to Sharpe ratios, VaR, position sizing and portfolio risk;
small convention differences (window, frequency, annualization) change it
materially.

**Never broken:** every volatility figure states its estimator, window,
frequency and annualization factor; historical volatility is not presented
as a forecast.

## When to use

- "How volatile has X been?", "Annualized vol?", "Rolling vol?"
- A volatility input for another skill.

## When not to use

- ATR, Bollinger Bands, chart volatility regimes → `volatility-analysis`.
- Implied volatility from options: needs option prices and a pricing model;
  outside this skill.
- Formal forecasting models (GARCH and similar): mention as an option;
  not implemented here.

## Inputs

### Required

| Input | If missing |
|---|---|
| Return series (or prices to compute them) with frequency | Stop and ask |
| Purpose (description, risk input, comparison) | Default: description |

### Optional

| Input | What it improves |
|---|---|
| OHLC data | Range-based estimators |
| Preferred window or λ | Matches the user's practice |

### Data requirements and alternatives

- Minimum: about 20 returns for a rough estimate; 60+ for something
  usable; more for comparisons.
- **Code or spreadsheet:** compute there (`references/volatility-estimators.md`
  has spreadsheet forms).
- **Neither:** feasible by hand only for very short series; show steps or
  say it cannot be done reliably.
- **No file access:** the user pastes dated prices or returns (open, high, low
  and close for range-based estimators).
- **No browsing:** not needed; all inputs come from the user.

## Workflow

1. **Get returns** (`return-calculation`): log returns by default for
   volatility; flag gap returns and exclude them or state their treatment.
2. **Choose the estimator** (Methods) and window.
3. **Compute** the per-period estimate.
4. **Annualize:** multiply by √P, stating P. Note the independence
   assumption.
5. **Uncertainty:** report an approximate confidence interval (reference)
   and the range of results across nearby windows (e.g. 20, 60, 120 bars).
6. **Context:** compare with the series' own history (percentile) if long
   enough.
7. **Report** (Output).

**Stop and ask the user when:** returns contain unexplained jumps that may be
data errors or unadjusted corporate actions; the periods per year for
annualization are unclear (24-hour markets, irregular sessions); or the user
wants a forecast of future volatility, which this skill does not make.

## Methods and decision criteria

| Estimator | Use when | Note |
|---|---|---|
| Sample standard deviation, fixed window | Default, transparent | Equal weights; drops old data abruptly |
| EWMA (λ = 0.94 daily is a common convention) | Recent conditions matter more | Reacts quickly; λ is a choice |
| Parkinson (high–low) | OHLC available, no big gaps | More efficient with continuous trading; ignores overnight gaps |
| Garman–Klass | OHLC available | Uses open and close too; still ignores gaps between sessions |

Demeaning: for daily returns, subtracting the mean barely changes the
result; for longer horizons it can. State whether the mean was removed.

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- Specification with every figure.
- Annualization by √P assumes independent returns; autocorrelated returns
  (common in illiquid assets and smoothed valuations) make it understate
  risk. Say so when relevant.
- Volatility estimated in calm periods understates stress risk.

## Output

1. **Estimate:** per-period and annualized, estimator, window, frequency,
   P, demeaning choice, data period.
2. **Uncertainty:** approximate interval and window sensitivity.
3. **Context:** percentile vs history, recent trend.
4. **Limitations.**

## Limitations and failure conditions

- Past volatility is not a forecast; volatility changes abruptly.
- Range estimators are biased low when there are overnight gaps or
  discrete trading.
- Short samples give wide uncertainty.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `return-calculation`, `volatility-analysis`,
  `risk-adjusted-performance`, `var-cvar-estimation`,
  `portfolio-risk-decomposition`
