---
name: var-cvar-estimation
description: Estimates Value at Risk and Conditional Value at Risk (expected shortfall) for a position or portfolio by historical simulation, parametric (normal) and, where justified, Monte Carlo methods, with stated confidence level, horizon, sign convention and sample, and checks the estimate against realized losses (VaR exceedance count). Explains small-sample and fat-tail limits plainly. Use when a user asks for VaR, CVaR, expected shortfall, tail risk, "how much could I lose on a bad day", or a tail-loss input for risk limits. Not for setting risk limits (risk-limits), stress scenarios (portfolio-stress-testing) or volatility alone (volatility-estimation).
license: MIT
metadata:
  version: "0.2.1"
---

# VaR and CVaR Estimation

Produces **tail-loss estimates with their method, assumptions and
reliability**. VaR answers "a loss this large or larger should happen on
only X% of periods, if the past is representative"; CVaR answers "and when
it does, how large on average?" Both are easy to compute and easy to
over-trust: they depend entirely on the sample and model, and say nothing
about losses beyond the sample's worst days.

**Never broken:** VaR is never described as a maximum loss; every figure
states confidence level, horizon, method, sample period and sign
convention.

## When to use

- "What's the VaR / CVaR / expected shortfall?"
- "How much could this lose on a bad day/week?"
- A tail-loss input for limits or sizing.

## When not to use

- Setting the limits → `risk-limits`.
- Hypothetical scenarios (e.g. "rates +200bp") → stress-testing skills.
- Volatility only → `volatility-estimation`.

## Inputs

### Required

| Input | If missing |
|---|---|
| Returns of the position or portfolio (or holdings and asset returns) | Stop and ask |
| Confidence level and horizon | Default 95% and 1 period; state it |
| Position value (to express VaR in currency) | Report in % only |

### Optional

| Input | What it improves |
|---|---|
| Longer history including stressed periods | More credible tail estimates |
| Holdings and weights | Portfolio VaR from asset returns |

### Data requirements and alternatives

- Historical VaR at 95% needs enough observations for the tail to contain
  several points: with 250 observations, the 5% tail holds about 12; at 99%,
  about 2–3 (unreliable).
- **Code or spreadsheet:** formulas in `references/var-methods.md`.
- **Neither:** sorting a short list of returns by hand is feasible; show it
  and its small-sample limits.
- **No file access:** the user pastes the returns and the portfolio value.
- **No browsing:** not needed; all inputs come from the user.

## Workflow

1. **Define:** confidence level c, horizon h, sign convention (VaR as a
   positive loss number), units (% and currency).
2. **Prepare returns** at the horizon's frequency if possible; otherwise
   state the scaling used to reach h (reference).
3. **Historical VaR and CVaR:** empirical quantile and tail mean of losses.
4. **Parametric VaR and CVaR** (normal) for comparison.
5. **Compare** the two: a large gap signals fat tails or skew.
6. **Backtest** (if enough history): count periods where the loss exceeded
   the VaR estimated beforehand; compare with the expected (1 − c) × n.
7. **Report** (Output).

**Stop and ask the user when:** the confidence level, horizon or portfolio
value is not given; there are fewer than about 250 observations for a 99%
historical estimate (only two or three losses would lie beyond it); or the
portfolio holds options or other non-linear positions, where return-based VaR
misstates the risk.

## Methods and decision criteria

| Method | Strength | Weakness |
|---|---|---|
| Historical simulation | No distribution assumed; captures fat tails present in the sample | Only as good as the window; ignores anything worse than the sample |
| Parametric normal | Smooth, needs few inputs | Understates tails for most financial returns |
| Monte Carlo | Flexible for non-linear positions | Only as good as the model; adds model risk |

Exceedance check: with c = 95% over 250 periods, about 12–13 exceedances
are expected; many more suggests the model understates risk.

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- State c, h, method, sample period, n, sign convention, scaling.
- Quantile definitions differ between tools (interpolation); state the one
  used.
- Square-root-of-time scaling assumes independent returns; label scaled
  figures.
- Never call VaR a worst case.

## Output

1. **Table:** method, VaR (% and currency), CVaR, c, h, sample, n.
2. **Comparison** of methods and tail-shape note.
3. **Exceedance backtest** (if done).
4. **Limitations** in plain words.

## Limitations and failure conditions

- VaR says nothing about the size of losses beyond it; CVaR helps but is
  still bounded by the sample.
- Calm-period samples understate risk; regime changes break all methods.
- Portfolio VaR from historical asset returns assumes current weights over
  the whole sample.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `volatility-estimation`, `return-distribution-analysis`,
  `portfolio-risk-decomposition`, `risk-adjusted-performance`
- Worked example: `examples/quantitative-analysis/performance-risk-synthetic.md`
