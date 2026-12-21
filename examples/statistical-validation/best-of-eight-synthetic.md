# The best of eight: validating and auditing a winner that has no skill

| Field | Value |
|---|---|
| Demonstrates | Skills `bootstrap-confidence-intervals`, `factor-exposure-analysis`, `multiple-testing-adjustment`, `permutation-testing`, `backtest-overfitting-probability`, `monte-carlo-robustness`, `backtest-audit` (0.1.0) |
| Data | **Synthetic.** 60 monthly returns in % for a market and eight strategy variants, generated in Python with random seed 7 (the first seed tried) and rounded to 2 decimals. The table below is the data |
| How the data was made | Market = normal(mean 0.7, sd 4). Each variant = 0.4 × market + a shared normal(0, 1.5) + its own normal(0, 2). **No variant has any skill:** true alpha is zero for all eight |
| Key assumptions | Returns are net of costs and in excess of cash (cash return taken as zero) |
| How figures were produced | Python standard library, from the rounded table. Simulated figures give their number of runs; other seeds move them slightly |
| Date written | 2026-12-20 |

> This example shows a method. It is not evidence that any strategy or
> security will perform well. Here the truth is known: none of these variants
> has an edge. The question is whether the tests say so.

## Scenario

"I tested eight versions of my rule on five years of monthly data. Version 3
made 38% with a Sharpe ratio of 0.72 and beat the other seven. Is it real?"

## Input data

All values *Synthetic*, monthly returns in %.

| Month | Market | V1 | V2 | V3 | V4 | V5 | V6 | V7 | V8 |
|---|---|---|---|---|---|---|---|---|---|
| 1 | −0.32 | 0.19 | 0.01 | −1.22 | 0.21 | 2.86 | 1.49 | 2.71 | 1.14 |
| 2 | 2.28 | −2.14 | 2.90 | 2.20 | 2.19 | −2.19 | −2.30 | −0.59 | 0.25 |
| 3 | 1.92 | 1.74 | −0.58 | 1.32 | 1.49 | −0.62 | 4.13 | 1.81 | 3.09 |
| 4 | −1.78 | −2.51 | −2.03 | −0.56 | −1.32 | −2.72 | −3.74 | −2.86 | 0.62 |
| 5 | −2.53 | 0.21 | −3.63 | −0.55 | 1.97 | −4.67 | −1.29 | −0.86 | −2.28 |
| 6 | 2.69 | −1.95 | 2.64 | 2.32 | 2.87 | 3.86 | 1.71 | 1.22 | −1.62 |
| 7 | 3.16 | −0.56 | −2.18 | −1.59 | −0.72 | 2.92 | −3.72 | −2.57 | 0.83 |
| 8 | 6.47 | −0.34 | −1.58 | 4.17 | 1.98 | 1.22 | 5.41 | 5.66 | 3.77 |
| 9 | 1.68 | 4.51 | 2.56 | 2.36 | 2.42 | −1.81 | 3.89 | 3.23 | 2.38 |
| 10 | −7.20 | −2.14 | −7.45 | −4.20 | −1.79 | −6.45 | −0.61 | −2.72 | −4.13 |
| 11 | 2.00 | 2.02 | 4.07 | 0.45 | 0.95 | 3.86 | 1.83 | 0.01 | 3.67 |
| 12 | 6.56 | −0.80 | 1.69 | 1.66 | 1.36 | 4.77 | −0.10 | 4.48 | −0.58 |
| 13 | −2.45 | 2.23 | 1.69 | 0.66 | 0.25 | 0.27 | 1.12 | −0.38 | 0.52 |
| 14 | 2.99 | 2.73 | 2.33 | 5.22 | 1.85 | 0.34 | 0.45 | 1.17 | 3.05 |
| 15 | −0.65 | 3.99 | −4.81 | −1.93 | 0.81 | 1.12 | 0.80 | −0.54 | 1.63 |
| 16 | 1.83 | 4.81 | 0.66 | −1.16 | −0.25 | −0.50 | −0.18 | −5.51 | −1.03 |
| 17 | 4.73 | 0.01 | 2.05 | 1.85 | 3.12 | −3.26 | −0.57 | −0.54 | 1.39 |
| 18 | 5.07 | 0.18 | −4.89 | −0.63 | −4.98 | −1.65 | 0.39 | −2.30 | −1.62 |
| 19 | 3.89 | 1.59 | 4.83 | 3.86 | 1.18 | 7.26 | −0.53 | 3.60 | 1.24 |
| 20 | 1.23 | 1.99 | 2.83 | −1.51 | −1.47 | 2.78 | −0.38 | −0.50 | −1.39 |
| 21 | 5.77 | 6.37 | 1.55 | 3.43 | 1.15 | 4.96 | 6.60 | 1.65 | 6.55 |
| 22 | 4.65 | −2.35 | 4.41 | 1.40 | 0.39 | 2.39 | 2.41 | 4.59 | −0.45 |
| 23 | 5.24 | 7.23 | 3.97 | 2.84 | 6.37 | 4.56 | 4.58 | 7.18 | 3.80 |
| 24 | −8.49 | −7.68 | −2.34 | −3.34 | −5.20 | −3.99 | −2.31 | −3.82 | −1.32 |
| 25 | 0.45 | 4.73 | 4.96 | 0.40 | 3.50 | −2.01 | −0.42 | −2.18 | 3.88 |
| 26 | −4.23 | −2.09 | −1.77 | −2.89 | −1.24 | 1.87 | −1.62 | −0.65 | 0.29 |
| 27 | −0.09 | −3.04 | 0.22 | −5.22 | −3.12 | 0.09 | −0.34 | −1.91 | −0.32 |
| 28 | 1.36 | −4.35 | −2.50 | 0.62 | −2.35 | −3.03 | −2.76 | −4.29 | −1.46 |
| 29 | −4.02 | −5.78 | −0.41 | −2.34 | −4.95 | 0.39 | −1.61 | −5.52 | −2.81 |
| 30 | 1.86 | 1.62 | 1.55 | 1.39 | 0.71 | 2.73 | 1.38 | 0.96 | −4.11 |
| 31 | 4.29 | 3.08 | 2.74 | 7.56 | 0.16 | 4.62 | 8.53 | 1.82 | 5.06 |
| 32 | 8.25 | 4.24 | 4.92 | 1.31 | 2.94 | 3.70 | 4.77 | 3.05 | 2.73 |
| 33 | −3.36 | −0.10 | −1.68 | −3.59 | −3.57 | 3.45 | 0.40 | −0.61 | −7.07 |
| 34 | 3.19 | 5.36 | 2.85 | 1.86 | 3.04 | −1.89 | 4.06 | 2.65 | 0.59 |
| 35 | 6.00 | 2.31 | 3.78 | 5.70 | 5.48 | 4.32 | 3.17 | 9.36 | 7.19 |
| 36 | −4.08 | −0.24 | −1.67 | −0.01 | −2.03 | −5.39 | −3.13 | −7.97 | −5.14 |
| 37 | 0.46 | −0.49 | 0.72 | 1.89 | 1.72 | 2.25 | 1.39 | 0.32 | 2.55 |
| 38 | 0.90 | −2.13 | −0.88 | −1.10 | −0.57 | −0.88 | −0.53 | −1.15 | −3.40 |
| 39 | 2.39 | 3.40 | 2.16 | 3.43 | 0.60 | −1.26 | 2.65 | 0.67 | 4.01 |
| 40 | −3.64 | −7.48 | −2.24 | −6.16 | −8.14 | −6.92 | −4.36 | −4.40 | −5.04 |
| 41 | 6.64 | 3.67 | 4.91 | 7.02 | 5.66 | 5.76 | 1.55 | 3.42 | 5.17 |
| 42 | −0.49 | 2.60 | 3.23 | 0.98 | 6.50 | 3.89 | 0.98 | 1.59 | 6.60 |
| 43 | −0.67 | 3.00 | 1.06 | −1.29 | 1.42 | 1.76 | 3.30 | 2.61 | 1.09 |
| 44 | 4.11 | 2.87 | 2.57 | 1.97 | 3.83 | 0.35 | 1.20 | 2.47 | −0.47 |
| 45 | −1.04 | −4.80 | −2.29 | −2.30 | −3.54 | −3.89 | −6.26 | 0.22 | −2.40 |
| 46 | 5.07 | 0.34 | −2.93 | 2.27 | 2.58 | −3.09 | 0.60 | 1.97 | −2.82 |
| 47 | −6.60 | −5.50 | −7.04 | −4.18 | −3.74 | −2.97 | −2.83 | −1.23 | −1.91 |
| 48 | −4.55 | −4.70 | −4.73 | −2.74 | −2.57 | −1.60 | −5.75 | −5.05 | −2.62 |
| 49 | −0.10 | −0.63 | −2.03 | 0.90 | 0.20 | −0.68 | −1.85 | −0.85 | −5.95 |
| 50 | −3.23 | −4.24 | −0.84 | −0.94 | −3.99 | −1.74 | −1.86 | −0.31 | −0.01 |
| 51 | 0.55 | −1.34 | −1.19 | 0.41 | −0.47 | −2.50 | −3.76 | −1.80 | −2.54 |
| 52 | −3.75 | −2.66 | −1.46 | −0.63 | −2.50 | 2.98 | −2.32 | 0.53 | −1.43 |
| 53 | 5.16 | −3.00 | −1.00 | −0.29 | 3.18 | −0.85 | 1.06 | 0.03 | 0.40 |
| 54 | 2.74 | 1.88 | −1.29 | 3.22 | −1.17 | 1.36 | 5.10 | 0.42 | 0.90 |
| 55 | 5.35 | 0.56 | 2.70 | 3.34 | 3.60 | 0.64 | 5.69 | 5.51 | 2.22 |
| 56 | 1.77 | 2.90 | −1.34 | 1.42 | −0.89 | −1.32 | 1.50 | 2.73 | 0.05 |
| 57 | −2.01 | 0.31 | 1.03 | 3.46 | 2.68 | −0.63 | 4.98 | 0.42 | 1.99 |
| 58 | −1.89 | −4.32 | 2.75 | 1.91 | −3.25 | −3.83 | −4.06 | 1.53 | −1.74 |
| 59 | 0.46 | −0.53 | −2.46 | −0.24 | −3.16 | −0.43 | 0.33 | 0.65 | −0.75 |
| 60 | −2.91 | −1.90 | 2.21 | 0.61 | −1.16 | −1.87 | −2.33 | −2.80 | −1.63 |

| Series | Mean a month | Standard deviation | Sharpe, annualized | Market loading |
|---|---|---|---|---|
| Market | 0.885% | 3.80% | 0.81 | 1 |
| V1 | 0.048% | 3.38% | 0.05 | 0.51 |
| V2 | 0.222% | 2.99% | 0.26 | 0.44 |
| **V3** | **0.580%** | **2.81%** | **0.72** | **0.51** |
| V4 | 0.170% | 3.03% | 0.19 | 0.50 |
| V5 | 0.145% | 3.19% | 0.16 | 0.43 |
| V6 | 0.432% | 3.13% | 0.48 | 0.48 |
| V7 | 0.272% | 3.18% | 0.30 | 0.53 |
| V8 | 0.177% | 3.10% | 0.20 | 0.43 |

All *Derived*. V3 compounded to +38.3% with a maximum drawdown of −12.2%.

## Walk-through

### 1. Scope of the audit (`backtest-audit`)

| Item | Status |
|---|---|
| Independence | **Self-review**: the same assistant generated the data and audits it. Highest possible disposition: *Exploratory result* |
| Evidence received | Monthly returns of all eight variants. No rules, trades, prices or cost model |
| Claims | "+38%", "Sharpe 0.72", "best of eight" |
| Recomputed | All three match the table |

### 2. How precise is the Sharpe ratio? (`bootstrap-confidence-intervals`)

Circular block bootstrap of V3, 10,000 resamples, block length 4 (60^(1/3) ≈ 3.9),
seed 1.

| Block length | 95% interval for the Sharpe ratio |
|---|---|
| 2 | −0.09 to 1.57 |
| **4** | **−0.07 to 1.54** |
| 8 | 0.00 to 1.51 |
| Formula, 0.715 ± 1.96 × 0.452 | −0.17 to 1.60 |

The interval includes zero at every block length. Against the market, paired by
month, the difference in annual mean return is −11.8 to +4.3 points: V3 did not
clearly trail the market either.

### 3. What explains the return? (`factor-exposure-analysis`)

Regression of V3 on the market:

| Term | Estimate | Standard error | t |
|---|---|---|---|
| Alpha, per month | 0.126% | 0.271% (Newey-West, 3 lags: 0.244%) | 0.46 (0.51) |
| Market loading | 0.514 | 0.070 | 7.3 |
| R² | 0.48 | | |

Of 6.96% a year, 5.45% came from holding about half a market and 1.51% is
unexplained, with a 95% interval of −5.0% to +8.0%. Most of the "edge" is market
exposure that could be had without the rule.

### 4. Allowing for the search (`multiple-testing-adjustment`)

Inputs: per-month Sharpe ratio 0.2065; T = 60; skewness 0.03; kurtosis 3.11;
standard deviation of the eight per-month Sharpe ratios 0.0608; average
correlation between variants 0.57, so N_eff = 0.57 + 0.43 × 8 ≈ 4.0.

| Trials assumed | Hurdle, annualized Sharpe | Probability measure |
|---|---|---|
| 1 (Probabilistic Sharpe Ratio against zero) | 0 | 0.942 |
| 4 (effective) | 0.22 | 0.861 |
| 8 (all) | 0.31 | 0.815 |
| 50 (if earlier ideas are counted) | 0.48 | 0.698 |

Without the search, 0.94 is close to the usual 0.95 convention, for a strategy
with no skill at all. With it, nothing remains notable.

### 5. Best of eight against random signs (`permutation-testing`)

Null: "after removing market exposure, monthly returns are symmetric around
zero". The same random sign flips were applied to all eight market-hedged series,
5,000 times, seed 2. Statistic: t-value of the mean.

| | Value |
|---|---|
| V3 hedged t-value | 0.48 |
| p-value for V3 alone | 0.31 |
| p-value for the best of eight | 0.79 |
| 95th percentile of the best of eight under the null | 2.50 |

Hedging removes most of V3's lead: as market-neutral returns it is no longer
unusual, and in this test the best of eight is ordinary. A shortcut: the market
loadings were estimated on the same data, so the hedge is slightly too good.

### 6. Does choosing the best help? (`backtest-overfitting-probability`)

Defensibility: all variants included ✓; same dates ✓; blocks of 10 months
against unknown holding periods (*not verifiable*); choice by highest Sharpe ✓.

With 6 blocks of 10 months there are 20 splits. The chosen variant ranked in the
lower half of the unseen side in 10: **PBO = 0.50**. It lost there in 8 of 20.
Average Sharpe ratio where chosen 0.88, where unseen 0.18. V3 was chosen in 11
splits, but its good unseen record in some of them is not a separate test: it is
the same history counted again.

With 4 blocks PBO = 0.50; with 10, 0.43. The skill's table of noise results shows
that a PBO from 8 variants and 60 months can land anywhere between about 0.1 and
0.9 even with no skill, so the figure warns without proving much.

A simple split makes the same point: choosing on months 1-30 would have picked V8
(Sharpe 0.68), which then returned −0.14 in months 31-60.

### 7. Drawdown to plan for (`monte-carlo-robustness`)

Monthly returns of V3 reshuffled or resampled 10,000 times, seed 3. Monthly
returns are used because there is no trade list.

| | 5th percentile | Median | 95th percentile |
|---|---|---|---|
| Maximum drawdown, reshuffled | −19.2% | −12.2% | −8.2% |
| Maximum drawdown, resampled | −23.5% | −12.2% | −6.5% |
| Five-year result, resampled | −3.2% | +38.4% | +96.6% |

The actual drawdown, −12.2%, sits at the median: an ordinary order. Plan for about
−19% to −24%. **Note the trap:** 93% of resampled paths end in profit, for a
strategy with no skill. Resampling assumes that the past average will recur, and
here it came from the market.

### 8. Audit areas (`backtest-audit`)

| # | Area | Status | Evidence |
|---|---|---|---|
| 1 | Data provenance and quality | Pass | Generation method and seed stated; table recomputed |
| 2 | Sample size | Concern | 60 months, one sample; trade count unknown |
| 3 | Signal timing | Not verifiable | No rules or trades |
| 4 | Execution assumptions | Not verifiable | No fills |
| 5 | Fees and slippage | Not verifiable | "Net of costs" claimed; no cost model |
| 6 | Survivorship and look-ahead | Not verifiable | No universe or signals |
| 7 | Parameter selection | Concern | Best of 8, chosen on the full sample |
| 8 | Out-of-sample integrity | Fail | No reserved data; choice and evaluation on the same 60 months |
| 9 | Benchmark choice | Concern | No benchmark named; the market at 0.5 exposure explains most of the return |
| 10 | Statistical uncertainty | Pass | Tested in steps 2-7 |
| 11 | Reproducibility | Pass | Figures reproduced from the table |

The *Fail* in area 8 is **major**, not voiding: it limits the evidence, it does
not make the numbers wrong.

| Test | Status |
|---|---|
| Bootstrap interval, factor regression, trial adjustment, sign-flip test, PBO, Monte Carlo | Completed (by the auditor) |
| Trade trace, one-bar delay, doubled costs | Suggested, not run: no trades |
| Out-of-sample test on new data | Suggested, not run |

## Output

| Item | Result |
|---|---|
| Disposition | **Insufficient evidence** (row 2: signal timing and costs not verifiable) |
| If rules and trades were supplied and passed | No better than *Exploratory result* (row 3: interval includes zero after the search) |
| Most serious finding | The return is mostly market exposure; the unexplained part cannot be told from zero |
| Next actions, fewest first | 1. Compare with holding half the market. 2. Supply rules and trades. 3. Freeze V3 and test it on new data |

## What to notice

- **Each test alone looked passable.** A Sharpe ratio of 0.72, a probability of
  0.94 against zero, 93% of Monte Carlo paths in profit. Only the search and the
  market exposure explained them.
- **The factor regression did the most work.** Most of the return was beta.
- **The audit was capped before it began.** Self-review cannot support more than
  *Exploratory result*, whatever the tests show.
- **The tests agreed here because the data has no skill.** With a real but small
  edge, sixty months would usually be just as inconclusive.
