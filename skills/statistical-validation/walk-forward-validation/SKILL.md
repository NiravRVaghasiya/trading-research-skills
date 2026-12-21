---
name: walk-forward-validation
description: Designs, runs and interprets walk-forward tests - choosing parameters on one window and testing on the next, repeated through history with rolling or expanding windows - including window lengths, gaps against leakage, stitching results, walk-forward efficiency and parameter stability. Use when a user asks about walk-forward analysis, rolling or anchored optimisation, re-optimising a strategy over time, or wants more out-of-sample data than one holdout gives. Not for a single split (out-of-sample-validation), mapping results across parameter values (parameter-sensitivity) or a strategy with no fitted parameters.
license: MIT
metadata:
  version: "0.1.1"
---

# Walk-Forward Validation

Produces a **stitched out-of-sample record** of a *procedure*: "choose
parameters this way, use them for this long, repeat". It tests the process of
choosing, which is what a user would actually do, and not one final parameter
set.

**Never broken:** each test window is judged only with choices made from data
before it, and all windows are reported.

## When to use

- A strategy has parameters that are, or will be, re-estimated.
- History is too short to give up a long holdout.
- Checking whether optimisation adds anything over fixed values.

## When not to use

- No parameter or model is fitted: test sub-periods instead.
- One final confirmation is wanted → `out-of-sample-validation`.

## Inputs

### Required

| Input | If missing |
|---|---|
| Strategy, parameter grid and selection measure | Stop; define with `parameter-research` |
| Data and a way to run repeated tests, or per-window results | Deliver the design only, marked "not run" |

### Optional

| Input | What it improves |
|---|---|
| Holding period | Gap length |
| Trades per year | Window length |
| Default (unoptimised) parameters | Essential comparison |

### Data requirements and alternatives

- **Can run code:** loop over windows. **Spreadsheet:** feasible with a small
  grid already computed by period. **Neither:** design, window dates and
  interpretation of supplied results.
- **No file access:** the user pastes the per-window table.
- **No browsing:** not needed; the skill uses only the user's results and
  data.

## Workflow

1. **Choose the scheme:** rolling or expanding (Methods).
2. **Set lengths:** development, test and step. Make the step equal to the test
   length, so test windows do not overlap.
3. **Set the gap** between development and test: at least the longest holding
   period.
4. **Fix everything in advance:** grid, selection measure, tie rule, minimum
   trades, costs, and what happens if no setting qualifies (stay in cash).
5. **For each window:** select on development data; record the choice and its
   result; apply it unchanged to the test window, with costs.
6. **Stitch** the test windows in time order. Charge the cost of switching
   parameters and handle positions open at the boundary: close them, or carry
   them, by a stated rule.
7. **Compare** with the default parameters and the benchmark over the **same**
   test dates.
8. **Examine** efficiency, share of positive windows and parameter drift.
9. **Judge,** then record the number of designs tried.

**Stop and ask the user when:** windows would contain fewer than about 30
trades for selection, or the design is being changed after seeing results.

## Methods and decision criteria

| Scheme | Development data | Prefer when |
|---|---|---|
| Rolling | Fixed length, moves forward | Relationships change over time |
| Expanding (anchored) | Starts at the beginning and grows | Relationships stable; data scarce |

```text
Number of windows = floor((N − development − gap − test) / step) + 1
```

*Synthetic:* 120 months, development 36, gap 0, test 12, step 12 → floor(72 / 12)
+ 1 = 7 windows and 84 stitched months.

**Starting lengths (defaults):** development long enough for 30+ trades and
more than one market condition; test 20-35% of the development length.

```text
Walk-forward efficiency = annualized return (or Sharpe) in test ÷ in development
```

*Synthetic:* development Sharpe averages 1.1, stitched test Sharpe 0.6 →
efficiency 0.55. Not meaningful when the development value is near zero or
negative.

| Evidence | Reading (default) |
|---|---|
| Stitched result positive with an interval above zero; most windows positive; beats fixed defaults | Selection procedure supported in this history |
| Positive, but no better than fixed defaults | Optimisation adds nothing: use the defaults |
| Profit from one or two windows | Weak: regime or luck |
| Chosen parameters jump between extremes | Noise is being fitted |
| Efficiency under about 0.5 | Strong overfitting in selection; look for causes |

The stitched Sharpe has a standard error of about 1 / √(stitched years): with
7 years, ±0.74 for a 95% interval.

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- Leakage: universes, scaling and volatility estimates are recomputed inside
  each development window.
- Data snooping moves up a level: trying many window lengths is itself
  optimisation. Fix one design, show one or two alternatives, and count them.
- Test windows become seen data once reported. A later change to the strategy
  needs new data.
- Never drop a window because it was "unusual".

## Output

1. **Verdict** with the procedure tested.
2. **Design:** scheme, lengths, gap, grid, measure, fallback.
3. **Window table:** dates, chosen parameters, development result, test
   result, trades.
4. **Stitched result** with interval, against defaults and benchmark.
5. **Efficiency, positive windows, parameter drift.**
6. **Boundary and switching treatment.**
7. **Designs tried, leakage checks, limitations.**

## Limitations and failure conditions

- The earliest years are never tested.
- It is one path through history; the windows are not independent of market
  regime.
- The strategy idea itself usually came from knowing the whole history.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `out-of-sample-validation`, `parameter-research`,
  `parameter-sensitivity`, `strategy-regime-analysis`
