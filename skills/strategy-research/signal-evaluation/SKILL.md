---
name: signal-evaluation
description: Measures whether a trading signal or ranking has predictive information before it is built into a strategy - forward returns by signal group, hit rate and payoff, information coefficient, decay over time, turnover and break-even cost - with correct timing and honest uncertainty. Use when a user asks "is this signal any good?", "does RSI below 30 predict anything?", about information coefficient, quantile spreads, hit rate or signal decay, or has a column of scores and later returns. Not for computing the indicator (technical-analysis skills), full portfolio simulation (backtesting skills) or tuning (parameter-research).
license: MIT
metadata:
  version: "0.1.2"
---

# Signal Evaluation

Produces a **signal report card**: how much a signal says about later returns,
for how long, how reliably, and whether the information is large enough to pay
for trading it. Studying the signal alone, without stops and sizing, shows
whether there is anything to build on.

**Never broken:** forward returns start at the first price available **after**
the signal was known, and every figure carries its number of independent
observations.

## When to use

- "Does this score predict next month's returns?"
- Checking an entry rule before writing the full strategy.
- Comparing candidate signals on equal terms.

## When not to use

- Computing the indicator → the technical-analysis skills.
- A whole family's effect in a market → `strategy-family-research`.
- Equity curve, drawdown, trade list → backtesting skills.

## Inputs

### Required

| Input | If missing |
|---|---|
| Signal values with the time each was known | Stop and ask; without timing, look-ahead cannot be excluded |
| Prices to compute later returns | Stop and ask |
| Signal type: event (on/off), time-series score, or cross-sectional rank | Infer, state it, and confirm |

### Optional

| Input | What it improves |
|---|---|
| Benchmark or universe returns | Removes general market movement |
| Cost per side | Break-even comparison |
| Number of signals already tried | Correct reading of significance |

### Data requirements and alternatives

- Event signals: 30+ independent events for any statement, several hundred for
  a precise one. Cross-sectional: 20+ names and 36+ periods.
- **Code or spreadsheet:** formulas, including spreadsheet versions, are in
  `references/signal-metrics.md`.
- **Neither:** feasible by hand for up to about 20 events; show the working.
- **No file access:** the user pastes signal dates and later returns.
- **No browsing:** not needed; the skill uses only the user's results and
  data.

## Workflow

1. **Classify the signal** and write its exact definition and known-at time.
2. **Choose horizons in advance** (for example 1, 5, 20 sessions), tied to the
   hypothesis.
3. **Compute forward returns** from the first tradable price after the signal.
   Subtract the benchmark, or the mean return of all days, as suited.
4. **Measure information** by type (Methods; formulas in
   `references/signal-metrics.md`).
5. **Measure uncertainty** with independent observations: one per
   non-overlapping window, or grouped by date when many names signal together.
6. **Decay:** repeat across horizons, and with the signal delayed by one bar.
7. **Stability:** by sub-period and by instrument.
8. **Economics:** turnover and break-even cost against the user's cost.
9. **Redundancy:** does it add anything to a simple known signal (past return,
   market state)? Test within groups of the simple signal.
10. **Grade and report.**

**Stop and ask the user when:** the signal's known-at time is unclear, or the
signal was fitted on the same data being used to judge it.

## Methods and decision criteria

| Signal type | Main measures |
|---|---|
| Event | Mean and median forward return against all other days; hit rate **with** average win and loss; worst outcomes |
| Time-series score | Forward return by group of past-only score percentiles; correlation |
| Cross-sectional rank | Rank information coefficient per period, its mean and t-statistic; return by rank group |

**Hit rate alone means little.** Expectancy = p × average win − (1 − p) ×
average loss. *Synthetic:* p = 45% with wins 1.5 times losses gives 0.45 × 1.5 −
0.55 = +0.125 loss units per trade; break-even p is 1 / (1 + 1.5) = 40%. With
100 trades, the 95% interval around a 45% hit rate is about ±10 points, so
this sample cannot exclude break-even.

| Grade | Rule (default, changeable) |
|---|---|
| Informative | Predicted sign; interval excludes zero; survives a one-bar delay; break-even cost at least 2× actual cost; most sub-periods agree |
| Weak | Predicted sign, but one or more of the other conditions fail |
| None found | Wrong sign, or the interval includes zero and the effect is below costs |
| Not assessable | Too few independent observations, or timing unknown |

Apply the rows from the bottom up: the first that fits is the grade.

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- Look-ahead: score percentiles use past data only, not the full sample.
- Survivorship: state whether failed or delisted names are included.
- Data snooping: report how many signals, horizons and thresholds were tried.
  With 20 unrelated useless signals, one is expected to pass a 5% test.
- Outliers: show the median and the result without the largest 1% of moves.
- Never convert a grade into a buy or sell instruction.

## Output

1. **Grade** with scope: signal, market, period, horizon.
2. **Definition and timing.**
3. **Information table:** horizon, effect, interval, independent n, measure.
4. **Group table:** forward return by signal group.
5. **Decay, delay and stability.**
6. **Economics:** turnover, break-even cost, actual cost.
7. **Redundancy result.**
8. **Trial count, not checked, limitations.**

## Limitations and failure conditions

- Information is not profit: capacity, fills and risk are outside this test.
- A relation that is real can fade after it becomes known.
- With strongly overlapping returns, simple t-statistics are too high; say so
  when an adjustment was not possible.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `strategy-family-research`, `strategy-rule-specification`,
  `correlation-beta-analysis`, `return-distribution-analysis`,
  `technical-indicator-analysis`
- Worked example: `examples/strategy-research/sma-crossover-synthetic.md`
