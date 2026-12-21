---
name: parameter-sensitivity
description: Tests how much a chosen strategy setting's result depends on its exact parameter values - one-at-a-time changes, two-way maps, neighbourhood statistics, joint random perturbation, and sensitivity to non-tuned choices such as start date or rebalance day - and reports whether the setting is stable, fragile or sitting on an edge. Use when a strategy and its parameters are fixed and the user asks "how sensitive is this?", "what if the stop were 2.5 instead of 2?" or wants a sensitivity table for a report. Not for picking the values in the first place (parameter-research) or testing on unseen data (out-of-sample-validation).
license: MIT
metadata:
  version: "0.1.1"
---

# Parameter Sensitivity

Produces a **sensitivity verdict for a fixed setting**: how far results move
when each assumption moves a little. The value was already chosen; this asks
how much trust the choice can bear. If a 10% change in one number removes the
profit, the profit belongs to the number and not to the idea.

**Never broken:** the result of this test is not used to pick a better setting.
Doing so turns a check into another round of optimisation.

## When to use

- After parameters are fixed, before relying on the result.
- Writing the sensitivity section of a report or audit.
- Finding which assumption matters most.

## When not to use

- Values are still being chosen → `parameter-research`.
- Costs, delays and data faults as well → `strategy-robustness-assessment`,
  which uses this skill's result as one row.

## Inputs

### Required

| Input | If missing |
|---|---|
| Fixed setting and its base result | Stop and ask |
| A way to rerun, or a grid containing the setting and its neighbours | Deliver the plan only, marked "not run" |

### Optional

| Input | What it improves |
|---|---|
| Trade count per cell | Separates sensitivity from noise |
| Uncertainty of the base result | Scale for judging changes |
| List of non-tuned choices | Hidden parameters |

### Data requirements and alternatives

- **Can run code:** all steps. **Spreadsheet:** one or two parameters with a
  data table. **Neither:** interpret a grid the user pastes; do not estimate
  missing cells.
- **No browsing:** not needed; the skill uses only the user's results and
  data.

## Workflow

1. **List all parameters,** including "fixed" ones: stop multiple, filters,
   universe size, rebalance day, start date.
2. **Define steps** that matter: ±10% and ±25% for continuous values (whole
   bars for lengths, at least ±1).
3. **One at a time:** change each with the others at base. Rank by effect.
4. **Two-way map** for the two most influential, since parameters interact.
5. **Joint perturbation** if it can be run: draw all parameters at random
   within ±20%, 100-500 times, and look at the whole distribution.
6. **Non-tuned choices:** vary start date and rebalance day in the same way.
7. **Judge against noise:** compare changes with the base result's standard
   error.
8. **Classify and report,** keeping the original setting.

**Stop and ask the user when:** the base setting lies at the edge of the tested
range, or they want to switch to a better neighbour.

## Methods and decision criteria

```text
Neighbourhood ratio = median of the cell and its neighbours ÷ base result
Elasticity          = (% change in result) ÷ (% change in parameter)
Share positive      = cells above zero after costs ÷ all cells
```

*Synthetic* Sharpe map (base: fast 20, slow 100 = 0.61):

| fast \ slow | 50 | 75 | 100 | 150 |
|---|---|---|---|---|
| 10 | 0.21 | 0.35 | 0.40 | 0.22 |
| **20** | 0.38 | 0.55 | **0.61** | 0.44 |
| 30 | 0.30 | 0.58 | 0.52 | 0.41 |
| 40 | −0.05 | 0.25 | 0.33 | 0.18 |

The nine cells around the base have a median of 0.44: ratio 0.44 / 0.61 = 0.72.
The worst neighbour is 0.22, and 15 of 16 cells are positive. Verdict: stable,
with a level nearer 0.4 than 0.6. The base is also the best cell of the map, so
it is probably flattered by selection.

| Verdict | Rule (default, changeable) |
|---|---|
| Stable | Ratio ≥ 0.7, no neighbour changes sign, ≥ 70% of cells positive |
| Moderately sensitive | Ratio 0.4-0.7, or one neighbour near zero |
| Fragile | Ratio < 0.4, or a neighbour changes sign |
| Edge | Base at the limit of the range: extend the range before judging |
| Not assessable | Under about 30 trades per cell, or cells missing |

Ratios need a base result clearly above zero. Otherwise report differences in
absolute terms.

**Changes smaller than about one standard error** of the base result (≈ 1 / √years
for a Sharpe ratio) cannot be told from noise; a smooth map is reassuring
mainly because neighbouring cells share most of their trades.

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- Parameter overfitting: state whether the base was chosen from this same
  grid and data.
- Data snooping: these runs are added to the trial count.
- Check exposure in each cell: results that change only because the strategy
  is invested more are not sensitivity of the signal.
- Costs included in every cell. Show every cell, including failed ones.

## Output

1. **Verdict** and the most influential parameter.
2. **Base setting and result** with standard error and trade count.
3. **One-at-a-time table:** parameter, change, result, difference.
4. **Two-way map.**
5. **Joint perturbation:** median, 5th and 95th percentiles, share positive, or
   "not run".
6. **Non-tuned choices** tested.
7. **Realistic level:** neighbourhood median as a less flattering figure.
8. **Trial count, not checked, limitations.**

## Limitations and failure conditions

- Stability is measured on the same history; a stable result can still be a
  stable accident.
- One-at-a-time tests miss interactions.
- Discrete choices (which indicator, which market) have no neighbours; test
  alternatives instead.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `parameter-research`, `strategy-robustness-assessment`,
  `walk-forward-validation`
