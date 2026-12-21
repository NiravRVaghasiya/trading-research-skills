---
name: company-overview
description: Builds a sourced starting profile of a listed company - legal identity, listings, what it sells, segments, geography, fiscal year, reporting currency and accounting standard, ownership, recent material events - together with an inventory of the primary documents available and a list of what is unknown. Use when a user says "tell me about company X", "start research on this stock", "what does this company do?" or before any deeper fundamental work. Not for judging how the business makes money (business-model-analysis), analysing the financial statements (financial-statement-analysis) or deciding whether to invest (investment-thesis).
license: MIT
metadata:
  version: "0.1.2"
---

# Company Overview

Produces a **company profile and source inventory**: who the company is, what
it does, how it reports, and which documents the later analysis will rest on.
Most errors in company research start here: the wrong share class, a stale
segment structure, a fiscal year mistaken for a calendar year.

**Never broken:** every fact carries its source and date. A fact that cannot be
sourced is written as *Unknown*, never filled from memory.

## When to use

- The first step of any company research.
- A user names a company and asks what it does.
- Checking that a set of documents refers to one entity, one share class and
  one reporting basis.

## When not to use

- How the company earns its money → `business-model-analysis`.
- Numbers and trends → `financial-statement-analysis`.
- A view on the shares → `investment-thesis`.

## Inputs

### Required

| Input | If missing |
|---|---|
| Company name, and ticker or exchange if known | Ask; names are often shared by unrelated companies |
| Documents: annual report, latest interim report, or permission to look them up | Without either, deliver a list of documents to obtain and stop |

### Optional

| Input | What it improves |
|---|---|
| Identifier such as an ISIN or the regulator's company number | Removes ambiguity |
| The user's purpose (screening, deep research, a single question) | How far to go |
| Date the analysis should be "as of" | Avoids mixing old and new facts |

### Data requirements and alternatives

- **Can browse:** use primary sources first (`references/source-hierarchy.md`).
  Record the address and access date of each.
- **No browsing:** work only from documents the user supplies, and say that
  anything published since may be missing.
- **No file access:** the user pastes the relevant pages; record which pages.
- Training-data knowledge of a company is not a source. It may suggest where to
  look, and is labelled *Unknown* until confirmed.
- **No code execution:** not needed; the work is reading documents and
  recording sources.

## Workflow

1. **Fix the entity:** legal name, listing(s), share classes, identifier. If the
   name matches several companies, stop and ask.
2. **Set the as-of date** and the latest reporting period available.
3. **Build the source inventory:** document, period covered, publication date,
   audited or not, where obtained.
4. **Record the reporting basis:** fiscal year end, reporting currency, units,
   accounting standard, auditor and audit opinion.
5. **Describe what it sells** in the company's own segment structure, with each
   segment's share of revenue and operating profit for the latest year.
6. **Geography and customers:** revenue by region; any customer the company
   discloses as material.
7. **Ownership and capital structure:** shares outstanding (date), share
   classes and voting rights, large holders as disclosed, net debt at the last
   balance sheet date.
8. **Material events** in the last two to three years: acquisitions, disposals,
   restatements, auditor changes, changes of chief executive or finance
   director, segment reorganisations. Each with date and source.
9. **List what is unknown** and what document would answer it.

**Stop and ask the user when:** the entity is ambiguous, documents conflict on
a basic fact, or the latest report is over 12 months old.

## Methods and decision criteria

| Decision | Rule | Default |
|---|---|---|
| Which source wins when two disagree | Higher in the source hierarchy; if equal, the later one; report both | Yes, always report the conflict |
| Latest period | The most recent audited annual report, plus later interim reports | Interim figures marked unaudited |
| Segment data | Company's own definitions; note any change of definition | Do not rebuild old segments without saying so |
| Freshness | Flag any fact older than the latest report | *Stale* with its date |

**Basic consistency checks:** segment revenues add up to group revenue (state
eliminations); share count date matches the price date used later; currency of
the listing may differ from the reporting currency.

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- **Evidence types.** Mark every statement as *Reported fact*, *Reported
  figure* (as published: document, period, publication date, currency,
  units), *Calculated*, *Assumption*, *Forecast* (whose, and dated),
  *Interpretation* or *Unknown*.
- Do not describe news coverage as a company disclosure.
- Never write management quotations unless copied from a cited document, and
  keep them short.
- Do not present the profile as a recommendation.

## Output

1. **Profile table:** entity, listings, identifier, fiscal year end, currency,
   units, standard, auditor, as-of date.
2. **What it sells:** segments with revenue and profit shares.
3. **Geography and material customers.**
4. **Ownership and capital structure.**
5. **Material events** with dates and sources.
6. **Source inventory.**
7. **Unknown and conflicting information,** with the document that would
   resolve each.

## Limitations and failure conditions

- A profile is only as current as its latest document.
- Company-defined segments can hide weak businesses inside strong ones.
- Disclosed ownership is often incomplete or dated.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `business-model-analysis`, `financial-statement-analysis`,
  `management-governance`, `data-provenance-freshness`
- Template: `templates/company-research.md`
