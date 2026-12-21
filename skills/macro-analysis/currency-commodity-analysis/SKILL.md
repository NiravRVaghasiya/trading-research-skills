---
name: currency-commodity-analysis
description: Analyses currency exchange rates and commodity markets - quote conventions, interest-rate differentials and carry, forward points and covered interest parity, real effective exchange rates and valuation, balance-of-payments and policy drivers for currencies; spot versus futures, term structure (contango and backwardation), roll yield, inventories, supply and demand drivers and seasonality for commodities. Use when a user asks "why is the dollar or yen moving?", "what does carry earn?", "is this currency over-valued?", "why is oil in backwardation?" or "what is roll yield?". Not for equity sector analysis, single-company commodity exposure (fundamental-analysis skills) or futures roll adjustment in price data (corporate-action-adjustments notes it briefly).
license: MIT
metadata:
  version: "0.1.1"
---

# Currency and Commodity Analysis

Produces a **driver map** for a currency pair or commodity: the price, how it
is quoted, what moved it, what carry or roll earns or costs, how it looks
against valuation and supply-demand evidence, and which drivers matter next.
Both markets are driven by flows and expectations that shift quickly, so
the map names drivers and evidence rather than predicting a level.

**Never broken:** quote direction and contract details are recorded before
any calculation. A currency "rising" must say against what, and a commodity
price must say which contract or benchmark.

## When to use

- Explaining a move in an exchange rate or commodity.
- Calculating carry, forward points or roll yield.
- Judging valuation (purchasing-power parity, real effective rate).
- Supplying currency or commodity context for another analysis.

## When not to use

- Policy rate decisions → `central-bank-policy`.
- How a company's earnings depend on a commodity → fundamental-analysis
  skills, with this skill for the commodity itself.
- Joining futures contracts into a continuous series for a backtest → note
  in `corporate-action-adjustments`; treat it as a data-preparation task.

## Inputs

### Required

| Input | If missing |
|---|---|
| The pair or commodity and its quote convention or contract | Ask |
| Prices with dates (spot; futures or forwards if relevant) | Stop and ask |

### Optional

| Input | What it improves |
|---|---|
| Interest rates in both currencies, same tenor | Carry and covered interest parity check |
| Price indices for both countries | Real exchange rate, purchasing-power parity |
| Futures curve (several expiries) | Term structure, roll yield |
| Inventory, production or positioning data, dated | Supply-demand evidence |

### Data requirements and alternatives

- **No browsing:** works from supplied prices; official statistics, central
  banks and exchanges publish rates and contract specifications (optional).
- **No code:** carry, forward points and roll yield are short calculations.
- **No futures curve:** describe spot only; term structure is *Unavailable*.
- **No file access:** the user pastes spot and forward or futures prices with
  their dates.

## Workflow

1. **Record conventions:** base/quote currency (EURUSD 1.10 = 1.10 US
   dollars per euro), or commodity benchmark, contract, unit and currency.
2. **Describe the move:** change over stated windows, against its own
   volatility (`volatility-estimation` if needed).
3. **Currencies:** rate differential, carry and forward check, valuation,
   balance-of-payments and policy drivers (`references/fx-drivers.md`).
4. **Commodities:** term structure, roll yield, inventories, supply and
   demand, seasonality (`references/commodity-drivers.md`).
5. **Check the common factor:** is the move one currency against all others
   (for example a broad dollar move) or specific to the pair? Is a commodity
   move shared by the whole complex?
6. **Rank drivers** by evidence, separating reported facts (data,
   announcements) from interpretation.
7. **List what would change the view** and the scheduled events.

**Stop and ask the user when:** the quote direction is unclear, futures
contracts of different expiries are mixed, or the user wants a price
target.

## Methods and decision criteria

```text
Covered interest parity:  F = S × (1 + i_quote × d/basis) ÷ (1 + i_base × d/basis)
Forward points            = (F − S) × pip multiplier
Carry (long base, unhedged, per year) ≈ i_base − i_quote   (earned only if spot is unchanged)
Real exchange rate        = S × P_base ÷ P_quote
Futures roll yield (annualised, near to next) ≈ (F_near − F_next) ÷ F_next × (365 ÷ days between expiries)
```

| Finding | Reading (default) |
|---|---|
| Futures curve upward sloping (contango) | Holding long futures loses roll yield if the curve stays put |
| Curve downward sloping (backwardation) | Often tight current supply; long futures earn roll yield if the curve stays put |
| Large deviation from covered parity | Funding stress or data error; check before interpreting |
| Real rate far from long-run average | Possible valuation gap; slow to correct, weak timing signal |

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- Carry is an expected return only if exchange rates stay put; carry trades
  have suffered sudden large losses.
- Purchasing-power parity and real-rate gaps can persist for years.
- Use point-in-time macro data for any historical study.
- A continuous futures series must state its roll method; returns from it
  differ from the spot price change.

## Output

1. **Summary:** the move and its main drivers.
2. **Conventions:** quote direction, contract, units, currency.
3. **Move table:** windows and size against volatility.
4. **Currency section:** differentials, carry, forward check, valuation,
   flows and policy; or **Commodity section:** curve, roll yield,
   inventories, supply and demand.
5. **Common-factor check.**
6. **Drivers ranked** with evidence type.
7. **Catalysts and limitations.**

## Limitations and failure conditions

- Exchange rates are hard to forecast over short horizons; valuation
  models have weak timing.
- Commodity data (inventories, production) is often revised and released
  with delays.
- Government intervention, sanctions and export controls can override
  every other driver.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `central-bank-policy`, `rates-yield-curve`, `cross-asset-analysis`,
  `volatility-estimation`
