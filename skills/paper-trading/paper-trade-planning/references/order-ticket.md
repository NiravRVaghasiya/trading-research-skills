# Hypothetical order ticket and fill conventions

| Field | Value |
|---|---|
| Scope | Fields of a paper order ticket and the rules that decide when and where a paper order counts as filled |
| Used by | `paper-trade-planning` (step 7); `paper-position-monitoring` applies the same rules |
| Version | 0.1.0 |
| Last reviewed | 2026-12-21 |

## Ticket fields

Head every ticket: **PAPER - hypothetical, no order sent.**

| Field | Example | Notes |
|---|---|---|
| Ticket ID | PT-2026-014-E1 | Plan ID + E (entry) or X (exit) + number |
| Instrument | Ticker, exchange, currency | Identifier precise enough to find the price later |
| Side | Buy / Sell / Sell short / Buy to cover | |
| Units | 250 | From the plan's size step |
| Order type | Market, limit, stop, stop-limit | Definitions below |
| Price(s) | Stop 50.00 | Limit and/or trigger price |
| Valid from | First bar after plan freeze | Never a bar that was already complete at plan time |
| Time in force | Day / until a date / until cancelled | Expiry ends the paper order unfilled |
| Fill convention | "Next-bar, adverse" | Chosen before freezing |
| Assumed costs | Slippage 0.02 per unit per side; commission 0 | Label *User-provided* or *Estimated* |
| Linked orders | Stop-loss X1 at 48.00 and target X2 at 55.00, one cancels the other | Exits become active only after the entry fills |

## Fill conventions (default: next-bar, adverse when ambiguous)

Applied to the user's bars (open, high, low, close) after the order becomes
valid. "Adverse" means against the paper trader.

| Order | Counts as filled when | Hypothetical fill price |
|---|---|---|
| Market | The next bar after the order becomes valid | That bar's open, plus slippage against the trade |
| Buy limit at L | The bar's low is **below** L (a touch at exactly L is *uncertain*; default: not filled) | L, or the open if the bar opens below L |
| Sell limit at L | The bar's high is **above** L (touch: not filled) | L, or the open if the bar opens above L |
| Buy stop at S | The bar's high reaches S | S plus slippage, or the open plus slippage if the bar opens above S (gap) |
| Sell stop at S | The bar's low reaches S | S minus slippage, or the open minus slippage if the bar opens below S (gap) |
| Stop-limit | Stop triggers as above, then the limit rule applies | May stay unfilled after a gap; record that |

**Stop and target in the same bar.** Without data inside the bar, assume the
stop was hit first. Record it as *Assumed - adverse*.

**Entry and exit in the same bar.** If the entry fills in a bar whose range
also contains the stop, assume the stop was hit after the entry (adverse),
unless the user supplies intrabar data showing the order.

**Limit orders are optimistic.** A real limit order at a touched price may
not fill because others were ahead in the queue. That is why a touch counts
as not filled by default.

## Wording

| Use | Do not use |
|---|---|
| "The hypothetical buy stop would have filled at 50.02" | "We bought at 50.02" |
| "Paper order expired unfilled" | "The order was cancelled by the broker" |
| "Paper position" | "Our position" (unless clearly paper) |

## Worked check

Buy stop at 50.00, slippage 0.02. Next bar: open 49.60, high 50.40.
High reaches 50.00 and the open is below it, so the fill is 50.00 + 0.02 =
**50.02**. If that bar had opened at 50.30 instead, the fill would be the
open plus slippage: **50.32**.
