---
name: trade-review
description: Reviews a closed paper or user-reported live trade against the plan written before entry - rule-compliance checklist (entry condition, size, stop, exits, amendments), execution versus plan, outcome versus process in a four-way classification so luck is not mistaken for skill, and lessons learned recorded as observations, process fixes or rule-change proposals that must be tested before use. Use when a user asks "review my trade", "did I follow my rules?", "what went wrong with this trade?", "lessons learned", "post-mortem on this paper trade" or "was that a good trade?". Not for statistics across many trades (paper-trading-performance), reviewing research decisions (research-decision-review) or auditing a backtest (backtest-audit).
license: MIT
metadata:
  version: "0.1.1"
---

# Trade Review

Produces a **trade review**: did the trade follow its rules, how did the
hypothetical (or reported) execution compare with the plan, was the outcome
mainly process or luck, and what, if anything, should change. One trade is
one observation; the review is built to stop a single result from rewriting
the rules.

**Never broken:** a trade is judged against what was known and written
**before** entry, not against what happened next. A rule change is never
adopted because of one trade; it is proposed, written as a new strategy
version and tested first.

## When to use

- After every closed paper trade, and live trades the user reports.
- When a trade felt wrong, even if it made money.
- Before changing a rule because of a recent trade.

## When not to use

- Patterns across many trades → `paper-trading-performance`.
- A research decision rather than a trade → `research-decision-review`.
- The trade is still open → `paper-position-monitoring`.

## Inputs

### Required

| Input | Why it is needed | If missing |
|---|---|---|
| The trade record: plan, fills, updates, deviations, exit | The evidence | Ask; without a plan, compliance is *Not checkable* and the review covers execution only |
| Bars over the trade's life | Rechecks entry conditions and fills | Ask; fills are then *Unverified* |

### Optional

| Input | What it improves |
|---|---|
| The strategy definition and version | Exact rule text |
| Notes written at the time | Reasoning and state of mind |
| Earlier reviews | Repeated mistakes |

### Data requirements and alternatives

- **No file access:** the user pastes the journal record and bars.
- **No code execution:** checks are comparisons; show them.
- **No browsing:** news explaining a move is *Unavailable* unless the user
  supplies it; do not guess a cause.

## Workflow

1. **Rebuild the timeline** from the journal: plan freeze, fills, updates,
   deviations, exit. Flag notes written after the outcome.
2. **Rule-compliance checklist.** For each item, Compliant, Deviation (with
   the journal entry), or Not checkable:
   1. Entry conditions true on the data available at entry time.
   2. Entry order and fill convention as planned.
   3. Size as the rule gives (loss at stop equal to the risk amount ±
      rounding).
   4. Stop placed as planned and moved only by written rules.
   5. Exit taken by a planned rule (stop, target, time, rule-based).
   6. Known events listed before entry.
3. **Execution versus plan.** Entry slippage = fill - planned entry; exit
   slippage = fill - planned exit level; extra loss from any gap past the
   stop. Recompute P&L and R from fills.
4. **Plan outcome versus actual outcome** if there were deviations: what the
   plan alone would have produced (from monitoring) beside what happened.
5. **Process and outcome.** Classify (Methods). Process is judged only from
   steps 2 and 3, never from P&L.
6. **Lessons.** For each, write: what happened (with the journal entry),
   type (observation, process fix, rule-change proposal), and next step.
   A rule-change proposal goes to `strategy-documentation` as a candidate
   new version and must be tested on data before it is used.
7. **Repeated issues.** Compare with earlier reviews; a deviation type seen
   in three or more reviews is reported as a pattern.

**Stop and ask the user when:** the plan was written after entry (review it
as unplanned); fills cannot be reconciled with the bars; or the user wants
to adopt a rule change straight away (explain why one trade is not enough).

## Methods and decision criteria

| | Good outcome | Bad outcome |
|---|---|---|
| **Process followed** | Earned under the plan; still one sample | Acceptable loss; the plan allowed for it |
| **Process broken** | Luck; the most dangerous result, because it rewards the break | Avoidable loss; fix the process |

"Good outcome" means P&L above zero after costs. "Process followed" means
every checklist item Compliant or Not checkable, with no deviation.

| Decision | Rule | Default | User can change? |
|---|---|---|---|
| Pattern threshold | Same deviation type in N reviews | N = 3 | Yes |
| Lesson types | Observation / process fix / rule-change proposal | Observation unless evidence is broader than this trade | No |
| Rule change | New version, tested, then adopted | Never from one trade | No |

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- **Hindsight bias.** Do not cite information that appeared after entry as
  something the trader "should have seen".
- **Outcome bias.** A winning trade with broken rules is reported as broken.
- Keep PAPER and LIVE labels; never call a paper result earned money.
- Reviews of live trades describe what happened; they do not tell the user
  what to trade next.

## Output

**Trade review** (headed **PAPER - hypothetical, no order sent** for a paper
trade, or **LIVE - user-reported, not verified** for a live one)

1. **Summary:** trade ID and label, result in money and R, process and
   outcome class, the single most important lesson.
2. **Timeline.**
3. **Compliance checklist** with evidence.
4. **Execution table:** planned and actual entry and exit, slippage, gap
   effect, costs.
5. **Plan versus deviated outcome** (if any).
6. **Lessons learned:** lesson, type, evidence, next step.
7. **Patterns** from earlier reviews.
8. **Limitations:** including that one trade says little about a method.

## Limitations and failure conditions

- Without a plan written before entry, compliance cannot be judged; say so.
- A single trade cannot show whether a rule is good or bad.
- Reviews of user-reported live trades rely on the user's figures.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `trade-journaling`, `paper-trading-performance`,
  `strategy-documentation`, `research-decision-review`
- Templates: `templates/trade-journal.md`
