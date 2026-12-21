# Signal metrics

| Field | Value |
|---|---|
| Scope | Forward returns, hit rate and expectancy, information coefficient, group spreads, decay, turnover, break-even cost |
| Used by | `signal-evaluation` |
| Version | 0.1.0 |
| Last reviewed | 2026-12-20 |

## Forward return

For a signal known at close t and tradable at open t+1, over h bars:

```text
FR(t, h) = C(t+h) / O(t+1) − 1
Excess   = FR(t, h) − benchmark return over the same span
```

Using C(t) as the start price assumes a fill at the price that produced the
signal. If only closes exist, start at C(t+1) and say so.

## Event signals

```text
p = winning events / all events          W = mean gain of winners
L = mean loss of losers (positive)       Expectancy = p × W − (1 − p) × L
Break-even p = L / (W + L)
Standard error of p ≈ sqrt(p (1 − p) / n)
Difference in means: t = (m1 − m0) / sqrt(s1²/n1 + s0²/n0)
```

Half-width of the 95% interval for p = 45%: about ±18 points at n = 30, ±10 at
n = 100, ±5 at n = 400.

## Information coefficient (cross-sectional)

For each period, IC = correlation across names between the signal and the next
period's return. The rank version (Spearman) resists outliers:

```text
Rank IC = 1 − 6 Σ d² / (m (m² − 1))      d = rank difference, m names, no ties
```

*Synthetic*, six names:

| Name | Signal | Next return | Signal rank | Return rank | d² |
|---|---|---|---|---|---|
| A | 1.8 | 2.1% | 1 | 1 | 0 |
| B | 0.9 | −0.4% | 2 | 4 | 4 |
| C | 0.4 | 1.3% | 3 | 2 | 1 |
| D | −0.2 | 0.6% | 4 | 3 | 1 |
| E | −0.7 | −1.2% | 5 | 6 | 1 |
| F | −1.5 | −0.9% | 6 | 5 | 1 |

Σd² = 8 → IC = 1 − 48 / 210 = 0.771. One period with six names proves nothing;
real monthly ICs are usually far smaller and change sign often.

**Across periods:**

```text
t = mean(IC) / (stdev(IC) / sqrt(T))          T = independent periods
```

*Synthetic* 12 monthly ICs: 0.06, −0.02, 0.09, 0.03, −0.05, 0.07, 0.04, 0.01,
−0.03, 0.08, 0.05, 0.03 → mean 0.030, standard deviation 0.0447, t = 2.32. The 5%
critical value with 11 degrees of freedom is 2.20, so this passes a single
test. It would not be convincing as the best of 20 signals tried.

Spreadsheet: ranks `=RANK.AVG(B2,B$2:B$7)`, then `=CORREL(...)` on the two rank
columns (this also handles ties).

## Group spread

Sort by signal, split into equal groups, average the next return in each.
Report all groups. In the six-name example, the top two minus the bottom two =
0.85% − (−1.05%) = 1.90%. An orderly rise across groups is better evidence than
one extreme group.

For a single instrument, define groups with percentiles from **past** values
only (expanding or rolling window).

## Overlap

A 20-day forward return sampled daily shares 19 of 20 days with its
neighbour. Either sample every 20 days, or use an overlap-robust standard
error (for example Newey-West with at least h − 1 lags). As a rough guide, the
independent count is total bars ÷ h.

## Turnover and break-even cost

```text
Traded value = Σ |new weight − old weight| over a year, as a multiple of equity
               (buys plus sells)
One-way turnover = traded value / 2
Break-even cost per side = gross annual excess return / traded value
```

*Synthetic:* 6% gross a year and traded value of 8× equity → 0.06 / 8 = 0.75% =
75 bps per side. Compare with the user's cost including spread.

## Decay

Compute the effect at several horizons and at delays of 0, 1 and 2 bars. An
effect that vanishes with one bar's delay may not be tradable, and may be a
bid-ask artefact.

## Common mistakes

- Reporting hit rate without win and loss size.
- Normalising a signal with full-sample mean and standard deviation.
- Treating 100 stocks that all signal on one day as 100 observations.
