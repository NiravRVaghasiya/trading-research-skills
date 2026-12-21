---
name: parameter-research
description: Plans and interprets parameter studies for a trading strategy - which parameters to vary, sensible ranges and steps, how many combinations to allow, how to read the resulting grid for broad stable regions rather than the single best cell, and how to choose a value without overfitting. Use when a user asks "what's the best RSI length?", "which moving averages should I use?", wants to optimise a strategy, or shares a table of results by parameter. Not for the formal sensitivity or walk-forward test of a finished strategy (parameter-sensitivity, walk-forward-validation) or for defining the rules (strategy-rule-specification).
license: MIT
metadata:
  version: "0.1.2"
---

# Parameter Research

Produces a **parameter study plan and reading**: a small, justified grid, the
full set of results, and a choice that rests on a stable region instead of a
lucky peak. "What is the best parameter?" is the question users ask; "does the
result depend on the parameter?" is the one that matters.

**Never broken:** every combination tried is counted and reported. The best
cell's result is never presented as the strategy's expected performance.

## When to use

- "What are the best settings for this strategy?"
- Reading a heat map or optimisation table.
- Setting research ranges in a strategy definition.

## When not to use

- Rules are still vague → `strategy-rule-specification`.
- Confirming a chosen setting on unseen data → `out-of-sample-validation`.
- Risk levels (volatility target, risk per trade) → these are preferences to
  decide, not parameters to optimise.

## Inputs

### Required

| Input | If missing |
|---|---|
| Specified strategy with named parameters | Stop; specify first |
| Either a results grid, or data and a way to run tests | Deliver the plan only, marked "not run" |

### Optional

| Input | What it improves |
|---|---|
| Mechanism | Ranges that make economic sense |
| Number of earlier trials | Correct discount for luck |
| Trades per cell and years of data | Uncertainty of each cell |

### Data requirements and alternatives

- **Can run code:** run the planned grid on the development data only.
- **Spreadsheet or no code:** interpret a grid the user supplies; test a
  handful of cells by hand or formula at most.
- **No file access:** the user pastes the grid as a table.
- Never fill an empty cell by guessing or interpolation.
- **No browsing:** not needed; the skill uses only the user's results and
  data.

## Workflow

1. **List every tunable choice,** including filters, universe and rebalance
   day. Fix as many as possible, with reasons.
2. **Set ranges from the mechanism,** not from earlier results, and choose
   steps that make neighbours genuinely different (for lengths, multiply by
   about 1.25-1.5 rather than adding 1).
3. **Set the budget** before running: prefer at most two parameters and about
   25 combinations. Record it.
4. **Choose one measure** in advance (for example Sharpe after costs), plus
   trade count and drawdown as side information.
5. **Run on development data only.** Keep the reserved data closed.
6. **Show the whole grid,** with trade counts.
7. **Read the shape** (Methods): plateau, slope, peak or noise.
8. **Compare the best cell with luck** using the table below.
9. **Choose** the centre of the stable region, or keep the original default
   if it lies inside. If there is no stable region, do not choose.
10. **Record** the count and hand the choice to validation.

**Stop and ask the user when:** the reserved data has already been used for
choosing, or the user wants the peak reported as the expected result.

## Methods and decision criteria

| Shape | Looks like | Reading |
|---|---|---|
| Plateau | Neighbours similar, most cells the same sign | Not dependent on exact values; choose near the centre |
| Slope | Improves steadily to the edge of the range | The range may be wrong, or the parameter only changes risk or exposure |
| Isolated peak | One good cell among poor ones | Likely luck; do not select |
| Noise | No pattern | The parameter does not matter, or there is no effect |

**Stability measure (default):** the median result of the chosen cell and its
immediate neighbours. Prefer the cell with the best neighbourhood median, not
the best single value. Ask that at least 70% of cells be positive after
costs.

**How good can luck look?** If N unrelated strategies have **zero** true
Sharpe, the expected best annualized Sharpe is approximately:

| Trials N | 3 years of data | 5 years | 10 years |
|---|---|---|---|
| 5 | 0.7 | 0.5 | 0.4 |
| 20 | 1.1 | 0.8 | 0.6 |
| 100 | 1.5 | 1.1 | 0.8 |
| 1000 | 1.9 | 1.5 | 1.0 |

Method and assumptions: `references/best-of-many.md`. Neighbouring cells are
correlated, so the effective N is below the number of cells; using the full
count is the cautious choice.

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- Parameter overfitting and data snooping: report cells tried in this study
  **and** earlier ones.
- Cells with fewer than about 30 trades are marked unreliable, whatever their
  result.
- Check whether the parameter changes average exposure. A higher return from
  simply holding more is not an improvement.
- Costs are included in every cell; short lengths look best without them.

## Output

1. **Answer:** choice (or "no stable choice") and why.
2. **Plan:** parameters varied and fixed, ranges, budget, measure.
3. **Full grid** with trade counts.
4. **Shape reading** and neighbourhood medians.
5. **Luck comparison:** best cell against the table, with N stated.
6. **Next step and limitations:** what must be confirmed on unseen data.

## Limitations and failure conditions

- A plateau can exist inside one lucky period; it does not replace
  out-of-sample testing.
- The best region moves over time. A choice is provisional.
- The luck table assumes independent trials and well-behaved returns.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `strategy-rule-specification`, `strategy-robustness-assessment`,
  `risk-adjusted-performance`
- Worked example: `examples/strategy-research/sma-crossover-synthetic.md`
