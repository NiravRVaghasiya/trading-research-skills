# Paper fill rules applied bar by bar

| Field | Value |
|---|---|
| Scope | Deciding from open, high, low and close whether a paper order filled, and at what price |
| Used by | `paper-position-monitoring` (steps 2 and 3) |
| Version | 0.1.0 |
| Last reviewed | 2026-12-21 |

These are the defaults ("next-bar, adverse when ambiguous"). If the frozen
plan states a different convention, the plan wins. The same table appears in
`paper-trade-planning`'s order-ticket reference so each skill works alone.

## Entry and exit orders

| Order | Filled in a bar when | Fill price |
|---|---|---|
| Market | First bar after the order becomes valid | Open ± slippage (against the trade) |
| Buy limit L | Low < L (touch = not filled) | min(L, open) |
| Sell limit L | High > L (touch = not filled) | max(L, open) |
| Buy stop S | High ≥ S | max(S, open) + slippage |
| Sell stop S | Low ≤ S | min(S, open) - slippage |
| Time exit | The bar the holding period ends | That bar's close ± slippage, unless the plan says next open |

## Order of checks for an open long position in one bar

1. Open ≤ stop → exit at open - slippage (gap past the stop).
2. Low ≤ stop and high ≥ target → stop first (*Assumed - adverse*).
3. Low ≤ stop → exit at stop - slippage.
4. High ≥ target (a sell limit: high > target) → exit at target (or the open
   if it opened above the target).
5. Time exit or rule-based exit at the close.
6. Trailing-stop update at the close, effective next bar.

For a short position, mirror every comparison.

## Worked check

Long from 50.02, stop 48.00, slippage 0.02. Next bar opens at 46.80. Step 1
applies: exit 46.80 - 0.02 = **46.78**, not 47.98. Loss per unit 3.24, against
a planned 2.04 (stop distance 2.00 plus 0.02 slippage on each side).
