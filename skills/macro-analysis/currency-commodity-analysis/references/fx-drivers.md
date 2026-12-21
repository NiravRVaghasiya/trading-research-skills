# Currency drivers

| Field | Value |
|---|---|
| Scope | Quote conventions, parity relations, valuation and drivers of exchange rates |
| Used by | `currency-commodity-analysis` |
| Version | 0.1.0 |
| Last reviewed | 2026-12-20 |

## Conventions

A pair is quoted as BASE/QUOTE: the price of one unit of the base currency
in the quote currency. If EURUSD rises from 1.10 to 1.12, the euro has risen
about 1.8% against the dollar and the dollar has fallen about 1.8% against the
euro (exactly: 1.10/1.12 − 1 = −1.79%).

Day-count basis for interest: 360 for most currencies, 365 for some (for
example sterling). Record which.

## Parity relations

| Relation | Statement | How well it holds |
|---|---|---|
| Covered interest parity | Forward = spot adjusted for the interest differential | Close in normal markets; gaps in funding stress |
| Uncovered interest parity | Higher-rate currency should fall by the differential | Often fails over short horizons; the failure is what carry trades earn |
| Purchasing-power parity | Exchange rates move to equalise price levels | Weak over months; some tendency over many years |

## Worked example (*Synthetic*)

Spot EURUSD 1.1000. Three-month (90 days, 360 basis) rates: USD 4.0%,
EUR 2.0%.

```text
F = 1.1000 × (1 + 0.040 × 90/360) ÷ (1 + 0.020 × 90/360)
  = 1.1000 × 1.0100 ÷ 1.0050 = 1.1055
Forward points ≈ +55 (pips, ×10,000)
```

A holder of long USD (short EURUSD) earns about 2.0% a year in carry,
which is lost if EURUSD rises more than that.

## Drivers

| Driver | Evidence |
|---|---|
| Interest-rate differentials and expected policy | Rate pricing (`central-bank-policy`) |
| Growth and terms of trade | Data, commodity prices for exporters |
| Current account and capital flows | Balance-of-payments data, with release lag |
| Risk appetite | Safe-haven currencies often rise in stress |
| Intervention and capital controls | Official announcements, reserve data |
| Valuation | Real effective exchange rate against its own history |

## Common mistakes

- Saying "the currency rose" without saying against which currency.
- Treating carry as risk-free income.
- Comparing interest rates of different tenors or day counts.
