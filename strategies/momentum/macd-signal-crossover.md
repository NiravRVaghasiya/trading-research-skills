# MACD signal-line crossover

| Field | Value |
|---|---|
| ID | macd-signal-crossover |
| Family | momentum |
| Version | 0.1.0 |
| Status | Defined |
| Last reviewed | 2026-12-20 |

> **Status meaning.** *Defined*: rules written, not tested. *Under
> research*: testing in progress, see linked evidence. *Rejected*: failed
> validation, kept for the record. No status means "proven". Inclusion in
> this catalogue says nothing about profitability.

## Market hypothesis

When an instrument is already in an uptrend (MACD above zero), a renewed
rise in short-term momentum marks continuation. The zero-line filter is there
to avoid buying rallies inside downtrends. **Falsified if** the signal adds
nothing over simply holding while MACD is above zero.

## Scope

| Item | Value |
|---|---|
| Asset classes | Liquid equities, index funds, futures |
| Bar frequency | Daily close |
| Typical holding period | Days to weeks |
| Universe | One instrument, or a fixed list chosen before testing |

## Required data

| Data | Frequency | Notes |
|---|---|---|
| Open and close, adjusted | Daily | Discard the first 100 bars after the indicators start: values depend on the seed |

## Signal rules

M = EMA(12) − EMA(26) of closes; G = EMA(9) of M. EMAs use α = 2 / (n + 1),
seeded with the simple average of the first n values.

**Entry (long):** flat, M(t) > G(t), M(t−1) ≤ G(t−1), and M(t) > 0.
**Entry (short):** not used.
**Exit:** long, and M(t) ≤ G(t).
**Signal timing:** known after close t; earliest execution is open t+1.

A cross that happens while M ≤ 0 is ignored, and no entry is made later
when M rises above zero without a new cross.

## Position sizing

Fixed fraction: units = floor(E(t) × w / C(t)), w = 100% for one instrument
or 1/K for a list.

## Portfolio constraints

Long only, no leverage, at most one position per instrument.

## Risk controls

- Catastrophe stop: exit at the next open if C(t) < entry fill − 4 × ATR(14)
  measured on the signal bar.
- After a catastrophe stop, require a new cross before re-entry.

## Parameters

| Parameter | Meaning | Default | Research range | Notes |
|---|---|---|---|---|
| fast / slow | EMA lengths (bars) | 12 / 26 | 8-16 / 20-40 | Must keep fast < slow |
| signal | EMA of M (bars) | 9 | 5-13 | Shorter means more trades |
| stop multiple | × ATR(14) | 4 | 3-6 | Meant to trigger rarely |

## Execution assumptions

[Shared conventions](../README.md#shared-conventions) apply. Cost figures are
*Estimated* placeholders: replace them with your own.

| Item | Assumption |
|---|---|
| Order type and timing | Market order at the earliest execution time stated under Signal rules |
| Fees (per side) | 5 bps |
| Slippage and spread (per side) | 5 bps |
| Liquidity | Order ≤ 1% of 20-day average daily volume |
| Rebalancing | None between signals |

## Expected market regimes

Better: trends with regular pauses. Worse: ranges, where crosses are
frequent and small; costs dominate.

## Known weaknesses and failure conditions

- High turnover relative to the size of the average move.
- Three length parameters plus a filter and a stop: easy to overfit.
- MACD is in price units. Do not compare its level across instruments or
  add a fixed price threshold; use PPO if a threshold is needed.

## Benchmarks

- Long whenever M > 0 (isolates the value of the signal line).
- Buy-and-hold of the same instrument.

## Validation requirements

Before Status can move past *Defined*:

- [ ] Data audited (skill `data-quality-audit`).
- [ ] Out-of-sample or walk-forward test with stated split.
- [ ] Costs and slippage included at stated levels, plus a higher-cost case.
- [ ] Parameter sensitivity across the research range.
- [ ] Results compared with the benchmarks.
- [ ] Independent audit of the backtest.
- [ ] Break-even cost reported next to the assumed cost.

## Example configuration

12 / 26 / 9, w = 100%. *Synthetic:* bar t−1: M = 0.42, G = 0.45; bar t: M =
0.51, G = 0.46. M crossed above G and M > 0 → buy at open t+1. Later M = 0.60,
G = 0.61 → M ≤ G → sell at the following open.

## Related

- Skills: `momentum-analysis`, `signal-evaluation`, `parameter-research`
- Rule conventions: [strategies/README.md](../README.md#shared-conventions)
