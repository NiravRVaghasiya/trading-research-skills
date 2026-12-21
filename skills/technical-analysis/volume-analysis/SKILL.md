---
name: volume-analysis
description: Analyses trading volume and volume-weighted measures - raw and relative volume (including time-of-day adjusted intraday volume), VWAP and anchored VWAP, On-Balance Volume, Money Flow Index and Chaikin Money Flow - to judge participation and whether volume confirms or contradicts price moves. Checks first whether the volume data is meaningful for the instrument (exchange-traded vs fragmented or OTC markets). Use when a user asks about volume, unusual activity, VWAP, OBV, money flow, accumulation or distribution, or whether a breakout or sell-off had volume behind it. Not for liquidity risk (liquidity-risk) or execution cost modelling (backtesting).
license: MIT
metadata:
  version: "0.2.1"
---

# Volume Analysis

Produces a **volume assessment**: whether current activity is normal or
unusual, whether volume confirms recent price moves, and where price sits
relative to volume-weighted average prices. Volume shows participation; it
is also the most often mismeasured field, so the first step is checking
what the volume number actually counts.

**Never broken:** volume readings describe participation; "accumulation"
and "distribution" are descriptions of patterns, not knowledge of who
traded or why.

## When to use

- "Was there volume on that move?", "Is volume unusual today?"
- Questions about VWAP, anchored VWAP, OBV, MFI, money flow.

## When not to use

- Liquidity limits and position size vs volume → `liquidity-risk`.
- Execution costs and slippage → backtesting skills.
- Instruments without meaningful volume (many FX and index series): say
  so and stop, unless the user supplies a proxy and accepts its limits.

## Inputs

### Required

| Input | If missing |
|---|---|
| OHLC and volume bars | Stop and ask |
| What volume counts (shares, contracts, currency value; one venue or consolidated) | Ask; record *Unknown* and limit conclusions |

### Optional

| Input | What it improves |
|---|---|
| Intraday bars | VWAP and time-of-day relative volume |
| Event dates (earnings, index rebalances, option expiries) | Explains spikes |
| Split history | Split-adjusted volume |

### Data requirements and alternatives

- Volume must be split-adjusted when comparing across a split
  (`corporate-action-adjustments`).
- **Code or spreadsheet:** compute there; formulas in the cards.
- **Neither:** relative volume for a few days and simple OBV steps can be
  done by hand; VWAP from intraday bars generally cannot: say so.
- **No file access:** the user pastes open, high, low, close and volume bars;
  state how many bars were supplied and which readings that rules out.
- **No browsing:** not needed; the skill reads only the supplied bars. Never
  quote a current price or indicator value from memory.

## Workflow

1. **Validate the volume field:** unit, venue coverage, zero or missing
   values, split adjustment. For fragmented markets (many crypto venues,
   FX), volume from one venue may not represent the market.
2. **Relative volume** (`references/relative-volume.md`): today vs the
   trailing average of prior sessions; intraday, vs the same time of day.
3. **Price–volume confirmation:** on the largest recent up and down moves,
   was relative volume high or low? Up moves on rising volume and pullbacks
   on falling volume are commonly read as confirmation; the reverse as
   weakness. These are interpretive conventions.
4. **Cumulative flow** (`references/obv-money-flow.md`): OBV trend vs price
   trend; MFI or CMF level. Read OBV by its direction only, never by its
   level.
5. **VWAP** (`references/vwap.md`), for intraday questions or from a
   chosen anchor (e.g. an event date): price above or below, distance in
   % and ATR.
6. **Report** (Output).

**Stop and ask the user when:** the volume field's unit or venue coverage
cannot be determined; volume is not split-adjusted while prices are; or only
one venue's volume is supplied for an instrument that trades on many venues
and the reading is meant for the whole market.

## Methods and decision criteria

| Reading | Default rule (changeable) |
|---|---|
| Unusually high volume | Relative volume ≥ 2 (twice the trailing 20-session average) |
| Unusually low volume | Relative volume ≤ 0.5 |
| OBV confirms an uptrend | OBV making higher confirmed swing highs with price |
| OBV divergence | Price at a new swing high, OBV not (or the mirror) |

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- Specification and volume unit with every value.
- Exclude the current bar from its own comparison average.
- Separate scheduled-event volume (index rebalances, expiries) from
  "unusual" volume.
- Do not infer who traded ("institutions are buying") from volume alone.

## Output

1. **Volume assessment** (one line), timeframe, data end.
2. **Volume validity note:** what the volume counts, venue coverage.
3. **Table:** relative volume, OBV direction, MFI/CMF value, VWAP distance,
   each with specification.
4. **Confirmation analysis** of recent moves.
5. **Limitations.**

## Limitations and failure conditions

- Volume on one venue can differ greatly from total market volume.
- Daily volume includes auctions and block trades that may not reflect
  continuous trading interest.
- Money-flow indicators assume close location within the bar reflects
  buying or selling pressure; that is a modelling assumption.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `technical-indicator-analysis`, `trend-analysis`,
  `corporate-action-adjustments`, `market-calendar-sessions`
