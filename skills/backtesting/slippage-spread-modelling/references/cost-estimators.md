# Spread and impact estimators

| Field | Value |
|---|---|
| Scope | Measuring spread and slippage from quotes, fills or daily prices; square-root impact; capacity |
| Used by | `slippage-spread-modelling` |
| Version | 0.1.0 |
| Last reviewed | 2026-12-20 |

## From quotes

```text
mid = (bid + ask) / 2            quoted spread = (ask − bid) / mid
cost per side = half the quoted spread
```

*Synthetic:* bid 49.98, ask 50.02 → spread 8 bps, 4 bps per side.

## From own fills

```text
slippage per trade (bps) = side × (fill − decision price) / decision price × 10,000
```

Weight by traded value. Include orders that did not fill: their cost is the
move missed. Measuring against the price at the moment of decision is known as
implementation shortfall.

Spreadsheet: side in B, decision price in C, fill in D, value in E:
`=B2*(D2-C2)/C2*10000`, then `=SUMPRODUCT(F2:F51,E2:E51)/SUM(E2:E51)`.

## From closing prices (Roll)

When trades alternate between bid and ask, successive price changes are
negatively correlated:

```text
spread ≈ 2 × √( −cov(ΔP(t), ΔP(t−1)) )
```

*Synthetic:* covariance −0.0004 → spread = 2 × 0.02 = 0.04, or 8 bps at a price
of 50. **Undefined when the covariance is positive**, which is common in daily
data. Assumes no information in successive price changes.

## From daily highs and lows (Corwin-Schultz)

Highs are mostly buyer-initiated and lows seller-initiated, so the daily range
contains the spread. Comparing one-day and two-day ranges separates it from
volatility:

```text
β = [ln(H1/L1)]² + [ln(H2/L2)]²        two consecutive days
γ = [ln(max(H1,H2) / min(L1,L2))]²
α = (√(2β) − √β) / (3 − 2√2) − √( γ / (3 − 2√2) )
spread = 2 (e^α − 1) / (1 + e^α)
```

Average over a month or more. Negative daily values are usually set to zero.
Overnight gaps need an adjustment. Use it to **rank** instruments more than to
set exact costs.

## Square-root impact and capacity

```text
impact ≈ Y × σ_day × √(Q / V)           Q order size, V daily volume, same units
largest order for an allowed impact I:  Q = V × (I / (Y σ_day))²
```

*Synthetic:* allowed 10 bps, σ = 2%, Y = 1 → Q / V = (0.001 / 0.02)² = 0.25%. With
50 million traded a day, that is 125,000 per order. Doubling the order raises
impact per unit by √2 = 1.41 and total impact cost by 2.83.

## Common mistakes

- Using end-of-day quotes for a strategy that trades at the open.
- Assuming that stops fill with the same slippage as entries.
- Applying the impact formula to an order larger than a tenth of daily volume.

## Sources

- Roll, R. (1984). "A Simple Implicit Measure of the Effective Bid-Ask Spread
  in an Efficient Market." *Journal of Finance*, 39(4), 1127-1139.
- Corwin, S. and Schultz, P. (2012). "A Simple Way to Estimate Bid-Ask Spreads
  from Daily High and Low Prices." *Journal of Finance*, 67(2), 719-760.
- Tóth, B. et al. (2011). "Anomalous Price Impact and the Critical Nature of
  Liquidity in Financial Markets." *Physical Review X*, 1(2), 021006.
- Perold, A. (1988). "The implementation shortfall: Paper versus reality."
  *Journal of Portfolio Management*, 14(3), 4-9.

Bibliographic details were checked; the papers' results were not reproduced.
