---
name: out-of-sample-validation
description: Sets up and judges an out-of-sample test - reserving data before development, protecting it from leakage, choosing a length that could show something, running it once, and deciding whether the result confirms, contradicts or cannot settle the in-sample finding. Use when a user asks "how do I split my data?", "my strategy failed out of sample, what does that mean?", "is my holdout valid?" or mentions train, validation and test sets for trading. Not for repeated rolling windows (walk-forward-validation), parameter maps (parameter-sensitivity) or designing the rest of the test (backtest-design).
license: MIT
metadata:
  version: "0.1.1"
---

# Out-of-Sample Validation

Produces a **holdout design or a holdout verdict**. Data that played no part
in choosing the strategy is the nearest thing to a fair test that history
offers. It works once: after the result is seen and used, that data has become
development data.

**Never broken:** the reserved data is used for one planned test. If it has
been looked at before, the result is not called out-of-sample.

## When to use

- Deciding the split before development starts.
- Interpreting a good or poor holdout result.
- Checking whether a claimed out-of-sample test is genuine.

## When not to use

- Too little data for one useful holdout → `walk-forward-validation`.
- The strategy is still changing → finish with `parameter-research` first.

## Inputs

### Required

| Input | If missing |
|---|---|
| History length, frequency and the dates already examined | Ask; if unknown, treat all as examined |
| Frozen rules and parameters (to run) or both periods' results (to judge) | Deliver the design only |

### Optional

| Input | What it improves |
|---|---|
| Expected Sharpe or effect per trade | Length calculation |
| Number of variants tried | How much decline to expect |
| Holding period and indicator lookback | Size of the gap between periods |

### Data requirements and alternatives

- Design and verdict need only a calculator. **Can run code or a
  spreadsheet:** run the frozen rules once. **Neither:** judge results that
  the user supplies, marked *not verified*.
- **No file access:** the user states the dates and results.
- **No browsing:** not needed; the skill uses only the user's results and
  data.

## Workflow

1. **List data already seen,** by the user, in published research on the idea,
   and by earlier tests.
2. **Choose the split** by time, never at random: development, optional
   selection period, reserved period.
3. **Check the length** (Methods). If the reserved part cannot distinguish a
   useful strategy from zero, say so now.
4. **Prevent leakage:** leave a gap of at least the longest holding period
   between periods; compute scalers, universes, thresholds and volatility
   targets from development data only. Indicator warm-up may use earlier bars.
5. **Write the pass rule** before running.
6. **Freeze** rules, parameters, costs and data version, with a date.
7. **Run once.** Record the result, whatever it is.
8. **Judge** using the rules below.
9. **Mark the data as used.** Any change of rules needs new data: later
   periods, or markets not yet examined.

**Stop and ask the user when:** they wish to adjust the strategy and rerun on
the same reserved data.

## Methods and decision criteria

**Length needed.** The standard error of an annualized Sharpe ratio from y
years is about 1 / √y for modest values. Years needed to detect a true Sharpe S
with 80% power in a 5% two-sided test: y ≈ (2.8 / S)².

| True Sharpe | 0.5 | 1.0 | 1.5 | 2.0 |
|---|---|---|---|---|
| Years needed | 31 | 8 | 3.5 | 2 |

A two-year holdout can therefore expose a disaster, but cannot confirm an
ordinary strategy.

**Comparing the two periods**

```text
z = (S_in − S_out) / √(1/y_in + 1/y_out)
interval for S_out ≈ S_out ± 1.96 / √y_out
```

*Synthetic:* 1.2 over 7 years in sample, 0.4 over 3 years out of sample: √(1/7 +
1/3) = 0.69, z = 1.16. The drop is not unusual. The interval for the holdout is
−0.7 to 1.5, so it does not confirm the strategy either.

Some decline is expected even for a real effect, because the in-sample figure
was selected for being high.

| Verdict | Rule (default) |
|---|---|
| Confirms | Pre-set rule met, interval excludes zero, holdout was clean |
| Consistent but not conclusive | Positive, but the interval includes zero |
| Contradicts | Interval lies below the smallest useful level, or loses where the mechanism predicted gains |
| Not a valid holdout | Data seen before, leakage found, or rules changed afterwards |

**Other unseen data:** another market, earlier history or later live paper
results. Related markets move together, so ten similar instruments are not ten
independent tests.

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- Leakage checks: full-sample statistics, overlapping labels, restated data,
  today's universe applied to the past.
- Count every look at the reserved data, including a glance at a chart.
- Never report only the better period or a merged figure.

## Output

1. **Verdict or design summary.**
2. **Timeline:** periods, gap, warm-up, what was seen when.
3. **Length assessment** and what the test can show.
4. **Leakage checklist:** clean, found, not checked.
5. **Pass rule** and freeze date.
6. **Results side by side** with intervals and z.
7. **Data status** afterwards: used or still reserved.
8. **Limitations and next step.**

## Limitations and failure conditions

- One holdout is one market period; passing in a bull market says little about
  others.
- Knowledge of history influences rules even without opening the data.
- Passing does not show that future performance will match.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `walk-forward-validation`, `parameter-sensitivity`,
  `strategy-hypothesis`, `strategy-rejection`
