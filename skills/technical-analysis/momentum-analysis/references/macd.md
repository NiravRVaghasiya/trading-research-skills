# MACD and percentage price oscillator

| Field | Value |
|---|---|
| Scope | Moving Average Convergence Divergence: line, signal, histogram; PPO for comparability |
| Used by | `momentum-analysis` |
| Version | 0.1.0 |
| Last reviewed | 2026-12-20 |

## What it measures

The gap between a fast and a slow exponential moving average, and how that
gap is changing. Combines trend (sign of the line) and momentum (change of
the gap).

## Inputs and assumptions

Closes; fast 12, slow 26, signal 9 by convention; EMAs with α = 2/(n+1),
each seeded with the SMA of its first n values.

## Formula

```text
MACD line = EMA(12) − EMA(26)
Signal    = EMA(9) of the MACD line
Histogram = MACD line − Signal

PPO = 100 × (EMA(12) − EMA(26)) / EMA(26)    (percentage version)
```

First MACD line value at bar 26; first signal value at bar 34.

## Interpretation

- MACD line above zero: fast EMA above slow EMA (upward trend context).
- Histogram growing: the gap is widening (momentum increasing); shrinking:
  momentum slowing.
- Signal-line crossovers: short-term changes in momentum; frequent and
  noisy.

## Failure modes

- MACD is in price units: values cannot be compared across instruments or
  across very different price levels of one instrument. Use PPO for that.
- Lag: built from moving averages, it confirms late.
- In ranges the line oscillates around zero with many false crossovers.

## Timeframe and regime sensitivity

Default parameters came from daily data conventions; on other timeframes
they mean different calendar spans. Report what the spans represent.

## Look-ahead and chart traps

- Values in the first ~100 bars depend on the seed.
- Histogram bars on charts are often coloured by direction of change; the
  colour of the current bar can flip before the close.
