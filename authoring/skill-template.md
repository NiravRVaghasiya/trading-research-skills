---
name: <skill-name>
description: <What it does, in one or two sentences with concrete nouns (data types, checks, outputs). Use when <situations, in user words>. Not for <near-miss tasks>. Max 1024 characters.>
license: MIT
metadata:
  version: "0.1.0"
---

<!--
SKILL TEMPLATE
1. Copy this file to skills/<category>/<skill-name>/SKILL.md.
2. Replace every <placeholder>. Delete every HTML comment like this one.
   Frontmatter (the block between the --- lines) must stay on line 1.
3. Delete a section only when it truly does not apply.
4. Keep the result under 500 lines; move detail into references/.
Rules: CONTRIBUTING.md sections 3-6. Review: authoring/skill-review-checklist.md.
-->

# <Skill title>

<One paragraph: what the skill produces, for whom, and why it matters. State
the main rule the assistant must never break in this task, if there is one.>

## When to use

- <Situation 1, as a user would describe it>
- <Situation 2>

## When not to use

- <Near-miss task> → use `<other-skill-name>` instead.
- <Task outside the bundle's scope, e.g. live order placement> → say this
  bundle does not do it.

## Inputs

### Required

| Input | Why it is needed | If missing |
|---|---|---|
| <input> | <reason> | <ask the user / proceed with a stated limitation / stop> |

### Optional

| Input | What it improves |
|---|---|
| <input> | <effect on the result> |

### Data requirements and alternatives

<!-- Minimum fields, frequency and history. Then one line per missing
capability: -->
- **No file access:** <what the user can paste instead, and how the result
  is limited>.
- **No code execution:** <spreadsheet formulas the user can run, manual
  checks feasible on small samples, or which steps cannot be done>.
- **No browsing:** <the skill works from user-provided material; external
  sources are optional>.

## Workflow

<!-- Numbered, imperative steps. Each step: what to do, what to check, what
to record. Point to references/ at the step that needs it. -->

1. **<Step name>.** <Action>. Record <what>.
2. **<Step name>.** <Action>. For detail see `references/<file>.md`.
3. ...

**Stop and ask the user when:** <conditions where guessing would make the
result unreliable>.

## Methods and decision criteria

<!-- The formulas or rules used, with units, frequency and assumptions.
Defaults must be stated as defaults and be changeable by the user. -->

| Decision | Rule | Default | User can change? |
|---|---|---|---|
| <decision> | <rule> | <value> | Yes |

## Quality and risk controls

- Label every figure: User-provided, Retrieved, Derived, Estimated, Stale,
  Synthetic or Unavailable.
- Report what was **not** checked, separately from what passed.
- <Task-specific bias checks: look-ahead, survivorship, data snooping...>
- <Task-specific sanity checks>
- Never <the main prohibited behaviour for this task>.

## Output

<!-- The exact structure of the deliverable. Use a report template from
templates/ if one fits; otherwise define it here. -->

1. **Summary:** <what it contains>
2. **<Section>:** <what it contains>
3. **Limitations and open questions.**

## Limitations and failure conditions

- <When the result is unreliable, and what the assistant must say then>

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `<skill-name>`
- References: `references/<domain>/<topic>.md`
- Roles: `agents/<role>/ROLE.md`
