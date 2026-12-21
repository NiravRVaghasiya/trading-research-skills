# Sizing methods

| Field | Value |
|---|---|
| Scope | Risk-based, cap-based and Kelly sizing with a worked example |
| Used by | `position-sizing` |
| Version | 0.1.0 |
| Last reviewed | 2026-12-20 |

## Worked example (*Synthetic*)

Capital 100,000. Long a stock at entry 50.00. ATR(14) 1.50. Stop at 2 ATR:
50.00 − 3.00 = 47.00. Risk per trade 1%. Max position 10% of capital.
Average daily volume 40,000 shares; max participation 5%.

| Rule | Calculation | Shares |
|---|---|---|
| Risk | 1,000 ÷ 3.00 | 333 |
| Capital cap | 10,000 ÷ 50.00 | 200 |
| Liquidity | 40,000 × 5% | 2,000 |
| **Binding** | Capital cap | **200** |

Position risk at 200 shares:

| Measure | Value |
|---|---|
| Planned loss at stop | 200 × 3.00 = 600 (0.6% of capital) |
| Gap loss, opening at 44.00 after bad news | 200 × 6.00 = 1,200 (1.2%) |
| Daily volatility in money (ATR proxy) | 200 × 1.50 = 300 |

The cap, not the risk rule, sets the size here, so the planned risk (0.6%)
is below the 1% budget.

## Futures and multipliers

Shares by risk = risk budget ÷ (stop distance in points × point value).
*Synthetic:* point value 50, stop 20 points, risk budget 1,000: 1,000 ÷
(20 × 50) = 1 contract. A minimum size of one contract can force a risk far
above the budget on small accounts; report that.

## Volatility sizing (no stop)

Size so that the position's daily volatility in money equals a target:
shares = (capital × target daily risk %) ÷ (price × daily σ).
*Synthetic:* 100,000 × 0.2% ÷ (50 × 2%) = 200 shares.

## Kelly

For a bet that wins b units with probability p and loses 1 unit otherwise,
the growth-maximising fraction is f* = p − (1 − p) ÷ b (Kelly, J. L. (1956).
"A New Interpretation of Information Rate." *Bell System Technical Journal*,
35(4), 917-926).

*Synthetic:* p = 0.5, b = 1.5: f* = 0.5 − 0.5/1.5 = 0.167. If p is really
0.45, f* = 0.45 − 0.55/1.5 = 0.083: half as much. Estimation error in p moves
the answer a lot, which is why only fractions of Kelly from validated
estimates are shown, and never as a recommendation.

## Common mistakes

- Sizing to the stop and forgetting the gap.
- Treating several correlated 1% positions as independent.
- Using backtest win rates in Kelly.
