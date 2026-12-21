# Distribution statistics and tests

| Field | Value |
|---|---|
| Scope | Moment definitions, Jarque–Bera, autocorrelation and Ljung–Box, robust outlier scores |
| Used by | `return-distribution-analysis` |
| Version | 0.1.0 |
| Last reviewed | 2026-12-20 |

## Moments

```text
m_k = Σ (r − r̄)^k / n                     central moments (population form)
Skewness (population) g1 = m3 / m2^(3/2)
Kurtosis (population)  b2 = m4 / m2²       (normal = 3)
Excess kurtosis        = b2 − 3            (normal = 0)
```

Spreadsheet `SKEW` and `KURT` return **sample-adjusted** skewness and
**excess** kurtosis; values differ slightly from the population forms in
small samples. State which is used.

## Jarque–Bera test

```text
JB = n/6 × ( S² + (K − 3)² / 4 )      S = skewness, K = kurtosis (not excess), population forms
```

Under normality JB is approximately χ² with 2 degrees of freedom: the 5%
critical value is 5.99 and the p-value is exp(−JB/2). The approximation is
poor in small samples.

## Autocorrelation

```text
ρ(k) = Σ_{t=k+1..n} (r(t) − r̄)(r(t−k) − r̄) / Σ_{t=1..n} (r(t) − r̄)²
Approximate 95% band under independence: ±1.96 / √n
Ljung–Box Q(m) = n(n + 2) × Σ_{k=1..m} ρ(k)² / (n − k)   ~ χ²(m) under independence
```

Apply to returns (linear dependence) and to squared or absolute returns
(volatility clustering).

## Robust outlier score

```text
MAD = median( |r − median(r)| )
Robust z = (r − median(r)) / (1.4826 × MAD)
```

1.4826 makes 1.4826 × MAD estimate the standard deviation for normal data.
Flag |robust z| > 5 by default (changeable); investigate before treating
any value as an error. (Data-error screening in `data-quality-audit` uses
a higher threshold, 8, because it looks for impossible values, not merely
unusual ones.)

## Normal tail frequencies

| Beyond | Two-sided share of a normal distribution |
|---|---|
| ±1σ | 31.73% |
| ±2σ | 4.55% |
| ±3σ | 0.27% |
