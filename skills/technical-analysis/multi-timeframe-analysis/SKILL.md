---
name: multi-timeframe-analysis
description: Combines technical readings from two or three timeframes (for example weekly, daily and hourly) into one view - higher timeframe for context, middle for the main assessment, lower for timing detail - with correct alignment so that each timeframe uses only bars completed at the decision time, explicit handling of conflicts between timeframes, and no double counting. Use when a user asks for a multi-timeframe view, whether the daily trend agrees with the weekly, or how to combine signals across timeframes. Not for building higher-timeframe bars (multi-timeframe-data, which this skill relies on) or for single-timeframe indicator work.
license: MIT
metadata:
  version: "0.3.0"
---

# Multi-Timeframe Analysis

Produces a **timeframe stack**: one row per timeframe with its trend,
momentum and volatility reading, how they agree or conflict, and what that
means for the question asked. Looking at several timeframes adds context;
it also adds two hazards: using a higher-timeframe bar before it has closed,
and treating the same information seen on three timeframes as three
independent confirmations.

**Never broken:** a higher-timeframe reading is used only if its bar had
closed at the time being analysed; conflicts are reported, not hidden.

## When to use

- "Give me a weekly/daily/hourly view."
- "Does the daily trend agree with the weekly?"
- Designing or reviewing an analysis that combines timeframes.

## When not to use

- Building weekly or monthly bars from daily (or daily from intraday) →
  `multi-timeframe-data` first.
- One timeframe only → the family skills directly.

## Inputs

### Required

| Input | If missing |
|---|---|
| Bars for the lowest timeframe needed (higher ones can be built) | Stop and ask |
| Timeframes to combine | Default: one step up and one step down from the user's main timeframe, with a ratio of about 4–6× between steps |
| Decision time (now, or a historical date) | Use the data end |

### Optional

| Input | What it improves |
|---|---|
| Timestamp and session specification | Correct bar completion times |

### Data requirements and alternatives

- Enough history on the highest timeframe for its indicators (e.g. 200
  weekly bars for a 200-week MA is about 4 years).
- **No code execution:** compute by hand only what is feasible (a short
  moving average, the latest confirmed swing highs and lows); say which
  timeframe readings could not be computed.
- **No file access:** the user pastes bars for each timeframe, or the lowest
  timeframe to aggregate; state how many bars were supplied and which readings
  that rules out.
- **No browsing:** not needed; the skill reads only the supplied bars. Never
  quote a current price or indicator value from memory.

## Workflow

1. **Assign roles:** higher = context, middle = main assessment, lower =
   detail. State them.
2. **Build or check bars** for each timeframe (`multi-timeframe-data`),
   noting the last completed bar on each at the decision time.
3. **Read each timeframe** with the same skills and parameters scaled to it
   (`trend-analysis`, `momentum-analysis`, `volatility-analysis`), using
   only completed bars. Mark an incomplete current bar as provisional.
   If those skills are not installed, use simplified readings and say so:
   trend = close against its 20-bar and 50-bar simple moving averages and
   their 10-bar slopes; momentum = 14-bar rate of change; volatility = the
   average of the last 14 high-low ranges as % of close.
4. **Build the stack** and classify the relationship:
   - **Aligned:** same trend direction on all.
   - **Pullback:** higher and middle agree, lower opposes.
   - **Conflict:** higher and middle disagree.
5. **Avoid double counting:** a weekly uptrend and a daily uptrend are
   largely the same price history; report agreement as consistency, not as
   independent evidence.
6. **Report** (Output).

**Stop and ask the user when:** the higher timeframe has too few completed
bars for the indicators used (for example under 50 weekly bars for a 50-period
MA); the user built the bars and the session boundaries are unknown; or the
decision time is not stated, so the last completed bar cannot be fixed.

## Methods and decision criteria

| Relationship | Usual description |
|---|---|
| Aligned | Consistent picture; still subject to each timeframe's limits |
| Pullback | Lower-timeframe move against the larger trend |
| Conflict | No clear multi-timeframe picture; say so instead of choosing one |

**Alignment rule:** at decision time T, each timeframe uses the latest bar
whose availability time is at or before T. On a Wednesday, the latest
weekly bar is the one that closed the previous week.

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- State the last completed bar for each timeframe.
- Same indicator definitions across timeframes, parameters stated per
  timeframe.
- Conflicts are reported explicitly.

## Output

1. **Timeframe stack** (table): timeframe, role, last completed bar, trend,
   momentum, volatility.
2. **Relationship:** aligned / pullback / conflict, with reasoning.
3. **What would change the picture** on each timeframe.
4. **Limitations**, including any provisional readings.

## Limitations and failure conditions

- Higher timeframes react slowly; their "context" can be out of date at
  turning points.
- Results depend on which timeframes are chosen; another set may conflict.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `multi-timeframe-data`, `trend-analysis`, `momentum-analysis`,
  `volatility-analysis`, `timestamp-integrity`
- Worked example: `examples/market-data/weekly-resampling-synthetic.md`
