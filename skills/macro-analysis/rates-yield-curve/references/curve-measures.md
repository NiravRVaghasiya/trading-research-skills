# Yield-curve measures

| Field | Value |
|---|---|
| Scope | Curve measures, real and breakeven yields, forward rates, and their caveats |
| Used by | `rates-yield-curve` |
| Version | 0.1.0 |
| Last reviewed | 2026-12-20 |

## Conventions to record

| Item | Why |
|---|---|
| Par, zero-coupon or yield-to-maturity of a specific bond | Slopes differ by convention |
| On-the-run (newest issue) or fitted curve | Newest issues often trade at a liquidity premium |
| Compounding (annual, semi-annual, continuous) | Forward-rate formulas depend on it |
| Closing time and time zone | Different markets close at different times |

## Worked example (*Synthetic*)

| Maturity | Nominal | Inflation-linked |
|---|---|---|
| 3-month | 4.50% | |
| 2-year | 4.00% | |
| 5-year | 3.80% | 1.60% |
| 10-year | 3.90% | 1.70% |

- 2s10s = 3.90 − 4.00 = −10 bp: inverted.
- 3m10y = 3.90 − 4.50 = −60 bp: inverted.
- Curvature = 2 × 3.80 − 4.00 − 3.90 = −30 bp: sagging in the middle.
- 10-year breakeven = 3.90 − 1.70 = 2.20%.
- Forward 2-year to 10-year (annual compounding):
  [(1.039)^10 ÷ (1.040)^2]^(1/8) − 1 ≈ 3.88% per year.

## Expectations and term premium

```text
Long yield ≈ average expected short rate over the life + term premium
```

The term premium is the extra yield for holding a long bond rather than
rolling short ones. It cannot be observed. Model estimates exist (some
central banks publish them) and differ from each other by large amounts.
Present a model estimate only by name and date and labelled *Estimated*.

## Curve and recessions

Research found that the slope of the US curve helped predict recessions,
for example Estrella, A. and Mishkin, F. (1998). "Predicting U.S. Recessions:
Financial Variables as Leading Indicators." *Review of Economics and
Statistics*, 80(1), 45-61. Cautions:

- Few recessions in the sample: each one is a single observation.
- Lead times between inversion and recession varied widely.
- Policy regimes, central-bank bond holdings and term premiums have changed.
- Results for one country do not carry over to others automatically.

## Breakevens

Breakeven = nominal − real yield for the same maturity. It contains expected
inflation plus an inflation-risk premium minus a liquidity premium on the
inflation-linked bond. In stress, inflation-linked bonds can become less
liquid and breakevens can fall for reasons unrelated to inflation.

## Common mistakes

- Subtracting a yield from one provider from a yield from another.
- Reading a forward rate as the market's forecast of the future rate.
- Saying "the curve predicts a recession in X months".
