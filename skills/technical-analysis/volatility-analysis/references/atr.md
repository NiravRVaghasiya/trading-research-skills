# Average True Range (ATR)

| Field | Value |
|---|---|
| Scope | True range, Wilder's ATR, ATR as % of price; related close-to-close realized volatility |
| Used by | `volatility-analysis` |
| Version | 0.1.0 |
| Last reviewed | 2026-12-20 |

## What it measures

The average size of a bar's full range including any gap from the
previous close, in price units.

## Inputs and assumptions

High, low, close; period n (Wilder's default 14); Wilder smoothing.

## Formula

```text
TR(t) = max(H(t) − L(t), |H(t) − C(t−1)|, |L(t) − C(t−1)|)
        (first bar, with no previous close: H − L)

First ATR (at bar n) = mean of TR over bars 1..n
ATR(t) = (ATR(t−1) × (n − 1) + TR(t)) / n

ATR% = 100 × ATR / C(t)
```

Some tools use an SMA or EMA of TR instead; report which.

## Interpretation

- "Typical move" per bar in price units: useful for distances (stops,
  targets, levels) expressed as multiples of ATR.
- ATR% allows comparison across time and instruments.
- Rising ATR: ranges widening; falling: narrowing.

## Failure modes

- Price-level dependent: ATR in price units falls simply because price
  fell. Use ATR% for comparisons.
- One large gap inflates ATR for many bars (slow decay with Wilder
  smoothing).
- Unadjusted splits create a giant false TR.

## Timeframe and regime sensitivity

ATR scales roughly with the square root of bar length in calm markets, but
not reliably in stressed ones. Compute it on the timeframe used.

## Look-ahead and chart traps

- The current bar's TR grows until the bar closes.
- Stops placed "k × ATR" in backtests must use ATR known at order time
  (the previous completed bar).

## Related measure: realized volatility (close to close)

```text
r(t) = ln(C(t) / C(t−1))
Realized vol (n bars) = sample standard deviation of the last n returns
Annualized = Realized vol × √P   (P = periods per year, e.g. 252 for US daily; state it)
```

Assumes returns are independent with constant variance; both assumptions
are often violated.
