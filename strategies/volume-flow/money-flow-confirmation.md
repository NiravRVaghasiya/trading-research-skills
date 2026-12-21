# Money-flow confirmation

| Field | Value |
|---|---|
| ID | money-flow-confirmation |
| Family | volume-flow |
| Version | 0.1.0 |
| Status | Defined |
| Last reviewed | 2026-12-20 |

> **Status meaning.** *Defined*: rules written, not tested. *Under
> research*: testing in progress, see linked evidence. *Rejected*: failed
> validation, kept for the record. No status means "proven". Inclusion in
> this catalogue says nothing about profitability.

## Market hypothesis

A price uptrend in which closes sit near the highs on heavier volume reflects
broader buying interest and should last longer than one without it.
**Falsified if** the volume condition does not improve results over the price
condition alone.

## Scope

| Item | Value |
|---|---|
| Asset classes | Exchange-traded equities and funds with reliable volume |
| Bar frequency | Daily |
| Typical holding period | Weeks |
| Universe | Fixed list chosen before testing |

## Required data

| Data | Frequency | Notes |
|---|---|---|
| OHLCV, with volume adjusted for splits | Daily | State whether volume covers one venue or all |

## Signal rules

CMF(20, t) = Σ(multiplier × volume) / Σ volume over 20 bars, multiplier = ((C
− L) − (H − C)) / (H − L), or 0 if H = L.

**Entry (long):** flat, C(t) > SMA(50, t) and CMF(20, t) > c_in.
**Entry (short):** not used.
**Exit (first that occurs, at close t):** CMF(20, t) < −c_out; or C(t) <
SMA(50, t).
**Signal timing:** known after close t, once final volume is published;
earliest execution is open t+1.

## Position sizing

Fixed fraction: 1/K of equity per instrument for a list of K, up to the cap
below.

## Portfolio constraints

Maximum 10% of equity per position; gross exposure ≤ 100%; no leverage.

## Risk controls

- Ignore signals when any bar in the window has missing, zero or
  provisional volume.
- Exclude index-rebalance and option-expiry days from the CMF sum in a
  sensitivity test.

## Parameters

| Parameter | Meaning | Default | Research range | Notes |
|---|---|---|---|---|
| CMF length | Bars | 20 | 10-40, step 10 | |
| c_in / c_out | Thresholds | 0.05 / 0.05 | 0-0.15 | The gap between them reduces flicker |
| SMA length | Bars | 50 | 20-100 | |

## Execution assumptions

[Shared conventions](../README.md#shared-conventions) apply. Cost figures are
*Estimated* placeholders: replace them with your own.

| Item | Assumption |
|---|---|
| Order type and timing | Market order at the earliest execution time stated under Signal rules |
| Fees (per side) | 5 bps |
| Slippage and spread (per side) | 10 bps |
| Liquidity | Order ≤ 1% of 20-day average daily volume |
| Rebalancing | None between signals |

## Expected market regimes

Better: broad, orderly advances. Worse: gap-driven markets, since CMF ignores
gaps between bars.

## Known weaknesses and failure conditions

- "Money flow" is inferred from where the close sits in the range; it does
  not observe buyers and sellers.
- Volume definitions change across data vendors and over time.
- Single-venue volume may misrepresent trading in fragmented markets.

## Benchmarks

- Price condition alone (C > SMA(50)): the essential comparison.
- Equal-weighted universe at the same average exposure.

## Validation requirements

Before Status can move past *Defined*:

- [ ] Data audited (skill `data-quality-audit`).
- [ ] Out-of-sample or walk-forward test with stated split.
- [ ] Costs and slippage included at stated levels, plus a higher-cost case.
- [ ] Parameter sensitivity across the research range.
- [ ] Results compared with the benchmarks.
- [ ] Independent audit of the backtest.
- [ ] Incremental value over the price-only rule, with uncertainty.
- [ ] Repeated with a second volume source, if available.

## Example configuration

Defaults. *Synthetic* bar: H 52.00, L 50.00, C 51.60 → multiplier = (1.60 −
0.40) / 2.00 = 0.60. Over 20 bars Σ(multiplier × volume) = 180,000 and Σ volume =
1,500,000 → CMF = 0.12 > 0.05; C > SMA(50) = 49.50 → buy at open t+1.

## Related

- Skills: `volume-analysis`, `signal-evaluation`, `strategy-comparison`
- Rule conventions: [strategies/README.md](../README.md#shared-conventions)
