# Deflated Sharpe Ratio

| Field | Value |
|---|---|
| Scope | Probabilistic and Deflated Sharpe Ratio: inputs, formula, spreadsheet version, reading |
| Used by | `multiple-testing-adjustment` |
| Version | 0.1.0 |
| Last reviewed | 2026-12-20 |

## What it asks

Is the observed Sharpe ratio higher than the best one that luck would be
expected to produce from N worthless trials, given the length of the record and
the shape of its returns?

## Inputs

| Symbol | Meaning | If missing |
|---|---|---|
| SR | Sharpe ratio of the selected strategy, **per period**, not annualized | Divide the annualized value by √(periods per year) |
| T | Number of return observations | Stop |
| g3, g4 | Skewness and kurtosis of the returns (normal: 0 and **3**) | Compute from returns; otherwise *Unavailable* |
| N | Number of independent trials | Show several values |
| σ_SR | Standard deviation of the **per-period** Sharpe ratios across all trials | Substitute 1/√T (the spread that luck gives unrelated trials) and label it *Estimated* |

If T, g3 or g4 cannot be obtained, do not compute the ratio: report the hurdle
SR0 only.

## Method

```text
E[max] = (1 − γ) × Φ⁻¹(1 − 1/N) + γ × Φ⁻¹(1 − 1/(N e))      γ = 0.5772, e = 2.71828, N > 1
SR0    = σ_SR × E[max]                                      the hurdle set by luck

z   = (SR − SR0) × √(T − 1) / √(1 − g3 × SR + (g4 − 1)/4 × SR²)
DSR = Φ(z)                                                  Φ = normal cumulative probability
```

With SR0 = 0 (a single trial) the same expression is the **Probabilistic Sharpe
Ratio** against zero.

Spreadsheet: Φ is `NORM.S.DIST(z,TRUE)`, Φ⁻¹ is `NORM.S.INV(p)`. `SKEW` gives a
sample version of skewness that is close enough. `KURT` returns **excess**
kurtosis: add 3.

**Assumptions:** returns independent over time; trials centred on zero skill;
N counts independent trials.

## Worked calculation

*Synthetic:* 60 monthly returns, annualized Sharpe ratio 1.5, skewness −0.5,
kurtosis 5; the trials' annualized Sharpe ratios have a standard deviation of
0.5.

```text
SR   = 1.5 / √12 = 0.4330          σ_SR = 0.5 / √12 = 0.1443
Denominator = √(1 + 0.5 × 0.4330 + 1.0 × 0.1875) = 1.1849
N = 20: E[max] = 1.901, SR0 = 0.2743
z = (0.4330 − 0.2743) × 7.681 / 1.1849 = 1.029     DSR = 0.848
```

| N | 1 (no search) | 5 | 20 | 100 |
|---|---|---|---|---|
| Hurdle SR0, annualized | 0 | 0.60 | 0.95 | 1.27 |
| DSR | 0.997 | 0.955 | 0.848 | 0.670 |

**Break-even count:** the DSR falls below 0.95 between the fifth and sixth
trial. Six trials are enough to make this "Sharpe 1.5" unconvincing.

## Interpretation

- A common convention asks for 0.95 or more. It is a convention.
- DSR is one minus a p-value against the luck hurdle. It is **not** the
  probability that the strategy will make money.
- Negative skewness and fat tails lower it when SR is positive: such returns
  hide their risk in short samples.

## Common mistakes

- Mixing annualized and per-period Sharpe ratios. This changes the result
  completely.
- Entering excess kurtosis where kurtosis is needed.
- Computing σ_SR only from the trials that were kept.
- Using the number of final candidates as N instead of everything tried.

## Sources

- Bailey, D. H. and López de Prado, M. (2014). "The Deflated Sharpe Ratio:
  Correcting for Selection Bias, Backtest Overfitting, and Non-Normality."
  *Journal of Portfolio Management*, 40(5), 94-107.
- Bailey, D. H. and López de Prado, M. (2012). "The Sharpe Ratio Efficient
  Frontier." *Journal of Risk*, 15(2), 3-44.

Bibliographic details were checked; the papers' results were not reproduced.
