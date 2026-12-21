# Correlation and beta formulas

| Field | Value |
|---|---|
| Scope | Covariance, Pearson and Spearman correlation, Fisher interval, regression beta and alpha with standard errors |
| Used by | `correlation-beta-analysis` |
| Version | 0.1.0 |
| Last reviewed | 2026-12-20 |

## Covariance and correlation

```text
cov(a, b) = Σ (a(i) − ā)(b(i) − b̄) / (n − 1)
ρ(a, b)   = cov(a, b) / (σ(a) × σ(b))
```

Spearman correlation: Pearson correlation of the ranks; less sensitive to
outliers.

Spreadsheet: `=COVARIANCE.S(A2:A61,B2:B61)`, `=CORREL(A2:A61,B2:B61)`.

**Approximate 95% interval (Fisher transform):**

```text
z = atanh(ρ) = 0.5 × ln((1 + ρ) / (1 − ρ))
z ± 1.96 / sqrt(n − 3)  → back-transform with tanh
```

Assumes roughly normal, independent returns; fat tails widen the true
interval.

## Beta and alpha (regression)

```text
Excess returns:  y = R(asset) − R(f),   x = R(benchmark) − R(f)
Regression:      y = α + β x + ε

β = cov(x, y) / var(x)
α = ȳ − β x̄                                  (per period)
Residual SE: s = sqrt( Σ ε² / (n − 2) )
SE(β) = s / sqrt( Σ (x − x̄)² )
SE(α) = s × sqrt( 1/n + x̄² / Σ (x − x̄)² )
R² = ρ(x, y)²
Annualized α ≈ α × P   (approximation; state it)
```

Spreadsheet: `=SLOPE(y,x)` for β, `=INTERCEPT(y,x)` for α, `=RSQ(y,x)`,
`=LINEST(y,x,TRUE,TRUE)` returns standard errors.

Without a risk-free series, the regression on raw returns gives the same β
(approximately) but α then also contains the risk-free effect; label it.

## Rolling estimates

Compute on windows ending at t using data up to t only. Overlapping windows
are dependent; their variation overstates how much independent information
exists.
