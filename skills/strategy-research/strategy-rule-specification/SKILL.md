---
name: strategy-rule-specification
description: Converts a described trading strategy into exact, testable rules - signals, entry, exit, position sizing, portfolio constraints, risk controls, parameters and execution timing kept separate - and finds the ambiguities, contradictions and look-ahead in an existing description. Use when a user says "write the rules for this strategy", "turn this idea into a spec", "is this strategy clear enough to backtest?" or shares vague rules such as "buy the dip in an uptrend". Not for forming the claim (strategy-hypothesis), choosing parameter values (parameter-research) or running a backtest (backtesting skills).
license: MIT
metadata:
  version: "0.1.1"
---

# Strategy Rule Specification

Produces a **strategy specification** that two people could code separately
and obtain the same trades. Most disputed backtests come down to details that
were never written: which bar's close, which price is filled, what happens
when two signals arrive at once.

**Never broken:** gaps are not filled silently. Every choice the user did not
make is listed as an assumption for them to confirm.

## When to use

- Turning a hypothesis or a verbal strategy into rules.
- Checking whether existing rules are complete enough to test.
- Comparing two versions of "the same" strategy.

## When not to use

- The reason for the strategy is unclear → `strategy-hypothesis` first.
- Selecting among parameter values → `parameter-research`.
- Simulating trades → backtesting skills.

## Inputs

### Required

| Input | If missing |
|---|---|
| Strategy description, any level of detail | Stop and ask |
| Instruments and bar frequency | Ask; everything else depends on them |

### Optional

| Input | What it improves |
|---|---|
| Hypothesis record | Rules can be checked against the mechanism |
| Broker or market limits: shorting, order types, costs, minimum size | Realistic execution section |
| Existing code or spreadsheet | Reveals the rules actually applied |

### Data requirements and alternatives

- No market data is required, though 20-30 bars allow a dry run (step 8).
- **No file access:** the user pastes the description.
- **No code execution:** do the dry run by hand on a few bars; short
  averages and channels are feasible.
- **No browsing:** not needed; contract specifications and calendars come from
  the user or are labelled *Estimated*.

## Workflow

1. **Extract** every rule stated. Quote the user's wording beside each.
2. **Sort** into the seven blocks: signals, entry/exit, sizing, portfolio
   constraints, risk controls, parameters, execution. A statement such as
   "buy 2% when RSI is low" belongs to two blocks.
3. **Make it exact.** Replace each vague term using the ambiguity table in
   `references/specification-guide.md`.
4. **Fix the timeline:** for each rule, when is the input known, when is the
   decision made, and when is the earliest fill? Default: known at close t,
   filled at open t+1.
5. **Resolve conflicts:** entry and exit on the same bar; several exits at
   once; more signals than capital; re-entry after a stop; missing bars; open
   positions on the last day.
6. **Name every number** as a parameter with default, range and unit, or mark
   it fixed. Count the free parameters.
7. **List assumptions** you had to make, most consequential first.
8. **Dry run** on a handful of bars: one entry and one exit, each value
   shown. Include one near miss (a bar that almost triggers).
9. **Check against the mechanism:** a rule with no link to the hypothesis is
   a candidate for removal.
10. **Deliver** with an ID, version and status *Defined*.

**Stop and ask the user when:** two readings of a rule would produce
materially different trades and neither is clearly intended.

## Methods and decision criteria

| Test | Pass condition |
|---|---|
| Codable | No undefined word such as "strong", "near", "confirmed" |
| Causal | Each input is available before its decision time |
| Complete | Every state (flat, long, short) has a defined response to every event |
| Separated | Sizing can change without altering signals, and the reverse |
| Economical | Each parameter has a reason; few free parameters relative to trades |

**Exit priority (default, changeable):** risk stop, then signal exit, then
time exit. With close-based rules all execute at the same next open, so the
order affects only the recorded reason.

**State versus event.** "Fast average above slow" is a state, true on many
bars. "Fast crosses above slow" is an event, true on one. They differ on the
first day of data and after a stop. Say which is meant.

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- Look-ahead traps: a channel that includes the current bar; a fill at the
  close that produced the signal; a weekly value before the week ends; a
  fundamental figure before its publication date.
- Survivorship: the universe rule must say how membership was known at the
  time.
- A changed rule is a new version; results for the old one do not carry
  over.
- Never mark a specification as tested or validated.

## Output

1. **Specification** in the block order given in
   `references/specification-guide.md`.
2. **Timeline:** data known → decision → order → fill.
3. **Assumptions to confirm.**
4. **Dry run** table.
5. **Completeness result:** the five tests above, pass or fail with reasons.
6. **Open questions and limitations.**

## Limitations and failure conditions

- A precise rule is not a good rule; this skill judges clarity only.
- Discretionary elements ("if the news looks bad") cannot be specified. Say
  so, and either remove them or record them as untestable.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `strategy-hypothesis`, `parameter-research`,
  `strategy-documentation`
- Filled-in specifications: `strategies/README.md`
- Worked example: `examples/strategy-research/sma-crossover-synthetic.md`
