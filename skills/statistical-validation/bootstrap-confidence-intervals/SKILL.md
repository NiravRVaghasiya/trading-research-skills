---
name: bootstrap-confidence-intervals
description: Puts a confidence interval around a backtest statistic - average return, Sharpe ratio, profit factor, or the difference from a benchmark - by resampling the returns in blocks, with block length, number of resamples, small-sample warnings and a plain reading of the result. Use when a user asks "how certain is this Sharpe ratio?", "is the difference from the index real?", "what is the margin of error?" or wants bootstrap intervals. Not for planning drawdowns from a trade list (monte-carlo-robustness), testing against a no-skill rule (permutation-testing) or correcting for many strategies tried (multiple-testing-adjustment).
license: MIT
metadata:
  version: "0.1.1"
---

# Bootstrap Confidence Intervals

Produces an **interval around a reported number**. The bootstrap treats the
observed returns as a stand-in for the unknown process, draws many artificial
histories from them, and measures how much the statistic moves.

**Never broken:** an interval covers sampling noise only. It does not correct
for look-ahead, missing costs, or having picked the best of many versions.

## When to use

- A report states a Sharpe ratio, average trade or excess return as one number.
- The statistic has no simple error formula (profit factor, a difference
  between two strategies).
- Returns are skewed, fat-tailed or correlated over time.

## When not to use

- A quick check of a Sharpe ratio only: standard error ≈ 1 / √years.
- The result is the best of several tried → also
  `multiple-testing-adjustment`.
- Maximum drawdown for planning → `monte-carlo-robustness`.

## Inputs

### Required

| Input | If missing |
|---|---|
| Dated periodic returns, net of costs, or independent trade returns | Stop and ask; an interval cannot be built from a summary number |
| The statistic and what counts as "no effect" | Default: the reported statistic against zero |

### Optional

| Input | What it improves |
|---|---|
| Benchmark returns on the same dates | Interval for the difference |
| Holding period | Block length |
| Smallest useful effect | A verdict that goes beyond "above zero" |

### Data requirements and alternatives

- At least about 30 independent observations; under 20, give the interval only
  as an illustration.
- **Can run code:** 10,000 resamples, seed recorded.
- **Spreadsheet** (60 returns in A2:A61): single-observation resampling with
  `=INDEX(A$2:A$61,RANDBETWEEN(1,60))` in 500 or more columns, then
  `=PERCENTILE.INC(...)`. Blocks need the method in the reference file.
- **Neither:** use the formula interval in `references/block-bootstrap.md`
  and label it *approximate*; mark the bootstrap *not run*.
- **No file access:** the user pastes the returns.
- **No browsing:** not needed; the skill uses only the user's results and
  data.

## Workflow

1. **Fix the statistic,** frequency and confidence level (default 95%) first.
2. **Check dependence:** holding period, overlap, correlation of returns with
   the previous period. Overlapping trades are not independent observations:
   use periodic portfolio returns.
3. **Choose the block length** (Methods; detail in
   `references/block-bootstrap.md`).
4. **Resample blocks with replacement** until the original length is reached.
   For a difference, draw the **same dates** for strategy and benchmark.
5. **Compute the statistic** on every resample.
6. **Take the 2.5th and 97.5th percentiles.**
7. **Repeat with half and double the block length.** If the conclusion changes,
   say that it depends on the choice.
8. **Compare** with the formula interval as a sanity check.
9. **Interpret** against the smallest useful effect, not only zero.

**Stop and ask the user when:** there are under 20 independent observations, or
the user wants to keep only the block length that excludes zero.

## Methods and decision criteria

| Choice | Default | User can change? |
|---|---|---|
| Resamples | 10,000 | Yes |
| Block length | Larger of n^(1/3), rounded, and the holding period in bars | Yes |
| Interval | Percentile, two-sided 95% | Yes |
| Sensitivity | Half and double the block | Yes |

*Synthetic example.* Twelve monthly values: 0.06, −0.02, 0.09, 0.03, −0.05, 0.07,
0.04, 0.01, −0.03, 0.08, 0.05, 0.03. Mean 0.030.

| Method | 95% interval |
|---|---|
| Student t (11 degrees of freedom) | 0.002 to 0.058 |
| Percentile bootstrap, 20,000 resamples, block 1 | 0.005 to 0.053 |

**The bootstrap looks more certain, and should not.** With small samples the
percentile interval is too narrow. In a simulation with normal data, intervals
labelled 95% contained the true mean about 90% of the time for n = 10, 92% for
20, 93% for 30 and 94% for 60. Under 30 observations, use the wider of the two.

| Result | Reading (default) |
|---|---|
| Whole interval above the smallest useful effect | Supports a useful effect, before trial adjustment |
| Above zero, but includes trivial values | Positive; size uncertain |
| Includes zero and the useful effect | Cannot tell. This is not proof of no effect |
| Whole interval below the useful effect | Evidence against a useful strategy |

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- The share of resamples below zero is **not** the probability that the
  strategy will lose, nor a p-value.
- Extremes (maximum drawdown, worst day) are poorly served by the bootstrap:
  no resample contains a day worse than the worst observed.
- Include periods without trades; dropping them inflates the Sharpe ratio.
- Data snooping: state the number of variants tried next to the interval.
- Never report an interval that was not computed. Say *suggested, not run*.

## Output

1. **Statement:** statistic, interval and reading in one sentence.
2. **Set-up:** n, frequency, period, block length, resamples, seed, method.
3. **Interval table:** chosen block, half, double, formula interval.
4. **Difference from benchmark,** paired by date, if available.
5. **Trial count** and whether adjusted.
6. **Not run and limitations.**

## Limitations and failure conditions

- If the sample holds one market condition, so does every resample.
- The method assumes a stable process; a trend in the mean or a change of
  regime breaks that.
- A narrow interval around a biased backtest is precisely wrong.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `risk-adjusted-performance`, `monte-carlo-robustness`,
  `permutation-testing`, `multiple-testing-adjustment`
- Worked example: `examples/statistical-validation/best-of-eight-synthetic.md`
