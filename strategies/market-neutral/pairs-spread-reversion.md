# Pairs spread reversion

| Field | Value |
|---|---|
| ID | pairs-spread-reversion |
| Family | market-neutral |
| Version | 0.1.0 |
| Status | Defined |
| Last reviewed | 2026-12-20 |

> **Status meaning.** *Defined*: rules written, not tested. *Under
> research*: testing in progress, see linked evidence. *Rejected*: failed
> validation, kept for the record. No status means "proven". Inclusion in
> this catalogue says nothing about profitability.

## Market hypothesis

Two securities driven by the same economics should keep a fairly stable price
relationship. A wide gap without a lasting cause tends to close, paying the
trader who supplies liquidity. **Falsified if** spreads selected in one period
do not revert in the next.

## Scope

| Item | Value |
|---|---|
| Asset classes | Liquid equities or funds that can be borrowed |
| Bar frequency | Daily |
| Typical holding period | Days to weeks |
| Universe | Pairs within one industry, from a point-in-time list |

## Required data

| Data | Frequency | Notes |
|---|---|---|
| Adjusted closes and opens of both legs | Daily, same time stamp | Non-synchronous closes create false spreads |
| Borrow availability and fee | Daily, or an estimate | Needed for the short leg |
| Corporate events | Event | Mergers break pairs |

## Signal rules

**Formation (F sessions):** regress ln A on ln B: ln A = α + β ln B + e. Keep
the pair if 0.5 ≤ β ≤ 2, an Engle-Granger test on e gives p < 0.05, and the
half-life of e is 2-40 sessions. Half-life = −ln 2 / ln φ, with φ from e(t) =
φ e(t−1) + u. Rank by p-value and keep the top `P` pairs. Freeze α, β and s =
standard deviation of e.

**Trading (next T sessions):** z(t) = (ln A(t) − β ln B(t) − α) / s.

**Entry (long spread):** flat, −z_stop < z(t) < −z_in: buy A, short B.
**Entry (short spread):** flat, z_in < z(t) < z_stop: short A, buy B.
**Exit (first that occurs):** z(t) crosses 0; |z(t)| > z_stop; `max_hold`
sessions held; the trading period ends; or a merger or delisting is announced.
**Signal timing:** known after close t; both legs execute at open t+1.

## Position sizing

For each 1 unit of currency in A, β units in B on the opposite side (this
matches the log-price regression). Gross capital per pair: 1 / P of the gross
limit.

## Portfolio constraints

At most 20 pairs; each security in at most two pairs; gross exposure ≤ 200%;
net exposure within ±10% of equity, so pairs with β far from 1 need an index
hedge or are skipped.

## Risk controls

- After a z_stop exit, the pair is closed for the rest of the trading period.
- If one leg cannot be filled, the other leg is not opened.
- Forced buy-ins of the short leg are treated as an exit at the next open.

## Parameters

| Parameter | Meaning | Default | Research range | Notes |
|---|---|---|---|---|
| F / T | Formation / trading (sessions) | 252 / 126 | 126-504 / 63-126 | Never overlap them |
| z_in / z_stop | Entry / stop | 2.0 / 4.0 | 1.5-2.5 / 3-5 | |
| max_hold | Time exit (sessions) | 40 | 20-60 | About two to three half-lives |

## Execution assumptions

[Shared conventions](../README.md#shared-conventions) apply. Cost figures are
*Estimated* placeholders: replace them with your own.

| Item | Assumption |
|---|---|
| Order type and timing | Market order at the earliest execution time stated under Signal rules |
| Fees (per side) | 5 bps per leg, plus borrow fee (default 1% a year) |
| Slippage and spread (per side) | 10 bps per leg |
| Liquidity | Order ≤ 1% of average daily volume in the thinner leg |
| Rebalancing | New formation every T sessions |

## Expected market regimes

Better: stable industries with temporary dislocations. Worse: structural
change (new technology, takeover, regulation) and forced unwinds.

## Known weaknesses and failure conditions

- Testing thousands of pairs guarantees false cointegration at p < 0.05.
  Report how many pairs were tested.
- Four transactions per round trip plus borrow: costs are the main hurdle.
- Losses come from the pairs that never converge, often in one event.

## Benchmarks

- Cash.
- Randomly chosen same-industry pairs traded with the same rules (isolates
  the selection step).

## Validation requirements

Before Status can move past *Defined*:

- [ ] Data audited (skill `data-quality-audit`).
- [ ] Out-of-sample or walk-forward test with stated split.
- [ ] Costs and slippage included at stated levels, plus a higher-cost case.
- [ ] Parameter sensitivity across the research range.
- [ ] Results compared with the benchmarks.
- [ ] Independent audit of the backtest.
- [ ] Selection repeated inside every walk-forward window, with the number of
  pairs tested recorded.
- [ ] Results with borrow fees doubled and entries delayed by one day.

## Example configuration

α = 0.42, β = 0.90, s = 0.020. *Synthetic:* A = 52, B = 48 → spread = 3.95124 −
0.90 × 3.87120 − 0.42 = 0.04716 → z = 2.36. Between 2.0 and 4.0 → short 10,000 of A,
buy 9,000 of B at the next open. With φ = 0.95, half-life = 13.5 sessions.

## Related

- Skills: `correlation-beta-analysis`, `timestamp-integrity`, `signal-evaluation`
- Rule conventions: [strategies/README.md](../README.md#shared-conventions)
- Background on the hypothesis (not evidence for these exact rules):
  - Gatev, E., Goetzmann, W. and Rouwenhorst, K. G. (2006). "Pairs Trading: Performance of a Relative-Value Arbitrage Rule." *Review of Financial Studies*, 19(3), 797-827.
  - Engle, R. and Granger, C. (1987). "Co-Integration and Error Correction: Representation, Estimation, and Testing." *Econometrica*, 55(2), 251-276.
