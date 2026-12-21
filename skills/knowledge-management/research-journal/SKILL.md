---
name: research-journal
description: Keeps an append-only research journal in plain documents - dated session entries (question, data and versions used, what was done, results with links, decisions, next steps), an index, and a rejected-ideas log that records each dropped idea with the reason, the evidence behind it and the condition that would justify reopening it. Use when a user says "keep a research log", "start a research journal", "record what I tried today", "log this idea I'm dropping", "what have I already tested?" or "keep a list of rejected ideas". Not for trade records (trade-journaling), a hypothesis register (hypothesis-tracking), formal rejection of a specified strategy (strategy-rejection) or a strategy's version history (strategy-documentation).
license: MIT
metadata:
  version: "0.1.0"
---

# Research Journal

Keeps the **research journal**: a dated, append-only record of what was
asked, tried, found and decided, plus a log of ideas that were dropped. Its
two jobs are to stop work being repeated and to make the true number of
things tried visible, which is what later tests for luck depend on.

**Never broken:** entries are added, never rewritten. Failed, inconclusive
and abandoned work is recorded with the same care as success. No database or
application is used: plain documents the user keeps.

## When to use

- At the end of any research session.
- When an idea is dropped before it reaches a formal strategy.
- Before starting new work: "have I tried this before?"

## When not to use

- Trades, paper or live → `trade-journaling`.
- A register of hypotheses with test criteria → `hypothesis-tracking`.
- Rejecting a specified strategy → `strategy-rejection` (log the result here
  as one line linking to the record).
- A strategy's versions and evidence → `strategy-documentation`.

## Inputs

### Required

| Input | Why it is needed | If missing |
|---|---|---|
| What was done in the session (question, steps, results) | The entry | Ask the user to summarise, or draft from this conversation and ask them to confirm |
| The existing journal, if any | Continuity and the index | Start a new one |

### Optional

| Input | What it improves |
|---|---|
| File names, data versions, code or spreadsheet versions | Reproducibility |
| Links to hypotheses, strategies and reports | Cross-references |

### Data requirements and alternatives

- **If files can be written:** one journal document, plus one rejected-ideas
  document; a new journal file per year if it grows long. **Otherwise:**
  output entries for the user to append, and ask for the latest journal at
  the next session, because the assistant may not remember it.
- **No code execution or browsing:** not needed.

## Workflow

1. **Load the journal** and its index, or start both.
2. **Write the session entry** (Methods): date, question, data and versions,
   steps, results with labels, decisions, next steps, and the **count of
   variants or tests run** in the session.
3. **Link** to hypothesis IDs, strategy IDs and versions, reports and files.
4. **Log dropped ideas** in the rejected-ideas log: idea, date, stage reached
   (thought only, quick look, tested), reason, evidence, reopen condition.
   A quick look counts as a trial: record what was looked at.
5. **Update the index:** topics, instruments, hypotheses and strategies,
   each with entry dates.
6. **Search before new work:** when the user proposes an idea, search the
   index and rejected-ideas log and report any earlier entries.
7. **Running trial count:** keep, per research question, the total number of
   variants tried across sessions; it feeds `multiple-testing-adjustment`.

**Stop and ask the user when:** an entry would contradict an earlier one
(add a correction entry that links to it, after the user confirms); or the
user asks to delete an entry (explain why the record is kept; a deletion,
if they insist, is itself logged).

## Methods and decision criteria

**Session entry fields:** entry ID (date plus number), date written, question,
data used (source, period, version, label), method, variants or tests run
(count), results (labelled), decisions, next steps, links.

**Rejected-idea fields:**

| Field | Content |
|---|---|
| Idea ID and date | |
| Idea | One sentence |
| Stage reached | Thought only / quick look / tested |
| Reason | Not supported by evidence / evidence against / impractical (costs, data, capacity) / superseded / not pursued (no reason) |
| Evidence | Link to entries or files; "none" if none |
| Variants tried | Count |
| Reopen only if | A specific, observable change |

"Rejected for lack of evidence" and "shown not to work" are different reasons
and are never merged.

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- Record the time each entry was written; notes written later are marked as
  such.
- Keep the trial count honest: every variant looked at counts, including
  ones dropped after a glance.
- No personal account details, passwords or keys in the journal.

## Output

1. **New session entry** (or entries) ready to append.
2. **Rejected-ideas log** additions.
3. **Index** changes.
4. **Earlier related entries** found by the search, if any.
5. **Running trial count** for the questions touched.

## Limitations and failure conditions

- The journal holds only what is written into it; unrecorded work stays
  invisible and the trial count understates the truth.
- The assistant may not remember earlier sessions; the user's saved copy is
  the record.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `hypothesis-tracking`, `evidence-ledger`, `strategy-rejection`,
  `strategy-documentation`, `multiple-testing-adjustment`
