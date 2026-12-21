---
name: market-structure-analysis
description: Identifies swing highs and lows with an objective, stated rule (fractal/pivot or percentage/ATR zigzag), dates each swing at the bar it was confirmed, and classifies structure - higher highs and higher lows, lower highs and lower lows, ranges, and breaks of structure - without hindsight. Use when a user asks about market structure, swing points, higher highs/lower lows, trend change by structure, ranges, or needs swing points for divergence, support and resistance or trend work. Not for indicator-based trend strength (trend-analysis), candlestick patterns (price-action-analysis) or chart-pattern trading rules (strategy-research).
license: MIT
metadata:
  version: "0.2.1"
---

# Market Structure Analysis

Produces a **swing table** and a **structure classification** built from an
explicit, repeatable swing rule. Swing points are the raw material for
trend structure, divergences and support/resistance, and they are where
hindsight creeps in most easily: a "swing high" is only known after price
has fallen away from it.

**Never broken:** every swing has a rule, a peak date and a confirmation
date; no structure is described using swings that were not yet confirmed.

## When to use

- Market structure, swing highs/lows, higher highs/lower lows, ranges.
- "Has the trend changed?" judged by structure.
- Supplying swing points to `momentum-analysis` (divergences),
  `support-resistance-research` or `trend-analysis`.

## When not to use

- Moving-average or ADX trend reading → `trend-analysis`.
- Single-bar or few-bar patterns → `price-action-analysis`.
- Named chart patterns as trade setups → strategy-research skills.

## Inputs

### Required

| Input | If missing |
|---|---|
| High, low, close bars | Stop and ask |
| Timeframe | Use the data's frequency |

### Optional

| Input | What it improves |
|---|---|
| Preferred swing rule or sensitivity | Matches the user's view |
| ATR series | ATR-based zigzag thresholds |

### Data requirements and alternatives

- **Code or spreadsheet:** apply the rule mechanically to all bars.
- **Neither:** apply it by hand to a short window (e.g. the last 40–60 bars)
  and show the swings found; say that earlier history was not analysed.
- **No file access:** the user pastes open, high, low and close bars; state
  how many bars were supplied and which readings that rules out.
- **No browsing:** not needed; the skill reads only the supplied bars. Never
  quote a current price or indicator value from memory.

## Workflow

1. **Choose and state the swing rule** (`references/swing-detection.md`):
   a k-bar pivot (default k = 3 on each side) or a zigzag with a reversal
   threshold (default 2 × ATR(14) or a fixed %).
2. **Find swings**, recording for each: type (high/low), price, peak bar,
   confirmation bar.
3. **Classify** the latest confirmed swings: compare each swing high with
   the previous swing high, and each swing low with the previous swing low.
4. **Label structure** (Methods) and note any **break of structure**: a
   close beyond the most recent confirmed swing low in an up-structure, or
   swing high in a down-structure.
5. **Note sensitivity:** would a different k or threshold change the label?
6. **Report** (Output).

**Stop and ask the user when:** the label changes under a nearby swing setting
(step 5) and the user's decision depends on it; or the data hold fewer than
two confirmed swings of each type.

## Methods and decision criteria

| Last two swing highs | Last two swing lows | Structure |
|---|---|---|
| Higher | Higher | Up-structure (HH, HL) |
| Lower | Lower | Down-structure (LH, LL) |
| Higher | Lower | Expanding / unclear |
| Lower | Higher | Contracting / range |
| Within a small tolerance (e.g. 0.5 × ATR) | Within tolerance | Range |

A break of structure is an observation that the pattern changed, not a
forecast of what follows.

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- The confirmation bar, not the peak bar, is when the swing became known.
- Report the rule and parameters; structure labels are rule-dependent.
- Equal highs/lows within the tolerance are "equal", not higher or lower.
- Any manual swing reading is marked as such.

## Output

1. **Structure label** with timeframe and data end.
2. **Swing table:** type, price, peak date, confirmation date, vs previous
   swing (higher/lower/equal).
3. **Breaks of structure** in the period, with dates.
4. **Sensitivity** to the swing rule.
5. **Limitations.**

## Limitations and failure conditions

- In choppy markets swing rules produce many small, contradictory swings.
- The most recent swing is always unconfirmed; the current structure may
  already be changing.
- Structure on one timeframe can conflict with another
  (`multi-timeframe-analysis`).

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `trend-analysis`, `support-resistance-research`,
  `momentum-analysis`, `price-action-analysis`
