# The best of many trials

| Field | Value |
|---|---|
| Scope | Expected maximum Sharpe ratio when N strategies without skill are tried |
| Used by | `parameter-research` |
| Version | 0.1.1 |
| Last reviewed | 2026-12-20 |

## Why it matters

Trying many settings and keeping the best produces an attractive number even
when nothing works. This gives the size of that effect, so a result can be
compared with what luck alone would yield.

## Method

With zero true Sharpe, an annualized Sharpe ratio estimated from y years has a
standard error of about 1 / √y. For N independent trials, the expected
maximum of N standard normal draws is approximately:

```text
E[max] ≈ (1 − γ) × Φ⁻¹(1 − 1/N) + γ × Φ⁻¹(1 − 1/(N e))
γ = 0.5772 (Euler-Mascheroni constant), e = 2.71828, Φ⁻¹ = inverse normal CDF

Expected best Sharpe ≈ E[max] / √y
```

Spreadsheet, N in A1 and y in B1:
`=((1-0.5772)*NORM.S.INV(1-1/A1)+0.5772*NORM.S.INV(1-1/(A1*EXP(1))))/SQRT(B1)`

**Assumptions:** independent trials, equal length, roughly normal and
uncorrelated returns, true Sharpe of zero.

## Worked calculation

N = 20, y = 5: Φ⁻¹(0.95) = 1.645; Φ⁻¹(1 − 1/54.37) = 2.088. E[max] = 0.4228 × 1.645 +
0.5772 × 2.088 = 1.90. Divided by √5 = 2.236 → 0.85.

| N | 5 | 10 | 20 | 50 | 100 | 500 | 1000 |
|---|---|---|---|---|---|---|---|
| E[max] | 1.19 | 1.57 | 1.90 | 2.28 | 2.53 | 3.05 | 3.26 |

A simulation of 20,000 sets of normal draws gave 1.17, 1.54, 1.86, 2.25 and 2.51
for N = 5, 10, 20, 50 and 100: the approximation is slightly high for small N.

## Interpretation

- A best result **below** this level is no better than luck would be expected
  to give.
- A result **above** it is not proof of skill: luck often exceeds its own
  average, and the true trial count is usually understated.

## Common mistakes

- Counting only the final grid and forgetting abandoned versions.
- Treating 100 nearly identical settings as 100 independent trials, or as one.

## Variants and alternatives

The Deflated Sharpe Ratio builds on this idea and also adjusts for sample
length, skewness and fat tails. It belongs to formal validation: skill
`multiple-testing-adjustment`, if the full repository is available.

## Sources

- Bailey, D. H. and López de Prado, M. (2014). "The Deflated Sharpe Ratio:
  Correcting for Selection Bias, Backtest Overfitting, and Non-Normality."
  *Journal of Portfolio Management*, 40(5), 94-107.
