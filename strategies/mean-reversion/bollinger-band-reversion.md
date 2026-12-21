# Bollinger Band reversion

| Field | Value |
|---|---|
| ID | bollinger-band-reversion |
| Family | mean-reversion |
| Version | 0.1.0 |
| Status | Defined |
| Last reviewed | 2026-12-20 |

> **Status meaning.** *Defined*: rules written, not tested. *Under
> research*: testing in progress, see linked evidence. *Rejected*: failed
> validation, kept for the record. No status means "proven". Inclusion in
> this catalogue says nothing about profitability.

## Market hypothesis

In a range-bound market, a close below the lower band followed by a close
back inside suggests the downward push has faded and price may return to its
average. **Falsified if** trades in range-bound conditions do not reach the
middle band often enough to cover losses and costs.

## Scope

| Item | Value |
|---|---|
| Asset classes | Liquid equities, index funds, major currency pairs |
| Bar frequency | Daily |
| Typical holding period | Days to three weeks |
| Universe | Fixed list chosen before testing |

## Required data

| Data | Frequency | Notes |
|---|---|---|
| OHLC, adjusted | Daily | Highs and lows are needed for ADX and ATR |

## Signal rules

Bands: middle = SMA(20) of closes; upper and lower = middle ± k × population
standard deviation of the same 20 closes. %B = (C − lower) / (upper − lower).

**Entry (long):** flat, %B(t−1) < 0, %B(t) ≥ 0, and ADX(14, t) < 25.
**Entry (short):** not used.
**Exit (first that occurs, at close t):** C(t) ≥ middle(t); C(t) < stop; or
`max_hold` sessions held.
**Signal timing:** known after close t; earliest execution is open t+1. Each
bar's %B uses that bar's own bands.

## Position sizing

Risk-based: units = floor(E(t) × r / (C(t) − stop)).

## Portfolio constraints

Maximum 20% of equity per position, at most 10 positions, no leverage.

## Risk controls

- Stop = lowest low of the bars since %B first went below 0, minus
  0.5 × ATR(14) on the signal bar; fixed at entry, checked on closes.
- After a stop, wait until C > middle before a new entry.

## Parameters

| Parameter | Meaning | Default | Research range | Notes |
|---|---|---|---|---|
| Length | SMA and SD (bars) | 20 | 10-40, step 10 | |
| k | Band width (SD) | 2.0 | 1.5-2.5, step 0.5 | |
| ADX limit | Range filter | 25 | 20-30, or off | Report the result without it |
| max_hold | Time exit (sessions) | 15 | 5-20 | |

## Execution assumptions

[Shared conventions](../README.md#shared-conventions) apply. Cost figures are
*Estimated* placeholders: replace them with your own.

| Item | Assumption |
|---|---|
| Order type and timing | Market order at the earliest execution time stated under Signal rules |
| Fees (per side) | 5 bps |
| Slippage and spread (per side) | 10 bps |
| Liquidity | Order ≤ 1% of 20-day average daily volume |
| Rebalancing | None; exits as above |

## Expected market regimes

Better: sideways markets with stable volatility. Worse: trends, where price
"walks" along a band.

## Known weaknesses and failure conditions

- The bands are not probability limits; closes outside ±2 SD are far more
  common than under a normal distribution.
- ADX reacts late, so the first trades of a new downtrend pass the filter.
- The target (middle band) falls while the trade is open, so reaching it
  does not guarantee a gain.

## Benchmarks

- Buy-and-hold at the strategy's average exposure.
- The same exits with entries on random range-bound days.

## Validation requirements

Before Status can move past *Defined*:

- [ ] Data audited (skill `data-quality-audit`).
- [ ] Out-of-sample or walk-forward test with stated split.
- [ ] Costs and slippage included at stated levels, plus a higher-cost case.
- [ ] Parameter sensitivity across the research range.
- [ ] Results compared with the benchmarks.
- [ ] Independent audit of the backtest.
- [ ] Results split by the ADX filter state on the entry day.
- [ ] Share of exits by type: target, stop, time.

## Example configuration

Defaults. *Synthetic:* bar t−1: bands 48.00 / 52.00, C = 47.60 → %B = −0.10.
Bar t: bands 47.60 / 52.00, C = 48.10 → %B = 0.50 / 4.40 = 0.114. ADX = 18 →
buy at open t+1. Lowest low 47.20, ATR = 0.80 → stop = 46.80; distance from
close = 1.30; with r = 0.5% of 100,000, units = floor(500 / 1.30) = 384 (value
18,470, or 18.5%).

## Related

- Skills: `volatility-analysis`, `trend-analysis`, `strategy-regime-analysis`
- Rule conventions: [strategies/README.md](../README.md#shared-conventions)
