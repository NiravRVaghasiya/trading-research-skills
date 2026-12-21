---
name: vectorized-backtest
description: Runs or reviews a backtest computed on whole columns of data at once, in a spreadsheet or array code - positions lagged against signals, correct returns for close or next-open fills, turnover-based costs, equity curve and exposure - and shows when this shortcut gives wrong answers. Use when a user has signals and prices in columns, asks for a quick backtest or a spreadsheet backtest, or wants a pandas-style calculation checked for look-ahead. Not for strategies with intrabar stops, limit orders or shared cash limits (event-driven-backtest) or for planning the test (backtest-design).
license: MIT
metadata:
  version: "0.1.1"
---

# Vectorized Backtest

Produces a **return series from columns**: signal, position, return, cost,
equity. It is fast, transparent and easy to audit, and one misplaced row turns
it into fiction. Nearly all errors here are a missing lag.

**Never broken:** a position earns only returns that occur **after** the time
its signal was known and its order could be filled.

## When to use

- Long/flat or long/short rules on one instrument.
- Fixed-weight or rank portfolios rebalanced at set dates.
- Screening many variants before a detailed simulation.

## When not to use

- Stops or targets inside the bar, limit orders, partial fills, cash shared
  among competing signals → `event-driven-backtest`.
- No plan yet → `backtest-design`.

## Inputs

### Required

| Input | If missing |
|---|---|
| Dated prices: open and close, adjusted consistently | Closes only: use close-to-close with one full bar of delay, and say so |
| Signal or target weight, with its known-at time | Stop and ask |
| Cost per side | Run zero and a stated placeholder (*Estimated*); show both |

### Optional

| Input | What it improves |
|---|---|
| Cash and borrowing rate | Return when flat or leveraged |
| Benchmark series | Comparison |

### Data requirements and alternatives

- **Code or spreadsheet:** column layout and formulas are in
  `references/return-alignment.md`.
- **Neither:** feasible by hand for about 20-30 bars; show the table.
  Otherwise supply the formulas for the user to run.
- **No file access:** the user pastes columns; check the row count first.
- **No browsing:** not needed; fees, calendars and benchmark data come from
  the user or are labelled *Estimated*.

## Workflow

1. **Check the data:** sorted, no duplicates, no missing opens, consistent
   adjustment.
2. **Compute the signal** for bar t from data up to close t.
3. **Build the position.** p(t) is the weight held **after** open t. For
   next-open fills p(t) = signal(t−1).
4. **Choose the return formula** matching the fill (Methods).
5. **Compute turnover** |p(t) − p(t−1)| and costs.
6. **Compound** to equity. Simple returns multiply; log returns add. Do not mix
   them.
7. **Run the alignment checks** (Methods).
8. **Trace two trades** by hand from signal to fill to profit.
9. **Summarise** and hand over to reporting.

**Stop and ask the user when:** the fill price is ambiguous, or the rule needs
information from inside the bar.

## Methods and decision criteria

**Next-open fills** (weights of 0 or ±1, or rebalanced at every open):

```text
R(t) = [1 + p(t−1) × (O(t)/C(t−1) − 1)]          old position, overnight
     × [1 − c × |p(t) − p(t−1)|]                  cost at the open
     × [1 + p(t) × (C(t)/O(t) − 1)]  − 1          new position, open to close
```

**Next-close fills:** R(t) = [1 + p(t−1) × (C(t)/C(t−1) − 1)] × [1 − c × |p(t) −
p(t−1)|] − 1, where p(t) = signal(t−1) is set at close t.

**Same-close fills** (signal and fill at close t) are acceptable only if the
order can truly be sent before the close using an estimate of it. State this,
and show the next-open result beside it.

**Alignment checks**

| Check | Pass |
|---|---|
| Constant position of 1, no cost | Equity equals C(end)/C(start) |
| Signal delayed one more bar | Result changes moderately; a collapse suggests look-ahead or a very short-lived effect |
| First position | Starts after the warm-up and after the first valid signal |
| Trade count | Equals the number of position changes found by hand in a sample |
| Sum of turnover × cost | Matches the gap between gross and net, approximately |

**Known approximation.** For weights other than 0 or ±1, the formula assumes
rebalancing to the target at every bar. With a fixed number of shares the
weight drifts; use `event-driven-backtest` if that matters.

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- Look-ahead: search for full-column statistics (mean, maximum, ranking) that
  include later rows.
- Filled or forward-carried prices must not create trades.
- Survivorship: in panels, a missing price after delisting is not a zero
  return.
- Never report gross results without the net result beside them.

## Output

1. **Result** net of costs, labelled historical simulation.
2. **Assumptions:** fill timing, cost, cash return, adjustment.
3. **Column definitions** so that another person can rebuild it.
4. **Alignment checks,** each passed, failed or not run.
5. **Two traced trades.**
6. **Summary:** period, trades, exposure, turnover, gross and net return,
   benchmark.
7. **Limitations,** including what the method ignored.

## Limitations and failure conditions

- It ignores cash limits, whole units, partial fills and order priority.
- It can give plausible numbers for impossible trades. Confirm any promising
  result with an event-driven run.
- Costs proportional to turnover miss fixed fees and market impact.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `backtest-design`, `event-driven-backtest`,
  `return-calculation`, `transaction-cost-modelling`
- Worked example: `examples/backtesting/breakout-ledger-synthetic.md`
