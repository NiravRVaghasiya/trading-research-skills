# Block bootstrap

| Field | Value |
|---|---|
| Scope | Resampling dependent returns in blocks; block length; paired differences; formula intervals for comparison |
| Used by | `bootstrap-confidence-intervals` |
| Version | 0.1.0 |
| Last reviewed | 2026-12-20 |

## Definitions

- **Resample:** an artificial history of the original length, drawn with
  replacement from the observed one.
- **Block:** consecutive observations kept together, so that short-run
  dependence survives.
- **Circular:** a block that runs past the last observation continues from the
  first, so every observation is equally likely to be drawn.

## Method: circular block bootstrap

```text
Given returns r(1..n), block length L, resamples B:
1. Draw a start s at random from 1..n.
2. Append r(s), r(s+1), ..., r(s+L−1), wrapping from n to 1.
3. Repeat until at least n values are collected; keep the first n.
4. Compute the statistic θ* on them.
5. Repeat B times. The percentile interval runs from the 2.5th to the
   97.5th percentile of the B values of θ*.
```

**Spreadsheet,** returns in A2:A61, L = 4, one resample per column: put the
starts in C2, C6, C10, ... as `=RANDBETWEEN(1,60)`; in the three rows below each
start use `=MOD(C2,60)+1` (filled down, so each row follows the one above);
read the return with `=INDEX(A$2:A$61,C2)`.

**Stationary variant.** Block lengths are random with average L: after each
value, start a new block with probability 1/L, otherwise take the next value.
Results depend less on the exact L.

**Assumptions:** the process does not change over the sample; dependence fades
within about one block.

## Choosing L

| Situation | Starting value |
|---|---|
| Independent trades, no clustering | 1 |
| Periodic returns | n^(1/3), rounded: 4 for n = 60, 10 for n = 1,000 |
| Positions held h bars | At least h |
| Volatility clustering matters to the statistic | Try 2 to 4 times larger |

n / L is the rough number of separate blocks. Below about 10 the interval rests
on too little. Data-driven rules exist (Politis and White, 2004); if one is used,
name it.

## Paired difference

For strategy a and benchmark b, draw positions once and apply them to both:
θ* = θ(a*) − θ(b*). Drawing them separately destroys their correlation and gives
a wrong interval, usually too wide.

## Formula intervals for comparison

```text
Mean:    r̄ ± t × s / √n        t from T.INV.2T(0.05, n−1)
Sharpe:  SR ± 1.96 × √((1 + SR²/2) / n)     per period; multiply by √P to annualize
```

P = periods per year. Both assume independent returns; the second also assumes
roughly normal ones. A large gap between formula and bootstrap needs an
explanation: dependence, skewness, or a mistake.

## Worked calculation

*Synthetic:* the best variant in the repository's worked example has 60 monthly
returns and an annualized Sharpe ratio of 0.715.

| Method | 95% interval |
|---|---|
| Formula: 0.715 ± 1.96 × 0.452 | −0.17 to 1.60 |
| Blocks of 1 | −0.15 to 1.66 |
| Blocks of 2 | −0.09 to 1.57 |
| Blocks of 4 (default) | −0.07 to 1.54 |
| Blocks of 8 | 0.00 to 1.51 |

The interval narrows with L partly because neighbouring returns here happen to
be negatively correlated (−0.18), and partly because 60 / 8 leaves fewer than
eight separate blocks. The reading is the same throughout: no clear distance
from zero. Picking blocks of 8 because it just reaches zero would be choosing
the answer.

## Common mistakes

- Resampling overlapping trades as if independent.
- Forgetting months in cash.
- Trying several L and reporting the one that gives significance.
- Using the bootstrap distribution, which is centred on the observed value, as
  if it were the no-effect distribution.

## Sources

- Politis, D. N. and Romano, J. P. (1994). "The Stationary Bootstrap." *Journal
  of the American Statistical Association*, 89(428), 1303-1313.
- Politis, D. N. and White, H. (2004). "Automatic Block-Length Selection for the
  Dependent Bootstrap." *Econometric Reviews*, 23(1), 53-70.

Bibliographic details were checked; the papers' results were not reproduced.
