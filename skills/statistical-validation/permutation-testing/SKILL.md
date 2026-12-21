---
name: permutation-testing
description: Tests whether a trading signal or strategy beats what the same trading with no information would give, by shuffling the link between signal and return - circular shifts of positions, label shuffles, sign flips, reshuffled price paths - and computing a p-value, including for the best of several strategies. Use when a user asks "could random entries do this?", "is my timing real or luck?", wants a randomisation or permutation test, or a p-value for a backtest. Not for intervals around a statistic (bootstrap-confidence-intervals), drawdown planning (monte-carlo-robustness) or cases where nothing can validly be shuffled, which it identifies.
license: MIT
metadata:
  version: "0.1.1"
---

# Permutation Testing

Produces a **p-value against a stated "no information" world**: how often would
a result this good appear if the signal had nothing to do with the returns? The
whole method depends on shuffling the right thing.

**Never broken:** write the null hypothesis in words before shuffling. If the
shuffle destroys something that would still be there without skill, the test is
invalid and is not reported.

## When to use

- Testing entry or timing value against random timing.
- Comparing returns on signal days with other days.
- Testing the best of several variants fairly, if all their returns exist.

## When not to use

- Nothing can be exchanged: one buy-and-hold position, or under about 10
  events.
- You want the size of an effect → `bootstrap-confidence-intervals`.
- The trades may contain look-ahead → `backtest-audit` first. A low p-value
  would only confirm the error.

## Inputs

### Required

| Input | If missing |
|---|---|
| Positions or signals by date, and the market's returns on the same dates | Ask; with strategy returns only, sign flips remain, with their stronger assumption |
| The statistic, fixed in advance | Default: mean return per period, or its t-statistic |

### Optional

| Input | What it improves |
|---|---|
| Returns of **all** variants tried | Test of the best one, corrected for choice |
| Costs per trade | Fair comparison when shuffles change turnover |
| Code that runs the full rules | Price-path test that includes optimisation |

### Data requirements and alternatives

- **Can run code:** 5,000 or more permutations, seed recorded.
- **Spreadsheet:** circular shifts with `=INDEX(...)` and an offset cell, one
  column per shift; small label tests can be listed completely.
- **Neither:** only very small exact tests by hand. Otherwise deliver the
  design, marked *suggested, not run*.
- **No file access:** the user pastes dated signals and returns.
- **No browsing:** not needed; the skill uses only the user's results and
  data.

## Workflow

1. **Write the null** in one sentence, for example "entry dates carry no
   information; exposure and holding times stay as they are".
2. **Choose what to shuffle** (Methods) so that everything else survives:
   average exposure, holding length, market drift, volatility clusters.
3. **Fix statistic, direction** (one- or two-sided) and number of permutations.
4. **Compute the observed statistic.**
5. **Permute and recompute.** Treat costs alike in every permutation.
6. **Compute the p-value** with the formula below. Never report zero.
7. **For the best of several,** use the maximum across variants in every
   permutation.
8. **Check the null distribution:** its centre should match the passive result,
   such as average exposure × market return. If not, the shuffle is wrong.
9. **Report** p, the spread of the null and the size of the effect.

**Stop and ask the user when:** no valid shuffle exists, or several nulls were
tried and only one gives a low p-value.

## Methods and decision criteria

| Null hypothesis | Shuffle | Preserves | Caution |
|---|---|---|---|
| Timing has no value | Shift the whole position series by a random number of bars, wrapping round | Exposure, holding times, turnover, market path | Only n − 1 different shifts; skip shifts shorter than the holding period |
| Signal days are like other days | Shuffle day labels | Number of signal days | Days must be independent; otherwise shuffle blocks |
| Returns are symmetric around zero | Flip signs at random | Size of each return | A long-biased strategy earns market drift: remove market exposure first |
| Order of price changes carries no information | Shuffle bar returns, rebuild prices, rerun **all** rules and tuning | Drift, distribution of returns | Destroys volatility clusters, so it can reject for that reason alone |
| No ranking skill across names | Shuffle scores among names within each date | Market and date effects | Keep sector groups together if scores are driven by sector |

```text
Random permutations:     p = (c + 1) / (B + 1)       c = permutations at least as good
All permutations listed: p = c / total               (the observed order is one of them)
Best of K variants:      c counts permutations where the maximum over K variants is at
                         least the observed best; apply the SAME shuffle to all K
```

*Synthetic example.* Returns in % on 4 signal days: 1.2, 0.8, −0.3, 1.5 (mean
0.80). On 4 other days: −0.6, 0.4, 0.1, −0.9 (mean −0.25). Difference 1.05 points.
Of the 70 ways to choose 4 days out of 8, 4 give a difference at least as large:
one-sided p = 4 / 70 = 0.057; two-sided 0.114. The smallest one-sided p possible
here is 1 / 70 = 0.014, so eight days could never give strong evidence.

| p-value | Reading (default) |
|---|---|
| Under 0.01, one planned test | Hard to explain by this null |
| 0.01-0.05 | Suggestive; needs new data |
| Over 0.05 | Not distinguishable from this null |
| Any value after several tests | Adjust with `multiple-testing-adjustment` |

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- A p-value is the chance of such data **if the null holds**. It is not the
  chance that the strategy is luck.
- Rejecting "random timing" does not show profit after costs.
- Data snooping: if parameters were tuned, the tuning must be repeated inside
  every permutation. Otherwise the p-value is too small.
- Report every null tried.

## Output

1. **Verdict:** null in words, p-value, reading.
2. **Design:** what was shuffled, what was preserved, statistic, sides,
   permutations, seed.
3. **Observed value against the null:** null mean, 5th and 95th percentiles.
4. **Best-of-several p-value** with the number of variants, if relevant.
5. **Validity check** of the null's centre.
6. **Not run and limitations.**

## Limitations and failure conditions

- Any dependence that the shuffle breaks can create a false result.
- A single history is used; the test says nothing about changed markets.
- With few events the test can rarely detect anything: a high p-value is then
  uninformative.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `signal-evaluation`, `benchmark-selection`,
  `multiple-testing-adjustment`, `bootstrap-confidence-intervals`
- Source for the "+1" in the formula: Phipson, B. and Smyth, G. K. (2010).
  "Permutation P-values Should Never Be Zero." *Statistical Applications in
  Genetics and Molecular Biology*, 9(1).
- Worked example: `examples/statistical-validation/best-of-eight-synthetic.md`
