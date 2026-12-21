---
name: portfolio-risk-decomposition
description: Computes portfolio volatility from weights and a covariance matrix and breaks it down into each holding's marginal, component and percentage risk contribution (Euler decomposition), showing how weights, volatilities and correlations combine - including why equal capital weights are not equal risk - and how sensitive the result is to the covariance estimate. Use when a user asks how risky a portfolio is, which holdings drive its risk, risk contribution, diversification benefit, or needs inputs for risk budgeting. Not for choosing weights (portfolio-construction, portfolio-optimization), risk budgets (risk-budgeting), setting limits (risk-limits) or estimating a single asset's volatility (volatility-estimation).
license: MIT
metadata:
  version: "0.2.1"
---

# Portfolio Risk Decomposition

Produces **portfolio volatility and each holding's share of it**. Capital
weights hide where risk comes from: a 20% position in a volatile asset that
is highly correlated with the rest can contribute far more than 20% of the
risk. The decomposition is exact arithmetic given the inputs; the inputs
(volatilities and correlations) are uncertain estimates, so the result is
only as good as they are.

**Never broken:** results state the covariance estimation window and
frequency, and are labelled as estimates that change when correlations
change, especially in stress.

## When to use

- "Which holdings drive my portfolio's risk?", "Risk contribution?"
- "How much does diversification help?"
- Inputs for risk budgeting or comparing allocations.

## When not to use

- Choosing weights or optimizing → `portfolio-construction`,
  `portfolio-optimization`; setting a risk budget → `risk-budgeting`.
- Limits and policies → `risk-limits`.
- Single-asset volatility → `volatility-estimation`.

## Inputs

### Required

| Input | If missing |
|---|---|
| Holdings and weights (or values) | Stop and ask |
| Return history for each holding, or volatilities and correlations | Ask; without them only capital weights can be described |

### Optional

| Input | What it improves |
|---|---|
| Covariance window and frequency preference | Matches the user's practice |
| Stressed-period dates | Stress-correlation comparison |

### Data requirements and alternatives

- Covariance estimated from aligned returns (`correlation-beta-analysis`);
  the number of observations should be several times the number of assets,
  otherwise the matrix is unreliable (and can be singular).
- **Code or spreadsheet:** matrix formulas in
  `references/risk-contribution.md`.
- **Neither:** two or three holdings can be done by hand and shown; more
  cannot be done reliably by hand.
- **No file access:** the user pastes weights, and returns or volatilities
  with correlations.
- **No browsing:** not needed; all inputs come from the user.

## Workflow

1. **Weights:** current market-value weights summing to 1 (state treatment
   of cash, leverage and shorts).
2. **Covariance:** from aligned returns at a stated frequency and window, or
   from given volatilities and correlations; annualize consistently.
3. **Portfolio volatility** σ_p = sqrt(wᵀ Σ w).
4. **Contributions:** marginal, component and percentage for each holding;
   check that components sum to σ_p and percentages to 100%.
5. **Diversification:** compare σ_p with the weighted sum of individual
   volatilities.
6. **Sensitivity:** recompute with a stressed correlation assumption (e.g.
   all correlations raised toward 1, or estimated over a stress period) and
   with a different window.
7. **Report** (Output).

**Stop and ask the user when:** weights do not sum to 1 and the treatment of
cash, leverage or shorts is not stated; there are fewer return observations
than about three times the number of holdings, so the covariance matrix is
unreliable; or supplied correlations do not form a valid matrix (for example,
a portfolio variance below zero for some weights).

## Methods and decision criteria

- A holding with a negative component contribution reduces portfolio risk
  (a hedge) at current weights.
- Percentage contribution far above capital weight: the holding is a risk
  concentration.
- Diversification ratio = Σ wᵢσᵢ / σ_p (≥ 1 for long-only portfolios);
  higher means more diversification benefit.

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- State window, frequency, annualization, n, treatment of cash and shorts.
- Contributions are marginal and local: they describe small weight changes
  at current weights, not what happens after large changes.
- Correlations tend to rise in stress; show the stressed case.

## Output

1. **Portfolio volatility** (annualized) with specification.
2. **Contribution table:** holding, weight, volatility, marginal
   contribution, component contribution, % of risk.
3. **Diversification ratio.**
4. **Sensitivity:** stressed and alternative-window results.
5. **Limitations.**

## Limitations and failure conditions

- Volatility-based decomposition ignores tail dependence and non-linear
  positions (options).
- Estimated correlations are noisy, especially with many assets and short
  histories.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `correlation-beta-analysis`, `volatility-estimation`,
  `var-cvar-estimation`
- Worked example: `examples/quantitative-analysis/portfolio-risk-contribution-synthetic.md`
