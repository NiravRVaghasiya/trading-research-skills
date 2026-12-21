---
name: credit-liquidity-conditions
description: Assesses credit conditions and financial liquidity - corporate bond spreads (investment grade and high yield), default and downgrade trends, bank lending standards surveys, loan and credit growth, funding-market stress indicators, central-bank balance sheets and bank reserves, and composite financial-conditions indices - and classifies conditions as easing, stable or tightening with the evidence for each. Use when a user asks "are credit conditions tightening?", "is there funding stress?", "what are spreads saying?", "is liquidity drying up?" or needs financial-conditions context for a market view. Not for a single company's credit risk (leverage-liquidity-analysis), the government curve (rates-yield-curve) or the trading liquidity of one security (slippage-spread-modelling).
license: MIT
metadata:
  version: "0.1.1"
---

# Credit and Liquidity Conditions

Produces a **conditions dashboard**: what credit spreads, lending, funding
markets and system liquidity show, whether conditions are easing or
tightening, and how far the evidence agrees. Credit often reacts to stress
before or alongside equities, and tight lending later slows the economy, so
the dashboard tracks both price signals and slower quantity signals.

**Never broken:** "liquidity" is always defined before it is measured. Market
liquidity (ease of trading), funding liquidity (ease of borrowing) and
central-bank or system liquidity (reserves, balance sheets) are different
things and are reported separately.

## When to use

- "Are financial conditions tight?"
- After a sharp move in spreads or a funding event.
- Context for equity, rates or business-cycle analysis.

## When not to use

- One issuer's balance sheet → `leverage-liquidity-analysis`.
- Government yields and inflation compensation → `rates-yield-curve`.
- Bid-ask cost of trading one instrument → `slippage-spread-modelling`.

## Inputs

### Required

| Input | If missing |
|---|---|
| At least one dated credit or funding series (spreads, lending survey, funding spread) | Stop and ask |
| Region and market (for example US high yield, euro investment grade) | Ask |

### Optional

| Input | What it improves |
|---|---|
| Spread history (3+ years) | Percentile context |
| Default and rating-change data | Realised credit stress |
| Bank lending survey results, dated | Lending standards and demand |
| Central-bank balance sheet and reserves | System liquidity |
| A published financial-conditions index, named and dated | Composite cross-check |

### Data requirements and alternatives

- **No browsing:** works from supplied series. Central banks and statistics
  agencies publish lending surveys, balance sheets and some indices; these
  are optional sources.
- **No code:** percentiles and changes for a few series can be done by hand
  or in a spreadsheet (`=PERCENTRANK.INC`).
- **Only one series:** give a reading for that series and say the
  dashboard is incomplete.
- **No file access:** the user pastes each series as a dated table.

## Workflow

1. **Define the scope:** region, markets, and which kind of liquidity.
2. **Record each series** with source, date, units and definition
   (option-adjusted spread, yield spread, index name).
3. **Place each signal** against its own history and recent change
   (`references/conditions-indicators.md`).
4. **Separate price from quantity:** spreads and funding rates move daily;
   lending, defaults and credit growth move over quarters.
5. **Classify** each signal as easing, stable or tightening (Methods).
6. **Check agreement** across signals; where they disagree, say which is
   more timely and which more reliable.
7. **Relate to the cycle and policy:** tightening credit with falling
   growth differs from tightening caused by higher policy rates alone.
8. **Report** with evidence and what to watch.

**Stop and ask the user when:** series come from different index providers
or definitions and the user wants them combined, or dates are missing.

## Methods and decision criteria

| Signal | Tightening when (default) | User can change? |
|---|---|---|
| Credit spread | Above its 3-year median **and** up more than 1 s.d. of 3-month changes over 3 months | Yes |
| Lending standards survey | Net share of banks tightening above zero and rising | Yes |
| Funding spread (short-term unsecured over risk-free) | Above its 1-year 90th percentile | Yes |
| Credit growth | Real growth falling for two quarters | Yes |
| Default rate | Rising trailing-12-month rate | Yes |
| Composite index | As defined by its publisher | No |

Overall: **tightening** if most timely signals tighten; **mixed** if price
and quantity signals disagree; **easing** if most ease. Always show the
count.

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- Spread indices change membership as bonds are downgraded or mature; a
  change in index composition can move the spread.
- Survey and default data arrive months after the period; label the lag.
- Percentiles use only history up to the reading date for any backtest.
- Composite indices are models; name the publisher and version.
- No forecast of a crisis or default wave is stated as fact.

## Output

1. **Summary:** easing, stable, tightening or mixed, with the count of
   signals behind it.
2. **Dashboard:** signal, latest, date, percentile, 3-month change, reading.
3. **Liquidity by type:** market, funding, system.
4. **Agreement and conflicts** between signals.
5. **Link to cycle and policy.**
6. **What to watch; limitations.**

## Limitations and failure conditions

- Spread levels are not comparable across eras when index quality mix
  changes.
- Central-bank support can compress spreads while underlying credit risk
  rises.
- Funding stress can appear and disappear within days; slower series miss
  it.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `rates-yield-curve`, `central-bank-policy`,
  `business-cycle-analysis`, `leverage-liquidity-analysis`
