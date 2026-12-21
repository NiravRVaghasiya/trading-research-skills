# Relative volume

| Field | Value |
|---|---|
| Scope | Daily relative volume and time-of-day adjusted intraday relative volume |
| Used by | `volume-analysis` |
| Version | 0.1.0 |
| Last reviewed | 2026-12-20 |

## What it measures

Current volume compared with normal volume for the instrument.

## Formula

```text
Daily:     RVOL(t) = V(t) / mean(V(t−n) .. V(t−1))       (n commonly 20; excludes today)
Intraday:  RVOL(t, τ) = cumulative volume today up to time τ
                        / mean of cumulative volume up to τ over the prior n sessions
```

A median instead of a mean reduces the influence of past spikes; state the
choice. Spreadsheet (volume in F, row 22): `=F22/AVERAGE(F2:F21)`.

## Interpretation

- RVOL ≈ 1: normal; ≥ 2: unusual activity (convention).
- Intraday, raw volume is U-shaped through the day (heavy at open and
  close on many exchanges); comparing early-session volume to a full-day
  average makes every morning look busy. Use the time-of-day version.

## Timeframe and regime sensitivity

Normal volume drifts over months (market-wide activity, index changes);
a 20-session window adapts, a 250-session one does not. In stressed
markets many instruments show high relative volume at once, so "unusual"
for one instrument may be market-wide.

## Failure modes

- Scheduled events (index rebalances, option expiries, half days) create
  predictable spikes or lulls.
- Splits change share volume; adjust first.
- Comparison windows containing past spikes inflate the average.

## Look-ahead and chart traps

- Today's full-day volume is unknown until the close; intraday decisions use
  intraday RVOL.
