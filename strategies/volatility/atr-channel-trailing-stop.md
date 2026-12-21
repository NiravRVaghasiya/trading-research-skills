# ATR channel with trailing stop

| Field | Value |
|---|---|
| ID | atr-channel-trailing-stop |
| Family | volatility |
| Version | 0.1.0 |
| Status | Defined |
| Last reviewed | 2026-12-20 |

> **Status meaning.** *Defined*: rules written, not tested. *Under
> research*: testing in progress, see linked evidence. *Rejected*: failed
> validation, kept for the record. No status means "proven". Inclusion in
> this catalogue says nothing about profitability.

## Market hypothesis

A close well outside the average range around the mean marks an unusually
strong move. Measuring both the entry and the exit distance in ATR lets one
rule adapt to calm and volatile periods. **Falsified if** the ATR-based exit
does no better out of sample than a fixed-time exit with the same entries.

## Scope

| Item | Value |
|---|---|
| Asset classes | Liquid equities, index funds, futures |
| Bar frequency | Daily |
| Typical holding period | Weeks to months |
| Universe | Fixed list chosen before testing |

## Required data

| Data | Frequency | Notes |
|---|---|---|
| OHLC, adjusted | Daily | 100+ bars of warm-up for EMA and Wilder ATR |

## Signal rules

Channel from the **previous** bar: Up(t) = EMA(20, t−1) + m × ATR(10, t−1).
Trailing stop for an open long: S(t) = max(S(t−1), HC(t) − k × ATR(20, t)),
where HC(t) is the highest close since the entry bar. The initial stop, set at
the fill, is entry fill − k × ATR(20) of the signal bar; it serves as S(t−1) in
the check at the entry bar's close.

**Entry (long):** flat and C(t) > Up(t) and C(t−1) ≤ Up(t−1).
**Entry (short):** not used.
**Exit:** long and C(t) < S(t−1). The stop is updated to S(t) only after this
check.
**Signal timing:** known after close t; earliest execution is open t+1.

## Position sizing

Risk-based: units = floor(E(t) × r / (k × ATR(20, t))).

## Portfolio constraints

Maximum 20% of equity per position, at most 10 positions, total open risk ≤
5% of equity, no leverage.

## Risk controls

- The stop only rises; it is never lowered when ATR increases.
- It is checked on closes. An intraday stop order is a different strategy
  with a different fill model.

## Parameters

| Parameter | Meaning | Default | Research range | Notes |
|---|---|---|---|---|
| m | Channel width (× ATR) | 2 | 1.5-3, step 0.5 | |
| k | Stop distance (× ATR) | 3 | 2-5, step 0.5 | Interacts with m: show the grid |
| EMA / ATR lengths | Bars | 20 / 10, 20 | Keep fixed | Fixing them limits overfitting |
| r | Equity at risk per trade | 0.5% | 0.25%-1% | Risk choice, not optimised |

## Execution assumptions

[Shared conventions](../README.md#shared-conventions) apply. Cost figures are
*Estimated* placeholders: replace them with your own.

| Item | Assumption |
|---|---|
| Order type and timing | Market order at the earliest execution time stated under Signal rules |
| Fees (per side) | 5 bps |
| Slippage and spread (per side) | 10 bps |
| Liquidity | Order ≤ 1% of 20-day average daily volume |
| Rebalancing | None; exit by stop only |

## Expected market regimes

Better: volatility expansion followed by trend. Worse: news spikes that
reverse, and ranges.

## Known weaknesses and failure conditions

- A trailing stop gives back up to k × ATR, or more after a gap, from the
  best close.
- Wide stops mean small positions and few trades; the sample may be thin.
- ATR in price units is not comparable across instruments.

## Benchmarks

- Same entries with a fixed holding time equal to the average trade length
  (isolates the stop).
- Buy-and-hold at the strategy's average exposure.

## Validation requirements

Before Status can move past *Defined*:

- [ ] Data audited (skill `data-quality-audit`).
- [ ] Out-of-sample or walk-forward test with stated split.
- [ ] Costs and slippage included at stated levels, plus a higher-cost case.
- [ ] Parameter sensitivity across the research range.
- [ ] Results compared with the benchmarks.
- [ ] Independent audit of the backtest.
- [ ] m × k grid shown in full.
- [ ] Trades where the exit fill was worse than the stop level counted and
  sized.

## Example configuration

Defaults. *Synthetic* entry: EMA(20, t−1) = 50.00, ATR(10, t−1) = 0.90 → Up(t)
= 51.80; C(t) = 52.10 → buy at open t+1. Later: highest close 55.00, ATR(20) =
1.10 → S = 55.00 − 3.30 = 51.70. A following close of 51.50 < 51.70 → sell at the
next open.

## Related

- Skills: `volatility-analysis`, `trend-analysis`, `parameter-research`
- Rule conventions: [strategies/README.md](../README.md#shared-conventions)
