# Trade journal

| Field | Value |
|---|---|
| ID | trade-journal |
| Version | 0.1.0 |
| Filled in by | Skills `paper-trade-planning`, `paper-position-monitoring`, `trade-journaling`, `trade-review` |

> **PAPER** trades are hypothetical: no order was sent to any broker and no
> money was at risk. **LIVE** trades are the user's own reports of real
> broker activity; the assistant cannot verify them. The two are never added
> together. Nothing here is a track record or advice.

## 1. Journal header

| Item | Entry |
|---|---|
| Owner (description, no personal identifiers) | |
| Currency | |
| Paper fill convention | Next-bar, adverse when ambiguous / other: ___ |
| Cost assumptions (slippage, commission, financing) | |
| Period covered and last updated | |

## 2. Summary: PAPER trades

| ID | Instrument | Dir. | Rule source and version | Entry date | Exit date | Exit type | P&L | R | Rule compliant |
|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | |

## 3. Summary: LIVE trades (user-reported)

| ID | Instrument | Dir. | Entry date | Exit date | P&L (User-provided) | R | Plan written before entry? |
|---|---|---|---|---|---|---|---|
| | | | | | | | |

## 4. Trade record (one per trade)

### <Trade ID> - PAPER / LIVE

**Plan** (frozen at ___; PAPER - hypothetical, no order sent)

| Item | Entry |
|---|---|
| Purpose and rule source (strategy ID, version) | |
| Market state at plan time (price, timestamp, source, label) | |
| Entry conditions and evidence | |
| Invalidation conditions | |
| Stop, targets, time exit, permitted stop adjustments | |
| Risk amount, per-unit risk, units, loss at stop, loss in a gap | |
| Reward-to-risk and break-even win rate | |
| Known events before the time exit | |

**Hypothetical order ticket(s)**

| Ticket | Side | Units | Type | Price(s) | Valid from | Time in force | Linked orders |
|---|---|---|---|---|---|---|---|
| | | | | | | | |

**Entries** (append only; never edit)

| Written at | Market time | Type (Entry, Update, Deviation, Exit, Correction, Review) | Detail | Price and label | Unrealised or realised P&L | R |
|---|---|---|---|---|---|---|
| | | | | | | |

**Close-out**

| Item | Plan | Actual |
|---|---|---|
| Entry price | | |
| Exit price and type | | |
| Costs | | |
| P&L and R | | |

**Review** (from `trade-review`): compliance, process and outcome class,
lessons with type (observation, process fix, rule-change proposal).

## 5. Checks

Trades without a plan, without an exit, without a review; P&L that does
not recompute from fills; gaps in the ID sequence.

## 6. Limitations

Paper fills ignore queue position, partial fills, rejection and market
impact, so they are likely better than real fills would have been. Small
numbers of trades say little about a method.
