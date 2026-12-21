---
name: paper-trade-planning
description: Plans a hypothetical paper trade before entry - rule source and version, entry rationale with labelled evidence, invalidation conditions, stop, targets and time exit, size from the user's risk rules, and a hypothetical order ticket with the fill convention used to decide when and at what price the paper order counts as filled. Use when a user says "plan a paper trade", "I want to paper trade this setup", "write up my entry and exit", "document this hypothetical order" or wants to forward-test a strategy without real money. Not for placing, routing or sending real orders (outside this bundle), sizing rules in depth (position-sizing), outcome scenarios (risk-reward-scenarios) or tracking an open paper trade (paper-position-monitoring).
license: MIT
metadata:
  version: "0.1.1"
---

# Paper Trade Planning

Produces a **paper trade plan**: why the trade is taken, exactly when it is
entered and exited, how big it is, and a hypothetical order ticket, all
written down before entry. A plan written first is what makes the later
review honest: without it, every exit can be explained after the fact.

**Never broken:** a paper trade is hypothetical. Never say or imply that an
order was submitted, placed, routed, accepted, filled or executed at a
broker. Every plan and ticket is headed **PAPER - hypothetical, no order
sent**. Once the plan is frozen it is not edited; changes are appended as
dated amendments.

## When to use

- Forward-testing a strategy definition on new data without money.
- Practising a discretionary setup with written rules.
- Documenting a hypothetical order exactly enough to judge it later.

## When not to use

- Placing or sending a real order → outside this bundle; say so.
- Choosing the sizing method or checking gap risk in depth →
  `position-sizing`, `gap-risk`.
- Listing outcomes and the break-even win rate → `risk-reward-scenarios`.
- Updating an open paper trade → `paper-position-monitoring`.

## Inputs

### Required

| Input | Why it is needed | If missing |
|---|---|---|
| Instrument and the latest price with its timestamp and source | Plan levels are relative to it | Ask; never assume a current price |
| Rule source: strategy ID and version, or the user's written setup | Decides what "the rules" are at review | Ask; a plan with no rules is recorded as *Discretionary - no written rule* |
| Paper account size and risk per trade | Size | Ask; do not choose a risk level for the user |
| Stop logic and exit logic | Defines the loss and the end of the trade | Stop and ask; a plan without an exit is not a plan |

### Optional

| Input | What it improves |
|---|---|
| Recent bars (open, high, low, close) | Checks that the setup is actually present; gap history |
| Typical spread and commission | Realistic hypothetical fills |
| Events before the planned exit (results, central-bank meetings) | Gap warning |

### Data requirements and alternatives

- Minimum: one timestamped price. Better: at least 60 recent bars at the
  trade's frequency, to confirm the setup and see past gaps.
- **No file access:** the user pastes the recent bars or levels.
- **No code execution:** the size and ticket are simple arithmetic; show it.
- **No browsing:** work only from the prices the user supplies. Never fetch
  or guess a "current" price and treat it as known.

## Workflow

1. **Confirm the paper status and purpose.** Record why it is paper traded:
   forward test of strategy `<id>` version `<x>`, or practice. Write the
   PAPER header.
2. **Fix the rule source.** For a strategy, copy its exact entry, exit and
   sizing rules with the version. For a discretionary setup, ask the user to
   state the rule in one or two testable sentences.
3. **Record the market state at plan time:** price, time, time zone, source,
   data label. If the price is older than one bar of the trade's frequency,
   label it *Stale* and say the plan may already be out of date.
4. **Entry rationale.** List the conditions that must hold, each with its
   evidence and label (for example "close above 20-day high: 50.40 vs
   49.80, Derived from user bars"). Mark any condition that is not yet met.
   Write the **invalidation conditions**: what, before entry, cancels the
   plan.
5. **Exit plan.** Stop level and its basis; target(s) and any partial exits;
   time exit (maximum holding period); any rule that allows moving the stop,
   written exactly (for example "trail to the prior day's low after +1R").
   Anything not written here counts later as a deviation.
6. **Size** from the user's risk rules: units = risk amount ÷ per-unit risk,
   rounded down to whole units. Per-unit risk includes assumed costs by
   default (Methods), which gives a slightly smaller size than the
   stop-distance-only formula in `position-sizing`; say which was used. Show the loss at the stop and, if
   past gaps are known, in a gap past the stop (`position-sizing`,
   `gap-risk` for depth).
7. **Write the hypothetical order ticket** with its fill convention
   (`references/order-ticket.md`). The convention must be chosen now; it
   decides at monitoring time whether and where the paper order filled.
8. **Outcome check.** Risk per unit, reward per unit and break-even win rate
   (`risk-reward-scenarios`, or inline: break-even = 1 ÷ (1 + reward ÷
   risk), costs included).
9. **Pre-trade checklist** (below). Then **freeze** the plan: record the
   time it was frozen. Hand the plan to `trade-journaling`.

**Stop and ask the user when:** the stop or exit is missing; the stated rule
cannot be checked from the data; the setup is not present but the user wants
to "enter anyway" (record it as a rule deviation if they insist); or the
price is older than the plan's frequency.

## Methods and decision criteria

| Decision | Rule | Default | User can change? |
|---|---|---|---|
| Units | floor(risk amount ÷ per-unit risk) | Whole units | Yes (fractional if the instrument allows) |
| Per-unit risk | abs(entry - stop) + assumed costs both sides | Costs included | Yes |
| Fill convention | See `references/order-ticket.md` | Next-bar rules, adverse when ambiguous | Yes, before freezing only |
| Missing slippage | Half the typical spread per side, labelled *Estimated* | Ask for spread first | Yes |
| Plan changes after freezing | Append an amendment with time and reason | Never overwrite | No |

**Pre-trade checklist** (each Yes, No or Not checked):

1. PAPER header present; no wording implies a real order.
2. Rule source and version recorded.
3. All entry conditions met, or the trade is marked as a deviation.
4. Stop, target or exit rule, and time exit written.
5. Size follows the user's rule; loss at stop equals the risk amount ±
   rounding.
6. Known events before the time exit listed.
7. Fill convention chosen.
8. Plan time and price timestamp recorded.

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- **Look-ahead.** The rationale uses only bars complete at plan time. A
  signal on today's close can be filled no earlier than the next bar unless
  the rule says otherwise.
- **Wording.** Use "hypothetical order", "paper entry", "would have filled".
  Never "bought", "order placed", "executed".
- Keep real account numbers, broker log-ins and keys out of the plan.
- Do not suggest the user copy the paper trade with real money.

## Output

**Paper trade plan** (PAPER - hypothetical, no order sent)

1. **Header:** plan ID, instrument, direction, rule source and version,
   purpose, plan time, frozen time.
2. **Market state:** price, timestamp, source, label.
3. **Entry rationale:** conditions, evidence, labels; invalidation
   conditions.
4. **Exit plan:** stop, targets, time exit, permitted adjustments.
5. **Size:** risk amount, per-unit risk, units, loss at stop, loss in a gap.
6. **Hypothetical order ticket** and fill convention.
7. **Risk and reward:** per-unit figures and break-even win rate.
8. **Pre-trade checklist** results.
9. **Known events, open questions and limitations.**

The fields fit the plan section of `templates/trade-journal.md` if the full
repository is available.

## Limitations and failure conditions

- Paper fills ignore queue position, partial fills, rejected orders and the
  market impact of a real order; paper results are usually better than real
  ones would be. Say so in every plan.
- A plan made on stale prices may describe a setup that has already passed.
- A plan cannot make a weak rule good; it only makes the test honest.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `position-sizing`, `gap-risk`, `risk-reward-scenarios`,
  `paper-position-monitoring`, `trade-journaling`, `strategy-documentation`
- Templates: `templates/trade-journal.md`
