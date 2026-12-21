---
name: hypothesis-tracking
description: Keeps a register of research hypotheses in a plain document - ID, statement, mechanism, prediction, pass, fail and inconclusive criteria fixed before testing, status (Proposed, Pre-registered, Testing, Supported provisionally, Refuted, Inconclusive, Abandoned), linked tests and the running count of trials per hypothesis family - so criteria cannot drift after results are seen and the number of ideas tested stays visible. Use when a user asks to "track my hypotheses", "what am I testing?", "update the status of this hypothesis", "pre-register this test" or "how many ideas have I tested?". Not for writing one hypothesis well (strategy-hypothesis), a general research log (research-journal) or weighing evidence for a claim (evidence-ledger).
license: MIT
metadata:
  version: "0.1.0"
---

# Hypothesis Tracking

Keeps the **hypothesis register**: every hypothesis under research, its test
criteria written before testing, its status, and the tests linked to it. The
register's job is to make two things visible that research otherwise hides:
criteria that moved after results arrived, and how many hypotheses were tried
to find the ones that "worked".

**Never broken:** pass, fail and inconclusive criteria are fixed before any
test result is seen. Changing them creates a new hypothesis that links to the
old one; the old one keeps its status. No status means "proven".

## When to use

- Several ideas are being researched at once.
- Before a test: to fix the criteria in writing.
- After a test: to update the status against the fixed criteria.
- When counting trials for `multiple-testing-adjustment`.

## When not to use

- Writing a single hypothesis with its mechanism and null →
  `strategy-hypothesis` (then register it here).
- Session notes → `research-journal`.
- Collecting evidence for and against a claim → `evidence-ledger`.

## Inputs

### Required

| Input | Why it is needed | If missing |
|---|---|---|
| Hypothesis statement and its prediction | What is tracked | Ask; send to `strategy-hypothesis` if vague |
| Criteria (for pre-registration) | Fixes the test | Ask; status stays *Proposed* until written |
| The existing register, if any | IDs and trial counts | Start one |

### Optional

| Input | What it improves |
|---|---|
| Test results with dates and versions | Status updates |
| Family (group of related hypotheses, e.g. "short-term reversal") | Trial counts per family |

### Data requirements and alternatives

- **If files can be written:** one register document. **Otherwise:** output
  the changed rows for the user to save, and ask for the latest register at
  the next session.
- **No code execution or browsing:** not needed.

## Workflow

1. **Load or start the register.**
2. **Add a hypothesis** with ID (for example H-2026-007), family, statement,
   mechanism, prediction, date proposed. Status *Proposed*.
3. **Pre-register** before testing: data and period (including reserved
   data), method, primary metric, pass, fail and inconclusive criteria,
   number of variants allowed. Record the date fixed. Status
   *Pre-registered*.
4. **Start a test:** link the test ID and data version. Status *Testing*.
5. **Record each result** against the fixed criteria only. Status follows
   the transition rules (Methods). Increase the family's trial count by
   every variant run, including those not reported.
6. **Criteria changes:** if the user wants different criteria after seeing
   results, create a new hypothesis (H-...-007b) linked to the parent, mark
   it as formed after seeing data, and keep the parent's result.
7. **Review the register:** hypotheses stuck in *Testing* for longer than
   the user's review period, families with many trials and few supported
   results, and *Supported provisionally* hypotheses with no reserved-data
   test.

**Stop and ask the user when:** a test result arrives for a hypothesis with
no fixed criteria (record it, but the status can only be *Inconclusive -
criteria not fixed*); or the user wants to edit criteria in place.

## Methods and decision criteria

| From | To | When |
|---|---|---|
| Proposed | Pre-registered | Criteria, data and method written and dated |
| Pre-registered | Testing | Test started on the stated data |
| Testing | Supported provisionally | Pass criteria met on the planned test, including any reserved data |
| Testing | Refuted | Fail criteria met |
| Testing | Inconclusive | Neither met, or the test was invalid |
| Any | Abandoned | Stopped without a result; reason recorded |
| Supported provisionally | Refuted or Inconclusive | Later tests meet fail criteria or invalidate the earlier one |

*Supported provisionally* is the strongest status. It means the planned test
passed, not that the effect is real or will persist.

**Trial count per family** = all variants run across all hypotheses in the
family, whether or not reported. Report it beside every *Supported* result.

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- Every date in the register is the date the entry was written, not the
  date it is about.
- Hypotheses formed after seeing the data are marked as such; they need new
  data to test.
- Refuted and abandoned hypotheses stay in the register.

## Output

1. **Register table:** ID, family, statement, status, date criteria fixed,
   tests, trial count, last updated.
2. **Changes made** in this session.
3. **Review flags** from step 7.
4. **Family trial counts.**

## Limitations and failure conditions

- The register proves nothing about timing by itself: dates are as honest as
  the person writing them. Saving dated copies helps.
- Trial counts are only as complete as the variants recorded.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `strategy-hypothesis`, `research-journal`,
  `multiple-testing-adjustment`, `out-of-sample-validation`,
  `strategy-rejection`
