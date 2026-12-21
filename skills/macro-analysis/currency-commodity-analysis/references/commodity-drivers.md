# Commodity drivers

| Field | Value |
|---|---|
| Scope | Spot and futures prices, term structure, roll yield and fundamental drivers |
| Used by | `currency-commodity-analysis` |
| Version | 0.1.0 |
| Last reviewed | 2026-12-20 |

## Prices

| Item | Note |
|---|---|
| Benchmark | Name the grade and delivery location; benchmarks for one commodity differ |
| Spot or physical price | Often assessed by price-reporting agencies, not traded on an exchange |
| Front-month future | Most-quoted price; changes contract at each expiry |
| Continuous futures series | Joins contracts; must state the roll rule and whether it is back-adjusted |
| Units and currency | Barrels, tonnes, bushels, troy ounces; usually US dollars |

## Term structure

| Shape | Meaning | Common explanation |
|---|---|---|
| Contango (later contracts dearer) | Normal when storage is plentiful | Storage and financing costs |
| Backwardation (later contracts cheaper) | Near-term scarcity | Low inventories; value of holding the physical good now |

**Return of a long futures position** ≈ change in spot + roll yield + interest
on collateral. When the curve is in contango and stays put, rolling from a
cheap expiring contract into a dearer next one loses money even if spot is
flat.

*Synthetic example:* near contract 80.00, next 82.00, 30 days apart. Annualised
roll ≈ (80 − 82) ÷ 82 × 365/30 ≈ −29.7% per year if the curve shape persists.
Curves rarely stay put for a year; read this as the current rate, not a
forecast.

## Fundamental drivers

| Driver | Evidence | Caution |
|---|---|---|
| Inventories | Official or exchange stock reports | Released with delays and revised |
| Supply | Production, capacity, outages, producer-group decisions | Announced quotas may differ from actual output |
| Demand | Industrial activity, imports of large consumers | Data quality varies by country |
| Currency | Most commodities priced in US dollars | Dollar moves alone change prices |
| Weather and seasonality | Harvest cycles, heating and driving seasons | Seasonal patterns shift |
| Positioning | Exchange or regulator positioning reports | Published with a lag; crowding is a judgement |

## Common mistakes

- Comparing a futures index return with the spot price change.
- Mixing benchmarks of different grades or locations.
- Treating a seasonal average as a reliable forecast.
