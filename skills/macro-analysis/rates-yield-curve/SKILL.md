---
name: rates-yield-curve
description: Analyses interest rates and government yield curves - level, slope (for example 10-year minus 2-year and 10-year minus 3-month), curvature, inversions, real yields and breakeven inflation, forward rates, and the decomposition of yield changes into bull or bear steepening and flattening - and reads them with stated caveats about term premiums and recession signals. Use when a user asks "what is the yield curve saying?", "is the curve inverted?", "why did long yields rise?", "what inflation is priced in?" or needs rates context for equities, credit or currencies. Not for the policy rate decision itself (central-bank-policy), corporate credit spreads (credit-liquidity-conditions) or bond portfolio management.
license: MIT
metadata:
  version: "0.1.1"
---

# Interest-Rate and Yield-Curve Analysis

Produces a **curve reading**: level, slope and shape of the government curve,
how it moved, what part of the move is real yields and what part is
inflation compensation, and what that may and may not imply. The curve mixes
expectations of future policy with a term premium that cannot be observed
directly, so every reading carries that caveat.

**Never broken:** an inverted curve is reported as a historical warning sign
with a small sample and variable lead times, never as a dated recession
forecast.

## When to use

- Describing the current curve or a change over a period.
- Explaining a sharp move in long-term yields.
- Reading inflation compensation from inflation-linked bonds.
- Supplying rates context for another analysis.

## When not to use

- Next policy decision → `central-bank-policy`.
- Corporate spreads and funding stress → `credit-liquidity-conditions`.
- Pricing individual bonds or managing duration in a portfolio → outside
  this skill; state that.

## Inputs

### Required

| Input | If missing |
|---|---|
| Government yields at several maturities, with date and time | Stop and ask |
| Country and yield convention (par, zero-coupon, on-the-run) | Ask; else *Unknown* and avoid mixing sources |

### Optional

| Input | What it improves |
|---|---|
| Yields on an earlier date | Decomposition of the move |
| Inflation-linked yields | Real yields and breakevens |
| Policy rate and implied path | Expectations versus term premium |
| Published term-premium model estimates, named and dated | Rough split of long yields |

### Data requirements and alternatives

- At least the 3-month, 2-year, 10-year and, if available, 30-year points.
- **No browsing:** works from supplied yields; official treasury and
  central-bank sites publish curves and are optional sources.
- **No code:** all measures are subtraction; a short history is manageable by
  hand.
- **Mixed sources:** do not subtract yields from different providers or
  conventions without saying so.
- **No file access:** the user pastes yields by maturity with their date and
  source.

## Workflow

1. **Record the curve:** date, time, source, maturities, convention.
2. **Measure level, slope and curvature** (Methods; formulas in
   `references/curve-measures.md`).
3. **Classify the move** between two dates: bull or bear, steepening or
   flattening.
4. **Split nominal into real and breakeven** if inflation-linked yields exist.
5. **Relate the front end to policy:** is the 2-year above or below the policy
   rate? That shows whether cuts or hikes are priced.
6. **Read the long end** with the term-premium caveat; cite any model
   estimate by name and date, labelled *Estimated*.
7. **Put it in history** if a history is supplied: percentile of slope and
   level over a stated window, labelled with the window.
8. **State implications and limits** for other assets.

**Stop and ask the user when:** yields come from different conventions or
dates, or the user asks for a recession date from the curve.

## Methods and decision criteria

```text
Slope (2s10s)   = y10 − y2           (basis points)
Slope (3m10y)   = y10 − y3m
Curvature       = 2 × y5 − y2 − y10   (butterfly; positive = humped)
Breakeven       = nominal yield − inflation-linked (real) yield, same maturity
Forward rate between t1 and t2 (annual compounding):
  f = [(1 + y2)^t2 ÷ (1 + y1)^t1]^(1/(t2 − t1)) − 1
```

| Move (between two dates) | Name |
|---|---|
| Yields fall, short end falls more | Bull steepening |
| Yields fall, long end falls more | Bull flattening |
| Yields rise, short end rises more | Bear flattening |
| Yields rise, long end rises more | Bear steepening |

| Reading | Default rule | User can change? |
|---|---|---|
| Inverted | Slope below zero on the chosen measure, at closing values | Yes (measure) |
| Persistent inversion | Inverted on most days for at least one month | Yes |
| Front end prices cuts | 2-year yield clearly below the policy rate (for example more than 25 basis points) | Yes |

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- Always state which slope measure is used; 2s10s and 3m10y can disagree.
- Breakevens include inflation-risk and liquidity premiums; they are not a
  pure inflation forecast.
- Term-premium figures are model outputs; different models disagree.
- Historical comparisons over decades cross different policy regimes; say so.
- No recession date, probability or market call is given as fact.

## Output

1. **Summary:** level, shape and the main change, in two sentences.
2. **Curve table:** maturities, yields, date, source.
3. **Measures:** slopes, curvature, real yields, breakevens.
4. **Move decomposition** and its classification.
5. **Front end against policy.**
6. **Historical context** with stated window.
7. **Implications and caveats** (term premium, small sample).

## Limitations and failure conditions

- The curve's record as a recession signal rests on a handful of episodes
  in a few countries, with lead times that varied widely.
- Central-bank bond buying and regulation can distort the long end.
- Yields of different countries are not directly comparable without
  adjusting for currency hedging costs.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `central-bank-policy`, `credit-liquidity-conditions`,
  `business-cycle-analysis`, `cross-asset-analysis`
