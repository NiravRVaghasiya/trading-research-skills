---
name: research-audit
description: Audits a finished piece of research - report, analysis, forecast note, strategy write-up or thesis - by tracing each key claim to its evidence, checking provenance, data labels and freshness, recomputing a sample of figures, testing method fit and reproducibility, looking for look-ahead, survivorship, selection and hidden multiple testing, and flagging overstated language and missing elements; ends with findings by severity and one verdict (Supported, Supported with qualifications, Not supported, Cannot assess). Use when a user asks "check this report", "audit this research", "is this analysis sound?", "review before I send it", or "can I trust this conclusion?". Not for backtests in depth (backtest-audit), writing the report (research-report-writing) or verifying a single news claim (source-verification).
license: MIT
metadata:
  version: "0.1.0"
---

# Research Audit

Produces a **research audit**: how far the conclusion of a piece of research
is supported by what the research actually shows. It reads the work as a
sceptical outsider: every key claim must trace to evidence in the document or
its stated sources.

**Never broken:** the audit separates what it checked from what it could
not check. A claim it could not verify is *Not verifiable*, never "correct".
When the same assistant wrote the research, the audit says so and its
verdict is labelled *Self-review*.

## When to use

- Before a report is shared or relied on.
- When a user receives research from someone else and asks how far to trust
  it.
- As the review step requested by a coordinator or role.

## When not to use

- The research is a backtest and the backtest is the main evidence →
  `backtest-audit` (this skill may wrap its result).
- Checking one news claim or quotation → `source-verification`.
- Writing or rewriting the report → `research-report-writing`.

## Inputs

### Required

| Input | Why it is needed | If missing |
|---|---|---|
| The research document | What is audited | Stop |
| Its version or date | Ties the audit to one text | Record the date received |
| Who produced it, if known | Sets the independence level | Record *Unknown author* |

### Optional

| Input | What it improves |
|---|---|
| Underlying data, code, spreadsheets | Recomputation |
| Cited sources | Claim tracing |
| The reader's decision | Which claims matter most |

### Data requirements and alternatives

- **No file access:** the user pastes the document and any data excerpts.
- **No code execution:** recompute a sample of figures by hand or with
  spreadsheet formulas; say which were recomputed.
- **No browsing:** citations are checked only against what the user
  supplies; the rest are *Not verifiable*.

## Workflow

1. **Scope.** Record the document, version, date received, author,
   independence level (Methods) and the question the research claims to
   answer.
2. **Extract key claims:** the conclusion and the three to ten claims it
   rests on, each quoted or closely paraphrased with its location.
3. **Trace each claim** to its evidence: in-document figure, cited source,
   calculation, assumption, or nothing. Record the evidence type and data
   label.
4. **Check the required elements:** date and scope, sources and provenance,
   data period and freshness, methodology, assumptions, results,
   limitations, risks, missing information, citations. Missing ones are
   findings.
5. **Recompute a sample** of figures (at least the headline number and two
   others, where data allow). Record each as Matches, Differs (by how much)
   or Not recomputable.
6. **Method fit.** Does the method answer the question? Is the sample long
   enough? Are the right comparisons made (benchmark, base rate, peers)?
7. **Bias checks:** look-ahead (data used before it was available);
   survivorship (only surviving companies, funds or strategies); selection
   (period, peers or examples chosen to fit); hidden multiple testing
   (variants tried but not reported); confirmation (no disconfirming
   evidence sought); stale data.
8. **Language check:** overstated certainty, promises, unlabelled forecasts,
   simulations described as performance.
9. **Classify findings** by severity and **set the verdict** (Methods).
10. **List the fewest actions** that would most raise the verdict.

**Stop and ask the user when:** the document's conclusion cannot be
identified; or the audit would require data the user says exists but has not
supplied.

## Methods and decision criteria

| Independence level | Meaning |
|---|---|
| Independent | Auditor did not produce the research |
| Self-review | Same assistant or person; label the verdict *Self-review* |
| Unknown | Author unknown |

| Severity | Meaning |
|---|---|
| Critical | The conclusion does not follow if this is right (for example look-ahead in the main result, a recomputed headline that differs materially) |
| Major | The conclusion is weaker than stated (missing costs, no uncertainty, stale data, untraced key claim) |
| Minor | Presentation or completeness; the conclusion stands |

| Verdict | Rule |
|---|---|
| Supported | No critical or major findings; key claims traced |
| Supported with qualifications | No critical findings; major findings stated with their effect |
| Not supported | At least one critical finding |
| Cannot assess | Key claims not traceable or main evidence not supplied |

"Materially" for a recomputed figure: a difference that changes the
conclusion's direction or a stated threshold; by default, more than 5% of the
reported value. The user can change this.

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- Each finding cites its location in the document and the evidence.
- Distinguish "wrong" from "not shown": absence of evidence is a finding
  about the document, not proof the claim is false.
- Do not substitute the auditor's own view of the market for the audit.
- The verdict is about the research's support for its conclusion, not about
  whether anyone should act on it.

## Output

**Research audit report** (fits `templates/research-audit.md` in the full
repository)

1. **Verdict,** independence level and the most serious finding.
2. **Scope:** document, version, author, date, question.
3. **Claims table:** claim, location, evidence type, traced (yes, partly,
   no), label.
4. **Required elements:** present, missing, not applicable.
5. **Recomputation table.**
6. **Findings:** severity, location, evidence, effect, remedy.
7. **Not verifiable,** and what would make it so.
8. **Fewest actions** to raise the verdict.
9. **Limitations of the audit.**

## Limitations and failure conditions

- An audit checks support, not truth: well-supported research can still be
  wrong about the future.
- Self-review is weaker than independent review; say so in the verdict.
- Without the underlying data, recomputation is limited to internal
  consistency.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `backtest-audit`, `source-verification`, `data-provenance-freshness`,
  `multiple-testing-adjustment`, `research-report-writing`
- Roles: `agents/research-critic/ROLE.md`
- Templates: `templates/research-audit.md`
