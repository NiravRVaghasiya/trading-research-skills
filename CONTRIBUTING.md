# Contributing

This bundle is written content, not software. A contribution is a new or
improved skill, strategy, role, reference, template or example. Read
[README.md](README.md) first for the product boundaries.

## 1. Never add

- Installers, a command-line tool, a Python package, `pyproject.toml`,
  package metadata, entry points or launchers.
- Applications, servers, databases or a required calculation engine.
- Anything that places live orders or connects to a broker account.
- A required API key, account or subscription for a core workflow.
- Empty or placeholder files. Add a file only when it has real content.

**Optional scripts** may sit inside one skill's own `scripts/` folder when
they clearly improve that workflow. The `SKILL.md` must still explain how to
do the task without the script.

## 2. Content rules

**Data honesty.** Never invent prices, financial statements, news,
quotations, citations, timestamps or market events. If evidence is missing,
say what is missing.

**Data labels.** Every figure an output relies on carries one of these labels:

| Label | Meaning |
|---|---|
| User-provided | Supplied by the user in a file or message |
| Retrieved | Fetched by the assistant from a named source, with access date |
| Derived | Calculated from labelled inputs, with the method shown |
| Estimated | An assumption or judgement, with the reasoning shown |
| Stale | Older than the analysis needs; give its date |
| Synthetic | Made up for illustration; never mixed with real data unlabelled |
| Unavailable | Needed but not obtained |

**Facts versus interpretation.** Keep reported facts, calculations,
assumptions, forecasts and opinions visibly separate.

**Conflicting evidence.** When two sources disagree, prefer the primary or
higher-ranked one, report both figures and the gap, and never average them or
drop one silently.

**Paper-trading labels.** Every paper-trading output is headed
**PAPER - hypothetical, no order sent**; user-reported live trades are
labelled LIVE and never combined with paper results.

**No performance promises.** Never state or imply guaranteed returns, or that
a backtest or catalogue entry shows future profitability. A strategy is
"defined", not "validated", until validation evidence is recorded.

**Provider independence.** Universal content does not name a required AI
vendor, model, tool name or runtime. Describe capabilities generically
("if you can run code", "if you can read the file") and always give a path
for when the capability is missing.

**No invented capabilities.** Do not claim a host can browse, run code, read
files or run parallel agents. Say "if available".

**Third-party material.** Contribute only text, data and images you have the
right to license under MIT. Explain published methods in your own words and
cite the source. Do not paste copyrighted text, paid research or proprietary
datasets. Real market data in examples needs a source and licence note, or
must be replaced with labelled synthetic data.

**Plain language.** Write for a careful non-programmer. Define jargon the
first time it appears in a file.

## 3. Naming

| Item | Rule | Example |
|---|---|---|
| Skill folder and `name` | lowercase letters, digits and single hyphens; 1-64 characters; no leading, trailing or double hyphen; **identical to the folder name**; unique across the whole repository | `data-quality-audit` |
| Skill category folder | one of the folders listed in [skills/README.md](skills/README.md) | `skills/market-data/` |
| Strategy file | `strategies/<family>/<strategy-id>.md`; the strategy ID follows the skill name rule | `strategies/trend-following/sma-crossover.md` |
| Role folder | `agents/<role-name>/ROLE.md` | `agents/risk-manager/ROLE.md` |
| Reference | `references/<domain>/<topic>.md` | `references/risk-management/value-at-risk.md` |
| Template | `templates/<report-type>.md` | `templates/backtest-report.md` |
| Example | `examples/<area>/<example-name>.md` | `examples/backtesting/sma-crossover-synthetic.md` |

Skill names must be unique across categories because users copy skill folders
into a single skills directory, where two folders with one name would clash.

## 4. Skill metadata

`SKILL.md` starts with YAML frontmatter. Use only these fields, all defined
by the open Agent Skills specification (see [COMPATIBILITY.md](COMPATIBILITY.md)):

```yaml
---
name: data-quality-audit
description: Audits a user-supplied market price file for missing sessions, duplicate timestamps, invalid OHLC values and other defects, and reports them without changing the data. Use when ... Do not use when ...
license: MIT
metadata:
  version: "0.1.0"
---
```

- `name` and `description` are required. The description is at most 1024
  characters, says what the skill does and when to use it and not use it,
  and contains the words a user would actually type.
- `license` and `metadata.version` are required by this project.
- `metadata` values are strings, so quote the version.
- Do not add platform-specific fields (for example tool permissions, model
  choice or invocation flags) to universal skills. Some hosts reject unknown
  fields on upload.

Strategies, roles, references, templates and examples are not skills: they
have no frontmatter requirement. They state their ID and version in a short
header block, defined in each folder's README.

## 5. Cross-references

- **Inside a skill**, link to its own files with paths relative to the skill
  folder: `references/ohlc-checks.md`. Keep links one level deep from
  `SKILL.md`.
- **Anything the skill needs to do its job lives inside the skill folder.**
  A skill is often copied on its own, and links outside its folder will then
  break.
- **Outside the skill folder**, write repository-relative paths as plain text
  in a "Related" section, for example `references/risk-management/value-at-risk.md`
  or skill `drawdown-analysis`. Mark these as optional further reading. The
  skill must work without them.
- Roles, strategies, templates and examples may link to anything with normal
  relative Markdown links, because they are read inside the repository.
- When you rename or move a file, search the repository for its old path and
  update every link in the same change.

## 6. Versioning

The repository uses [Semantic Versioning](https://semver.org/), recorded in
[CHANGELOG.md](CHANGELOG.md). Each skill, strategy and role also has its own
version.

| Change | Bump |
|---|---|
| Changes the meaning of outputs, required inputs, decision rules or strategy rules | Major (1.0.0 → 2.0.0) |
| Adds a step, check, section or optional input without breaking earlier use | Minor (1.0.0 → 1.1.0) |
| Fixes wording, typos, links or an error that does not change the workflow | Patch (1.0.0 → 1.0.1) |

Content starts at `0.1.0`. It reaches `1.0.0` only after an independent
review (section 7). A strategy whose rules change gets a major bump, because
past research no longer applies to it.

Add every user-visible change to the `[Unreleased]` section of the changelog.

## 7. Writing and review

Write new content from the templates in [authoring/](authoring/README.md),
which also explains the quality bar and how to split detail between
`SKILL.md` and `references/`.

Every change is reviewed with
[authoring/skill-review-checklist.md](authoring/skill-review-checklist.md)
by a second person, or as a separate review pass, before it is merged.

Before each release, repeat the release audit recorded in
[ROADMAP.md](ROADMAP.md#final-audit-milestone-15): the structural checks,
recomputing every worked figure that changed, checking new citations, the
PAPER-label and safety searches, and the product-boundary search. Record the
date, the reviewer and what was not checked.

Report problems or proposals as issues on the repository before large changes.
