---
name: backtest-design
description: Plans a historical test of a trading strategy before it is run - question and pass criteria, data and universe, signal and order timing, starting capital, sizing, costs, benchmark, development and reserved periods, and a bias checklist covering look-ahead, survivorship, data snooping, corporate actions and delistings - and chooses between a vectorized and an event-driven method. Use when a user asks "how should I backtest this?", "design a backtest for my strategy" or is about to run one without a plan. Not for writing the strategy rules (strategy-rule-specification), running the simulation (vectorized-backtest, event-driven-backtest) or auditing a finished one.
license: MIT
metadata:
  version: "0.1.0"
---

# Backtest Design

Produces a **backtest plan**: every decision that could change the result,
made and written down before the result is known. A backtest has dozens of
small choices. Made afterwards, each is a chance to steer the answer.

**Never broken:** the plan is fixed before the first full run. Later changes
are logged with a reason, and the earlier result is kept.

## When to use

- A strategy has rules and is about to be tested.
- A test must be repeated by someone else.
- Reviewing whether a proposed test could answer the question at all.

## When not to use

- Entry or exit rules are still vague → `strategy-rule-specification`.
- Only the signal's predictive value is in question → `signal-evaluation`.
- The plan exists and needs running → `vectorized-backtest` or
  `event-driven-backtest`.

## Inputs

### Required

| Input | If missing |
|---|---|
| Strategy rules with parameters | Stop; specify them first |
| Available data: fields, period, frequency, source | Ask; the plan cannot be finished without it |
| The decision the test should inform | Ask: "what will you do differently if it passes or fails?" |

### Optional

| Input | What it improves |
|---|---|
| Hypothesis record with pass and fail criteria | Reuse instead of inventing new ones |
| Capital, broker fees, market access | Realistic sizing and costs |
| Earlier tests on the same data | Which periods are already used up |

### Data requirements and alternatives

- A plan needs only a description of the data. **No file access or code:** the
  full plan can still be written; the user runs it elsewhere.
- **No browsing:** fee schedules and calendars are *User-provided* or
  *Estimated*.

## Workflow

1. **State the question and criteria:** measure, threshold, and what counts as
   inconclusive.
2. **Check feasibility:** expected number of independent trades and years. If
   under about 30 trades, say that the test will mostly show mechanics.
3. **Define data and universe.** Run the checks in
   `references/bias-checklist.md` and record each as clean, found or not
   checked.
4. **Draw the timeline:** data known → signal → order → fill → mark. Default:
   signal at close t, fill at open t+1.
5. **Set capital and sizing:** starting equity, unit rounding, cash return,
   leverage limit, what happens when cash is short.
6. **Set costs:** fees, spread and slippage, financing, borrow; plus a
   higher-cost case.
7. **Set exits:** stops and targets, when they are checked, and how gaps fill.
8. **Choose benchmarks,** including one at the same average exposure.
9. **Split the history:** development and reserved periods, with warm-up bars
   taken from before each start date.
10. **Choose the method** (Methods).
11. **List the runs in advance:** base case, higher cost, one-bar delay,
    parameter grid. This is the trial budget.
12. **Define a sanity test** with a known answer (Methods).
13. **Freeze:** date, version and file names of rules, data and plan.

**Stop and ask the user when:** the universe contains only today's survivors
and no alternative exists, or the reserved period has already been examined.

## Methods and decision criteria

| Condition | Method |
|---|---|
| One instrument or fixed weights; decisions and fills at opens or closes; no stops inside the bar | `vectorized-backtest` |
| Stops, targets or limit orders; shared cash; position limits; partial fills | `event-driven-backtest` |
| Exits depend on the order of prices within a bar | Event-driven with finer bars, or a stated worst-case rule |
| Final check of any candidate worth pursuing | Both, reconciled |

**Sanity tests with a known answer**

| Test | Expected result |
|---|---|
| Always long, zero cost | Equals buy-and-hold |
| Never in the market | Equals the cash return |
| Random entries, many runs, zero cost | Average near the market return × exposure |
| Same random entries with costs | Lower by about traded value × cost |
| Signal shifted one bar **earlier** | Suspiciously better: shows how much look-ahead would be worth |

**Default split:** the latest 30% of the history reserved, or at least two
years, whichever is longer. If that leaves too few trades for development, say
so and use walk-forward windows instead.

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- Every bias in the checklist gets a status. "Not checked" is acceptable;
  silence is not.
- Data snooping and selection: record how the strategy, universe and dates
  were chosen.
- Trading calendars: each market uses its own sessions; never fill on a day
  that market was closed.
- Never adjust dates, costs or universe after seeing results without logging
  it as a new run.

## Output

**Backtest plan**

1. Question, criteria, strategy ID and version.
2. Data and universe, with provenance and known gaps.
3. Timeline and fill rules.
4. Capital, sizing, cash and leverage.
5. Costs: base and higher case.
6. Benchmarks.
7. Periods: warm-up, development, reserved.
8. Method and sanity tests.
9. Planned runs and trial budget.
10. Bias checklist with statuses.
11. Assumptions to confirm, limitations, freeze date.

## Limitations and failure conditions

- A good plan cannot repair bad data or too short a history.
- The user's knowledge of past markets already influences the rules. No split
  fully removes that.
- A backtest is a historical simulation. It does not show future results.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `strategy-hypothesis`, `execution-assumptions`,
  `benchmark-selection`, `out-of-sample-validation`, `data-quality-audit`
- Worked example: `examples/backtesting/breakout-ledger-synthetic.md`
