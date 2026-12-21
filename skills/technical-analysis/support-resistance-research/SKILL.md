---
name: support-resistance-research
description: Identifies candidate support and resistance levels and zones with stated, repeatable methods - confirmed swing points, clusters of prior highs and lows, high-volume price areas, prior period highs/lows/closes, round numbers and moving averages - sizes them as zones using volatility, records how often and how recently price reacted, and treats every level as a hypothesis to test rather than a fact. Use when a user asks about support, resistance, key levels, where buyers or sellers might be, or zones for stops and targets. Not for trend classification (trend-analysis), breakout trading rules (strategy-research) or volume profile from tick data the user cannot supply.
license: MIT
metadata:
  version: "0.2.1"
---

# Support and Resistance Research

Produces a **level map**: candidate support and resistance zones with the
method that produced each, how many times price reacted there, how
recently, and how far each is from the current price in ATR. Levels drawn
by eye after the fact always look convincing; this skill uses explicit
methods and records the evidence so the levels can be checked.

**Never broken:** a level is a zone with evidence, not a price where
reversal is expected. Levels are never drawn using data that was not
available at the date being discussed.

## When to use

- "Where is support/resistance?", "What are the key levels?"
- Context for stops, targets or scenario analysis.

## When not to use

- Trend direction → `trend-analysis`.
- Testing whether levels "work" statistically → strategy-research and
  backtesting skills (this skill can supply the level definition).

## Inputs

### Required

| Input | If missing |
|---|---|
| OHLC bars, split-adjusted | Stop and ask |
| Timeframe and lookback | Default: daily bars, last 12 months |

### Optional

| Input | What it improves |
|---|---|
| Volume | Volume-at-price areas |
| Swing table from `market-structure-analysis` | Consistent swing points |
| Levels the user already watches | Can be checked with the same evidence |

### Data requirements and alternatives

- **Code or spreadsheet:** compute swings, clusters and touch counts.
- **Neither:** list the most recent confirmed swing highs/lows and prior
  period highs/lows by hand from the data, and state that clustering and
  touch counts over the full lookback were not computed.
- **No file access:** the user pastes open, high, low and close bars (volume
  too for high-volume areas); state how many bars were supplied and which
  readings that rules out.
- **No browsing:** not needed; the skill reads only the supplied bars. Never
  quote a current price or indicator value from memory.

## Workflow

1. **Collect candidate levels** with `references/level-methods.md`:
   confirmed swing highs/lows; prior period (day/week/month) highs, lows
   and closes; high-volume price areas if volume exists; round numbers;
   widely watched MAs (labelled dynamic).
2. **Turn levels into zones:** width = a fraction of ATR (default
   ± 0.25 × ATR(14)); merge candidates whose zones overlap.
3. **Score evidence, not strength:** for each zone count touches (bars whose
   range entered the zone) and reactions (price moved at least 1 × ATR away
   in the opposite direction within a set number of bars), with the date
   of the last reaction.
4. **Classify** zones below price as candidate support and above as
   candidate resistance; note zones that flipped role (former resistance now
   below price).
5. **Distance:** current price to each zone in ATR and %.
6. **Report** the nearest two or three zones on each side (Output).

**Stop and ask the user when:** there are fewer than about 100 bars, so few
confirmed swings exist; prices are unadjusted across a split; or the user
wants levels described as places where price will turn (they are areas of past
reactions only).

## Methods and decision criteria

| Field | Rule (defaults, changeable) |
|---|---|
| Zone width | ± 0.25 × ATR(14) around the level |
| Touch | Bar's high–low range overlaps the zone |
| Reaction | Price moves ≥ 1 × ATR(14) away from the zone, in the opposite direction to the approach, within 10 bars |
| Recency | Date of last reaction; older than the lookback = stale |

More touches do not mean a stronger level: repeated tests can also mean
orders there are being absorbed. Report counts; do not rank by them alone.

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- Every zone lists its method and evidence.
- Swings used must be confirmed at the date discussed.
- Round numbers and MAs are included only when stated as such; they are
  conventions others may watch, not evidence of orders.
- Avoid drawing so many levels that some will always be "near" price;
  report only the nearest few on each side.

## Output

1. **Level map** (table): zone (low–high), side (support/resistance),
   methods, touches, reactions, last reaction date, distance (ATR, %).
2. **Notes:** role flips, stale zones, round numbers.
3. **Specification:** lookback, timeframe, ATR, zone and reaction rules.
4. **Limitations.**

## Limitations and failure conditions

- Levels are subjective even with rules; another method gives other levels.
- Gaps can jump through zones without any touch.
- Past reactions do not imply future reactions.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `market-structure-analysis`, `volatility-analysis`,
  `volume-analysis`, `trend-analysis`
