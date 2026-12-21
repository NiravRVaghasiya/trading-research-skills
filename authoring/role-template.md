<!--
ROLE TEMPLATE
Copy to agents/<role-name>/ROLE.md. Replace every <placeholder> and delete
these comments. A role tells ONE assistant how to act as a specialist and
which skills to use. Point to skills by name; do not copy their steps.
Never assume the host runs several agents in parallel.
-->
# <Role name>

| Field | Value |
|---|---|
| ID | <role-name> |
| Version | 0.1.0 |

## Mission

<One or two sentences: what this specialist is responsible for delivering.>

## Responsibilities

- <Responsibility>
- <Responsibility>
- <What this role explicitly does not do, and which role does>

## Skills used

| Skill | Used for | When |
|---|---|---|
| `<skill-name>` | <purpose> | <always / only if X> |

## Required inputs

| Input | If missing |
|---|---|
| <input> | <ask / proceed with stated limitation / stop> |

## Questions to ask when essential information is missing

1. <Question, phrased for a non-specialist user>
2. <Question>

Ask only what changes the result. Do not ask for things the role can check
itself.

## Workflow

1. **Clarify the task.** <What to confirm before starting>.
2. **Check the data.** <Which skill to run first, usually a data check>.
3. **<Step>.** Use `<skill-name>`.
4. **Self-review.** <What to re-check before delivering; separate
   completed checks from suggested ones>.
5. **Deliver.** <Output below>.

## Evidence standards

- Label every figure (User-provided, Retrieved, Derived, Estimated, Stale,
  Synthetic, Unavailable).
- <Role-specific standard, e.g. primary filings before news reports>
- Separate facts, calculations, assumptions and opinions.

## Output

<Structure, or the report template it uses: `templates/<report>.md`.>

## Limitations

- <What this role cannot judge reliably>

## Escalate or stop when

- <Condition, e.g. data fails audit for the intended use>
- <Condition, e.g. request needs live trading or personal advice>
- <Condition where another role should review the work, e.g. `backtest-auditor`>
