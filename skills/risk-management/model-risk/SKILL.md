---
name: model-risk
description: Assesses model risk in trading and investment research - the chance that a decision is wrong because a model, estimate or calculation is wrong, misused or outside its tested range - by keeping an inventory of models in use (risk estimates, valuation models, signals, optimisers, AI-assisted analysis), recording each one's purpose, inputs, assumptions, validation status and known limits, testing sensitivity to key assumptions, checking usage against the conditions it was built for, and ranking models by impact and uncertainty. Use when a user asks "how much should I trust this model?", "what could make this analysis wrong?", "review the assumptions behind my risk numbers", "inventory the models I rely on" or "is this model being used outside its range?". Not for auditing a specific backtest (backtest-audit), overfitting tests (backtest-overfitting-probability) or software testing.
license: MIT
metadata:
  version: "0.1.1"
---

# Model Risk

Produces a **model-risk register**: every model a decision relies on, what
it assumes, how it was validated, where it is being used, how sensitive its
outputs are, and which models deserve the most scrutiny. Every number in
risk and research work comes from a model, including AI-assisted
calculations; the register makes that dependence visible.

**Never broken:** a model's validation status is recorded as evidence
shows: *Validated* (with the test and date), *Partly tested*, *Untested* or
*Known to fail in* (stated conditions). Untested models are never
described as reliable.

## When to use

- Before relying on a risk number, valuation or signal for a decision.
- Periodic review of models in use.
- When a model's results look surprising.
- Reviewing analysis produced by an AI assistant.

## When not to use

- Full review of a backtest → `backtest-audit`.
- Overfitting probability → `backtest-overfitting-probability`.
- Code testing of software → outside this bundle.

## Inputs

### Required

| Input | If missing |
|---|---|
| The models or analyses in scope and the decisions they support | Ask |
| For each: inputs, method and main assumptions, as far as known | Ask; unknowns recorded as *Unknown* |

### Optional

| Input | What it improves |
|---|---|
| Validation records, backtests, out-of-sample results | Status |
| Realised outcomes against past model outputs | Performance check (for example VaR exceedances) |
| Input data for re-running the model | Sensitivity tests |

### Data requirements and alternatives

- **Code or spreadsheet:** re-run models with changed assumptions.
- **No code:** qualitative register and simple one-input sensitivities by
  hand.
- **No browsing:** works from supplied documentation.
- **No file access:** the user pastes the model description, its inputs and
  its outputs.

## Workflow

1. **Inventory models:** name, owner, purpose, decision supported.
2. **Record each model's specification:** inputs, method, assumptions,
   data period, version.
3. **Record validation:** tests performed, dates, results; or *Untested*.
4. **Check use against design:** is it applied to assets, horizons or
   conditions it was not built or tested for?
5. **Sensitivity:** change each key assumption within a plausible range;
   record how the output and the decision change.
6. **Compare with outcomes** where possible (forecasts against realised).
7. **Rate impact and uncertainty** (Methods); rank the register.
8. **Recommend reviews,** not decisions: which models need validation,
   simpler alternatives or independent checks.

**Stop and ask the user when:** a model's method is unknown but it drives a
large decision, or the user wants a model declared "safe".

## Methods and decision criteria

| Dimension | Low | High |
|---|---|---|
| Impact | Output informs a small or reversible decision | Output sets size, limits or large allocations |
| Uncertainty | Validated, stable to assumption changes, used within design | Untested, sensitive, or used outside design |

Priority: high impact and high uncertainty first.

Common model-risk sources:

| Source | Example |
|---|---|
| Wrong assumption | Normal returns in a tail-risk estimate |
| Estimation error | Optimiser driven by noisy expected returns |
| Out-of-range use | Daily model used for monthly horizons |
| Data error | Unadjusted prices feeding volatility |
| Implementation error | Formula off by one period (look-ahead) |
| AI-assisted error | A calculation or citation produced but not checked |

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- Validation status only from evidence; "widely used" is not validation.
- Self-review is weaker than independent review; record who reviewed.
- AI-produced figures are re-computed or marked *Unchecked*.

## Output

1. **Summary:** highest-priority models and why.
2. **Register:** model, purpose, decision, assumptions, validation status,
   use within design, sensitivity, impact, uncertainty, priority.
3. **Sensitivity results.**
4. **Outcome comparisons.**
5. **Reviews proposed; limitations.**

## Limitations and failure conditions

- Some model risk is invisible until conditions change.
- Sensitivity tests explore only the assumptions someone thought of.
- A register is only as complete as the inventory.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `backtest-audit`, `backtest-overfitting-probability`,
  `var-cvar-estimation`, `portfolio-optimization`, `risk-limits`
