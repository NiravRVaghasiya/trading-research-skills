---
name: portfolio-stress-testing
description: Runs scenario analysis and stress tests on a portfolio - historical scenarios replayed on today's holdings from user-supplied episode returns, hypothetical shocks to factors (equities, rates, spreads, currencies, commodities, volatility) applied through stated sensitivities, correlation-breakdown and liquidity stresses, and reverse stress tests that find the shock size that breaches a loss limit - and reports estimated losses by holding and factor with every assumption shown. Use when a user asks "what happens to my portfolio if markets fall 30%?", "how would this portfolio have done in a past crisis?", "what loss breaks my limit?", "stress test these holdings" or "scenario analysis". Not for statistical VaR (var-cvar-estimation), single-event scenario mapping (event-impact-scenarios) or forecasting losses.
license: MIT
metadata:
  version: "0.1.1"
---

# Portfolio Stress Testing and Scenario Analysis

Produces a **stress report**: for each scenario, the estimated portfolio
loss, which holdings and factors drive it, and how the loss compares with
the user's limits; plus a reverse stress test showing what it would take to
breach them. Stress tests ask "what if", not "what will"; their value lies
in revealing exposures that averages hide.

**Never broken:** historical scenario returns come from data the user
supplies or the assistant retrieves and cites. Crisis returns are never
recalled from memory or invented; a scenario without data is marked
*Hypothetical* and its shocks are stated as assumptions.

## When to use

- "What if equities fall 30% and spreads widen?"
- Replaying a past crisis on today's holdings.
- Finding the shock that breaches a loss limit.
- Before adding leverage or a concentrated position.

## When not to use

- Probability-based tail loss → `var-cvar-estimation`.
- Scenarios for one scheduled event → `event-impact-scenarios` (its scenarios
  can feed this skill).
- Forecasting next year's loss → outside this skill.

## Inputs

### Required

| Input | If missing |
|---|---|
| Holdings with values (dated) | Stop and ask |
| Scenarios: historical episodes with returns, or hypothetical shocks | Ask; else offer the standard hypothetical set (Methods), labelled |

### Optional

| Input | What it improves |
|---|---|
| Sensitivities per holding (beta, duration, spread duration, currency) | Hypothetical shocks |
| Return history for holdings or proxies over past episodes | Historical replay |
| Loss limits | Breach checks and reverse stress |
| Leverage, margin terms | Forced-selling effects |
| Liquidity data (average daily volume) | Liquidity stress |

### Data requirements and alternatives

- **Code or spreadsheet:** shocks × sensitivities × values per holding.
- **No code:** a dozen holdings and five scenarios are manageable by hand.
- **No episode data:** use hypothetical shocks only; mark historical replay
  *Unavailable*.
- **Holdings that did not exist in an episode:** use a stated proxy and
  label the result *Proxy*.
- **No file access:** the user pastes holdings, values and sensitivities.
- **No browsing:** not needed; moves in historical episodes come from the user
  or replay is marked *Unavailable*.

## Workflow

1. **Record holdings** and the valuation date.
2. **Map exposures:** each holding's sensitivity to each factor, labelled
   *Measured* (from holdings data) or *Estimated* (from regressions or
   proxies) (`references/scenario-design.md`).
3. **Define scenarios:** historical (episode dates and the supplied returns),
   hypothetical (shock sizes), and at least one combining shocks that hurt
   this portfolio most.
4. **Compute losses:** holding by holding; sum to portfolio; attribute by
   factor.
5. **Apply second-order effects** where relevant: correlations rising
   toward one, liquidity haircuts, margin calls forcing sales.
6. **Compare with limits** and with the portfolio's VaR, if supplied.
7. **Reverse stress test:** scale the worst scenario until the loss reaches
   the limit; report the scale factor.
8. **Report** with assumptions and what was not covered.

**Stop and ask the user when:** large holdings have no sensitivity or proxy,
or a scenario's data source is unknown.

## Methods and decision criteria

```text
Linear loss_i ≈ value_i × Σ_f (sensitivity_i,f × shock_f)
Bond:   Δprice ≈ − duration × Δyield + ½ × convexity × Δyield²
Credit: Δprice ≈ − spread duration × Δspread
Equity: Δprice ≈ beta × market shock
Currency: Δvalue (base) ≈ value × FX change
Reverse stress: k = loss limit ÷ loss(scenario)   (k < 1 means the scenario already breaches)
```

Standard hypothetical set (illustrative; the user may replace):

| Scenario | Shocks |
|---|---|
| Equity crash | Equities −30%, credit spreads +200 bp, volatility doubles |
| Rates shock | Yields +200 bp across the curve, equities −10% |
| Stagflation | Equities −20%, yields +150 bp, commodities +30% |
| Base-currency rally | Foreign currencies −15% against base |
| Correlation breakdown | All pairwise correlations set to 0.9; volatilities ×1.5 |

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- Distinguish **measured** exposure (from holdings) and **estimated**
  exposure (from models or proxies) in every table.
- Linear approximations understate losses on options and large moves; flag
  non-linear holdings.
- Historical replay assumes today's holdings behave like their past
  returns or proxies; say so.
- Missing holdings, stale prices and unknown sensitivities are listed with
  their value at risk of being missed.

## Output

1. **Summary:** worst scenario, loss, main driver, limit status.
2. **Scenario table:** scenario, type, shocks, portfolio loss (amount and
   percent), breach.
3. **Attribution:** loss by holding and by factor for the worst scenarios.
4. **Reverse stress result.**
5. **Assumptions:** exposures (measured or estimated), proxies, linearity.
6. **Not covered and limitations.**

## Limitations and failure conditions

- The next crisis will differ from every scenario.
- Correlations, liquidity and volatility change together in stress;
  separate shocks understate joint effects.
- Results are only as good as the sensitivities.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `var-cvar-estimation`, `event-impact-scenarios`,
  `exposure-concentration`, `liquidity-risk`, `leverage-risk`,
  `correlation-risk`, `risk-limits`
