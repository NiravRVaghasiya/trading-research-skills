---
name: trade-journaling
description: Keeps an append-only trade journal in a plain document - plan, hypothetical entry, updates, deviations, exit and review entries for each trade, each timestamped and labelled PAPER (hypothetical) or LIVE (user-reported broker activity the assistant cannot verify) - with realised P&L, R-multiples, costs and notes, and paper and live records never combined. Use when a user says "start a trade journal", "log this trade", "add this to my journal", "record my paper trades" or "keep track of my trades". Not for planning a trade (paper-trade-planning), judging trades (trade-review), aggregate statistics (paper-trading-performance) or a research log of ideas and tests (research-journal).
license: MIT
metadata:
  version: "0.1.0"
---

# Trade Journaling

Keeps the **trade journal**: one record per trade, built from dated entries
that are added and never rewritten. Its value is that it records what was
planned and known at each moment, so later reviews are judged against that
and not against memory.

**Never broken:** every trade is labelled **PAPER** (hypothetical, no order
sent) or **LIVE** (the user reports real broker activity; the assistant
cannot verify it and labels its figures *User-provided*). Paper and live
trades are never added together. Entries are never edited after the fact;
corrections are new entries that point to the one they correct.

## When to use

- Starting or continuing a journal of paper trades.
- Recording live trades the user reports, for their own review.
- Turning plans and monitoring updates into one consistent record.

## When not to use

- Writing the plan → `paper-trade-planning`.
- Judging a closed trade → `trade-review`.
- Statistics over many trades → `paper-trading-performance`.
- Logging research ideas, tests and decisions → `research-journal`.

## Inputs

### Required

| Input | Why it is needed | If missing |
|---|---|---|
| Trade type: PAPER or LIVE | Keeps the two apart | Ask; never assume LIVE |
| The plan or, for a live trade, the user's stated reason and levels | Baseline for review | Record *Unavailable - no plan written before entry* |
| Fills: price, units, time, costs | P&L | Paper: from monitoring; live: ask the user for broker confirmation figures |

### Optional

| Input | What it improves |
|---|---|
| Existing journal | Continuity of IDs and totals |
| Notes on reasoning and state of mind at the time | Later behavioural review |
| Screenshots or chart notes the user keeps | Context (store references, not images) |

### Data requirements and alternatives

- **If files can be written:** one journal document (or one per year), plus
  a summary table at the top. **Otherwise:** output the new entries for the
  user to append, and ask for the latest journal at the next session,
  because the assistant may not remember it.
- **No code execution:** P&L and R are subtractions and divisions; show them.
- **No browsing:** not needed.

## Workflow

1. **Load the journal** or start one with its header (owner's description,
   currency, cost assumptions, paper fill convention).
2. **Open a trade record** with a trade ID (for example PT-2026-014 for
   paper, LT-2026-003 for live) and its label.
3. **Append entries** of these types, each with the time written and the
   market time it refers to:
   *Plan* (frozen plan or its summary), *Entry* (fill), *Update* (mark to
   market), *Deviation* (change outside the plan, with reason), *Exit*
   (fill and exit type), *Correction* (points to the entry corrected),
   *Review* (link to the `trade-review` output).
4. **On exit, compute** realised P&L, costs, R-multiple and holding period
   (Methods). For a deviated trade, also record the plan-only outcome from
   monitoring.
5. **Update the summary table** at the top: one line per trade, paper and
   live in separate tables.
6. **Check the journal:** every closed trade has a plan or an
   *Unavailable* note, an exit, and P&L that recomputes from its fills.

**Stop and ask the user when:** a trade's label is unclear; live fill
figures are missing (do not estimate a real fill); or a new entry would
contradict an earlier one (record a *Correction* instead of changing it).

## Methods and decision criteria

| Quantity | Formula |
|---|---|
| Realised P&L | (exit price - entry price) × units × direction - all costs, where direction is +1 long, -1 short |
| 1R | Planned (entry - stop) per unit × units, from the plan; costs included if the plan included them |
| R-multiple | Realised P&L ÷ 1R |
| Holding period | Exit time - entry time, in bars and calendar days |
| Excursions | Maximum favourable and adverse prices after entry, from monitoring |

Use the planned 1R even when the actual fill differs, so R-multiples show how
far the outcome strayed from the plan. A live trade with no planned stop has
no R; write "no R: no stop planned".

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- Paper fills come from the plan's convention, never from a chosen "good"
  price.
- Losing and abandoned trades are journalled with the same care as winners;
  a journal that drops them overstates results.
- Keep account numbers, broker log-ins and personal identifiers out of the
  journal.
- Paper totals are never called a track record or performance.

## Output

The journal, or the entries to append, in this structure (fits
`templates/trade-journal.md` in the full repository):

1. **Header:** owner description, currency, cost and fill conventions.
2. **Summary tables:** PAPER trades and LIVE trades separately: ID,
   instrument, direction, entry and exit dates, P&L, R, exit type, rule
   compliant (from review).
3. **Trade records:** each with its dated entries in order.
4. **Checks:** trades missing plans, exits or reviews.

## Limitations and failure conditions

- The assistant cannot confirm live trades; the journal records what the
  user reports.
- Notes written after the outcome is known are less reliable than notes
  written at the time; each note carries the time it was written.
- A journal records; it does not show whether a method works. That needs
  enough trades and the analysis in `paper-trading-performance`.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `paper-trade-planning`, `paper-position-monitoring`,
  `trade-review`, `paper-trading-performance`
- Templates: `templates/trade-journal.md`
