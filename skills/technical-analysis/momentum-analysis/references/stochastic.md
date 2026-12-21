# Stochastic oscillator

| Field | Value |
|---|---|
| Scope | Fast and slow stochastic (%K, %D) |
| Used by | `momentum-analysis` |
| Version | 0.1.0 |
| Last reviewed | 2026-12-20 |

## What it measures

Where the close sits within the high–low range of the last n bars, from 0
(at the lowest low) to 100 (at the highest high).

## Inputs and assumptions

High, low, close; lookback n (14 by convention); smoothing periods (3).

## Formula

```text
HH = highest high of the last n bars (including the current bar)
LL = lowest low of the last n bars (including the current bar)

Fast %K = 100 × (C(t) − LL) / (HH − LL)       (undefined if HH = LL)
Fast %D = SMA(3) of Fast %K

Slow %K = SMA(3) of Fast %K   (= Fast %D)
Slow %D = SMA(3) of Slow %K
```

Including the current bar here is correct: the value describes where the
current close sits in the range up to now.

## Interpretation

- Conventional zones: above 80 "overbought", below 20 "oversold".
- %K crossing %D: short-term change in position within the range.
- Read like RSI: stretched readings persist in trends.

## Failure modes

- Very sensitive; the fast version is noisy.
- Flat ranges (HH = LL) make it undefined; narrow ranges make it jumpy.
- Gaps can move it from one extreme to the other in a bar.

## Timeframe and regime sensitivity

Works as a range-position measure; in trends it pins near an extreme.

## Look-ahead and chart traps

- Tools differ on "fast" and "slow" naming; report the exact smoothing.
- The current bar's value changes until the close.
