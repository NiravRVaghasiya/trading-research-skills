---
name: momentum-analysis
description: Measures and interprets price momentum - the speed and persistence of recent moves - with RSI, MACD (and percentage price oscillator), the stochastic oscillator, and rate of change, including overbought/oversold conventions, divergences, centreline and signal-line behaviour, with explicit parameters, smoothing and look-ahead controls. Produces a momentum assessment in its trend context, never a standalone buy or sell signal. Use when a user asks about RSI, MACD, stochastics, ROC, overbought or oversold conditions, divergences or whether a move is losing steam. Not for trend direction (trend-analysis), cross-sectional momentum strategies (strategy-research) or volatility (volatility-analysis).
license: MIT
metadata:
  version: "0.2.1"
---

# Momentum Analysis

Produces a **momentum assessment**: whether recent price change is
accelerating, steady or fading, whether it is stretched relative to the
instrument's own history, and whether momentum and price disagree
(divergence). Momentum oscillators are all transformations of recent price
changes; their main value is context, and their main danger is reading
"overbought" as "about to fall".

**Never broken:** an oscillator reading is not a reversal forecast or a
trade instruction.

## When to use

- Questions about RSI, MACD, stochastics, rate of change, momentum.
- "Is this overbought?", "Is the rally losing steam?", "Is there a
  divergence?"

## When not to use

- Trend direction and strength → `trend-analysis` (run it first; momentum
  is read in trend context).
- Ranking instruments by past returns (cross-sectional momentum) →
  strategy-research skills.
- Unchecked data → `data-quality-audit`.

## Inputs

### Required

| Input | If missing |
|---|---|
| Close prices (high and low for stochastics) | Stop and ask |
| Timeframe | Use the data's frequency |

### Optional

| Input | What it improves |
|---|---|
| Trend assessment | Correct reading of extremes |
| User's tool and parameters | Matching values |

### Data requirements and alternatives

- RSI(14) needs 15 closes for a first value and about 150 for a stable one;
  MACD(12,26,9) needs 34 for a first value and about 100+ for stability.
- **Code or spreadsheet:** compute there (formulas in the cards).
- **Neither:** ROC and a single RSI update from given averages can be shown
  by hand; a full RSI or MACD series cannot be done reliably: say so.
- **No file access:** the user pastes closing prices (high and low too for the
  Stochastic); state how many bars were supplied and which readings that rules
  out.
- **No browsing:** not needed; the skill reads only the supplied bars. Never
  quote a current price or indicator value from memory.

## Workflow

1. **Get trend context** (`trend-analysis`) or state that it is unknown.
2. **Choose one oscillator for "stretch"** (RSI or Stochastic) and **one for
   "acceleration"** (MACD histogram or ROC). See the cards:
   `references/rsi.md`, `references/stochastic.md`, `references/macd.md`,
   `references/roc-momentum.md`.
3. **Compute** with stated parameters; discard warm-up.
4. **Locate the reading in the instrument's own history**: percentile of
   the current value over a trailing window (e.g. 2 years), not only the
   fixed 70/30 or 80/20 conventions.
5. **Check divergence** only between confirmed swing points (Methods), and
   date it at the bar it became observable.
6. **Assess** momentum: accelerating / steady / fading; stretched / normal;
   divergence present / absent.
7. **Report** (Output).

**Stop and ask the user when:** there are fewer bars than the warm-up plus the
trailing percentile window; prices are not split-adjusted; or the user asks
whether a reading predicts returns (that is a test: `signal-evaluation`).

## Methods and decision criteria

| Reading | How it is read | In an uptrend | In a range |
|---|---|---|---|
| RSI above ~70 (convention) | Strong recent gains | Often persists; describes strength | More often precedes pullbacks |
| RSI below ~30 (convention) | Strong recent losses | Rare; may mark a trend change | More often precedes rebounds |
| MACD histogram shrinking | Short-term momentum slowing relative to longer-term | Possible pause | Little meaning near zero |
| MACD line crossing zero | Short EMA crossing long EMA | Trend-change evidence (lagging) | Frequent, unreliable |

**Divergence:** price makes a higher confirmed swing high while the
oscillator makes a lower high at the corresponding swing (bearish), or the
mirror (bullish). It shows weakening momentum; it often persists for a long
time and does not time reversals.

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- Parameters and smoothing with every value.
- Count RSI, Stochastic, ROC and MACD agreeing as **one** observation.
- Swing points for divergences are confirmed only after the following
  bars; the divergence date is the confirmation date.
- Conventional thresholds are conventions; say so.

## Output

1. **Momentum assessment** (one line) with timeframe and data end.
2. **Indicator table:** name, specification, value, percentile in trailing
   history.
3. **Divergences**, with swing dates and confirmation dates.
4. **Reading in trend context**, and what would change it.
5. **Limitations.**

## Limitations and failure conditions

- Oscillators stay "overbought" or "oversold" for long periods in trends.
- Divergences are identified more easily in hindsight than in real time.
- Parameter choices change readings materially; report sensitivity when a
  conclusion depends on them.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `trend-analysis`, `technical-indicator-analysis`,
  `market-structure-analysis`, `volatility-analysis`
- Worked example: `examples/technical-analysis/rsi-atr-donchian-synthetic.md`
