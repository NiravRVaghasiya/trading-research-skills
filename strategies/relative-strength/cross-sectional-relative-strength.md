# Cross-sectional relative strength

| Field | Value |
|---|---|
| ID | cross-sectional-relative-strength |
| Family | relative-strength |
| Version | 0.1.0 |
| Status | Defined |
| Last reviewed | 2026-12-20 |

> **Status meaning.** *Defined*: rules written, not tested. *Under
> research*: testing in progress, see linked evidence. *Rejected*: failed
> validation, kept for the record. No status means "proven". Inclusion in
> this catalogue says nothing about profitability.

## Market hypothesis

Among similar securities, those that outperformed over the past several
months (skipping the latest month) have in some published samples tended to
keep outperforming for a time, possibly from under-reaction to news.
**Falsified if** returns do not rise across rank groups out of sample, or the
effect disappears after realistic costs.

## Scope

| Item | Value |
|---|---|
| Asset classes | Listed equities in one market |
| Bar frequency | Monthly decision |
| Typical holding period | One to several months |
| Universe | Point-in-time index members or a liquidity-ranked list, including delisted names |

## Required data

| Data | Frequency | Notes |
|---|---|---|
| Total-return prices | Daily or monthly | With delisting returns |
| Universe membership | Point in time | Today's members applied to the past is survivorship bias |
| Value traded, price | Daily | Liquidity filter |

## Signal rules

At month-end t: **RS(t) = P(t−1) / P(t−12) − 1** (months; the latest month is
skipped). Eligible: 12 months of history, median daily value traded above
the liquidity floor, price above the minimum.

**Entry (long):** RS in the top `q` of eligible names.
**Entry (short):** not used (long/short is a separate variant).
**Exit:** at a later month end, rank falls outside the top `q_exit`, or the
name becomes ineligible.
**Signal timing:** known after the month's final close; earliest execution
is the next session's open. Ties break by higher median value traded.

## Position sizing

Equal weight across the target number of names n = round(q × eligible
names), reset at each monthly rebalance.

## Portfolio constraints

Fully invested in stocks; maximum 25% of weight in one sector (skip to the
next ranked name in another sector when full); no leverage.

## Risk controls

- Minimum 30 holdings; if fewer qualify, hold the remainder in cash.
- Delisted holdings take the delisting return; if it is unknown, use a
  stated conservative assumption, labelled *Estimated*.

## Parameters

| Parameter | Meaning | Default | Research range | Notes |
|---|---|---|---|---|
| Lookback / skip | Months | 12 / 1 | 6-12 / 0-1 | |
| q | Entry fraction | 20% | 10%-30% | |
| q_exit | Retention fraction | 40% | q to 50% | Buffer to lower turnover |
| Liquidity floor | Median daily value traded | Set per market | User choice | State the currency |

## Execution assumptions

[Shared conventions](../README.md#shared-conventions) apply. Cost figures are
*Estimated* placeholders: replace them with your own.

| Item | Assumption |
|---|---|
| Order type and timing | Market order at the earliest execution time stated under Signal rules |
| Fees (per side) | 5 bps |
| Slippage and spread (per side) | 15 bps, higher for small companies |
| Liquidity | Order ≤ 2% of 20-day average daily volume per day |
| Rebalancing | Monthly, with the retention buffer |

## Expected market regimes

Better: stable leadership. Worse: sharp rebounds after market falls, when
past losers rise fastest ("momentum crashes").

## Known weaknesses and failure conditions

- Turnover is high; small-company versions may not survive costs.
- Holdings concentrate in whatever sector or style has been winning.
- Very sensitive to survivorship bias and missing delisting returns.

## Benchmarks

- Equal-weighted eligible universe, same rebalance dates (isolates the
  ranking).
- The market index the universe is drawn from.

## Validation requirements

Before Status can move past *Defined*:

- [ ] Data audited (skill `data-quality-audit`).
- [ ] Out-of-sample or walk-forward test with stated split.
- [ ] Costs and slippage included at stated levels, plus a higher-cost case.
- [ ] Parameter sensitivity across the research range.
- [ ] Results compared with the benchmarks.
- [ ] Independent audit of the backtest.
- [ ] Returns reported for all rank groups, not only the top one.
- [ ] Exposure to market, size and sector measured.

## Example configuration

*Synthetic* prices (month t−12 → t−1): A 40 → 52 (+30%); B 100 → 118 (+18%);
C 25 → 24 (−4%); D 60 → 63 (+5%); E 80 → 76 (−5%). Ranks: A, B, D, C, E. With
q = 20% of five names, hold A only. (Five names show the arithmetic; the
30-holding minimum would block this in practice.)

## Related

- Skills: `signal-evaluation`, `correlation-beta-analysis`, `strategy-family-research`
- Rule conventions: [strategies/README.md](../README.md#shared-conventions)
- Background on the hypothesis (not evidence for these exact rules):
  - Jegadeesh, N. and Titman, S. (1993). "Returns to Buying Winners and Selling Losers: Implications for Stock Market Efficiency." *Journal of Finance*, 48(1), 65-91.
  - Daniel, K. and Moskowitz, T. (2016). "Momentum crashes." *Journal of Financial Economics*, 122(2), 221-247.
