# Weekly trend, daily pullback

| Field | Value |
|---|---|
| ID | weekly-trend-daily-pullback |
| Family | trend-following |
| Version | 0.1.0 |
| Status | Defined |
| Last reviewed | 2026-12-20 |

> **Status meaning.** *Defined*: rules written, not tested. *Under
> research*: testing in progress, see linked evidence. *Rejected*: failed
> validation, kept for the record. No status means "proven". Inclusion in
> this catalogue says nothing about profitability.

## Market hypothesis

Within a larger uptrend, short pauses are more often interruptions than
reversals. Entering as the daily price turns back up, while the weekly trend
is up, should give a better entry price than buying at any time in that
trend. **Falsified if** entries do no better than random entry dates drawn
from the same weekly-uptrend periods.

## Scope

| Item | Value |
|---|---|
| Asset classes | Liquid equities, index funds, futures |
| Bar frequency | Daily signals with a weekly filter |
| Typical holding period | Days to a few weeks |
| Universe | Fixed list chosen before testing, or a point-in-time index membership list |

## Required data

| Data | Frequency | Notes |
|---|---|---|
| OHLC, adjusted | Daily | Weekly bars are built from these |
| Trading calendar | Daily | To know when each week is complete |

## Signal rules

**Weekly filter (W):** using the latest **completed** week w, weekly close >
SMA(40 weeks, w) and SMA(40, w) > SMA(40, w−4).

**Entry (long):** flat, W true, C(t−1) ≤ SMA(10, t−1) and C(t) > SMA(10, t)
on daily bars.
**Entry (short):** not used.
**Exit (first that occurs, checked at each close t):**
1. C(t) < stop, where stop = lowest low of the 10 bars ending at the signal
   bar, fixed at entry.
2. W becomes false.
3. The position has been held for `max_hold` sessions.

**Signal timing:** daily condition known at close t. On the last session of
a week, that week's bar is complete at the same close and may be used; on
any other day the latest usable week is the previous one. Earliest
execution: open t+1.

## Position sizing

Risk-based: units = floor(E(t) × r / (C(t) − stop)), with r the fraction of
equity at risk, capped by the maximum weight below. If C(t) − stop <
0.5 × ATR(14, t), use 0.5 × ATR(14, t) as the distance, to avoid oversized
positions.

## Portfolio constraints

At most 10 positions; maximum 20% of equity per position; gross exposure ≤
100%. If there are more signals than slots, take them in order of weekly
close ÷ SMA(40), highest first.

## Risk controls

- Stop checked on closes, executed at the next open: the actual loss can
  exceed r.
- Total open risk (sum of position risks) ≤ 6% of equity; skip new entries
  above that.

## Parameters

| Parameter | Meaning | Default | Research range | Notes |
|---|---|---|---|---|
| weekly SMA | Trend length (weeks) | 40 | 26-52 | Change slowly; few independent trends |
| daily SMA | Pullback length (bars) | 10 | 5-20 | |
| max_hold | Time exit (sessions) | 30 | 10-60 | |
| r | Equity at risk per trade | 0.5% | 0.25%-1% | Risk choice, not a parameter to optimise |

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

Better: steady uptrends with shallow dips. Worse: market tops, where the
weekly filter is still up while daily breaks fail repeatedly.

## Known weaknesses and failure conditions

- The most common coding error is using the current unfinished week, which
  is look-ahead.
- Positions cluster: many pullbacks resolve together on one market move.
- More rules mean more hidden choices; count every variant tried.

## Benchmarks

- Holding the same instruments whenever W is true (isolates the value of the
  pullback entry).
- Buy-and-hold of the equal-weighted universe.

## Validation requirements

Before Status can move past *Defined*:

- [ ] Data audited (skill `data-quality-audit`).
- [ ] Out-of-sample or walk-forward test with stated split.
- [ ] Costs and slippage included at stated levels, plus a higher-cost case.
- [ ] Parameter sensitivity across the research range.
- [ ] Results compared with the benchmarks.
- [ ] Independent audit of the backtest.
- [ ] Weekly alignment verified by hand on at least three dates, including a
  mid-week one.
- [ ] Comparison with random entries inside weekly uptrends.

## Example configuration

Defaults, E = 100,000. *Synthetic* signal: C(t) = 50.00, 10-bar low = 48.00,
ATR(14) = 1.20. Distance = 2.00 (above the 0.60 floor). Units = 100,000 ×
0.005 / 2.00 = 250; value 12,500 = 12.5% of equity, under the 20% cap.

## Related

- Skills: `multi-timeframe-analysis`, `multi-timeframe-data`, `signal-evaluation`
- Rule conventions: [strategies/README.md](../README.md#shared-conventions)
