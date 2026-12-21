---
name: strategy-robustness-assessment
description: Judges whether a strategy's reported results are likely to hold up, by stress-testing the assumptions behind them - parameters, costs, delays, start dates, instruments, best trades, data defects and number of trials - and gathers the evidence into one stated disposition without a magic score. Use when a user asks "is this backtest robust?", "could this be overfitted?", "what would break this strategy?" or before spending time on formal validation. Not a replacement for walk-forward, bootstrap or independent audit (walk-forward-validation, bootstrap-confidence-intervals, backtest-audit); it decides whether those are worth doing and lists which are missing.
license: MIT
metadata:
  version: "0.1.3"
---

# Strategy Robustness Assessment

Produces a **robustness matrix and disposition**: which reasonable changes the
result survives, which break it, and what has not been tested. A robust result
degrades gently when assumptions move; a fragile one collapses.

**Never broken:** a test that was suggested but not run is never shown as
passed. Missing evidence lowers the disposition; it is not filled with
opinion.

## When to use

- A backtest looks good and the user asks whether to believe it.
- Screening candidates before formal validation.
- Reviewing someone else's reported strategy.

## When not to use

- Rules are incomplete → `strategy-rule-specification`.
- Choosing parameter values → `parameter-research`.
- The formal tests themselves → `out-of-sample-validation`,
  `bootstrap-confidence-intervals`, `multiple-testing-adjustment`; the full
  review → `backtest-audit`.

## Inputs

### Required

| Input | If missing |
|---|---|
| Strategy rules | Stop and ask; results without rules cannot be assessed |
| Results: at least period, return, volatility, trade count, costs | Ask; mark each gap *Unavailable* |

### Optional

| Input | What it improves |
|---|---|
| Trade list and daily returns | Lets most stress tests be run |
| Price data and a way to run the rules | Full matrix |
| Development history: versions and parameters tried | Judgement on overfitting |

### Data requirements and alternatives

- **Can run code:** rerun with each change.
- **Spreadsheet with a trade list:** costs, best-trade removal, sub-periods
  and start dates can be done without rerunning signals.
- **Neither:** assess from the report; most rows will read "not run", and the
  disposition cannot exceed *Exploratory result*.
- **No file access:** the user pastes rules, summary and trade list.
- **No browsing:** not needed; the skill uses only the user's results and
  data.

## Workflow

1. **Check for disqualifying faults first:** look-ahead, survivorship, fills
   at impossible prices, missing costs. If one is found, stop: robustness of
   an invalid result is meaningless.
2. **Record the base case** and the number of variants tried to reach it.
3. **Run the stress tests** (Methods), one change at a time.
4. **Record each** as survived, weakened, broke or not run, with numbers.
5. **Combine the two most likely adverse changes,** usually higher costs with
   a one-bar delay.
6. **Compare with the mechanism:** does it break where theory says it should?
7. **Assign the disposition** and name the single most damaging finding.
8. **List the missing formal tests** in order of value.

**Stop and ask the user when:** a disqualifying fault appears, or the history
of trials is unknown and the result is presented as final.

## Methods and decision criteria

| Test | Change | Survives if (default) |
|---|---|---|
| Costs | 2× and 3× base cost | Still positive after 2× |
| Delay | Fill one bar later | Keeps at least half of the excess return |
| Parameters | Each ±20% | No change of sign; median of neighbours at least 70% of base |
| Best trades | Remove the top 3, or top 5% if larger | Still positive, or the concentration is predicted by the mechanism |
| Sub-periods | Halves and thirds | Positive in most; no single part gives over 70% of profit |
| Start date | Shift by 1-12 months, or each rebalance day | Spread of outcomes smaller than the effect |
| Instruments | Leave each out; try similar ones | No single name carries the result |
| Data | A second source, or ±1 tick noise | Trades and result broadly the same |
| Liquidity | Cap orders at 1% of volume | Feasible at the intended capital |
| Benchmark | Same average exposure | Excess return remains |

*Weakened* = same sign but misses its threshold. *Broke* = sign changes or the
strategy cannot be run.

| Disposition | Meaning |
|---|---|
| Insufficient evidence | Key inputs missing, or too few trades (under about 30) |
| Exploratory result | Some effect, but most tests not run or the trial count is unknown |
| Promising but unvalidated | Costs, delay, parameters, best trades and sub-periods all survived; formal validation not done |
| Provisionally robust under stated assumptions | As above, **plus** completed out-of-sample validation and an independent audit, both cited |
| Rejected or not robust | A disqualifying fault, or any of costs, delay or parameters broke |

This skill alone can reach at most *Promising but unvalidated*.

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- Name the biases checked: look-ahead, survivorship, data snooping,
  selection. For each: checked and clean, found, or not checked.
- These tests reuse the same history. Passing them reduces doubt about
  fragility, not about luck.
- No composite score. If the user wants one, show each dimension, its
  evidence and the weights.
- Describe results as historical simulation.

## Output

1. **Disposition** and the most damaging finding.
2. **Disqualifying checks.**
3. **Base case** with trial count.
4. **Robustness matrix:** test, change, result, base, verdict.
5. **Combined adverse case.**
6. **What breaks it** in plain words.
7. **Not run,** and formal tests still needed, in order.
8. **Limitations.**

## Limitations and failure conditions

- Thresholds are conventions; explain borderline cases instead of hiding
  behind them.
- A strategy with few, large wins by design can fail the best-trades test
  and still be coherent: say so and rely on longer history.
- Surviving every test does not imply future profit.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `parameter-research`, `strategy-regime-analysis`,
  `strategy-rejection`, `data-quality-audit`, `backtest-audit`,
  `monte-carlo-robustness`,
  `strategy-comparison`
