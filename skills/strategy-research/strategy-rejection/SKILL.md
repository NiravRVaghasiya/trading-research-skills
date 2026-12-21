---
name: strategy-rejection
description: Decides whether to stop researching a trading strategy and records the decision - checking results against criteria set beforehand, separating "shown not to work" from "not enough evidence", resisting rescue by endless tweaks, and writing a rejection record that states what was learned and what would justify reopening. Use when a user asks "should I give up on this strategy?", "it failed out of sample, can I fix it?", or keeps adding filters to save a result. Not for closing a live position or for judging a strategy that has not been tested yet.
license: MIT
metadata:
  version: "0.1.2"
---

# Strategy Rejection

Produces a **stop, revise or continue decision with a written record**. Most
ideas should be rejected; a research process that never rejects is not testing
anything. A good record stops the same idea from being retested next year and
keeps the trial count honest.

**Never broken:** criteria are not loosened to keep an idea alive, and
rejected work is kept, not deleted.

## When to use

- Results missed the criteria, or evidence is unclear after real effort.
- The user proposes another filter or parameter after a failure.
- Reviewing a list of open ideas.

## When not to use

- No test has been run → `strategy-hypothesis` or `signal-evaluation`.
- It is unclear how fragile a good result is →
  `strategy-robustness-assessment`.
- Whether to sell a holding → outside this skill.

## Inputs

### Required

| Input | If missing |
|---|---|
| What was tested and the results | Stop and ask |
| Pass and fail criteria set before the test | Say none were recorded; apply the defaults below and mark the decision as made after the fact |

### Optional

| Input | What it improves |
|---|---|
| Versions and parameters tried | Detects rescue attempts |
| Time and data left | Whether continuing is realistic |

### Data requirements and alternatives

- Works from results in any form; no code or files are needed. **No file
  access:** the user states the key numbers.
- Do not recompute results here. If a number looks wrong, mark it *not
  checked* and recommend an audit.
- **No browsing:** not needed; the skill uses only the user's results and
  data.

## Workflow

1. **Restate the hypothesis and its criteria,** with dates.
2. **Check validity first.** A test with look-ahead, wrong data or missing
   costs is **void**, whether it passed or failed. Fix the fault and repeat.
3. **Compare** each criterion with its result: met, missed, not tested.
4. **Classify** using the decision table.
5. **Test any proposed rescue** (Methods).
6. **Ask what was learned:** which step of the mechanism failed?
7. **Write the record,** including reopening conditions.
8. **Update** the strategy's status and the trial count.

**Stop and ask the user when:** the criteria and the user's wish conflict.
State the conflict; the decision is theirs, and the record shows both.

## Methods and decision criteria

| Evidence | Decision | Status |
|---|---|---|
| Valid test; interval below the smallest useful effect, or wrong sign | **Reject** | Rejected |
| Valid test; breaks under realistic cost or one-bar delay | **Reject** for this cost level | Rejected |
| Mechanism contradicted, even if profitable | **Reject the hypothesis**; a new one needs a new record and new data | Rejected |
| Interval too wide to tell, more data obtainable | **Pause** with the amount needed | Under research |
| Interval too wide, no more data obtainable | **Stop: untestable** | Rejected, reason "untestable" |
| Invalid test | **Void**; repeat | Unchanged |
| Criteria met | **Continue** to the next stage | Under research |

**Rescue test.** A change after failure is acceptable only if all hold:

1. It corrects an error, or follows from the mechanism and not from looking
   at the losing trades.
2. It is written as a new version with its own criteria.
3. It will be judged on data not yet used.
4. The total number of versions is counted.

Default limit: two revisions. After a third failure, reject.

**Signs of rescue by overfitting:** each filter removes one specific losing
period; the parameter count grows while the trade count falls; the story
changes to match the results.

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- "No evidence that it works" and "evidence that it does not work" are
  different conclusions. State which applies and why.
- Scope the rejection: this rule, market, period and cost level. Do not
  declare a whole family useless from one test.
- Time already spent is not a reason to continue; leave it out of the
  argument.
- Also review ideas that passed: a process with no rejections suggests that
  criteria are too loose or failures go unrecorded.

## Output

**Rejection record**

| Field | Content |
|---|---|
| ID, version, date | |
| Hypothesis | As first written |
| Criteria and results | Met, missed, not tested |
| Validity of the test | Checks done and not done |
| Decision and status | From the table |
| Reason | One sentence |
| Versions and parameters tried | Count |
| What was learned | Which assumption failed |
| Reopen only if | A specific, observable change, e.g. cost under 3 bps per side, or ten more years of data |
| Where the evidence is kept | File names |

## Limitations and failure conditions

- A true effect can be rejected through bad luck in a short sample; reopening
  conditions exist for that reason.
- Criteria written after seeing results weaken the decision; the record must
  say so.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `strategy-hypothesis`, `strategy-robustness-assessment`,
  `strategy-documentation`,
  `research-journal`
