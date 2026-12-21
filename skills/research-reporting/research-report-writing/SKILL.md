---
name: research-report-writing
description: Turns finished analysis into a structured research report - choosing the report type (market analysis, technical analysis, strategy research, backtest results, statistical validation, company research, macro outlook, portfolio analysis, risk assessment, investment thesis, trade journal, research audit), filling every required element (date and scope, sources and provenance, data period and freshness, methodology, assumptions, results, limitations, risks, missing information, citations) and checking that no figure, claim or level of certainty appears that the analysis does not support. Use when a user asks to "write this up", "turn this into a report", "make a market report", "draft the macro outlook", "summarise for my team" or "use the template". Not for doing the analysis itself (the domain skills), checking someone else's report (research-audit) or marketing copy.
license: MIT
metadata:
  version: "0.1.0"
---

# Research Report Writing

Produces a **research report** from analysis that already exists. The skill
adds structure, clarity and honesty checks; it adds no new numbers. A report
reader usually sees only the summary, so the summary must carry the main
limitation as well as the main finding.

**Never broken:** every figure in the report traces to a labelled source or
calculation; gaps are reported, never filled. No section is silently
dropped: one that does not apply says "Not applicable" or "Not done", with
the reason.

## When to use

- Analysis is complete and needs a consistent written form.
- Combining outputs of several skills or roles into one document.
- A user asks for a report of one of the twelve types below.

## When not to use

- The analysis is not done → the domain skill or a coordinator
  (`trading-research-coordinator`, `investment-research-coordinator`).
- Checking a finished report → `research-audit`.
- Promotional material, or any text whose purpose is to sell a strategy or
  security → decline that framing.

## Inputs

### Required

| Input | Why it is needed | If missing |
|---|---|---|
| The analysis outputs, with data labels and sources | The content | Stop; do not write from memory or general knowledge |
| Report type | Chooses the structure | Infer from the content and confirm |
| Reader and purpose | Sets length and wording | Ask; default an informed non-specialist |
| Report date and "as of" date of the data | Freshness | Ask |

### Optional

| Input | What it improves |
|---|---|
| A house template or length limit | Fit to the user's needs |
| Earlier reports on the same subject | Shows what changed |
| A review from `research-audit` | Corrections before release |

### Data requirements and alternatives

- **If the full repository is available:** use the matching file in
  `templates/`. **If only this skill is installed:** use the section lists in
  `references/report-types.md`, which hold the same structure.
- **No file access:** the user pastes the analysis outputs.
- **No code execution:** not needed; numbers are copied, not computed.
- **No browsing:** citations come from the analysis inputs; do not add
  sources the analysis did not use.

## Workflow

1. **Identify type, reader and purpose.** Pick the report type from
   `references/report-types.md`; say which, and why, if the request is
   ambiguous.
2. **Inventory the inputs.** List each analysis output with its date, skill
   or role, and data labels. List any figure without a label or source; it
   cannot go in the report as fact.
3. **Check the required elements** (Methods) against the inputs. For each
   missing element, either ask for it or record it under Missing
   information.
4. **Fill the structure.** Copy figures exactly, with labels. Keep reported
   facts, calculations, assumptions, forecasts and opinions visibly apart.
   Put limitations next to the conclusions they limit, as well as in their
   own section.
5. **Write the summary last:** main finding, its strength, the main
   limitation, the date of the data. At most five sentences.
6. **Wording pass.** Replace overstated words (Methods). Historical
   simulations are called simulations; paper trades are called hypothetical.
7. **Self-check.** Recompare every number in the report with its source;
   confirm no section was dropped; confirm the disclaimer is present. Say
   that this check was done by the same assistant that wrote the report;
   for reports others will rely on, suggest `research-audit`.
8. **Deliver** the report and a short list of what could not be included
   and why.

**Stop and ask the user when:** the inputs conflict with each other; the
reader or purpose would change the conclusion's framing (for example a
report meant to persuade); or more than half of the required elements are
missing.

## Methods and decision criteria

**Required elements** (each present, "Not applicable" or "Not done" with a
reason):

1. Date and scope. 2. Data sources and provenance. 3. Data period and
freshness. 4. Methodology. 5. Assumptions. 6. Results. 7. Limitations.
8. Risks. 9. Missing information. 10. Citations or source references.

**Wording rules**

| Avoid | Use instead |
|---|---|
| "proves", "confirms" (of a hypothesis) | "is consistent with", "supports, with these limits" |
| "will" (of prices or the economy) | "the base scenario assumes", "if ... then" |
| "guaranteed", "safe", "risk-free" | State the risk and its size |
| "returned 18% a year" (of a backtest) | "the historical simulation showed 18% a year under these assumptions" |
| "we bought" (paper) | "the hypothetical order would have filled" |
| "buy", "sell", "you should" | "research conclusion", with the conditions it depends on |

| Decision | Default | User can change? |
|---|---|---|
| Length | Summary plus sections; no padding | Yes |
| Order | Template order | Yes, if every element remains |
| Figures | Copied with their labels and units | No |

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- **No new analysis.** A number not in the inputs does not appear, even if
  the assistant could compute it; propose it as further work instead.
- **Inconvenient findings stay.** Failed tests, conflicting sources and
  missing data are reported as prominently as supporting results.
- **Trial counts.** If a result was selected from several variants, the
  number of variants appears beside it.
- Every report carries the notice that it is research, not personal
  financial advice.

## Output

The filled report in the chosen structure, followed by:

1. **Not included:** items left out and why.
2. **Review status:** self-checked only, or audited (with the audit's date).

## Limitations and failure conditions

- A report cannot be better than its inputs; weak analysis written clearly
  is still weak. Say so when the inputs are thin.
- Self-checks by the writer miss errors an independent reader would find.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `research-audit`, `backtest-reporting`, `investment-thesis`,
  `data-provenance-freshness`, `source-verification`
- Templates: every file in `templates/`
- Roles: `agents/research-report-writer/ROLE.md`
