---
name: portfolio-optimization
description: Runs and critiques constrained portfolio optimisation - mean-variance (maximum Sharpe, target return or target risk), minimum variance, maximum diversification and risk-parity solutions - with stated expected returns, covariance estimates, constraints and costs, and treats estimation error explicitly through shrinkage, resampling or input perturbation, reporting how stable the optimal weights are rather than one precise answer. Use when a user asks "optimise this portfolio", "what is the efficient frontier?", "maximum Sharpe weights", "why does the optimiser put everything in one asset?" or wants to test an optimiser's output. Not for choosing among simple weighting schemes (portfolio-construction), setting risk budgets (risk-budgeting) or personalised advice.
license: MIT
metadata:
  version: "0.1.1"
---

# Portfolio Optimization

Produces an **optimisation report**: the problem as solved (objective,
inputs, constraints), the resulting weights, how much they change when the
inputs change within their uncertainty, and a comparison with a simple
benchmark allocation. Optimisers magnify errors in expected returns, so the
report's main finding is often how fragile the "optimal" weights are.

**Never broken:** expected returns used by an optimiser are shown with
their source and labelled *Estimated*. Historical average returns are never
used as expected returns without saying so and showing the sensitivity.

## When to use

- Mean-variance, minimum-variance or maximum-diversification weights.
- An efficient frontier.
- Reviewing optimiser output that looks extreme.

## When not to use

- Comparing simple schemes without an optimiser → `portfolio-construction`.
- Allocating risk to sleeves by policy → `risk-budgeting`.
- Choosing a strategy's parameters → `parameter-research`.

## Inputs

### Required

| Input | If missing |
|---|---|
| Universe and return history, or a covariance matrix with its source | Stop and ask |
| Objective (minimum variance, maximum Sharpe, target return, target risk) | Ask; default to minimum variance, which needs no expected returns |
| Constraints (long-only, caps, groups, leverage, turnover) | Ask; else long-only, fully invested, max 25% each (illustrative) |

### Optional

| Input | What it improves |
|---|---|
| Expected returns with source | Return-seeking objectives |
| Risk-free rate | Sharpe objective |
| Current weights and cost per trade | Turnover-aware solution |
| Benchmark weights | Active-risk objective |

### Data requirements and alternatives

- **Code available:** solve with a quadratic optimiser; resample or perturb
  inputs (`references/optimization-methods.md`).
- **Spreadsheet only:** a solver add-in can handle small problems; record
  its settings.
- **Neither:** solve the two-asset case by formula only; for more assets
  mark the optimisation *Not computed* and offer `portfolio-construction`
  schemes instead.
- Enough history: at least several times as many observations as assets;
  otherwise the covariance matrix is unreliable and must be shrunk.
- **No file access:** the user pastes expected returns (with their source),
  volatilities and correlations, or a return table.
- **No browsing:** not needed; capital-market assumptions come from the user
  and are labelled.

## Workflow

1. **Write the problem:** objective, inputs and their sources, constraints,
   costs.
2. **Estimate the covariance** with a stated window and method; apply
   shrinkage if observations are few relative to assets.
3. **Set expected returns** (if needed) from a stated source: equilibrium
   (implied from benchmark weights), user views, or historical means (with
   warning).
4. **Solve** and record weights, risk, expected return (labelled
   *Estimated*), binding constraints.
5. **Test stability:** perturb inputs within their uncertainty or resample
   the history; record the range of each weight.
6. **Compare** with equal weight and minimum variance: how much expected
   improvement does the optimiser claim, and is it larger than the input
   uncertainty?
7. **Report** weights as ranges with the binding constraints, not as precise
   targets.

**Stop and ask the user when:** expected returns have no source, the
solution needs leverage or shorting the user has not allowed, or the
history is shorter than the number of assets.

## Methods and decision criteria

```text
Mean-variance:   maximise wᵀμ − (λ/2) wᵀΣw   subject to constraints
Maximum Sharpe:  maximise (wᵀμ − r_f) ÷ √(wᵀΣw)
Minimum variance: minimise wᵀΣw
Diversification ratio = Σ wᵢσᵢ ÷ σp   (maximum diversification maximises it)
Shrinkage:       Σ_shrunk = δ F + (1 − δ) S   (F a structured target, S the sample matrix)
```

| Finding | Reading (default) | User can change? |
|---|---|---|
| A weight swings by more than 10 points across perturbations | Unstable: report a range, not the point | Yes |
| More than half the holdings at zero or at a cap | Optimiser driven by estimates; consider simpler scheme | Yes |
| Expected gain over equal weight smaller than the uncertainty in expected returns | No evidence the optimiser helps | No |

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- Expected returns and the resulting expected portfolio return are always
  *Estimated*.
- Look-ahead: in any backtest of an optimiser, estimate inputs from data
  before each rebalance date only.
- Costs and turnover limits are part of the problem, not an afterthought.
- An optimal portfolio is optimal only for its inputs and objective.

## Output

1. **Summary:** the solution and how stable it is.
2. **Problem statement:** objective, inputs and sources, constraints.
3. **Weights:** point solution and stability range; binding constraints.
4. **Risk and estimated return,** with labels.
5. **Comparison** with simple allocations.
6. **Frontier,** if requested, with the caveat that it is estimated.
7. **Limitations.**

## Limitations and failure conditions

- Mean-variance results are highly sensitive to expected returns.
- Variance treats gains and losses alike and ignores fat tails.
- Out-of-sample, simple allocations have often done as well as optimised
  ones; an optimiser must earn its complexity in a proper test.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `portfolio-construction`, `risk-budgeting`,
  `portfolio-risk-decomposition`, `walk-forward-validation`
