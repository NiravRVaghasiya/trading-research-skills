# Keltner and Donchian channels

| Field | Value |
|---|---|
| Scope | Keltner Channels (modern ATR version and original) and Donchian channels |
| Used by | `volatility-analysis` |
| Version | 0.1.0 |
| Last reviewed | 2026-12-20 |

## Keltner Channels

**Measures:** a smoothed price centre with bands set by average range.

```text
Middle = EMA(20) of closes
Upper  = Middle + m × ATR(10)
Lower  = Middle − m × ATR(10)        (m commonly 2; some use 1.5)
```

Variants: the original version (attributed to Chester Keltner) used a
10-day SMA of typical price (H+L+C)/3 with bands at ± the 10-day average of
(H − L). Report the variant and parameters.

**Interpretation:** closes outside the channel indicate unusually large
moves relative to average range. Bollinger Bands inside Keltner Channels is
a common "squeeze" definition (low close-price dispersion relative to
range).

**Failure modes:** like all bands, closes outside are not reversal or
continuation signals by themselves.

## Donchian channels

**Measures:** the highest high and lowest low over the last n bars.

```text
Upper(t) = highest high of bars t−n .. t−1      (previous n bars)
Lower(t) = lowest low  of bars t−n .. t−1
Middle   = (Upper + Lower) / 2
```

**Interpretation:** a close above Upper means a new n-bar high; channel
width measures the recent range.

**Failure modes:** breakouts beyond the channel often fail in ranges.

## Timeframe and regime sensitivity (both channels)

Channel width scales with the bar length and lookback; a 20-bar channel on
weekly bars spans about five months. In trending regimes price rides one
band; in ranges it oscillates between them. Compare widths in ATR or %,
not price units.

## Look-ahead trap (both channels)

When a channel is used as a **trigger** ("close above the 20-bar high"), the
channel must be computed from bars before the current one, as above. If the
current bar is included, the close can never exceed a high that includes
its own bar's high: the rule never triggers, or (if the comparison uses
the high) triggers on its own bar. Charting tools often draw the channel
including the current bar; state which version is used.
