---
name: volatility-analysis
description: Describes how much an instrument is moving and whether that is unusual, using price-range indicators - Average True Range, Bollinger Bands (%B, bandwidth, squeezes), Keltner and Donchian channels - alongside return-based realized volatility, with percentiles against the instrument's own history and regime labels (contracting, normal, expanding). Use when a user asks how volatile something is, about ATR, Bollinger Bands, squeezes, channels, typical daily range, or wants a volatility input for stop distances or position sizing. Not for statistical volatility estimation in depth (volatility-estimation), risk limits (risk-limits) or channel-breakout trading rules (strategy-research).
license: MIT
metadata:
  version: "0.2.1"
---

# Volatility Analysis

Produces a **volatility profile**: the size of typical moves in price and
percentage terms, whether volatility is low, normal or high against the
instrument's own history, and whether it is expanding or contracting.
Volatility matters for nearly every other decision: how far is "far", how
wide a stop should be, how large a position can be, and how reliable other
indicators are.

**Never broken:** a volatility reading is not a forecast of direction, and
a "squeeze" is not a prediction of a breakout.

## When to use

- "How volatile is X?", "What's the typical daily range?"
- Questions about ATR, Bollinger Bands, squeezes, Keltner or Donchian
  channels.
- Supplying a volatility measure to sizing, stop or risk work.

## When not to use

- Annualized return volatility, EWMA, range-based estimators in depth →
  `volatility-estimation`.
- Setting limits or stops → `risk-limits`, `position-sizing` (they can use
  this skill's output).
- Breakout rules → strategy-research skills.

## Inputs

### Required

| Input | If missing |
|---|---|
| OHLC bars, split-adjusted | Closes alone allow Bollinger and realized volatility only |
| Timeframe | Use the data's frequency |

### Optional

| Input | What it improves |
|---|---|
| Longer history (2+ years) | Meaningful percentiles |
| Known events (earnings dates) | Explains spikes |

### Data requirements and alternatives

- **Code or spreadsheet:** compute there. Spreadsheet true range (H in C,
  L in D, C in E, row 3): `=MAX(C3-D3,ABS(C3-E2),ABS(D3-E2))`.
- **Neither:** true ranges and a short average can be computed by hand for
  a few bars; percentiles over long history cannot: say so.
- **No file access:** the user pastes open, high, low and close bars; state
  how many bars were supplied and which readings that rules out.
- **No browsing:** not needed; the skill reads only the supplied bars. Never
  quote a current price or indicator value from memory.

## Workflow

1. **Check inputs:** split-adjusted OHLC (an unadjusted split creates a
   false giant true range), gaps, last bar completeness.
2. **ATR** (`references/atr.md`): ATR(14) in price units and as % of close.
3. **Bollinger Bands** (`references/bollinger-bands.md`): (20, 2); record
   %B and bandwidth.
4. **Realized volatility** of returns over 20 bars, annualized with the
   stated periods per year (formula in `references/atr.md`, "Related
   measure"). For depth use `volatility-estimation`.
5. **Channels** if relevant (`references/keltner-donchian.md`).
6. **Context:** percentile of ATR % and bandwidth over a trailing window
   (e.g. 1–2 years); direction of change over the last 10–20 bars.
7. **Classify** regime: contracting / normal / expanding, and low / normal /
   high level (Methods).
8. **Report** (Output). If the user needs a stop or sizing input, give ATR
   in price units and % with its specification.

**Stop and ask the user when:** prices are unadjusted across a split; the
periods per year for annualization are unclear; or there are fewer than about
250 bars for the percentile context in step 6.

## Methods and decision criteria

| Label | Rule (defaults, changeable) |
|---|---|
| Low level | Current ATR % below the 20th percentile of its trailing 1–2 years |
| High level | Above the 80th percentile |
| Contracting | ATR % or bandwidth falling over the last 10–20 bars |
| Expanding | Rising over the last 10–20 bars |
| Squeeze (descriptive) | Bandwidth at a multi-month low; or Bollinger Bands inside Keltner Channels |

Volatility clusters: high-volatility periods tend to be followed by high
volatility, and low by low, but transitions are abrupt and not predictable
from these indicators alone.

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- Specification with every value.
- Use % measures (ATR % of price, bandwidth) when comparing across time or
  instruments.
- Annualization assumes independent returns; say so.
- Note event-driven spikes separately from the background level.

## Output

1. **Volatility profile:** level (low/normal/high), direction
   (contracting/normal/expanding), timeframe, data end.
2. **Indicator table:** ATR (price and %), Bollinger %B and bandwidth,
   realized volatility (annualized, with convention), percentiles.
3. **Context:** recent events, gaps, clustering.
4. **For downstream use** (if requested): ATR value and specification.
5. **Limitations.**

## Limitations and failure conditions

- All measures look backward; volatility can jump without warning.
- Gaps are partly captured by ATR (through true range) but not by
  intrabar-only ranges.
- Short histories make percentiles unreliable.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `volatility-estimation`, `technical-indicator-analysis`,
  `trend-analysis`, `market-calendar-sessions`
- Worked example: `examples/technical-analysis/rsi-atr-donchian-synthetic.md`
