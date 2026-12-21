# ADX and directional movement (+DI, −DI)

| Field | Value |
|---|---|
| Scope | Wilder's directional movement system: +DI, −DI, DX and ADX |
| Used by | `trend-analysis` |
| Version | 0.1.0 |
| Last reviewed | 2026-12-20 |

## What it measures

+DI and −DI measure how much of recent range expansion was upward vs
downward. ADX measures the **strength** of directional movement,
regardless of direction.

## Inputs and assumptions

High, low, close. Period n (Wilder's default 14). Wilder smoothing:
RMA(t) = (RMA(t−1) × (n − 1) + x(t)) / n, seeded with the simple average of
the first n values. (Wilder's original running sums are n × RMA; the ratios
below are identical.)

## Formula

```text
Up move   = H(t) − H(t−1)
Down move = L(t−1) − L(t)
+DM = Up move   if Up move > Down move and Up move > 0, else 0
−DM = Down move if Down move > Up move and Down move > 0, else 0
TR  = max(H(t) − L(t), |H(t) − C(t−1)|, |L(t) − C(t−1)|)

+DI = 100 × RMA(+DM, n) / RMA(TR, n)
−DI = 100 × RMA(−DM, n) / RMA(TR, n)
DX  = 100 × |+DI − −DI| / (+DI + −DI)
ADX = RMA(DX, n)
```

The first ADX needs n bars of DM (from bar 2) plus n values of DX: about
2n bars. Values remain seed-dependent for much longer.

## Interpretation

- +DI above −DI: upward pressure dominates; the reverse for downward.
- ADX rising: directional movement strengthening (up or down).
- Common conventions: ADX below about 20 = weak or no trend; above about 25
  = trending. These are conventions to check per instrument and timeframe.
- ADX turning down from a high level: trend strength fading, not
  necessarily reversal.

## Failure modes

- ADX lags heavily (double smoothing); it confirms trends late.
- In choppy markets DI lines cross often; DI crossovers whipsaw.
- High ADX in a sharp decline can be misread as bullish.

## Timeframe and regime sensitivity

Shorter n responds faster with more noise. Typical levels differ by asset
and timeframe; compare with the instrument's own history.

## Look-ahead and chart traps

- Tools differ (Wilder vs EMA smoothing); report the method.
- ADX readings early in a data series reflect the seed, not the market.
