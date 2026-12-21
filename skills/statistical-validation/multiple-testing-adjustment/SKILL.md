---
name: multiple-testing-adjustment
description: Corrects backtest evidence for the number of strategies, parameters, markets and filters that were tried - counting trials honestly, estimating how many were really different, adjusting p-values (Bonferroni, Holm, Benjamini-Hochberg) and computing the Deflated Sharpe Ratio when its inputs exist - and warns when the count is unknown. Use when a user says "I tried 200 combinations and this one works", asks about data snooping, data mining, p-hacking, multiple comparisons or the deflated Sharpe ratio. Not for planning a parameter study (parameter-research) or testing a selection procedure by splitting history (backtest-overfitting-probability).
license: MIT
metadata:
  version: "0.1.1"
---

# Multiple-Testing Adjustment

Produces an **adjusted judgement**: is the result still notable once the search
that found it is taken into account? With 20 useless, unrelated strategies, the
chance that at least one passes a 5% test is 64%.

**Never broken:** if the number of trials is unknown, the adjusted result is
*Unavailable*. A range of "what if" counts may be shown; a guess is never
presented as the answer.

## When to use

- The reported strategy is the best, or only surviving, of several.
- Many signals, markets or filters are being screened.
- A published idea is tested: others have searched the same data.

## When not to use

- One hypothesis, written down beforehand and tested once. Say so and stop.
- All variants' return series exist and the **selection procedure** is the
  question → `backtest-overfitting-probability` as well.
- The backtest itself may be faulty → `backtest-audit` first.

## Inputs

### Required

| Input | If missing |
|---|---|
| Number of trials, with how it was counted | Ask with the list in step 1; if unknown, show the break-even count |
| Result of the selected strategy: Sharpe ratio with length and frequency, or a p-value | Stop and ask |

### Optional

| Input | What it improves |
|---|---|
| Results of all trials | Holm, Benjamini-Hochberg, spread of Sharpe ratios |
| Average correlation between trials | Effective number of trials |
| Skewness and kurtosis of returns | Required for the Deflated Sharpe Ratio |

### Data requirements and alternatives

- Everything here can be done in a spreadsheet.
- **No code or spreadsheet:** use the table in Methods and compare the observed
  z-value by eye; Bonferroni and Holm need only multiplication.
- **No file access:** the user states the numbers.
- **No browsing:** not needed; the skill uses only the user's results and
  data.

## Workflow

1. **Count the trials.** Ask about parameter combinations; rules added or
   dropped; markets; timeframes; date ranges; stop and filter variants; changed
   cost assumptions; versions abandoned early; ideas taken from others'
   searches.
2. **Estimate how many were really different** (Methods).
3. **Choose the goal:** trust **one** chosen strategy (control the chance of any
   false finding) or shortlist **several** for more testing (control the share
   of false ones).
4. **Adjust** with the matching method.
5. **For a Sharpe ratio,** compute the Deflated Sharpe Ratio if length,
   skewness, kurtosis and the spread across trials are available. Steps and a
   spreadsheet version are in `references/deflated-sharpe-ratio.md`.
6. **Compute the break-even count:** how many trials make the result
   unremarkable?
7. **Judge** and state what data would settle the question.

**Stop and ask the user when:** the count looks implausibly low ("just this
one" after visible tuning), or failed trials were deleted.

## Methods and decision criteria

**What luck alone gives**

| Independent trials | 1 | 5 | 10 | 20 | 50 | 100 | 1,000 |
|---|---|---|---|---|---|---|---|
| Chance of at least one false pass at 5% | 5% | 23% | 40% | 64% | 92% | 99% | ~100% |
| z needed for 5% overall, two-sided (Bonferroni) | 1.96 | 2.58 | 2.81 | 3.02 | 3.29 | 3.48 | 4.06 |

For an annualized Sharpe ratio over y years, z ≈ Sharpe × √y.

**Break-even count** for a two-sided p-value p at the 5% level: 0.05 / p. A
result with p = 0.004 stops passing at 13 trials.

**Effective number of trials,** a rough interpolation: N_eff = ρ̄ + (1 − ρ̄) × N,
where ρ̄ is the average correlation between the trials' returns. Eight variants
with ρ̄ = 0.57 count as about 4. Always show the result for the full N as well.

| Goal | Method | Rule, K p-values sorted from small to large |
|---|---|---|
| Trust one | Bonferroni | Adjusted p = K × p |
| Trust one, more power | Holm | (K − i + 1) × p(i), never lower than the one before |
| Shortlist | Benjamini-Hochberg | p(i) × K / i, never higher than the one after |
| Trust one, correlated variants | Best-of-K shuffle | Skill `permutation-testing` |
| Sharpe ratio of the best | Deflated Sharpe Ratio | Reference file |

*Synthetic example,* five signals:

| Raw p | 0.004 | 0.012 | 0.021 | 0.035 | 0.300 | Pass at 5% |
|---|---|---|---|---|---|---|
| Bonferroni | 0.020 | 0.060 | 0.105 | 0.175 | 1.000 | 1 |
| Holm | 0.020 | 0.048 | 0.063 | 0.070 | 0.300 | 2 |
| Benjamini-Hochberg | 0.020 | 0.030 | 0.035 | 0.044 | 0.300 | 4 |

Passing Benjamini-Hochberg at 5% means "expect up to about 5% of a list chosen
this way to be false, on average", not "each one is 95% certain". It assumes
independent or positively related tests.

| Finding | Reading (default) |
|---|---|
| Passes with the full N | Survives the search, if the count is honest |
| Passes with N_eff, fails with N | Depends on how alike the trials were: *Exploratory result* |
| Fails with N_eff | Consistent with a lucky search |
| Count unknown | *Unavailable*: at most *Exploratory result*; report the break-even count |

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*. A trial count from memory is *Estimated*.
- Counts are almost always too low. Say so beside the result.
- Adjustment repairs nothing else: look-ahead or missing costs survive it.
- Do not choose the correction after seeing which one passes.
- Reserved data reduces the need for correction only if it was used once.

## Output

1. **Adjusted verdict** in one sentence, with the trial count.
2. **Trial count:** how obtained, what is included, likely direction of error.
3. **Effective count** and average correlation, or *Unavailable*.
4. **Adjustment table:** raw and adjusted figures.
5. **Deflated Sharpe Ratio** with all inputs, or which input is missing.
6. **Break-even count.**
7. **Limitations and next test.**

## Limitations and failure conditions

- No formula recovers trials that nobody recorded.
- Strict correction can hide a real but small effect; new data is better than
  a better formula.
- The effective number of trials is a rough guide, not a measurement.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `parameter-research`, `permutation-testing`,
  `backtest-overfitting-probability`, `out-of-sample-validation`
- Source for the Benjamini-Hochberg rule: Benjamini, Y. and Hochberg, Y.
  (1995). "Controlling the False Discovery Rate." *Journal of the Royal
  Statistical Society, Series B*, 57(1), 289-300.
- Worked example: `examples/statistical-validation/best-of-eight-synthetic.md`
