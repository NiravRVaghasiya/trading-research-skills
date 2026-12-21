# Monthly trend filter

| Field | Value |
|---|---|
| ID | monthly-trend-filter |
| Family | trend-following |
| Version | 0.1.0 |
| Status | Defined |
| Last reviewed | 2026-12-20 |

> **Status meaning.** *Defined*: rules written, not tested. *Under
> research*: testing in progress, see linked evidence. *Rejected*: failed
> validation, kept for the record. No status means "proven". Inclusion in
> this catalogue says nothing about profitability.

## Market hypothesis

Broad markets sometimes move in persistent multi-month trends, because
investors react slowly to news and adjust holdings gradually. Holding the
asset only while it trades above its long average should avoid part of long
declines at the cost of late re-entry. **Falsified if**, out of sample and
after costs, the rule does not reduce maximum drawdown compared with a
constant mix holding the same average exposure.

## Scope

| Item | Value |
|---|---|
| Asset classes | Liquid index funds, index futures, broad commodity or bond funds |
| Bar frequency | Monthly close (built from daily bars) |
| Typical holding period | Months to years |
| Universe | One instrument, or a fixed list chosen before testing |

## Required data

| Data | Frequency | Notes |
|---|---|---|
| Close adjusted for splits and distributions | Daily, resampled to month end | At least 15 years; only completed months |
| Cash or short-term rate | Monthly | Return earned while out of the market |

## Signal rules

**Entry (long):** flat, and at month-end close t, C(t) > SMA(N, t) of
month-end closes.
**Entry (short):** not used.
**Exit:** long, and C(t) ≤ SMA(N, t) at a month-end close.
**Signal timing:** known after the last session of the month closes;
earliest execution is the next session's open.

## Position sizing

Single instrument: 100% of allocated capital when long, 0% when flat. For a
list of K instruments: 1/K of capital each, with the share of any flat
instrument held in cash.

## Portfolio constraints

No leverage, no shorting, gross exposure 0-100%. Unused shares are not
redistributed to other instruments.

## Risk controls

- No intramonth stop: losses between month ends are accepted by design and
  must be reported.
- Do not trade if the month-end close is missing or stale; keep the prior
  position and log it.

## Parameters

| Parameter | Meaning | Default | Research range | Notes |
|---|---|---|---|---|
| N | SMA length in months | 10 | 6-14, step 2 | Neighbouring values should behave alike |
| Evaluation day | Day the month is sampled | Last session | Last session −5 to last session | Tests luck of the calendar day |

## Execution assumptions

[Shared conventions](../README.md#shared-conventions) apply. Cost figures are
*Estimated* placeholders: replace them with your own.

| Item | Assumption |
|---|---|
| Order type and timing | Market order at the earliest execution time stated under Signal rules |
| Fees (per side) | 5 bps |
| Slippage and spread (per side) | 5 bps |
| Liquidity | Order ≤ 1% of 20-day average daily value |
| Rebalancing | Monthly check; trade only when the state changes |

## Expected market regimes

Better: long, persistent bull and bear markets. Worse: sharp V-shaped falls
and recoveries, and sideways markets that cross the average repeatedly.

## Known weaknesses and failure conditions

- Few independent trades: even 20 years may hold under 20 round trips, so
  statistical evidence stays weak.
- Re-entry after a fast rebound can be at a higher price than the exit.
- Results can depend on the sampling day.
- Taxes on realised gains can outweigh the benefit; they are not modelled.

## Benchmarks

- Buy-and-hold of the same instrument (same asset, full exposure).
- A constant mix holding the strategy's average exposure, rest in cash
  (separates timing from simply owning less).

## Validation requirements

Before Status can move past *Defined*:

- [ ] Data audited (skill `data-quality-audit`).
- [ ] Out-of-sample or walk-forward test with stated split.
- [ ] Costs and slippage included at stated levels, plus a higher-cost case.
- [ ] Parameter sensitivity across the research range.
- [ ] Results compared with the benchmarks.
- [ ] Independent audit of the backtest.
- [ ] Results shown for every evaluation day in the range, not only the best.

## Example configuration

N = 10. *Synthetic* month-end closes: 100, 102, 101, 104, 106, 105, 108,
110, 109, 112. SMA(10) = 105.70; 112 > 105.70 → long at the next open. Next
month closes at 104: SMA = (1057 − 100 + 104) / 10 = 106.10; 104 ≤ 106.10 →
exit at the following open.

## Related

- Skills: `trend-analysis`, `multi-timeframe-data`, `strategy-family-research`
- Rule conventions: [strategies/README.md](../README.md#shared-conventions)
- Background on the hypothesis (not evidence for these exact rules):
  - Faber, M. (2007). "A Quantitative Approach to Tactical Asset Allocation." *Journal of Wealth Management*, 9(4), 69-79.
