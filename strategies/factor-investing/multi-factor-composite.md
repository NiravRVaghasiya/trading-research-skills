# Multi-factor composite

| Field | Value |
|---|---|
| ID | multi-factor-composite |
| Family | factor-investing |
| Version | 0.1.0 |
| Status | Defined |
| Last reviewed | 2026-12-20 |

> **Status meaning.** *Defined*: rules written, not tested. *Under
> research*: testing in progress, see linked evidence. *Rejected*: failed
> validation, kept for the record. No status means "proven". Inclusion in
> this catalogue says nothing about profitability.

## Market hypothesis

Cheapness, past performance, profitability and low volatility have each been
linked to later returns in some published samples, for different reasons. Combining them
should be steadier than any single one, because they do not fail at the same
time. **Falsified if** the composite does not improve on the equal-weighted
universe out of sample, or the result rests on one factor alone.

## Scope

| Item | Value |
|---|---|
| Asset classes | Listed equities in one market or region |
| Bar frequency | Monthly or quarterly decision |
| Typical holding period | Months to a year |
| Universe | Point-in-time, liquid, 200+ names |

## Required data

| Data | Frequency | Notes |
|---|---|---|
| Total-return prices with delistings | Daily | |
| Financial statements | Quarterly or annual, **as first reported** | Use the publication date; if unknown, lag the period end by at least 90 days (quarterly) or 120 days (annual) |
| Sector, share count | Point in time | |

## Signal rules

| Factor | Measure (higher = better) |
|---|---|
| Value | Trailing 12-month earnings ÷ market value |
| Momentum | 12-month return skipping the latest month |
| Quality | Gross profit ÷ total assets |
| Low volatility | −1 × standard deviation of daily returns, 252 sessions |

For each factor: winsorise at the 2.5th and 97.5th percentiles, subtract the
**sector** mean, divide by the sector standard deviation, cap at ±3. Composite
= simple average of the four scores. A missing factor scores 0; names missing
two or more are excluded.

**Entry (long):** composite in the top `q`.
**Entry (short):** not used (long-only version).
**Exit:** composite falls outside the top `q_exit` at a rebalance, or the name
becomes ineligible.
**Signal timing:** uses only data published by the rebalance close; earliest
execution is the next session's open.

## Position sizing

Equal weight among selected names, reset at each rebalance.

## Portfolio constraints

50+ names; sector weights within ±5 points of the universe; at most 3% per
name; no leverage.

## Risk controls

- Report exposure to each factor, the market and size at each rebalance.
- Two-way turnover cap of 30% per rebalance: the largest rank changes trade
  first.

## Parameters

| Parameter | Meaning | Default | Research range | Notes |
|---|---|---|---|---|
| q / q_exit | Entry / retention fraction | 20% / 35% | 10%-30% / q to 50% | |
| Factor weights | Share of each factor | 25% each | Fixed | Optimising weights on past returns invites overfitting |
| Rebalance | Frequency | Quarterly | Monthly-semi-annual | |

## Execution assumptions

[Shared conventions](../README.md#shared-conventions) apply. Cost figures are
*Estimated* placeholders: replace them with your own.

| Item | Assumption |
|---|---|
| Order type and timing | Market order at the earliest execution time stated under Signal rules |
| Fees (per side) | 5 bps |
| Slippage and spread (per side) | 15 bps, higher for small companies |
| Liquidity | Order ≤ 2% of average daily volume per day |
| Rebalancing | Quarterly with retention buffer |

## Expected market regimes

Depends on which factors lead. Long periods of underperformance lasting years
are normal for each factor and possible for the composite.

## Known weaknesses and failure conditions

- Restated financials or missing publication dates create look-ahead bias.
- Many factors and definitions have been published; the well-known ones were
  selected partly because they worked.
- Earnings yield and gross profitability do not suit banks and insurers;
  exclude them or use separate measures.

## Benchmarks

- Equal-weighted eligible universe, same dates and sector rules.
- The market-value-weighted index, with size exposure disclosed.

## Validation requirements

Before Status can move past *Defined*:

- [ ] Data audited (skill `data-quality-audit`).
- [ ] Out-of-sample or walk-forward test with stated split.
- [ ] Costs and slippage included at stated levels, plus a higher-cost case.
- [ ] Parameter sensitivity across the research range.
- [ ] Results compared with the benchmarks.
- [ ] Independent audit of the backtest.
- [ ] Each factor tested alone, and the composite with each one left out.
- [ ] Point-in-time data confirmed, or the lag rule documented.

## Example configuration

Defaults. *Synthetic* stock with sector-relative scores: value 1.2, momentum 0.4,
quality −0.3, low volatility 0.8 → composite (1.2 + 0.4 − 0.3 + 0.8) / 4 = 0.525. If
the top-20% cut-off is 0.50, the stock is selected at equal weight.

## Related

- Skills: `signal-evaluation`, `portfolio-risk-decomposition`, `data-provenance-freshness`
- Rule conventions: [strategies/README.md](../README.md#shared-conventions)
- Background on the hypothesis (not evidence for these exact rules):
  - Asness, C., Moskowitz, T. and Pedersen, L. H. (2013). "Value and Momentum Everywhere." *Journal of Finance*, 68(3), 929-985.
  - Harvey, C., Liu, Y. and Zhu, H. (2016). "… and the Cross-Section of Expected Returns." *Review of Financial Studies*, 29(1), 5-68.
