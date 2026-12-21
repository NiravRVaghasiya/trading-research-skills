# Bollinger Bands

| Field | Value |
|---|---|
| Scope | Bollinger Bands, %B and bandwidth |
| Used by | `volatility-analysis` |
| Version | 0.1.0 |
| Last reviewed | 2026-12-20 |

## What it measures

A moving average with bands a set number of standard deviations above and
below it: where price sits relative to its recent average and dispersion,
and how wide that dispersion is.

## Inputs and assumptions

Closes (some variants use typical price); n = 20, k = 2 by convention;
standard deviation of the last n closes. Bollinger's own definition uses
the population standard deviation (divide by n); many tools follow it, some
use the sample version (n − 1). Report which.

## Formula

```text
Middle = SMA(n) of closes
SD     = standard deviation of the last n closes
Upper  = Middle + k × SD
Lower  = Middle − k × SD

%B        = (C − Lower) / (Upper − Lower)
Bandwidth = (Upper − Lower) / Middle
```

Spreadsheet (closes in E from row 2, row 21): middle `=AVERAGE(E2:E21)`,
SD `=STDEV.P(E2:E21)`.

## Interpretation

- %B above 1: close above the upper band; below 0: below the lower band.
- Bandwidth at a multi-month low ("squeeze"): unusually low recent
  dispersion. Describes calm; says nothing about the direction of any
  later move.
- Repeated closes along the upper band ("walking the band") are common in
  strong uptrends.

## Failure modes

- The bands are not probability bounds: closes outside ±2 SD happen far more
  often than a normal distribution would suggest, because prices are not
  normally distributed and the SD is of price levels, not returns.
- Mean-reversion readings ("touching the band means reversal") fail in
  trends.

## Timeframe and regime sensitivity

Band width depends on n and on trend: a steady trend widens the bands even
with small daily moves, because price levels drift away from the average.

## Look-ahead and chart traps

- The current bar moves the middle and the bands while it forms.
- Comparing bandwidth across instruments is fine; comparing raw band
  distance is not.
