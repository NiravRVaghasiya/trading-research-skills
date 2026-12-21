---
name: position-sizing
description: Sizes a position from the user's own risk rules - fixed fractional risk per trade, stop-distance sizing (ATR or price-level stops), volatility-based sizing, maximum position size caps by capital, volatility, liquidity and group, and Kelly-type sizing with heavy caution - and measures the position's risk (loss at the stop, loss in a gap past the stop, volatility contribution) so the planned risk and the realistic risk are both visible. Use when a user asks "how many shares should I buy with a stop at X?", "how big can this position be?", "risk 1% per trade", "where should the stop go for this size?" or "what is my maximum position size?". Not for whole-portfolio weights (portfolio-construction), scaling the portfolio to a volatility target (volatility-targeting) or placing orders.
license: MIT
metadata:
  version: "0.1.2"
---

# Position Sizing, Position Risk and Stop-Loss Sizing

Produces a **sizing sheet**: the position size each of the user's rules
allows, the binding rule, the planned loss at the stop, the realistic loss
if price gaps through the stop, and the position's share of portfolio risk.
Stops limit planned loss, not actual loss; the sheet always shows both.

**Never broken:** risk per trade, caps and stop rules are the user's,
stated before sizing. Defaults are shown as illustrative and never as the
right risk for this person. The sheet is research; no order is placed.

## When to use

- Converting a trade idea with an entry and stop into a size.
- Checking a planned position against maximum-size rules.
- Measuring the risk of an existing position.

## When not to use

- Portfolio weights across many holdings → `portfolio-construction`.
- Scaling the whole portfolio to a volatility target → `volatility-targeting`.
- Gap risk in depth (events, overnight, weekends) → `gap-risk`.
- Order placement → outside this bundle.

## Inputs

### Required

| Input | If missing |
|---|---|
| Account or portfolio value (dated) | Stop and ask |
| Instrument, entry price, and stop price or stop rule | Ask; without a stop, size by volatility or cap only and say so |
| Risk per trade as a percent of capital | Ask; else show sizes at 0.5%, 1% and 2%, labelled illustrative |

### Optional

| Input | What it improves |
|---|---|
| ATR or volatility | Volatility-based stop and size (`volatility-analysis`) |
| Caps: max % of capital per position, per group | Binding constraints |
| Average daily volume | Liquidity cap |
| Contract multiplier, point value, currency | Futures, options, foreign assets |
| Win rate and payoff ratio from validated research | Kelly reference |

### Data requirements and alternatives

- All methods are short arithmetic; no code needed.
- **No volatility data:** use the stop distance only.
- **No browsing:** uses supplied prices; stale prices flagged.
- **No file access:** the user states capital, risk per trade, entry and stop.

## Workflow

1. **Record the inputs:** capital, entry, stop, risk %, caps, multiplier,
   currency, price date.
2. **Size by risk:** shares = (capital × risk %) ÷ (stop distance × multiplier)
   (`references/sizing-methods.md`). Round down to lot size.
3. **Size by each cap:** capital cap, volatility cap, liquidity cap
   (percent of average daily volume), group cap.
4. **Take the smallest** size; name the binding rule.
5. **Measure position risk:** planned loss at stop; gap loss for a stated
   gap (default: the stop distance again, or the largest past overnight gap
   if supplied); daily volatility in money.
6. **Check stop placement:** is the stop inside normal noise (for example
   less than one ATR from entry)? If so, say the stop is likely to be hit
   by ordinary movement.
7. **Kelly reference** only if validated win-rate and payoff exist; show it
   as an upper bound, and fractional Kelly.
8. **Report** the sheet.

**Stop and ask the user when:** the stop is on the wrong side of entry,
the sized position breaks a cap the user set, or leverage would be needed.

## Methods and decision criteria

```text
Risk budget (money) = capital × risk %
Shares by risk      = floor( risk budget ÷ (|entry − stop| × multiplier) )
Shares by capital cap = floor( capital × cap % ÷ (entry × multiplier) )
Shares by liquidity = floor( ADV × max participation )
Volatility stop     = entry − k × ATR   (long; k user-set, e.g. 2)
Gap loss            = shares × |entry − gap price| × multiplier
Kelly fraction (binary payoffs) f* = p − (1 − p) ÷ b    (p win rate, b win ÷ loss)
```

| Decision | Rule (default, illustrative) | User can change? |
|---|---|---|
| Risk per trade | 1% of capital | Yes |
| Max position | 10% of capital | Yes |
| Liquidity | At most 5% of average daily volume | Yes |
| Stop too tight | Stop distance below 1 ATR | Yes |
| Kelly | Show at most ½ Kelly; never above validated evidence | No |

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- Planned loss and gap loss are reported side by side.
- Win rate and payoff for Kelly come only from validated research; backtest
  estimates overstate them, so Kelly from a backtest is labelled
  *Upper bound, likely too large*.
- Correlated positions add up: several 1% risks in one theme are one larger
  risk (`correlation-risk`).
- Currency of the instrument and of the account are converted explicitly.

## Output

1. **Size:** shares or contracts, and the binding rule.
2. **Sizing table:** size under each rule.
3. **Position risk:** planned loss, gap loss, daily volatility in money,
   share of capital.
4. **Stop check.**
5. **Kelly reference,** if applicable.
6. **Assumptions and limitations;** statement that no order was placed.

## Limitations and failure conditions

- Stops can fill far beyond their price in gaps, fast markets or halts.
- Volatility changes after entry; size fixed at entry may become too large.
- Kelly sizing is extremely sensitive to estimation error.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `gap-risk`, `volatility-targeting`, `liquidity-risk`,
  `volatility-analysis`, `exposure-concentration`, `risk-limits`,
  `risk-reward-scenarios`, `paper-trade-planning`
