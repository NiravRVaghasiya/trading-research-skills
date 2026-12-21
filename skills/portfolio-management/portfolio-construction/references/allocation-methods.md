# Allocation methods

| Field | Value |
|---|---|
| Scope | Weighting schemes, caps and their calculation |
| Used by | `portfolio-construction` |
| Version | 0.1.0 |
| Last reviewed | 2026-12-20 |

## Worked example (*Synthetic*)

Three assets, annualised volatilities A 20%, B 10%, C 5%; correlations
ρAB = 0.5, ρAC = 0.0, ρBC = 0.2.

**Equal weight:** 33.3% each.

**Inverse volatility:** 1/σ = 5, 10, 20; sum 35.
Weights A 5/35 = 14.3%, B 10/35 = 28.6%, C 20/35 = 57.1%.

**Portfolio volatility (inverse volatility weights):**

```text
σp² = Σᵢ Σⱼ wᵢ wⱼ σᵢ σⱼ ρᵢⱼ
    = (0.143×0.20)² + (0.286×0.10)² + (0.571×0.05)²
      + 2×0.143×0.286×0.20×0.10×0.5 + 2×0.143×0.571×0.20×0.05×0
      + 2×0.286×0.571×0.10×0.05×0.2
    ≈ 0.000816 + 0.000816 + 0.000816 + 0.000816 + 0 + 0.000327 = 0.003592
σp ≈ 6.0%
```

## Applying caps

1. Compute uncapped weights.
2. Set any weight above its cap to the cap.
3. Share the excess among uncapped holdings in proportion to their weights.
4. Repeat until no weight exceeds its cap.

*Synthetic:* inverse-volatility weights above with a 40% cap. C is capped at
40%; excess 17.1% is shared between A and B in ratio 14.3 : 28.6, giving A
14.3 + 5.7 = 20.0% and B 28.6 + 11.4 = 40.0%. B now sits exactly at the cap;
no further pass needed.

## Risk parity (equal risk contribution)

Each holding's contribution wᵢ × (Σw)ᵢ ÷ σp is equal. There is no closed form
with correlations; iterate (for example start from inverse volatility, then
repeatedly scale each weight by target contribution ÷ current contribution
and renormalise). With all correlations equal, risk parity equals inverse
volatility.

## Minimum variance

Minimise wᵀ Σ w subject to Σw = 1 and constraints. Unconstrained solutions
can short assets or put most weight in one; always apply the user's caps.
For the effect of estimation error, see `portfolio-optimization`.

## Strategic and tactical allocation

| Layer | Meaning | Record |
|---|---|---|
| Strategic | Long-run target weights from objective and constraints | Targets and the reasoning |
| Tactical | Temporary deviations from target | Allowed range, reason, review date |

Tactical moves are research views. Label the reason *Interpretation* and
set a date to review it.

## Common mistakes

- Counting two funds that hold the same stocks as diversification.
- Using correlations from a calm period only.
- Reading inverse-volatility weights as "lower risk" without computing the
  portfolio volatility.
