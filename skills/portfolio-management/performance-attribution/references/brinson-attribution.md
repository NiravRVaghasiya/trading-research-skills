# Brinson attribution and linking

| Field | Value |
|---|---|
| Scope | Single-period Brinson effects, currency, and multi-period linking |
| Used by | `performance-attribution` |
| Version | 0.1.1 |
| Last reviewed | 2026-12-21 |

## Single period (*Synthetic* example)

| Group | wp | rp | wb | rb |
|---|---|---|---|---|
| Technology | 40% | 10% | 30% | 8% |
| Energy | 10% | −5% | 20% | −2% |
| Other | 50% | 4% | 50% | 3% |

Rp = 0.40×10 + 0.10×(−5) + 0.50×4 = 5.50%.
Rb = 0.30×8 + 0.20×(−2) + 0.50×3 = 3.50%. Active = 2.00%.

| Group | Allocation (wp−wb)(rb−Rb) | Selection wb(rp−rb) | Interaction (wp−wb)(rp−rb) |
|---|---|---|---|
| Technology | 0.10 × 4.5 = 0.45 | 0.30 × 2 = 0.60 | 0.10 × 2 = 0.20 |
| Energy | −0.10 × −5.5 = 0.55 | 0.20 × −3 = −0.60 | −0.10 × −3 = 0.30 |
| Other | 0 | 0.50 × 1 = 0.50 | 0 |
| **Total** | **1.00** | **0.50** | **0.50** |

1.00 + 0.50 + 0.50 = 2.00 = active return. Residual 0.

## Conventions

The approach follows Brinson, G., Hood, L. and Beebower, G. (1986).
"Determinants of Portfolio Performance." *Financial Analysts Journal*, 42(4),
39-44, with the allocation term measured against the benchmark total
(Brinson-Fachler form: Brinson, G. P. and Fachler, N. (1985). "Measuring
Non-US Equity Portfolio Performance." *Journal of Portfolio Management*,
11(3), 73-76). Some practitioners fold interaction into selection
(selection = wp × (rp − rb)). Either is acceptable if stated.

## Currency

For a portfolio in base currency holding foreign assets:
local return effects are computed as above in local currency; the currency
effect per group ≈ (wp − wb) × (currency return − benchmark currency return)
plus the effect of any hedging. Separating local and currency returns needs
the currency returns for each group.

## Multi-period linking

Arithmetic effects for each period do not add up to the compounded active
return over several periods. Options:

| Method | Idea |
|---|---|
| Carino smoothing | Scale each period's effects by a logarithmic factor so they sum to the total |
| Geometric attribution | Express effects as ratios so they compound |
| Simple sum with residual | Add effects and show the unexplained linking residual |

State which is used. For a few periods with small returns the residual is
small; show it anyway.

## Common mistakes

- End-of-period weights (include the period's returns: look-ahead).
- Cash left out of the groups.
- Calling one period's selection effect "stock-picking skill".
