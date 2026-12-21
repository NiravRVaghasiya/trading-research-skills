---
name: paper-position-monitoring
description: Updates an open paper trade from prices the user supplies - checks each new bar against the frozen plan's entry, stop, target, time-exit and trailing rules using the plan's fill convention, marks the paper position to market in money and R, flags stale updates, gaps past the stop and rule deviations, and writes a journal update. Use when a user says "here's today's price, update my paper trade", "did my stop get hit?", "mark my paper positions", "check my open paper trades" or pastes new bars for a planned trade. Not for live broker positions or orders (outside this bundle), writing the plan (paper-trade-planning) or reviewing a closed trade (trade-review).
license: MIT
metadata:
  version: "0.1.1"
---

# Paper Position Monitoring

Applies the **frozen plan** to each price update the user supplies and
records what the paper trade would have done: not filled yet, filled, still
open, stopped out, at target, timed out. The plan's rules decide; the
assistant does not.

**Never broken:** monitoring never changes the plan. A stop is moved only by
a rule written in the plan; any other change the user asks for is recorded as
a **deviation** with its time and reason, and the original plan stays
visible. Nothing here refers to a real broker position, and the assistant
never sees live prices unless the user supplies them.

## When to use

- New bars or quotes arrive for an open or pending paper trade.
- The user asks whether a paper stop or target was reached.
- Periodic marking of several paper trades.

## When not to use

- No frozen plan exists → `paper-trade-planning` first.
- The trade is closed and needs judging → `trade-review`.
- Real positions at a broker → outside this bundle; the user's broker
  statement is the record.

## Inputs

### Required

| Input | Why it is needed | If missing |
|---|---|---|
| The frozen plan (levels, rules, fill convention, ticket) | The rules to apply | Stop and ask for it; do not rebuild it from memory |
| New bars (open, high, low, close) or quotes with timestamps and source | The evidence | Ask; a close alone cannot show whether a stop was touched inside the bar |
| The last journal state (filled or not, current stop) | Continuity | Ask for the latest journal entry |

### Optional

| Input | What it improves |
|---|---|
| Intrabar data (shorter bars) | Resolves stop-and-target-in-one-bar cases |
| Corporate actions or events in the period | Explains gaps; adjusts levels after splits |

### Data requirements and alternatives

- Bars at the plan's frequency or finer, with high and low.
- **No file access:** the user pastes the new bars.
- **No code execution:** each bar is a few comparisons; show them.
- **No browsing:** never fetch or assume a current price. If the user gives
  no new data, report the position as of the last supplied price, labelled
  *Stale* with its date.

## Workflow

1. **Check the update.** Each bar has a timestamp later than the last one
   used, a source and a label. Missing sessions between updates are listed;
   they may hide a stop hit. A split or other corporate action in the period
   means levels must be adjusted first; stop and ask.
2. **Pending entry.** Apply the fill convention to each bar in order
   (`references/fill-rules.md`). Record fill or no fill. Check the plan's
   invalidation conditions and the order's expiry.
3. **Open position, each bar in order:**
   a. Gap: did the bar open beyond the stop? Then the exit fills at the open
      (with slippage).
   b. Stop and target both inside the bar: assume the stop first unless
      intrabar data shows otherwise; label *Assumed - adverse*.
   c. Otherwise stop, then target, then time exit, then any rule-based exit.
   d. Trailing or other stop adjustments only by the plan's written rule,
      evaluated at the bar's close and effective from the next bar.
4. **Mark to market** at the last close: unrealised P&L = (close - fill
   price) × units × direction - entry costs; also in R. Record maximum
   favourable and maximum adverse excursion so far (best and worst prices
   reached against the fill).
5. **Deviations.** If the user wants to move a stop, add units or exit
   early outside the rules, record it as a deviation: time, change, stated
   reason, and the plan's level beside it. Keep tracking the **plan's**
   outcome in a separate column so the review can compare the two.
6. **Staleness.** If the gap since the last update is longer than the plan's
   checking frequency, say the record may have missed events.
7. **Write the journal update** (`trade-journaling` entry type *Update*,
   *Exit* or *Deviation*).

**Stop and ask the user when:** bars are missing between updates and the
missing period could contain the stop; a corporate action occurred; or the
supplied prices conflict with earlier ones for the same time.

## Methods and decision criteria

| Decision | Rule | Default | User can change? |
|---|---|---|---|
| Fill and exit prices | The plan's fill convention | Next-bar, adverse | No, not after freezing |
| Stop and target in one bar | Stop first | Adverse | Only with intrabar data |
| Trailing stop | Plan rule, at close, effective next bar | None if not in plan | No, not after freezing |
| Excursions | From bar highs and lows after the fill bar | Include the fill bar's range only after the fill price | Yes |

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- Process bars strictly in time order; never use a later bar to decide an
  earlier fill (look-ahead).
- Keep plan outcome and deviated outcome as separate columns.
- Wording: "the paper stop would have filled at", never "you were stopped
  out" or "sold".
- Do not recommend exiting, adding or holding; apply the rules and report.

## Output

Every update is headed **PAPER - hypothetical, no order sent**.

1. **Status line:** pending, open, closed (exit type), or cancelled, as of
   the last bar's timestamp.
2. **Bars processed:** timestamp, open, high, low, close, events triggered.
3. **Fills:** ticket, fill price, rule that decided it, label.
4. **Mark to market:** unrealised or realised P&L in money and R,
   excursions.
5. **Deviations:** plan level, changed level, time, reason, P&L under each.
6. **Data gaps and staleness.**
7. **Journal entries** ready to append.

## Limitations and failure conditions

- Bar data cannot show the order of prices inside a bar; adverse assumptions
  may overstate losses slightly, which is preferable to overstating gains.
- Paper fills assume the order would have been accepted and filled in full.
- Updates the user skips are not seen; the record is only as complete as
  the data supplied.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `paper-trade-planning`, `trade-journaling`, `trade-review`,
  `corporate-action-adjustments`, `market-calendar-sessions`
