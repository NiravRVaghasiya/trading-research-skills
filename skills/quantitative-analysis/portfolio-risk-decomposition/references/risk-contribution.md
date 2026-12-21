# Portfolio volatility and risk contribution

| Field | Value |
|---|---|
| Scope | Portfolio variance, marginal, component and percentage contributions (Euler decomposition), diversification ratio |
| Used by | `portfolio-risk-decomposition` |
| Version | 0.1.0 |
| Last reviewed | 2026-12-20 |

## Formulas

```text
Σ(i, j) = ρ(i, j) × σ(i) × σ(j)                 covariance matrix
σ_p     = sqrt( wᵀ Σ w ) = sqrt( Σ_i Σ_j w(i) w(j) Σ(i, j) )

Marginal contribution   MC(i) = (Σ w)(i) / σ_p
Component contribution  CC(i) = w(i) × MC(i)
Percentage contribution PC(i) = CC(i) / σ_p

Σ_i CC(i) = σ_p      and      Σ_i PC(i) = 100%

Diversification ratio = Σ_i w(i) σ(i) / σ_p
```

Two assets: σ_p² = w₁²σ₁² + w₂²σ₂² + 2 w₁ w₂ ρ σ₁ σ₂.

## Spreadsheet

With weights in a column range `w` (n × 1) and covariance in `S` (n × n):

- Portfolio variance: `=MMULT(TRANSPOSE(w),MMULT(S,w))` (array formula in
  older versions).
- (Σ w) vector: `=MMULT(S,w)`; divide by σ_p for marginal contributions;
  multiply element-wise by `w` for component contributions.

## Interpretation notes

- Marginal contribution: approximate change in σ_p per unit increase in a
  weight (funded from cash).
- The decomposition is exact for volatility because σ_p is homogeneous of
  degree one in the weights (Euler's theorem).
- Results scale with the volatility estimates and depend heavily on
  correlations.
