# Beta-neutral low-beta

| Field | Value |
|---|---|
| ID | beta-neutral-low-beta |
| Family | market-neutral |
| Version | 0.1.0 |
| Status | Defined |
| Last reviewed | 2026-12-20 |

> **Status meaning.** *Defined*: rules written, not tested. *Under
> research*: testing in progress, see linked evidence. *Rejected*: failed
> validation, kept for the record. No status means "proven". Inclusion in
> this catalogue says nothing about profitability.

## Market hypothesis

Some investors cannot borrow and buy high-beta stocks instead to raise
expected returns, which may make those stocks expensive relative to their
risk. A long low-beta, short high-beta portfolio with zero net beta would earn
the difference. **Falsified if** the beta-neutral return is not positive out of
sample after financing and borrow costs.

## Scope

| Item | Value |
|---|---|
| Asset classes | Listed equities in one market |
| Bar frequency | Monthly decision, daily data for beta |
| Typical holding period | Months |
| Universe | Point-in-time, liquid, borrowable names |

## Required data

| Data | Frequency | Notes |
|---|---|---|
| Total-return prices with delistings | Daily | 252+ sessions per name |
| Market index and cash rate | Daily | Same currency and close time |
| Borrow fee | Monthly, or an estimate | High-beta names can be costly to short |

## Signal rules

At month-end t: β_raw = regression beta over the past 252 sessions;
β_i = 0.6 × β_raw + 0.4 × 1 (shrunk towards 1).

**Entry (long):** β_i in the lowest `q` of eligible names.
**Entry (short):** β_i in the highest `q`.
**Exit:** at a later month end the name leaves its group.
**Signal timing:** known after the month's final close; earliest execution is
the next session's open.

## Position sizing

Equal weight inside each leg. Leg sizes make net beta zero at gross exposure
G: long = G × (1/β_L) / (1/β_L + 1/β_H); short = G × (1/β_H) / (1/β_L + 1/β_H),
with β_L and β_H the average shrunk betas of the legs.

## Portfolio constraints

G = 200% by default; net sector weight within ±10%; at most 2% of equity per
name. The portfolio is neutral in **beta**, not in currency: net long exposure
is expected and must be reported.

## Risk controls

- Rebalance early if estimated net beta leaves ±0.10.
- Report ex-post (realized) beta each month against the zero target.

## Parameters

| Parameter | Meaning | Default | Research range | Notes |
|---|---|---|---|---|
| Beta window | Sessions | 252 | 126-756 | |
| Shrinkage | Weight on raw beta | 0.6 | 0.5-1.0 | |
| q | Fraction per leg | 20% | 10%-30% | |

## Execution assumptions

[Shared conventions](../README.md#shared-conventions) apply. Cost figures are
*Estimated* placeholders: replace them with your own.

| Item | Assumption |
|---|---|
| Order type and timing | Market order at the earliest execution time stated under Signal rules |
| Fees (per side) | 5 bps, plus financing and borrow fee (default 1% a year) |
| Slippage and spread (per side) | 10 bps |
| Liquidity | Order ≤ 2% of average daily volume per day |
| Rebalancing | Monthly |

## Expected market regimes

Better: steady or falling markets with normal credit. Worse: sharp rallies
led by high-beta stocks, and funding stress.

## Known weaknesses and failure conditions

- "Market neutral" refers to estimated beta; realized beta drifts and can
  be far from zero when it matters most.
- Often holds large sector and interest-rate exposures (for example
  utilities against technology).
- Needs leverage and shorting, which many investors cannot use cheaply.

## Benchmarks

- Cash (net beta is designed to be zero).
- A zero-beta portfolio of randomly chosen legs with the same constraints.

## Validation requirements

Before Status can move past *Defined*:

- [ ] Data audited (skill `data-quality-audit`).
- [ ] Out-of-sample or walk-forward test with stated split.
- [ ] Costs and slippage included at stated levels, plus a higher-cost case.
- [ ] Parameter sensitivity across the research range.
- [ ] Results compared with the benchmarks.
- [ ] Independent audit of the backtest.
- [ ] Realized beta, sector and rate exposure reported.
- [ ] Return separated into long leg, short leg, financing and borrow.

## Example configuration

Defaults, G = 100% for illustration. *Synthetic:* β_L = 0.70, β_H = 1.40 → long
66.7%, short 33.3%. Net beta = 0.667 × 0.70 − 0.333 × 1.40 = 0. Net currency
exposure = +33.3%.

## Related

- Skills: `correlation-beta-analysis`, `portfolio-risk-decomposition`, `strategy-family-research`
- Rule conventions: [strategies/README.md](../README.md#shared-conventions)
- Background on the hypothesis (not evidence for these exact rules):
  - Frazzini, A. and Pedersen, L. H. (2014). "Betting against beta." *Journal of Financial Economics*, 111(1), 1-25.
