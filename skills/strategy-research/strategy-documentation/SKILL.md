---
name: strategy-documentation
description: Writes and maintains the record of a trading strategy - definition, version history, evidence log, decisions, known weaknesses and current status - so someone else can understand it, repeat the tests and see what changed and why. Use when a user asks to document a strategy, write it up, keep track of versions, prepare a strategy for review, or when rules, code and results have drifted apart. Not for creating the rules (strategy-rule-specification), writing a backtest report (backtest-reporting, research-report-writing) or keeping a trade journal (trade-journaling).
license: MIT
metadata:
  version: "0.1.2"
---

# Strategy Documentation

Produces a **strategy record** in one plain document: the current rules, every
version, each test linked to the version it tested, and a status the evidence
supports. Its main use is to answer, a year later, "which rules produced this
result?"

**Never broken:** a result is always tied to the exact version, data and date
that produced it. Earlier entries are corrected by adding a note, never by
rewriting them.

## When to use

- A strategy has been specified and work is starting.
- Rules have changed and old results are still being quoted.
- Preparing for handover, review or audit.

## When not to use

- Rules are not yet exact → `strategy-rule-specification`.
- Deciding whether to drop it → `strategy-rejection`.

## Inputs

### Required

| Input | If missing |
|---|---|
| Current rules | Stop; specify them first |
| Strategy name or ID | Propose one: lowercase words joined by hyphens |

### Optional

| Input | What it improves |
|---|---|
| Earlier versions, notes, code, results | History and evidence log |
| Who wrote and reviewed it | Accountability |

### Data requirements and alternatives

- No market data needed. **If files can be written:** keep one document per
  strategy. **Otherwise:** output the full text for the user to save, and ask
  for the latest copy at the next session, because the assistant may not
  remember it.
- **No file access:** the user pastes rules and results.
- **No code execution:** not needed; the record is written text and tables.
- **No browsing:** not needed; the skill uses only the user's results and
  data.

## Workflow

1. **Collect** rules, versions, results and decisions. Record what cannot be
   found as *Unavailable*; do not reconstruct it from memory.
2. **Compare rules with implementation** if code, spreadsheet or trades
   exist. List every difference; the user decides which is intended.
3. **Write the definition** in blocks: hypothesis, scope, data, signals,
   sizing, constraints, risk controls, parameters, execution.
4. **Build the version table.** Apply the numbering rule (Methods).
5. **Build the evidence log,** one row per test, each tied to a version.
6. **Mark outdated evidence:** results from an earlier major version are
   *historical*, not support for the current rules.
7. **Set the status** from current evidence only.
8. **Write weaknesses** and the conditions that would end the strategy.
9. **Repeatability check:** could a stranger rerun the latest test from this
   document? List what is missing.

**Stop and ask the user when:** rules and implementation disagree, or a result
cannot be tied to any version.

## Methods and decision criteria

| Change | New version | Earlier evidence |
|---|---|---|
| Any rule, default parameter, universe or fill assumption that can alter trades | Major (1.0.0 → 2.0.0) | Becomes historical |
| Added reporting, optional variant, or wider documented range | Minor | Still applies |
| Wording or typing error | Patch | Still applies |

Before 1.0.0, a rule change raises the middle number (0.1.0 → 0.2.0), and
earlier evidence still becomes historical.

| Status | Requires |
|---|---|
| Defined | Complete rules; no valid evidence for the current version |
| Under research | At least one logged, valid test of the current version |
| Rejected | A rejection record |

There is no status meaning "proven" or "validated". State the strength of
evidence in the log.

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- Log failed and inconclusive tests with the same care as good ones.
- Record the number of variants tried beside each result.
- Each result is labelled live, paper or simulated. Simulated results are
  never called a track record.
- Keep personal account numbers, passwords and keys out of the document.

## Output

**Strategy record**

1. **Header:** ID, name, family, version, status, author, last reviewed.
2. **Summary:** three sentences, including the main weakness.
3. **Definition** in the blocks listed in step 3.
4. **Version table:** version, date, change, reason, evidence carried over
   (yes or no).
5. **Evidence log:** test ID, date, version, data source and period, method,
   variants tried, result, label, validity checks, file.
6. **Decisions:** date, decision, reason.
7. **Known weaknesses and stop conditions.**
8. **Differences between rules and implementation.**
9. **Repeatability gaps and open questions.**

## Limitations and failure conditions

- The record is only as complete as what the user supplies; gaps are stated.
- Good documentation shows what was done. It does not make the strategy good.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `strategy-rule-specification`, `strategy-rejection`,
  `data-provenance-freshness`, `hypothesis-tracking`, `research-journal`
- Document format used in this repository: `strategies/README.md`
