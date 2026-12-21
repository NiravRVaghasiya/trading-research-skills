# Sector rotation

| Field | Value |
|---|---|
| ID | sector-rotation |
| Family | relative-strength |
| Version | 0.1.0 |
| Status | Defined |
| Last reviewed | 2026-12-20 |

> **Status meaning.** *Defined*: rules written, not tested. *Under
> research*: testing in progress, see linked evidence. *Rejected*: failed
> validation, kept for the record. No status means "proven". Inclusion in
> this catalogue says nothing about profitability.

## Market hypothesis

Leadership among industries changes slowly because business conditions and
investor flows persist. Holding recent leaders should capture part of this.
**Falsified if** the selected sectors do no better out of sample than an
equal-weighted mix of all sectors.

## Scope

| Item | Value |
|---|---|
| Asset classes | Sector index funds of one market |
| Bar frequency | Monthly decision |
| Typical holding period | One to several months |
| Universe | One complete sector classification (e.g. all 11 sectors), fixed in advance |

## Required data

| Data | Frequency | Notes |
|---|---|---|
| Total-return sector prices | Daily or monthly | Classifications change: record each sector's start date |
| Cash rate | Monthly | For the absolute filter and cash returns |

## Signal rules

At month-end t, for each sector with a full history: RS(t) = P(t) / P(t−L) − 1.

**Entry (long):** sector is in the top `n` by RS **and** RS(t) > cash return
over the same L months.
**Entry (short):** not used.
**Exit:** either condition fails at a later month end.
**Signal timing:** known after the month's final close; earliest execution
is the next session's open. Ties break alphabetically by sector name.

## Position sizing

Each of the `n` slots receives 1/n of capital. A slot whose sector fails the
cash test stays in cash.

## Portfolio constraints

Maximum weight 1/n per sector; no leverage; no shorting.

## Risk controls

- The cash test is the only market-level protection and acts monthly.
- If fewer than eight sectors have data, do not trade; the ranking is too
  thin.

## Parameters

| Parameter | Meaning | Default | Research range | Notes |
|---|---|---|---|---|
| L | Lookback (months) | 6 | 3-12, step 3 | |
| n | Sectors held | 3 | 2-5 | Fewer means more luck |

## Execution assumptions

[Shared conventions](../README.md#shared-conventions) apply. Cost figures are
*Estimated* placeholders: replace them with your own.

| Item | Assumption |
|---|---|
| Order type and timing | Market order at the earliest execution time stated under Signal rules |
| Fees (per side) | 5 bps |
| Slippage and spread (per side) | 5 bps |
| Liquidity | Order ≤ 1% of 20-day average daily value |
| Rebalancing | Monthly; trade changes only, re-equalise slots quarterly |

## Expected market regimes

Better: long-lasting sector trends. Worse: rapid rotation, or markets where
all sectors move together.

## Known weaknesses and failure conditions

- About ten sectors is a small cross-section: evidence accumulates slowly.
- Sector funds have short histories; spliced index data was not investable
  and must be labelled.
- The cash filter may explain most of the result, so test without it.

## Benchmarks

- Equal-weighted sectors, rebalanced on the same dates.
- The parent market index.

## Validation requirements

Before Status can move past *Defined*:

- [ ] Data audited (skill `data-quality-audit`).
- [ ] Out-of-sample or walk-forward test with stated split.
- [ ] Costs and slippage included at stated levels, plus a higher-cost case.
- [ ] Parameter sensitivity across the research range.
- [ ] Results compared with the benchmarks.
- [ ] Independent audit of the backtest.
- [ ] Tested with and without the cash filter.
- [ ] Compared with random choices of n sectors (distribution, not one draw).

## Example configuration

L = 6, n = 3. *Synthetic* 6-month returns: Technology 14%, Energy 9%, Health
1.5%, Utilities 1%, the rest negative; cash 2%. Top three: Technology,
Energy, Health. Health fails 1.5% > 2% → weights 1/3 Technology, 1/3
Energy, 1/3 cash.

## Related

- Skills: `return-calculation`, `strategy-comparison`, `strategy-regime-analysis`
- Rule conventions: [strategies/README.md](../README.md#shared-conventions)
- Background on the hypothesis (not evidence for these exact rules):
  - Moskowitz, T. and Grinblatt, M. (1999). "Do Industries Explain Momentum?" *Journal of Finance*, 54(4), 1249-1290.
