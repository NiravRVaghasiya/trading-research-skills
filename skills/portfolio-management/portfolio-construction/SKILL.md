---
name: portfolio-construction
description: Builds and compares candidate portfolios and asset allocations from the user's own stated objective, horizon, constraints and risk limits - strategic and tactical allocation, weighting schemes (equal weight, market-cap, inverse volatility, risk parity, minimum variance, conviction-capped), position and sector caps, cash and currency policy - and shows each candidate's expected risk, concentration and trade-offs instead of naming one "right" portfolio. Use when a user asks "how should I weight these holdings?", "what asset allocation fits these constraints?", "equal weight or risk parity?" or "turn this watch list into a portfolio". Not for mean-variance optimisation in depth (portfolio-optimization), sizing one trade (position-sizing) or personalised financial advice.
license: MIT
metadata:
  version: "0.1.1"
---

# Portfolio Construction and Asset Allocation

Produces a **construction comparison**: two to four candidate portfolios
built from the user's universe and rules, each with weights, expected risk,
risk contributions, concentration and turnover, and a plain statement of
what each candidate assumes. The user chooses; the skill shows the
trade-offs.

**Never broken:** objectives, constraints and limits are the user's, stated
in writing before weights are built. Without them the output is a set of
labelled illustrations, never a recommendation for that person.

## When to use

- Turning a list of holdings or asset classes into weights.
- Comparing weighting schemes.
- Setting a strategic allocation with ranges for tactical moves.

## When not to use

- Formal mean-variance or constrained optimisation → `portfolio-optimization`.
- How much to risk on one trade → `position-sizing`.
- Allocating a risk budget across sleeves → `risk-budgeting`.
- When to trade back to targets → `rebalancing`.
- Personalised advice on what a person should own → outside the bundle;
  present alternatives and assumptions instead.

## Inputs

### Required

| Input | If missing |
|---|---|
| Universe (holdings or asset classes) | Stop and ask |
| Objective and horizon in the user's words | Ask; else produce illustrations only, labelled so |
| Constraints: long-only or not, leverage, max weight per holding and group, cash | Ask; else use the stated illustrative defaults and label them |

### Optional

| Input | What it improves |
|---|---|
| Return history or volatility and correlation estimates | Risk of each candidate |
| Expected returns with their source | Return trade-offs (labelled *Estimated*) |
| Current portfolio | Turnover and transition cost |
| Benchmark | Active risk |
| Tax, currency or liquidity constraints | Feasibility |

### Data requirements and alternatives

- **Code or spreadsheet:** compute weights and portfolio volatility with
  `=MMULT` or code (`references/allocation-methods.md`).
- **No code:** equal weight and inverse volatility can be done by hand;
  minimum variance and risk parity need iteration, so mark them
  *Not computed*.
- **No return data:** build capital weights only; risk is *Unavailable*.
- **No browsing:** works from the user's universe and data only.
- **No file access:** the user pastes the universe, constraints and returns or
  volatilities.

## Workflow

1. **Write the brief:** objective, horizon, constraints, limits, benchmark,
   base currency. Repeat it back to the user.
2. **Check the universe:** duplicates, overlapping funds (look through to
   holdings if supplied), missing data, liquidity.
3. **Choose two to four schemes** suited to the brief (Methods).
4. **Build weights** for each, then apply caps and redistribute the excess
   proportionally. Record every cap that binds.
5. **Measure each candidate:** volatility, risk contributions
   (`portfolio-risk-decomposition` method), concentration (effective number
   of holdings), largest group exposure, turnover from the current portfolio.
6. **Stress the inputs:** recompute with correlations raised (for example
   +0.2) and volatilities from a different window; report how much weights
   and risk move.
7. **Compare** in one table; state what each candidate assumes and when it
   would do badly.
8. **Hand over** limits to `risk-limits` and the rebalancing rule to
   `rebalancing`.

**Stop and ask the user when:** constraints conflict (for example max weight
5% with only ten holdings fully invested), or the user asks which portfolio
they personally should hold.

## Methods and decision criteria

| Scheme | Weight rule | Needs | Weakness |
|---|---|---|---|
| Equal weight | 1/N | Nothing | Ignores risk differences |
| Market-cap | Cap ÷ total cap | Market values | Concentrates in the largest |
| Inverse volatility | (1/σᵢ) ÷ Σ(1/σⱼ) | Volatilities | Ignores correlation |
| Risk parity (equal risk contribution) | Each holding's risk contribution equal | Covariance, iteration | Leans on low-volatility assets; may need leverage for return targets |
| Minimum variance | Lowest volatility subject to constraints | Covariance, optimiser | Concentrates; sensitive to estimates |
| Conviction-capped | User scores, then caps | User's scores | Scores are opinions |

Illustrative defaults (label as such; the user replaces them): long-only, no
leverage, max 10% per holding, max 30% per sector or asset class, cash 0-5%.

```text
Effective number of holdings = 1 ÷ Σ wᵢ²
Portfolio volatility σp = √(wᵀ Σ w)
```

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- Expected returns are *Estimated* with their source; historical means are
  not forecasts.
- Volatility and correlation estimates change, especially in stress; show
  the sensitivity from step 6.
- Distinguish **measured** exposure (from holdings) from **estimated**
  exposure (from models or returns).
- Missing holdings, stale prices or unknown fund contents are listed, not
  ignored.

## Output

1. **Brief** as agreed (or "illustrative defaults used").
2. **Candidate table:** weights per holding or asset class.
3. **Risk table:** volatility, top risk contributors, effective number,
   largest group, turnover.
4. **Input sensitivity.**
5. **Trade-offs:** what each assumes and when it does badly.
6. **Binding constraints and open questions.**
7. **Statement:** analysis, not personalised advice.

## Limitations and failure conditions

- Every scheme depends on estimates that will be wrong to some degree.
- Past correlations understate how assets move together in crises.
- A portfolio that fits the numbers may not fit the user's taxes, liquidity
  needs or behaviour; ask, do not assume.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `portfolio-optimization`, `risk-budgeting`, `rebalancing`,
  `portfolio-risk-decomposition`, `exposure-concentration`, `risk-limits`
