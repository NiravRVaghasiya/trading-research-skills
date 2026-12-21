# Combinatorially symmetric cross-validation (CSCV)

| Field | Value |
|---|---|
| Scope | Step-by-step calculation of the Probability of Backtest Overfitting; number of splits; a worked table |
| Used by | `backtest-overfitting-probability` |
| Version | 0.1.1 |
| Last reviewed | 2026-12-21 |

## Definitions

- **Split:** one way of giving half of the blocks to the *chosen* side and the
  other half to the *unseen* side. Every split also appears with its sides
  exchanged, hence "symmetric".
- **Rank:** position of a variant on the unseen side, 1 = worst, N = best.

## Method

```text
Table of returns: T periods × N variants. S = even number of blocks.

1. Cut the T periods into S consecutive blocks of equal length. If T is not a
   multiple of S, drop the oldest periods and say so.
2. For each way c of choosing S/2 blocks out of S:
   a. Join the chosen blocks in time order. Compute the measure for all N.
   b. n* = the variant with the best measure.
   c. Join the other blocks in time order. Compute the measure for all N.
   d. rank(c) = rank of n* there;  ω = rank(c) / (N + 1)
   e. λ(c) = ln( ω / (1 − ω) )
3. PBO = number of splits with λ(c) ≤ 0, divided by all splits.
```

λ ≤ 0 means ω ≤ 0.5: the chosen variant is at or below the middle. Dividing by
N + 1 keeps ω away from 0 and 1. Give tied variants the average rank.

**Assumption:** blocks are comparable pieces of history, and little is shared
across their borders.

## Number of splits

| S | 4 | 6 | 8 | 10 | 12 | 16 |
|---|---|---|---|---|---|---|
| Splits | 6 | 20 | 70 | 252 | 924 | 12,870 |

Larger S gives more splits but shorter blocks. Keep each block several times
longer than the longest holding period.

## Worked calculation

*Synthetic:* 8 variants without skill, 60 months, S = 6, so blocks of 10 months
(data in the repository's worked example). Sharpe ratios annualized. Five of the
20 splits:

| Chosen blocks | Best there | Sharpe there | Sharpe unseen | Rank of 8 | ω | λ |
|---|---|---|---|---|---|---|
| 1, 2, 3 | V8 | 0.68 | −0.14 | 3 | 0.333 | −0.69 |
| 1, 2, 4 | V1 | 0.99 | −0.63 | 1 | 0.111 | −2.08 |
| 1, 2, 6 | V3 | 1.40 | 0.30 | 6 | 0.667 | 0.69 |
| 1, 3, 6 | V3 | 0.66 | 0.76 | 8 | 0.889 | 2.08 |
| 3, 4, 6 | V6 | 0.96 | −0.13 | 2 | 0.222 | −1.25 |

Over all 20 splits, λ ≤ 0 in 10: **PBO = 0.50**. The chosen variant lost on the
unseen side in 8 of 20 (40%). Its average Sharpe ratio was 0.88 where it was
chosen and 0.18 where it was not. With S = 4 the PBO is 0.50, with S = 10 it is
0.43.

## Common mistakes

- Shuffling single periods instead of blocks.
- Including only parameter settings that survived an earlier filter.
- Ranking 1 = best, which reverses the result.
- Treating the splits as independent observations.

## Source

Bailey, D. H., Borwein, J. M., López de Prado, M. and Zhu, Q. J. (2016). "The
Probability of Backtest Overfitting." *Journal of Computational Finance*,
20(4), 39-69 (issue dated 2017).
https://doi.org/10.21314/JCF.2016.322

Bibliographic details were checked; the paper's results were not reproduced.
