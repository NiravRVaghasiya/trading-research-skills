# Review checklist

Use this for every new or changed item. The reviewer should not be the
author, or should do the review as a separate pass after a break. Copy the
relevant parts into the pull request or review notes and record the result.

Mark each line **Pass**, **Fail** or **N/A**, with a short note for every
Fail.

## A. All content

- [ ] Real content of the right type, in the right folder. No empty or placeholder files.
- [ ] Follows its template in `authoring/`; every `<placeholder>` and template comment removed.
- [ ] Names, IDs and version follow [CONTRIBUTING.md](../CONTRIBUTING.md) sections 3, 4 and 6.
- [ ] No invented prices, financials, news, quotations, citations, dates or events.
- [ ] Every figure in examples carries a data label; synthetic data is named as synthetic.
- [ ] Formulas state units, frequency and assumptions, and the reviewer has checked them.
- [ ] No promise or implication of profit; backtests described as historical simulation.
- [ ] No vendor, model or tool name is required; capability wording is generic.
- [ ] Third-party material is cited, in the author's own words, and licence-compatible.
- [ ] Links resolve. Any outside a skill's own folder are marked optional.
- [ ] Does not duplicate or contradict existing content (search for overlapping skills).
- [ ] Plain language; jargon defined on first use.
- [ ] CHANGELOG and ROADMAP coverage matrix updated.

## B. Skills (in addition to A)

**Format**
- [ ] File is `SKILL.md`; frontmatter starts on line 1.
- [ ] `name` equals the folder name: lowercase, digits, single hyphens, 1-64 characters, unique in the repository.
- [ ] `description` ≤1024 characters; says what, when to use and when not to; uses words a user would type.
- [ ] Only `name`, `description`, `license`, `metadata` in frontmatter.
- [ ] `SKILL.md` under 500 lines; long detail moved to `references/`.

**Usefulness**
- [ ] Solves one specific task; "When not to use" names the better alternative.
- [ ] Required inputs say what happens if each is missing.
- [ ] Workflow is numbered, concrete and includes when to stop and ask the user.
- [ ] Methods are specific enough that two assistants would do the same thing; defaults stated and changeable.
- [ ] Output structure is defined precisely.
- [ ] A competent analyst would learn something or save time from it. It is not a generic "analyse X" prompt.

**Evidence and safety**
- [ ] Requires data labels and separates facts, calculations, assumptions and opinions.
- [ ] Distinguishes "checked and passed" from "not checked".
- [ ] Names the task-specific biases (look-ahead, survivorship, snooping...) and how to check them.
- [ ] Never modifies source data silently; transformations are proposed and logged.
- [ ] Limitations and failure conditions say what the assistant must tell the user.
- [ ] Does not give personalised advice from incomplete information.

**Portability**
- [ ] Works from user-provided data alone, with no account or API key.
- [ ] Gives a path for no file access, no code execution and no browsing.
- [ ] Usable when copied alone: everything needed is inside the skill folder.
- [ ] Scripts, if any, are optional and the workflow works without them.
- [ ] References are pointed to at the step that needs them, one level deep.

## C. Strategies (in addition to A)

- [ ] Every required section of the strategy template is filled.
- [ ] Signal, sizing, portfolio constraints and execution are separate sections.
- [ ] Rules are exact enough to code identically; signal timing and earliest execution are stated.
- [ ] Status is *Defined* unless linked evidence supports otherwise.
- [ ] Weaknesses, failure conditions and benchmarks are given.

## D. Roles (in addition to A)

- [ ] Points to skills by name instead of restating them.
- [ ] Works as a single-assistant workflow; no assumed parallel agents.
- [ ] Questions for missing information and escalation conditions are present.

## E. References, templates and examples (in addition to A)

- [ ] Reference: one topic; worked calculation checks out; sources real and checked.
- [ ] Template: includes date, scope, sources, data period, method, assumptions, results, limitations, risks, missing information.
- [ ] Example: label block complete; every number reproducible from what is shown.

## Review record

| Field | Value |
|---|---|
| Item and version | |
| Reviewer | |
| Date | |
| Result | Approve / Approve after changes / Revise and re-review |
| Fails and notes | |
