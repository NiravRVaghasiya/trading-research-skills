---
name: evidence-ledger
description: Maintains an evidence ledger in a plain document - one row per piece of evidence for or against each research claim, with source and source type, publication and access dates, data label, direction (supports, contradicts, neutral), strength, independence from other rows, where it is used and when it must be rechecked - and rates each claim Well supported, Mixed, Weak or Unsupported from the rows, so reports cite evidence rather than memory. Use when a user asks to "track the evidence", "keep an evidence log", "what supports this claim?", "list sources for my thesis" or "which of my claims are stale?". Not for verifying one source or quotation (source-verification), registering hypotheses and tests (hypothesis-tracking) or auditing a finished report (research-audit).
license: MIT
metadata:
  version: "0.1.0"
---

# Evidence Ledger

Keeps the **evidence ledger**: for every claim a piece of research relies on,
the evidence for it, the evidence against it, and how fresh each item is.
The ledger makes contrary evidence as easy to find as supporting evidence,
and stops one source repeated in many places from counting many times.

**Never broken:** contradicting evidence is logged with the same care as
supporting evidence. Copies of one source (syndicated articles, reports
quoting the same filing) count once. No evidence is invented; an empty claim
is rated *Unsupported*.

## When to use

- Building a thesis, macro view or strategy case over weeks.
- Before writing a report: to cite from the ledger.
- Periodic checks for stale evidence.

## When not to use

- Checking whether one source or quotation is genuine →
  `source-verification` (then add the result here).
- Tracking hypotheses and their tests → `hypothesis-tracking`.
- Judging a finished report → `research-audit`.

## Inputs

### Required

| Input | Why it is needed | If missing |
|---|---|---|
| The claims being researched | Rows hang off claims | Ask the user to list them, or extract them from their draft and confirm |
| Evidence items with source and date | Rows | Ask; an item without a source is recorded as *Unsourced* and given no weight |

### Optional

| Input | What it improves |
|---|---|
| The existing ledger | Continuity |
| Recheck period per claim | Staleness flags (default below) |

### Data requirements and alternatives

- **If files can be written:** one ledger document per research subject.
  **Otherwise:** output the new rows for the user to save, and ask for the
  latest ledger next session.
- **No browsing:** evidence comes from the user; *Retrieved* items need a
  source and access date and are only added if browsing is available.
- **No code execution:** not needed.

## Workflow

1. **List claims** with IDs (C1, C2...), each one testable sentence.
2. **Add evidence rows** (Methods). For each, record the source type and
   tier: primary (filing, official statistics, exchange data), reputable
   secondary, data provider, commentary.
3. **Check independence:** group rows that trace to the same original
   source; only the original counts toward the rating.
4. **Rate direction and strength** of each row (Methods).
5. **Rate each claim** from its independent rows.
6. **Set recheck dates.** Flag rows past their date as *Stale* and claims
   whose rating rests on stale rows.
7. **Link usage:** which reports or decisions rely on each claim, so a
   change in rating shows what must be revisited.

**Stop and ask the user when:** a claim is too vague to be supported or
contradicted; or two rows from primary sources conflict (record both; ask
which period or definition the claim means).

## Methods and decision criteria

**Row fields:** row ID, claim ID, evidence (one sentence), source, source
type, published date, accessed date, data label, direction, strength,
independent of (row IDs), used in, recheck by.

| Strength | Meaning |
|---|---|
| Strong | Primary source, directly on the claim, recent enough for its purpose |
| Moderate | Reputable secondary or indirect primary evidence |
| Weak | Commentary, anecdote, small or old sample |

| Claim rating | Rule (independent rows only) |
|---|---|
| Well supported | At least one strong supporting row and no strong or moderate contradicting row |
| Mixed | Moderate or strong rows on both sides |
| Weak | Only weak supporting rows, or one moderate row with no strong row |
| Unsupported | No supporting rows |

| Default recheck period | Evidence type |
|---|---|
| Next release | Economic data, company results |
| 3 months | Market structure, positioning, sentiment |
| 12 months | Business model, industry structure |

All defaults can be changed by the user.

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- Look for contradicting evidence for every claim rated *Well supported*
  before a report relies on it; record that the search was made, even if
  it found nothing.
- Record publication time and event time separately; evidence published
  after a decision cannot have informed it.
- Opinions are evidence of opinion, not of the fact they assert.

## Output

1. **Claim summary:** claim, rating, number of independent rows for and
   against, oldest row in use, stale flag.
2. **Ledger rows** added or changed.
3. **Duplicates found** and merged.
4. **Stale items** and the reports or decisions that rely on them.

## Limitations and failure conditions

- Ratings summarise the ledger, not the world: unlogged evidence is missing.
- Strength ratings are judgements; two people may rate a row differently.
  Record the reasoning when it is not obvious.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `source-verification`, `data-provenance-freshness`,
  `research-journal`, `research-audit`, `investment-thesis`
