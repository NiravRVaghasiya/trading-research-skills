---
name: research-decision-review
description: Keeps a decision log and reviews past research decisions - what was decided, the options considered, the information available and missing at the time, the expected outcomes, the rule or reason used and who decided - then judges each decision by the information it had (not by its outcome), separates decision quality from luck, checks whether stated decision rules were followed, and finds recurring process faults across decisions. Use when a user asks "was that the right call?", "review my research decisions", "why did we drop that idea?", "keep a decision log", "what do my past decisions have in common?" or wants a post-mortem of a research choice. Not for single trades (trade-review), scoring probability forecasts (forecast-outcome-review) or a strategy's rejection record (strategy-rejection).
license: MIT
metadata:
  version: "0.1.0"
---

# Research Decision Review

Keeps the **decision log** and produces a **decision review**. Research is a
chain of decisions: which idea to test, which data to use, when to stop,
what to report. Reviewing them by outcome alone teaches the wrong lessons,
because good decisions sometimes turn out badly. This skill judges each
decision by what was known when it was made.

**Never broken:** a decision is judged against the information recorded at
the time. Information that arrived later is listed separately and never
used to call the decision "obviously wrong".

## When to use

- Recording a significant research decision as it is made.
- Periodic review of past decisions.
- After a surprising result, before drawing a lesson from it.

## When not to use

- A trade → `trade-review`.
- Scoring forecasts → `forecast-outcome-review`.
- Formally rejecting a strategy → `strategy-rejection` (log the decision
  here too).

## Inputs

### Required

| Input | Why it is needed | If missing |
|---|---|---|
| The decision record, or the user's account of it with dates | What is reviewed | Ask; a decision reconstructed later is marked *Reconstructed* and is weaker evidence |
| What happened afterwards | The outcome | Ask; review can still cover process |

### Optional

| Input | What it improves |
|---|---|
| Research journal, evidence ledger, hypothesis register entries from the time | Evidence of what was known |
| The decision rules in force (for example pass criteria, risk limits) | Compliance check |

### Data requirements and alternatives

- **If files can be written:** one decision log document. **Otherwise:**
  output entries for the user to save.
- **No code execution or browsing:** not needed.

## Workflow

1. **Log decisions as they are made** (Methods): one entry per decision.
2. **For a review, reconstruct the information set:** from entries dated
   before the decision, list what was known, what was assumed and what was
   known to be missing. Mark *Reconstructed* where it comes from memory.
3. **List what arrived later,** apart.
4. **Check the rule:** was a decision rule in force (pass criteria, a stop
   condition, a limit)? Was it followed? If not, was the exception recorded
   with a reason at the time?
5. **Judge the decision quality** on the information set (Methods): were
   the options reasonable, the missing information sought where cheap, the
   expected outcomes stated, the rule followed?
6. **Compare outcome with expectation:** inside the expected range, outside
   it, or not stated.
7. **Classify** decision quality and outcome together (Methods).
8. **Patterns across decisions:** repeated faults (for example stopping
   early after good results, skipping reserved data, ignoring contrary
   evidence). Report a pattern only when it appears in three or more
   reviewed decisions (default).
9. **Process changes:** each linked to its evidence; changes to decision
   rules are written as proposals for the user to adopt.

**Stop and ask the user when:** no record from the time exists and the
review would rest entirely on memory (proceed only with the *Reconstructed*
label and say so); or the user wants the review to assign blame to a person
(the review covers decisions and process).

## Methods and decision criteria

**Decision entry fields:** ID, date and time, decision, options considered,
information used (links), information known to be missing, assumptions,
expected outcome or range, rule or reason, who decided, review date.

| | Outcome as expected or better | Outcome worse than expected |
|---|---|---|
| **Sound decision** | Confirms the process, weakly | Bad luck or an unknowable risk; keep the process |
| **Unsound decision** | Good luck; the process still needs fixing | Avoidable; fix the process |

A decision is **sound** if, on the information set: reasonable options were
considered, cheap missing information was sought, expected outcomes were
stated, and any rule in force was followed or the exception recorded.

| Decision | Default | User can change? |
|---|---|---|
| Pattern threshold | 3 decisions | Yes |
| Review date | 3 months after the decision, or when the outcome is known | Yes |

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- **Hindsight bias:** keep the "known later" list apart and never cite it as
  a missed signal unless it was available and cheap at the time.
- **Outcome bias:** good outcomes from unsound decisions are reported as
  luck.
- **Survivorship:** review decisions that led nowhere (dropped ideas) as
  well as ones that led to results.

## Output

1. **Summary:** decisions reviewed, classes, main pattern, proposed process
   changes.
2. **Decision table:** ID, date, decision, sound or unsound (with the
   reason), outcome versus expectation, class.
3. **Per decision:** information set, known later, rule check.
4. **Patterns** with the decisions that show them.
5. **Process-change proposals.**
6. **Limitations,** including how many decisions were reconstructed.

## Limitations and failure conditions

- Reconstructed decisions are biased by what is known now; label them and
  weigh them less.
- A few decisions cannot separate skill from luck; patterns need repeats.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `research-journal`, `evidence-ledger`, `hypothesis-tracking`,
  `forecast-outcome-review`, `trade-review`, `strategy-rejection`
