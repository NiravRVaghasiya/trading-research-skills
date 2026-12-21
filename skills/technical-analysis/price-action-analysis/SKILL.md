---
name: price-action-analysis
description: Describes recent price action from bars alone - bar ranges and bodies, close location within the range, wicks, gaps, inside and outside bars, range expansion and contraction, and sequences such as consecutive closes - in objective, measurable terms scaled by volatility, and states what is observation versus interpretation. Use when a user asks what price has been doing, about candlesticks, wicks, gaps, inside or outside bars, or wants a factual description of the latest bars. Not for indicator readings (technical-indicator-analysis), swing structure (market-structure-analysis) or named-pattern trading rules (strategy-research).
license: MIT
metadata:
  version: "0.2.1"
---

# Price Action Analysis

Produces a **price action description**: what the recent bars did, in
measured terms (range in ATR, close location, gap size), with
interpretation kept separate. Candlestick names and pattern labels are
convenient shorthand, but they hide definitions that differ between
sources; this skill uses measurable bar features instead and adds names
only with their definition.

**Never broken:** observations and interpretations are kept apart; a bar
pattern is not a forecast.

## When to use

- "What has price been doing?", "Describe the last few days."
- Questions about candles, wicks, gaps, inside/outside bars.

## When not to use

- Swing structure → `market-structure-analysis`.
- Indicator readings → `technical-indicator-analysis` and family skills.
- Testing a pattern's edge → strategy-research and backtesting skills.

## Inputs

### Required

| Input | If missing |
|---|---|
| OHLC bars (at least the last 20 for context) | Stop and ask |

### Optional

| Input | What it improves |
|---|---|
| Volume | Participation context |
| Event dates | Explains gaps |

### Data requirements and alternatives

- Bar features are simple arithmetic; they can be computed by hand for a
  few bars and in code or a spreadsheet for many.
- ATR(14) is needed for scaling; if it cannot be computed, use the
  average of the last 14 high–low ranges and say so.
- **No file access:** the user pastes open, high, low and close bars; state
  how many bars were supplied and which readings that rules out.
- **No browsing:** not needed; the skill reads only the supplied bars. Never
  quote a current price or indicator value from memory.

## Workflow

1. **Compute bar features** for recent bars (Methods): range in ATR, body
   share, close location, upper and lower wicks, gap from prior close in
   ATR, inside/outside status.
2. **Describe sequences:** consecutive higher closes, narrowing or widening
   ranges, closes repeatedly near highs or lows.
3. **Flag unusual bars:** range ≥ 2 × ATR, gap ≥ 1 × ATR, close in the
   extreme 10% of the range.
4. **Name patterns only with definitions**, e.g. "inside bar (high below
   previous high and low above previous low)".
5. **Separate interpretation** (e.g. "closes near the lows on wide ranges are
   often read as selling pressure") and label it as interpretation.
6. **Report** (Output).

**Stop and ask the user when:** fewer than 15 bars precede those described, so
ATR(14) cannot be computed; open prices are missing, so bodies and gaps cannot
be measured; or the user names a pattern whose definition they have not given
and the reading depends on it.

## Methods and decision criteria

```text
Range        = H − L                      Range in ATR = Range / ATR(14, previous bar)
Body         = |C − O|                    Body share   = Body / Range
Close location (CLV) = (C − L) / (H − L)  (0 = at low, 1 = at high)
Upper wick   = H − max(O, C)              Lower wick   = min(O, C) − L
Gap          = O(t) − C(t−1)              Gap in ATR   = Gap / ATR(14, previous bar)
Inside bar:  H(t) < H(t−1) and L(t) > L(t−1)
Outside bar: H(t) > H(t−1) and L(t) < L(t−1)
```

Use the ATR from the previous completed bar so the current bar does not
scale itself.

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- Observations *Derived* from named bars; interpretations labelled as such.
- Pattern names always with their definition.
- Note when the last bar is incomplete; its features will change.
- Do not cite pattern success rates unless they come from a test the user
  ran or a cited source.

## Output

1. **Summary** (two or three sentences): what price did, measured.
2. **Bar table:** date, range in ATR, body share, close location, gap in
   ATR, inside/outside.
3. **Notable bars and sequences.**
4. **Interpretation** (clearly separated) and **limitations**.

## Limitations and failure conditions

- Bars hide the order of events inside them (whether the high or low came
  first).
- Daily bar features vary with session definition (extended hours).
- Patterns without tested evidence are descriptions only.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `market-structure-analysis`, `volatility-analysis`,
  `volume-analysis`, `support-resistance-research`
