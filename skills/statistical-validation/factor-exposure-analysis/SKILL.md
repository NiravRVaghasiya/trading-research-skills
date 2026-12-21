---
name: factor-exposure-analysis
description: Tests how much of a strategy's or portfolio's return is explained by known exposures - the market, size, value, momentum, quality, bond, credit or currency factors - using a returns regression that reports factor loadings, unexplained return (alpha) with its uncertainty, and a split of average return by source. Use when a user asks "is this alpha or just beta?", "what factors am I exposed to?", "why does it beat the index?" or wants a multi-factor regression. Not for a single beta or correlation (correlation-beta-analysis), choosing the benchmark (benchmark-selection) or splitting risk by holding (portfolio-risk-decomposition).
license: MIT
metadata:
  version: "0.1.1"
---

# Factor Exposure Analysis

Produces a **split of past return into what known exposures explain and what
they do not**. A strategy can beat cash for years only because it held the
market, small companies or long bonds. That may be fine, but it is not skill,
and it can usually be had more cheaply.

**Never broken:** "alpha" always means *unexplained by the named factors in this
sample*, and is never given without its standard error. Leaving a factor out
creates alpha.

## When to use

- A strategy beats its benchmark and the user wants to know why.
- A "market-neutral" or "diversifying" claim needs checking.
- Two strategies look different but may be the same bet.

## When not to use

- One asset against one index → `correlation-beta-analysis`.
- The benchmark is still undecided → `benchmark-selection`.
- No factor series exist and none can be supplied → use a broad market index
  only, and say that other exposures were not tested.

## Inputs

### Required

| Input | If missing |
|---|---|
| Strategy returns, net, dated | Stop and ask |
| At least one factor or index return series, same dates, currency and frequency | Ask; never invent factor returns |
| Risk-free return for the period | Use raw returns, and say that alpha then contains part of the cash return |

### Optional

| Input | What it improves |
|---|---|
| Further factor series with their source and construction | A fuller explanation |
| Exposure or position history | Tells changing exposure from constant exposure |
| Number of variants tried | Weight given to a significant alpha |

### Data requirements and alternatives

- At least 36 monthly observations, and at least 10 per factor (defaults).
- **Can run code:** regression with autocorrelation-robust errors.
- **Spreadsheet:** `=LINEST(y,x_range,TRUE,TRUE)`. Coefficients come back in
  **reverse** column order, with ordinary errors only.
- **Neither:** no regression by hand beyond one factor. Interpret supplied
  output.
- **No file access:** the user pastes aligned returns. **No browsing:** factor
  data is *User-provided*; name its source and download date.

## Workflow

1. **List plausible exposures from the rules,** before regressing: what does the
   strategy hold, and what does that imply?
2. **Choose few factors** (Methods) and fix them.
3. **Align** dates, currency, frequency and return type. Subtract the risk-free
   return from the strategy and from long-only indices, not from long-short
   factors.
4. **Regress.** Formulas, robust errors and lags are in
   `references/factor-regression.md`.
5. **Check the fit:** R², remaining autocorrelation, factors that move together,
   single points that drive the result.
6. **Split the average return:** loading × factor average, for each factor, plus
   alpha.
7. **Check stability:** halves of the sample, or rolling 36-month loadings.
8. **Adjust** the reading of alpha for the number of variants tried.
9. **Interpret:** which exposures are intended, which are accidental.

**Stop and ask the user when:** factor currency or construction is unknown, or
factors are being added or removed until alpha looks significant.

## Methods and decision criteria

| Strategy | Start with |
|---|---|
| Long-only or long/flat equity | Market |
| Stock selection | Market, size, value, momentum; add profitability or quality if available |
| Multi-asset | Equity, government bonds, commodities, currency |
| Bonds and credit | Term, credit |
| Trend following | The same markets held long, plus a simple trend benchmark |
| Market neutral | Market, to confirm a loading near zero, then the style factors |

*Synthetic example,* 60 monthly returns of the best of eight variants, one
factor (market average 0.885% a month):

```text
Loading β = 0.51 (standard error 0.07)      R² = 0.48
Alpha = 0.126% a month (standard error 0.271), t = 0.46
Average return a year: 6.96% = 5.45% from the market + 1.51% unexplained
95% interval for alpha: −5.0% to +8.0% a year
```

Nearly four fifths of the return came from owning half a market. The rest
cannot be told from zero.

| Finding | Reading (default) |
|---|---|
| Alpha t under 2 | Not distinguishable from zero; return explained by exposures is still real past return |
| Alpha t of 2 to 3 | Suggestive, only if one strategy was tried |
| Alpha t above 3 | Notable; check trials, costs, missing factors |
| Loading large and unintended | Hidden bet: compare with simply holding the factor |
| Low R² with a "market-neutral" claim | Consistent with the claim, if loadings are stable and stress months agree |
| Loadings change sign between halves | Constant-exposure model unsuitable: average loadings mislead |

Harvey, Liu and Zhu (2016) argue that newly proposed factors should clear a
t-statistic of about 3, because so many have been searched for.

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- Published factor returns usually exclude trading and borrowing costs.
  Comparing them with a net strategy is strict on the strategy: say so.
- Stale or asynchronous prices push loadings toward zero and create false
  alpha. Use lags or lower frequency.
- Selection bias: report every factor set tried.
- A strategy that times the market can have a low average loading and a high
  one when it hurts. Look at the worst 10% of market months separately.

## Output

1. **Answer:** share of return explained, alpha with interval, main exposure.
2. **Factor list** with source, currency, construction and reason.
3. **Regression table:** loading, standard error, t; R²; n; error type.
4. **Return split** by source, adding up to the total.
5. **Stability and stress months.**
6. **Intended and accidental exposures.**
7. **Not tested:** factors unavailable.
8. **Limitations.**

## Limitations and failure conditions

- Explains the past sample with the factors supplied; another set can give
  another alpha.
- Regression finds average association, not cause.
- Options and other non-linear payoffs are badly described by constant loadings.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `correlation-beta-analysis`, `benchmark-selection`,
  `portfolio-risk-decomposition`, `multiple-testing-adjustment`,
  `exposure-concentration`
- Worked example: `examples/statistical-validation/best-of-eight-synthetic.md`
