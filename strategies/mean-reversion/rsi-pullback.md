# RSI pullback

| Field | Value |
|---|---|
| ID | rsi-pullback |
| Family | mean-reversion |
| Version | 0.1.0 |
| Status | Defined |
| Last reviewed | 2026-12-20 |

> **Status meaning.** *Defined*: rules written, not tested. *Under
> research*: testing in progress, see linked evidence. *Rejected*: failed
> validation, kept for the record. No status means "proven". Inclusion in
> this catalogue says nothing about profitability.

## Market hypothesis

In an instrument that is rising over the long term, a short burst of selling
is more often followed by recovery than by a lasting decline. A very short
RSI measures the burst. **Falsified if** entries do no better than random days
on which the long-term filter was true.

## Scope

| Item | Value |
|---|---|
| Asset classes | Broad index funds; large liquid equities |
| Bar frequency | Daily |
| Typical holding period | Two to ten sessions |
| Universe | Fixed list, or point-in-time index members |

## Required data

| Data | Frequency | Notes |
|---|---|---|
| Open and close, adjusted | Daily | 200 bars of warm-up |

## Signal rules

RSI uses Wilder smoothing with length n, seeded by simple averages.

**Entry (long):** flat, C(t) > SMA(200, t) and RSI(n, t) < low.
**Entry (short):** not used.
**Exit (first that occurs, at close t):** RSI(n, t) > high; C(t) < SMA(200, t);
or `max_hold` sessions held.
**Signal timing:** known after close t; earliest execution is open t+1. After
an exit, a new entry needs RSI ≥ low on at least one close in between.

## Position sizing

Equal slots: 1 / `slots` of equity (100% for a single index fund).

## Portfolio constraints

At most 10 slots, at most 3 in one sector; no leverage; no adding to a losing
position.

## Risk controls

- The SMA(200) and time exits limit how long a failed trade is held; they do
  not limit an overnight gap.
- Report the worst adverse move during trades (maximum adverse excursion).

## Parameters

| Parameter | Meaning | Default | Research range | Notes |
|---|---|---|---|---|
| n | RSI length (bars) | 3 | 2-5 | RSI(14) rarely reaches these levels |
| low / high | Entry / exit levels | 15 / 60 | 5-30 / 50-70 | Report the whole grid |
| max_hold | Time exit (sessions) | 10 | 5-15 | |

## Execution assumptions

[Shared conventions](../README.md#shared-conventions) apply. Cost figures are
*Estimated* placeholders: replace them with your own.

| Item | Assumption |
|---|---|
| Order type and timing | Market order at the earliest execution time stated under Signal rules |
| Fees (per side) | 5 bps |
| Slippage and spread (per side) | 5 bps (index funds), 10 bps (stocks) |
| Liquidity | Order ≤ 1% of 20-day average daily volume |
| Rebalancing | None; exits as above |

## Expected market regimes

Better: long uptrends with short dips. Worse: the early phase of a bear
market, before price falls below the 200-day average.

## Known weaknesses and failure conditions

- Widely published, so past results are strongly selected and the effect may
  have weakened.
- High win rate with rare large losses; judge by loss size, not win rate.
- Wilder RSI and simple-average RSI give different trades: the variant is
  part of the rules.

## Benchmarks

- Holding whenever C > SMA(200) (isolates the RSI entry).
- Buy-and-hold at the strategy's average exposure.

## Validation requirements

Before Status can move past *Defined*:

- [ ] Data audited (skill `data-quality-audit`).
- [ ] Out-of-sample or walk-forward test with stated split.
- [ ] Costs and slippage included at stated levels, plus a higher-cost case.
- [ ] Parameter sensitivity across the research range.
- [ ] Results compared with the benchmarks.
- [ ] Independent audit of the backtest.
- [ ] Comparison with random entry days above SMA(200).
- [ ] Results before and after the rule became widely known, if the date can
  be sourced.

## Example configuration

Defaults. *Synthetic:* average gain 0.10, average loss 0.80 → RS = 0.125 →
RSI(3) = 100 − 100 / 1.125 = 11.1 < 15, and C = 104 > SMA(200) = 98 → buy at
open t+1.

## Related

- Skills: `momentum-analysis`, `signal-evaluation`, `strategy-robustness-assessment`
- Rule conventions: [strategies/README.md](../README.md#shared-conventions)
