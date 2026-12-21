---
name: risk-budgeting
description: Sets and monitors a risk budget - how much of a portfolio's total volatility, tracking error or tail risk each holding, sleeve, strategy or asset class is allowed to contribute - then compares actual risk contributions with the budget, flags overspends, and proposes weight changes that would restore it, with the covariance assumptions and their uncertainty stated. Use when a user asks "how should risk be split across these sleeves?", "which part of my portfolio is using too much risk?", "set up a risk budget" or "risk parity across asset classes". Not for computing contributions alone (portfolio-risk-decomposition), hard limits and breach handling (risk-limits) or general weighting schemes (portfolio-construction).
license: MIT
metadata:
  version: "0.1.1"
---

# Risk Budgeting

Produces a **risk-budget report**: the budget (share of total risk allowed
per unit), actual contributions measured the same way, the gap, and
weight changes that would close it. Capital weights hide where risk sits;
the budget makes that choice explicit and checkable.

**Never broken:** the budget is the user's policy. The skill proposes budget
shapes only as labelled alternatives and never presents one as correct for
the user.

## When to use

- Deciding how much risk each sleeve, strategy or asset class may use.
- Monthly or quarterly check of actual against budgeted risk.
- Converting a risk budget into capital weights.

## When not to use

- Just "which holdings drive risk?" → `portfolio-risk-decomposition`.
- Hard limits, breaches and escalation → `risk-limits`.
- Picking a weighting scheme for a new portfolio → `portfolio-construction`.

## Inputs

### Required

| Input | If missing |
|---|---|
| Units to budget (holdings, sleeves, strategies) and current weights | Stop and ask |
| Risk measure: volatility, tracking error or expected shortfall | Ask; default volatility |
| Return history or covariance matrix with source and window | Stop and ask |
| The budget, or a request to propose alternatives | Ask |

### Optional

| Input | What it improves |
|---|---|
| Benchmark | Budget in tracking error |
| Tolerance band around each budget | Fewer needless trades |
| Total risk target | Scaling the whole portfolio |

### Data requirements and alternatives

- **Code or spreadsheet:** contributions from wᵢ(Σw)ᵢ ÷ σp; solving weights
  for a budget needs iteration.
- **No code:** for two or three units, contributions by hand; weights for a
  budget by trial and error, labelled approximate.
- **No browsing:** works from supplied data only.
- **No file access:** the user pastes weights, and volatilities with
  correlations or a return table.

## Workflow

1. **Define units and measure,** with window and frequency.
2. **State the budget** in percent of total risk per unit, plus tolerance
   bands; or propose alternatives (equal risk, risk proportional to
   conviction, fixed sleeve shares) labelled as options.
3. **Measure actual contributions** with the Euler method (contribution =
   weight × marginal risk; contributions sum to total risk).
4. **Compare:** actual minus budget per unit; flag those outside the band.
5. **Find the cause:** weight drift, a volatility change, or a correlation
   change. Each needs a different response.
6. **Solve weights** that meet the budget (iterate), within the user's
   constraints; report the turnover needed.
7. **Test robustness:** recompute with another estimation window; if the
   flags change, say the budget check is estimate-sensitive.
8. **Report** and hand breaches of hard limits to `risk-limits`.

**Stop and ask the user when:** the budget does not add to 100%, the units
overlap (a fund and its holdings), or meeting the budget needs leverage
the user has not allowed.

## Methods and decision criteria

```text
Marginal risk  MRᵢ = (Σw)ᵢ ÷ σp
Contribution   RCᵢ = wᵢ × MRᵢ ;  Σ RCᵢ = σp
Share          %RCᵢ = RCᵢ ÷ σp
Budget weights (iteration): wᵢ ← wᵢ × (budgetᵢ ÷ %RCᵢ)^k, renormalise, repeat (k = 0.5 damps oscillation)
```

| Decision | Rule (default) | User can change? |
|---|---|---|
| Overspend | %RC above budget by more than 5 points | Yes |
| Act on it | Overspend in two consecutive checks, or above 10 points once | Yes |
| Estimate-sensitive | Flag changes between two estimation windows | No |

*Synthetic:* two sleeves, 60% equities (vol 16%) and 40% bonds (vol 6%),
correlation 0.1. Contributions: equities 92%, bonds 8% of total risk. A
50/50 risk budget needs about 27% equities and 73% bonds (by iteration).

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- Contributions depend on estimated correlations, which rise in stress;
  show a stressed-correlation version.
- A volatility budget ignores tail and liquidity risk; say so, or budget
  expected shortfall too.
- Look-ahead: historical checks use estimates available at each check date.

## Output

1. **Summary:** where risk is over or under budget.
2. **Budget table:** unit, weight, budget, actual %RC, gap, flag.
3. **Causes:** drift, volatility or correlation.
4. **Weights that meet the budget** and turnover.
5. **Robustness** across windows and stressed correlations.
6. **Limitations.**

## Limitations and failure conditions

- Equal risk shares do not mean equal losses in a crisis.
- Budgets built on short windows chase recent volatility.
- Leverage needed to reach a return target with a low-risk-heavy budget
  adds its own risks (`leverage-risk`).

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `portfolio-risk-decomposition`, `risk-limits`,
  `portfolio-construction`, `volatility-targeting`, `leverage-risk`
