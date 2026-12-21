# VWAP and anchored VWAP

| Field | Value |
|---|---|
| Scope | Session VWAP, anchored VWAP, and bar-based approximations |
| Used by | `volume-analysis` |
| Version | 0.1.0 |
| Last reviewed | 2026-12-20 |

## What it measures

The average price paid per unit traded since a starting point (the session
open, or a chosen anchor), weighting each price by its volume.

## Formula

```text
VWAP(t) = Σ (Price(i) × V(i)) / Σ V(i),   i from the anchor to t
```

- From trade data, Price is each trade's price: the true VWAP.
- From bars, Price is usually the typical price (H + L + C) / 3: an
  approximation. Label it so. Finer bars give a closer approximation.
- **Session VWAP** resets at each session open. **Anchored VWAP** starts
  at a chosen bar (e.g. an earnings date or a swing low).

Spreadsheet (typical price in G, volume in F, rows 2..): cumulative
`=SUMPRODUCT($G$2:G2,$F$2:F2)/SUM($F$2:F2)` copied down within one
session or from the anchor.

## Interpretation

- Price above session VWAP: buyers today have paid less on average than
  the current price (a common intraday reference). Many execution
  benchmarks use VWAP.
- Anchored VWAP from an event: the average cost of volume traded since
  then; often watched as a reference level.

## Failure modes

- Daily-bar VWAP (one typical price per day) is not a session VWAP; it is a
  crude multi-day volume-weighted average.
- Extended-hours volume included or not changes the value.
- Late in the session, VWAP barely moves, so it says little about late
  price action.

## Timeframe and regime sensitivity

Session VWAP is an intraday measure; it has no meaning on daily bars
except as an anchored multi-day average. Its usefulness as a reference
depends on how much of the session's volume has already traded.

## Look-ahead and chart traps

- Session VWAP at time t uses only trades up to t. The final daily VWAP is
  known only after the close; using it for a decision during that session
  is look-ahead.
- Anchors chosen after seeing the chart (e.g. "the low that worked") are
  hindsight; record why and when an anchor was chosen.
