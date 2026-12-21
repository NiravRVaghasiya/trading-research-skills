# Relative Strength Index (RSI)

| Field | Value |
|---|---|
| Scope | Wilder's RSI and common variants |
| Used by | `momentum-analysis` |
| Version | 0.1.0 |
| Last reviewed | 2026-12-20 |

## What it measures

The balance of average gains to average losses over a trailing period,
scaled from 0 to 100. High values mean recent gains dominated.

## Inputs and assumptions

Closes; period n (Wilder's default 14); Wilder smoothing. Not related to
"relative strength" between two instruments.

## Formula

```text
Change(t) = C(t) − C(t−1)
Gain(t) = max(Change, 0);  Loss(t) = max(−Change, 0)

First averages (at bar n, using changes 1..n):
  AvgGain = mean(Gain(1..n));  AvgLoss = mean(Loss(1..n))
Then:
  AvgGain(t) = (AvgGain(t−1) × (n − 1) + Gain(t)) / n
  AvgLoss(t) = (AvgLoss(t−1) × (n − 1) + Loss(t)) / n

RS  = AvgGain / AvgLoss
RSI = 100 − 100 / (1 + RS)        (RSI = 100 if AvgLoss = 0)
```

**Variant (often called Cutler's RSI):** simple averages of the last n
gains and losses instead of Wilder smoothing. Values differ; it has no
dependence on the start of the data.

## Interpretation

- 50 = average gains equal average losses.
- Conventional zones: above 70 "overbought", below 30 "oversold" (some use
  80/20). In strong uptrends RSI often ranges about 40–80; in downtrends
  about 20–60. These are observations, not rules.
- Failure swings and divergences: see the momentum skill.

## Failure modes

- Persistent extremes in trends; mean-reversion reading fails there.
- Short periods (e.g. 2–5) swing to extremes constantly.
- Gaps produce large single changes that dominate the averages.

## Timeframe and regime sensitivity

Distribution of RSI values depends on period, timeframe and the
instrument's volatility pattern; compare with the instrument's own
percentiles.

## Look-ahead and chart traps

- Wilder RSI depends on how much history was loaded; early values differ
  between tools.
- The current bar's RSI changes until the bar closes.
