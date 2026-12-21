# Authoring standard

This folder is for **contributors**. It holds the blank templates used to
write new content and the checklist used to review it. Nothing here is loaded
by an AI assistant during research.

> `templates/` (at the repository root) holds **report** templates that
> skills fill in for users. `authoring/` holds templates for **writing the
> bundle itself**. Keep the two apart.

| File | Use it to write |
|---|---|
| [skill-template.md](skill-template.md) | A new skill (`skills/<category>/<name>/SKILL.md`) |
| [strategy-template.md](strategy-template.md) | A strategy definition (`strategies/<family>/<id>.md`) |
| [role-template.md](role-template.md) | A specialist role (`agents/<role>/ROLE.md`) |
| [reference-template.md](reference-template.md) | A reference document, shared or skill-local |
| [example-template.md](example-template.md) | A worked example (`examples/<area>/<name>.md`) |
| [skill-review-checklist.md](skill-review-checklist.md) | Reviewing any new or changed content |

The finished skill
[`skills/market-data/data-quality-audit/`](../skills/market-data/data-quality-audit/SKILL.md)
shows the standard applied in full. Read it before writing your first skill.

## The quality bar

A skill must do more than tell an assistant to "analyse" something. It must
give:

1. **A workflow:** numbered steps a careful analyst would actually follow,
   including when to stop and ask the user.
2. **Required evidence:** what data is needed, how to label it, and what to
   do when it is missing.
3. **Methods:** the calculations or judgement rules, with units and
   assumptions, specific enough that two assistants would do the same thing.
4. **Checks:** bias, sanity and quality controls, and how to tell "checked
   and passed" from "not checked".
5. **A deliverable:** the exact output structure.

If a section could be pasted unchanged into an unrelated skill, it is too
generic. Make it specific or remove it.

## Progressive disclosure

Assistants read only each skill's `name` and `description` until the skill
is needed, then read `SKILL.md`, then open other files only when a step
points to them. Write for that:

- **`description`** (≤1024 characters): what the skill does, when to use it
  and when not to, in the words a user would type. This decides whether the
  skill is ever used.
- **`SKILL.md`** (under 500 lines): the workflow and decision rules. Enough
  to do the task correctly in the common case.
- **`references/` inside the skill**: long check catalogues, formulas,
  thresholds, spreadsheet formulas, edge cases. Each file covers one topic.
  `SKILL.md` names the file at the step that needs it ("for thresholds see
  `references/check-catalogue.md`"), so the assistant opens it only then.
- **Root `references/`**: optional depth shared across many items. Never
  required to complete a skill.

Never tell an assistant to read a whole folder or the whole reference
library.

## Writing for every host

- Describe capabilities, not products: "if you can run code", "if you can
  read the file", "if you can browse".
- Give the fallback for each: pasted data, spreadsheet formulas the user can
  run, manual checks on small samples, or a clear statement that the step
  cannot be done.
- Do not refer to a vendor's tool names, models or features in universal
  content.
- Spreadsheet formulas: use functions common to current spreadsheet
  programs, say which need array entry, and note that decimal-comma locales
  use `;` between arguments.
