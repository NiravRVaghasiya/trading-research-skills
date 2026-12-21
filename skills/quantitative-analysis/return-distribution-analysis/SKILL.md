---
name: return-distribution-analysis
description: Describes the statistical shape of a return series - mean, median, standard deviation, skewness, excess kurtosis, percentiles, tail frequencies versus a normal distribution, normality tests (Jarque-Bera), autocorrelation of returns and of squared returns (volatility clustering), and robust outlier detection - and explains what the shape means for risk measures and models that assume normal, independent returns. Use when a user asks whether returns are normal, about fat tails, skew, outliers, autocorrelation, volatility clustering, or wants a statistical profile of a market or strategy. Not for VaR estimates (var-cvar-estimation), performance ratios (risk-adjusted-performance) or data errors (data-quality-audit).
license: MIT
metadata:
  version: "0.2.1"
---

# Return Distribution Analysis

Produces a **distribution profile**: central tendency, spread, asymmetry,
tail heaviness, dependence over time, and outliers, each with how far it
departs from the normal, independent model that many formulas assume.
Financial returns typically have fatter tails than a normal distribution and
show volatility clustering; this matters for VaR, Sharpe ratio
interpretation, annualization and any test that assumes independence.

**Never broken:** test results are reported with sample size and
assumptions; "not rejected" is never reported as "proven normal"; outliers
are flagged, never removed silently.

## When to use

- "Are these returns normally distributed?", "How fat are the tails?"
- Skew, kurtosis, outliers, autocorrelation, volatility clustering.
- Before using methods that assume normality or independence.

## When not to use

- Tail-loss estimates → `var-cvar-estimation`.
- Data errors that look like outliers → `data-quality-audit` first.
- Ratios → `risk-adjusted-performance`.

## Inputs

### Required

| Input | If missing |
|---|---|
| Return series with frequency | Stop and ask |

### Optional

| Input | What it improves |
|---|---|
| Event dates | Explains outliers |
| A comparison series | Relative shape |

### Data requirements and alternatives

- At least 100 observations for meaningful skew and kurtosis; even then
  they are noisy and driven by a few extreme points.
- **Code or spreadsheet:** spreadsheet functions in
  `references/distribution-tests.md`.
- **Neither:** mean, median and a sorted list are feasible by hand for
  short series; moments and tests are not reliable by hand.
- **No file access:** the user pastes the dated returns.
- **No browsing:** not needed; events behind outliers are named only if the
  user supplies them.

## Workflow

1. **Confirm data quality** (extreme values may be errors:
   `data-quality-audit`, check P1/P2).
2. **Moments and percentiles:** mean, median, standard deviation, skewness,
   excess kurtosis, 1st/5th/95th/99th percentiles, min, max.
3. **Tails vs normal:** count returns beyond ±2σ and ±3σ and compare with
   the normal expectation (about 4.55% and 0.27% of observations).
4. **Normality test:** Jarque–Bera with p-value; interpret with n.
5. **Dependence:** autocorrelation of returns at lags 1–5; autocorrelation
   of squared or absolute returns (volatility clustering); Ljung–Box if
   available.
6. **Outliers:** robust z-scores using the median and MAD; list the largest
   with dates and any known event.
7. **Implications** for the user's purpose (Methods).
8. **Report** (Output).

**Stop and ask the user when:** extreme values have not been checked as
possible data errors and the user wants tail statistics; there are fewer than
about 100 observations for skewness, kurtosis or a normality test; or the
series mixes frequencies.

## Methods and decision criteria

| Finding | Implication |
|---|---|
| Excess kurtosis > 0 (fat tails) | Normal-based VaR understates tail losses; ±2σ bands are crossed more often than 5% |
| Negative skew | Large losses more common than large gains of the same size; Sharpe flatters |
| Return autocorrelation | √P annualization misstates volatility and Sharpe; possible stale pricing |
| Squared-return autocorrelation | Volatility clustering; recent volatility is informative; fixed-window estimates lag |

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- Report n, frequency, period and the exact skew/kurtosis definitions used
  (sample-adjusted or not; kurtosis or excess kurtosis).
- Show how much skew and kurtosis change when the single largest outlier is
  excluded (sensitivity), without removing it from the data.

## Output

1. **Profile table:** n, period, mean, median, SD, skew, excess kurtosis,
   percentiles, min, max.
2. **Tail table:** observed vs normal frequency beyond ±2σ, ±3σ.
3. **Tests:** Jarque–Bera (statistic, p-value); autocorrelations.
4. **Outliers** with dates.
5. **Implications** and **limitations**.

## Limitations and failure conditions

- Higher moments are dominated by a few observations; estimates are
  unstable.
- Tests have low power in small samples and reject trivially in huge ones;
  read effect sizes, not only p-values.
- Distribution shape changes across regimes.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `var-cvar-estimation`, `volatility-estimation`,
  `data-quality-audit`, `risk-adjusted-performance`
- Worked example: `examples/quantitative-analysis/performance-risk-synthetic.md`
