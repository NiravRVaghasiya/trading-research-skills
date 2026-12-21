---
name: strategy-hypothesis
description: Turns a trading or investment idea into a falsifiable hypothesis before any backtest - mechanism, measurable prediction, null hypothesis, required sample, competing explanations, and pass, fail and inconclusive criteria written down in advance. Use when a user has an idea or market belief and asks how to test it, wants to "formulate a hypothesis", or is about to run a backtest without stating what would prove the idea wrong. Not for brainstorming (strategy-ideation), writing entry and exit rules (strategy-rule-specification) or running the test itself.
license: MIT
metadata:
  version: "0.1.1"
---

# Strategy Hypothesis

Produces a **pre-registered hypothesis record**: what is claimed, why, what
the data should show if it is true, and what result would end the research. A
backtest without this can always be explained afterwards. Writing the failure
criteria first is the cheapest protection against fooling oneself.

**Never broken:** pass and fail criteria are fixed before results are seen.
If they change later, the change and its date are recorded and the old test
no longer counts as a confirmation.

## When to use

- "I think small caps do better in January. How do I test that?"
- Before specifying rules or running any backtest.
- Reviewing research where the claim was never clearly stated.

## When not to use

- No idea yet → `strategy-ideation`.
- The claim is agreed and needs exact rules → `strategy-rule-specification`.
- Results already exist and are being explained → record that this is
  after the fact, and use the skill to plan a test on **unused** data.

## Inputs

### Required

| Input | If missing |
|---|---|
| The idea, in the user's words | Stop and ask |
| Market, instruments and horizon | Ask; propose a default and mark it *Estimated* |
| What data has already been looked at | Ask; if unknown, treat all available history as already seen |

### Optional

| Input | What it improves |
|---|---|
| Cost estimate | Smallest effect worth finding |
| Volatility of the traded return | Sample-size estimate |
| Prior research | Expected effect size and known counter-evidence |

### Data requirements and alternatives

- Only summary facts are needed: history length, frequency, and approximate
  volatility. **No file access or code:** the sample-size formula below works
  on a calculator.
- **No browsing:** prior research is *User-provided* or marked as not checked.

## Workflow

1. **Restate the idea** as: population, condition, outcome, horizon.
2. **State the mechanism:** who is on the other side and why it persists.
3. **Write the prediction** with direction and unit: "mean 5-day excess return
   after the condition is above that on all other days".
4. **Write the null:** usually "no difference from the benchmark after costs".
5. **Set the smallest useful effect:** the round-trip cost plus the margin the
   user needs. A real effect below this is irrelevant.
6. **Check the sample** (Methods). If too small, redesign or stop now.
7. **List competing explanations** (market exposure, size, sector, a few
   events, data errors) and the observation that would separate each from the
   hypothesis.
8. **Derive side predictions.** If the mechanism is right, where should the
   effect be stronger, weaker or absent? These are harder to fit by luck.
9. **Fix the decision rules:** pass, fail, inconclusive, and the number of
   variants allowed.
10. **Reserve untouched data** for the final test and write its dates down.
11. **Date the record** and assign an ID.

**Stop and ask the user when:** no observation could falsify the claim, or
all the data has already been examined.

## Methods and decision criteria

**Sample size (approximate).** To detect a mean effect d when one
independent observation has standard deviation s, with a 5% two-sided test
and 80% power:

```text
n ≈ (2.8 × s / d)²
```

2.8 is 1.96 + 0.84. Assumes independent observations of roughly equal
variance. *Synthetic* example: s = 4% per trade and d = 0.5% → n ≈ (2.8 × 8)² ≈
502 trades. Overlapping or simultaneous trades are not independent: count
distinct periods instead.

**Decision rules (default wording; agree on the numbers with the user)**

| Outcome | Rule |
|---|---|
| Pass to next stage | Effect has the predicted sign, the interval excludes zero, the point estimate exceeds the smallest useful effect, and main side predictions hold |
| Fail | The interval lies below the smallest useful effect, or the key side prediction is contradicted |
| Inconclusive | Anything else. Not a pass; say how much more data would be needed |

**Quality test for a hypothesis:** specific, measurable, directional,
falsifiable, and stated without reference to its own backtest.

| Weak | Testable |
|---|---|
| "Momentum works" | "Among the 500 most liquid stocks, the top fifth by 12-1 month return beats the equal-weighted universe over the next month by more than 0.3% before costs" |
| "Buy when oversold" | "When 3-day RSI closes below 15 above the 200-day average, the mean return over the next 5 sessions exceeds that of other days above the average" |

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- Data snooping: state the number of related hypotheses already tested; more
  attempts require stronger evidence.
- Look-ahead: confirm that the condition can be known before the outcome
  window starts.
- "Not significant" does not mean "no effect" when the sample is small.
- Never rewrite the hypothesis to fit the result. Open a new record.

## Output

**Hypothesis record**

| Field | Content |
|---|---|
| ID, date, version | |
| Claim | One sentence: population, condition, outcome, horizon |
| Mechanism | Counterparty and reason it persists |
| Prediction and null | With units |
| Smallest useful effect | With the cost basis |
| Sample | Needed n, available independent n |
| Competing explanations | Each with its separating test |
| Side predictions | Two or more |
| Decision rules | Pass, fail, inconclusive |
| Data | Already seen; reserved (dates) |
| Variants allowed | Number |

Follow it with **open questions** and the next step.

## Limitations and failure conditions

- A well-formed hypothesis can still be false, and a true one can fail in a
  short sample.
- The sample formula is approximate; fat tails and dependence raise the
  number needed.
- If the history has been seen, only new or different data can confirm: tell
  the user this directly.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `strategy-ideation`, `strategy-rule-specification`,
  `signal-evaluation`, `strategy-rejection`,
  `hypothesis-tracking`
- Worked example: `examples/strategy-research/sma-crossover-synthetic.md`
