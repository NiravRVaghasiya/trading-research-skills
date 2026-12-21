# Rate of change and momentum

| Field | Value |
|---|---|
| Scope | Rate of change (ROC) and the price-difference momentum indicator |
| Used by | `momentum-analysis` |
| Version | 0.1.0 |
| Last reviewed | 2026-12-20 |

## What it measures

How much price changed over the last n bars: the simplest momentum
measure.

## Inputs and assumptions

Closes (adjusted for splits and, for long lookbacks, dividends); lookback n.

## Formula

```text
ROC(n, t)      = 100 × (C(t) / C(t−n) − 1)     (percent)
Momentum(n, t) = C(t) − C(t−n)                  (price units)
```

Spreadsheet (closes in column E from row 2), ROC(10) in row 12:
`=100*(E12/E2-1)`.

## Interpretation

- Positive: price higher than n bars ago; size shows the speed.
- ROC compared across instruments is meaningful (percent); Momentum is not
  (price units).
- ROC over 12 months (often skipping the latest month) is the common input
  for cross-sectional momentum research; that use belongs to strategy
  research.

## Failure modes

- Depends on a single past price C(t−n): an outlier there distorts the
  reading for one bar (the "drop-off effect").
- Unadjusted splits create huge false values.

## Timeframe and regime sensitivity

Short lookbacks capture noise; long ones capture trend. Choose n to match
the question and report it.

## Look-ahead and chart traps

- None specific beyond using closed bars and adjusted data.
