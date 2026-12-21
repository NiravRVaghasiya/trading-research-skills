# Swing detection rules

| Field | Value |
|---|---|
| Scope | Two objective swing rules and their confirmation timing |
| Used by | `market-structure-analysis` |
| Version | 0.1.0 |
| Last reviewed | 2026-12-20 |

## Rule A: k-bar pivot (fractal)

```text
Swing high at bar p if H(p) > H(p−i) and H(p) > H(p+i) for i = 1..k
Swing low  at bar p if L(p) < L(p−i) and L(p) < L(p+i) for i = 1..k
Confirmation bar = p + k
```

Default k = 3 (some use 2 or 5). Ties: treat equal highs as not
qualifying, or take the first; state the choice.

**Known at:** the close of bar p + k. Before then, bar p is only a
candidate.

## Rule B: zigzag with a reversal threshold

```text
Track the running extreme since the last confirmed swing.
In an up-leg, a swing high is confirmed when price falls from the running
high by at least the threshold; the swing high is the running high.
Then track the down-leg the same way.
Threshold: fixed % (e.g. 5%) or a multiple of ATR (e.g. 2 × ATR(14) at
the confirmation bar).
```

**Known at:** the bar on which the reversal threshold is first reached.
Chart zigzag lines usually redraw the last leg as price moves: that leg is
not confirmed.

## Choosing

| Need | Prefer |
|---|---|
| Fixed, simple timing | Pivot (Rule A) |
| Swings scaled to volatility | ATR zigzag (Rule B) |
| Comparing instruments | % or ATR-scaled thresholds, not fixed price amounts |

## Hindsight check

For any historical statement ("the trend changed on date X"), ask: on date
X, which swings were confirmed? Use only those.
