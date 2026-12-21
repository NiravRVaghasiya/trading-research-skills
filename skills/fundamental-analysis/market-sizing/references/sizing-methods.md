# Market sizing methods

| Field | Value |
|---|---|
| Scope | Bottom-up and top-down formulas, TAM/SAM/SOM, triangulation, growth split, sensitivity, implied share; a worked synthetic example |
| Used by | `market-sizing` |
| Version | 0.1.0 |
| Last reviewed | 2026-12-21 |

## Formulas

```text
Bottom-up:   Market = customers × adoption × units per customer × price per unit
Top-down:    Market = measured total × share belonging to this market
TAM:         Market with adoption = 100% at today's prices
SAM:         Market × Π (restriction factors: regions, segments, channels served)
SOM:         SAM × obtainable share                      (always an Assumption)

Agreement ratio = larger estimate ÷ smaller estimate     (investigate above 2.0)

CAGR over h years = (Market(h) / Market(0))^(1/h) − 1
Growth split:   (1 + g_market) = (1 + g_volume) × (1 + g_price)
Implied share = company revenue(t) ÷ SAM(t)              same year, same definition
```

Spreadsheet: bottom-up `=B2*B3*B4*B5`; CAGR `=(B10/B9)^(1/5)-1`.

## Worked example (*Synthetic*)

Market: annual subscription spending on point-of-sale software by independent
restaurants in a made-up country, base year, local currency, nominal, at the
price restaurants pay. Every input below is invented.

**Bottom-up**

| Input | Value |
|---|---|
| Independent restaurants | 40,000 |
| Share using such software (adoption) | 60% |
| Average annual spend per user | 1,100 |
| Current market | 40,000 × 0.60 × 1,100 = **26.4 million** |
| TAM (adoption 100%) | 40,000 × 1,100 = 44.0 million |

**Top-down**

| Input | Value |
|---|---|
| Independent restaurant revenue | 12.0 billion |
| Technology spending as share of revenue | 0.4% |
| Point-of-sale share of technology spending | 50% |
| Current market | 12.0 bn × 0.004 × 0.50 = **24.0 million** |

Agreement ratio 26.4 ÷ 24.0 = 1.10: well within 2.0. Report the current market
as **24-26 million**.

**SAM and SOM.** The company sells in two regions holding 55% of restaurants:
SAM = 26.4 × 0.55 = 14.5 million. Assuming it could win 10% of SAM: SOM = 1.45
million (*Assumption*).

**Growth over five years.** Restaurant count flat; adoption 60% → 75%; price
+2% a year.

```text
Spend per user in year 5 = 1,100 × 1.02^5 = 1,214.5
Market in year 5 = 40,000 × 0.75 × 1,214.5 = 36.4 million
CAGR = (36.4 / 26.4)^(1/5) − 1 = 6.66%
Volume (adoption): (0.75 / 0.60)^(1/5) − 1 = 4.56%;  price 2.00%
Check: 1.0456 × 1.0200 − 1 = 6.66%
```

**Implied share.** The company forecasts revenue of 6.0 million in year 5. SAM
in year 5 = 36.4 × 0.55 = 20.0 million, so the forecast needs **30%** of SAM:
above the 20% default, so it needs evidence (current share, win rates,
competitors' shares).

**Sensitivity (one input at a time, current market in millions)**

| Input | Low | High | Market low | Market high | Swing |
|---|---|---|---|---|---|
| Average spend | 900 | 1,300 | 21.6 | 31.2 | 9.6 |
| Adoption | 50% | 70% | 22.0 | 30.8 | 8.8 |
| Restaurant count | 36,000 | 44,000 | 23.8 | 29.0 | 5.3 |

All three low together give 16.2 million; all three high, 40.0 million. Spend
and adoption matter most: those are the inputs to source best.

## Common mistakes

- Calling a full-adoption TAM "the market" and comparing it with company
  revenue.
- Back-solving the top-down share from the bottom-up answer, which makes the
  cross-check meaningless.
- Adding a component market to the market of the products that contain it.
- Using a marketplace's gross transaction value as its revenue market.
- Mixing a nominal market growth rate with real GDP growth.
- Quoting a published "market size" without its definition and year.
