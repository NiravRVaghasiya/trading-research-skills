# On-Balance Volume and money-flow indicators

| Field | Value |
|---|---|
| Scope | On-Balance Volume (OBV), Money Flow Index (MFI), Chaikin Money Flow (CMF) |
| Used by | `volume-analysis` |
| Version | 0.1.0 |
| Last reviewed | 2026-12-20 |

## On-Balance Volume

**Measures:** a running total that adds volume on up-closes and subtracts
it on down-closes.

```text
OBV(t) = OBV(t−1) + V(t)   if C(t) > C(t−1)
       = OBV(t−1) − V(t)   if C(t) < C(t−1)
       = OBV(t−1)          otherwise
```

**Read only its direction and swings.** The level depends on the start date
and is meaningless.

**Failure modes:** a tiny up-close counts the whole day's volume as
positive; one huge-volume day can dominate for months.

## Money Flow Index (n = 14)

**Measures:** an RSI-like oscillator weighted by volume.

```text
TP(t) = (H + L + C) / 3
Raw money flow(t) = TP(t) × V(t)
Positive flow = raw flow on bars where TP(t) > TP(t−1); negative where TP(t) < TP(t−1)
Money ratio = Σ positive flow (last n) / Σ negative flow (last n)
MFI = 100 − 100 / (1 + money ratio)
```

Conventional zones: above 80 and below 20. Same persistence caveats as
RSI.

## Chaikin Money Flow (n = 20)

**Measures:** where closes sit within bar ranges, weighted by volume.

```text
Multiplier(t) = ((C − L) − (H − C)) / (H − L)      (0 if H = L)
CMF = Σ (Multiplier × V) over n / Σ V over n        (between −1 and +1)
```

Positive values: closes tended to be near bar highs on heavier volume.

## Timeframe and regime sensitivity

On intraday bars these indicators react to every small close change and
are noisy; on weekly bars they lag. Volume patterns shift with market
structure (venue changes, index inclusion), so compare with the
instrument's recent history only.

## Common caveats

- All three treat close position or close change as a proxy for buying vs
  selling pressure; that is an assumption.
- Gaps are ignored by CMF (it looks within the bar only).
- Use split-adjusted volume.
