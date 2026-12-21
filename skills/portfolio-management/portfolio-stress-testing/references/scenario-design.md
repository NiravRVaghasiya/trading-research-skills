# Scenario design

| Field | Value |
|---|---|
| Scope | Building historical and hypothetical scenarios and computing their losses |
| Used by | `portfolio-stress-testing` |
| Version | 0.1.0 |
| Last reviewed | 2026-12-20 |

## Scenario types

| Type | Built from | Strength | Weakness |
|---|---|---|---|
| Historical replay | Actual returns of holdings or proxies over a past episode | Real joint moves | Today's holdings may behave differently; the next crisis differs |
| Hypothetical factor shock | Stated shocks × sensitivities | Any scenario, transparent | Shocks and linearity are assumptions |
| Portfolio-specific worst case | Shocks chosen against the portfolio's largest exposures | Finds hidden weak spots | Subjective |
| Reverse stress | Scale a scenario until a limit breaks | Shows distance to failure | Says nothing about likelihood |

## Recording a historical episode

| Field | Example |
|---|---|
| Name | User's label for the episode |
| Start and end dates | Peak-to-trough of a stated index, or fixed dates |
| Data source | Where each return came from, with access date |
| Proxies | Which holdings used proxies, and which |
| Return type | Price or total return, currency |

Do not quote crisis returns from memory. If the user cannot supply them and
there is no browsing, use a hypothetical scenario of similar shape and say so.

## Worked example (*Synthetic*)

Portfolio 1,000,000:

| Holding | Value | Sensitivity |
|---|---|---|
| Equity fund | 500,000 | Beta 1.0 (*Measured* from holdings) |
| Government bond fund | 300,000 | Duration 7 (*Measured*) |
| Corporate bond fund | 200,000 | Duration 5, spread duration 5 (*Measured*) |

Scenario "Equity crash": equities −30%, yields −50 bp (flight to safety),
spreads +200 bp.

| Holding | Calculation | Loss |
|---|---|---|
| Equity fund | 500,000 × (1.0 × −30%) | −150,000 |
| Government bonds | 300,000 × (−7 × −0.50%) | +10,500 |
| Corporate bonds | 200,000 × (−5 × −0.50% − 5 × 2.00%) | −15,000 |
| **Portfolio** | | **−154,500 (−15.5%)** |

Reverse stress against a 20% loss limit (200,000): k = 200,000 ÷ 154,500 ≈
1.29. The same shape of scenario, 29% larger (equities about −39%), breaches
the limit. Whether yields would fall again in such a scenario is an
assumption; rerun with yields unchanged: loss −170,000, k ≈ 1.18.

## Second-order effects

- **Correlation:** set stressed correlations and recompute volatility-based
  measures.
- **Liquidity:** apply a haircut to positions that would take more than a
  stated number of days to sell (`liquidity-risk`).
- **Leverage:** if losses trigger margin calls, model forced sales at
  stressed prices (`leverage-risk`).

## Common mistakes

- Replaying an episode with a proxy and not saying so.
- Using only shocks that the portfolio happens to benefit from.
- Treating the reverse-stress factor as a probability.
