# Time-series momentum

| Field | Value |
|---|---|
| ID | time-series-momentum |
| Family | momentum |
| Version | 0.1.0 |
| Status | Defined |
| Last reviewed | 2026-12-20 |

> **Status meaning.** *Defined*: rules written, not tested. *Under
> research*: testing in progress, see linked evidence. *Rejected*: failed
> validation, kept for the record. No status means "proven". Inclusion in
> this catalogue says nothing about profitability.

## Market hypothesis

An asset's own past-year excess return has tended to say something about the
sign of its next-month return, possibly through slow reaction to information
and gradual position changes. **Falsified if** the sign of the past return
does not separate later returns out of sample across most of the instruments.

## Scope

| Item | Value |
|---|---|
| Asset classes | Diversified liquid futures; or a list of broad funds (long/flat version) |
| Bar frequency | Monthly decision, daily data for volatility |
| Typical holding period | One month, often renewed |
| Universe | Fixed list across several asset classes, chosen before testing |

## Required data

| Data | Frequency | Notes |
|---|---|---|
| Total-return or correctly rolled futures series | Daily | State the roll and back-adjustment method; ratio-adjusted series for returns |
| Cash rate | Monthly | For excess return (futures returns are already excess returns) |

## Signal rules

At month-end t, with lookback L: R(L, t) = P(t) / P(t−L) − 1 minus the cash
return over the same L months (omit the subtraction for futures).

**Entry (long):** R(L, t) > 0.
**Entry (short):** R(L, t) < 0 (futures version). Long/flat version: hold
cash instead.
**Exit:** the sign changes at a later month end. R = 0 keeps the previous
position.
**Signal timing:** known after the month's final close; earliest execution
is the next session's open.

## Position sizing

Volatility-scaled: weight = sign × min(w_max, σ_target / σ̂(t)) / K, where
σ̂ is annualized volatility from daily returns over the past 60 sessions, K is
the number of instruments, and σ_target applies to each instrument alone.

## Portfolio constraints

w_max = 2 per instrument before division by K; gross exposure ≤ 200% for
futures and ≤ 100% for the long/flat fund version; no asset class above 40%
of gross exposure.

## Risk controls

- σ̂ has a floor of 5% annualized, to prevent oversized positions after calm
  periods.
- Margin use is reported at each rebalance.

## Parameters

| Parameter | Meaning | Default | Research range | Notes |
|---|---|---|---|---|
| L | Lookback (months) | 12 | 3-12, step 3 | Report all values |
| σ_target | Volatility per instrument | 10% | 5%-15% | Risk level, not an optimisation target |
| σ̂ window | Sessions | 60 | 20-120 | |

## Execution assumptions

[Shared conventions](../README.md#shared-conventions) apply. Cost figures are
*Estimated* placeholders: replace them with your own.

| Item | Assumption |
|---|---|
| Order type and timing | Market order at the earliest execution time stated under Signal rules |
| Fees (per side) | 2 bps (futures), 5 bps (funds) |
| Slippage and spread (per side) | 3 bps |
| Liquidity | Order ≤ 1% of average daily volume |
| Rebalancing | Monthly, plus futures rolls (charge each roll as a trade) |

## Expected market regimes

Better: long trends in several asset classes, including some prolonged
crises. Worse: abrupt reversals after long trends; range-bound markets.

## Known weaknesses and failure conditions

- Crowded trend positions can unwind together.
- Part of the result may come from volatility scaling or a persistent long
  bias rather than from the signal: test both separately.
- Back-adjusted prices can make percentage returns meaningless.

## Benchmarks

- Same instruments, always long, with identical volatility scaling
  (isolates the signal).
- Cash for the long/short version; a diversified buy-and-hold mix for the
  long/flat version.

## Validation requirements

Before Status can move past *Defined*:

- [ ] Data audited (skill `data-quality-audit`).
- [ ] Out-of-sample or walk-forward test with stated split.
- [ ] Costs and slippage included at stated levels, plus a higher-cost case.
- [ ] Parameter sensitivity across the research range.
- [ ] Results compared with the benchmarks.
- [ ] Independent audit of the backtest.
- [ ] Decomposition into signal, volatility scaling and average net exposure.

## Example configuration

L = 12, σ_target = 10%, K = 10. *Synthetic:* 12-month return 12%, cash 4% →
excess 8% > 0 → long. σ̂ = 20% → 10% / 20% = 0.50; weight = 0.50 / 10 = 5%
of equity.

## Related

- Skills: `volatility-estimation`, `momentum-analysis`, `strategy-family-research`
- Rule conventions: [strategies/README.md](../README.md#shared-conventions)
- Background on the hypothesis (not evidence for these exact rules):
  - Moskowitz, T., Ooi, Y. H. and Pedersen, L. H. (2012). "Time series momentum." *Journal of Financial Economics*, 104(2), 228-250.
