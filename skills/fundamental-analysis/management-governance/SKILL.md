---
name: management-governance
description: Researches a listed company's management and governance from disclosed evidence - board composition and independence, ownership and voting control, executive pay and the measures it rewards, related-party transactions, auditor and finance-director changes, restatements, guidance track record and shareholder rights - and states where incentives and shareholders' interests may diverge. Use when a user asks "is management trustworthy?", "how is the CEO paid?", "who controls this company?", "any governance red flags?" Not for judging capital allocation results (capital-allocation), personal background checks on individuals or legal advice.
license: MIT
metadata:
  version: "0.1.1"
---

# Management and Governance Research

Produces a **governance profile**: who controls the company, how management is
paid and for what, what checks exist, and what record management has of doing
what it said. The aim is to find where incentives and shareholders' interests
may part.

**Never broken:** judgements rest on disclosed documents and dated records.
Never speculate about a person's character or private life, and never present
allegations as facts.

## When to use

- Part of any long-term company research.
- Controlled companies, dual-class shares, founder-led firms.
- After a restatement, auditor change or management departure.

## When not to use

- What management did with cash → `capital-allocation`.
- Researching an individual beyond their public role: decline.
- Legal opinions on rights or disputes: say this bundle does not give legal
  advice.

## Inputs

### Required

| Input | If missing |
|---|---|
| Latest annual report governance and pay sections, or meeting documents | Ask; without them, report *Unknown* for each area |

### Optional

| Input | What it improves |
|---|---|
| Several years of pay reports | Trend and target changes |
| Major-holder disclosures | Control and alignment |
| Past guidance with dates | Track record |
| Voting results | Shareholder dissent |

### Data requirements and alternatives

- **No browsing:** work from supplied documents.
- **No file access:** the user pastes the relevant sections.
- **No code execution:** not needed; the work is reading and tabulating
  disclosures.

## Workflow

1. **Control:** share classes, voting rights, holders above disclosure
   thresholds, shareholder agreements.
2. **Board:** size, independence as defined by the company and by the local
   code, tenure, chair and chief executive separated or not, committees.
3. **Pay:** fixed and variable parts; measures used (for example adjusted EPS,
   revenue, total shareholder return, ROIC); targets and whether they were
   changed; share ownership requirements.
4. **Alignment:** management's shareholding against annual pay; measures that
   can be met without creating value (for example EPS growth from buybacks
   funded by debt).
5. **Related parties:** transactions with directors, controlling holders or
   their companies.
6. **Audit and reporting:** auditor tenure and changes, opinion, restatements,
   finance-director turnover.
7. **Track record:** past guidance and strategic goals against outcomes.
8. **Shareholder rights:** meeting votes, dissent levels, takeover defences.
9. **Summarise** areas of alignment and of concern, each with evidence.

**Stop and ask the user when:** documents show legal proceedings against
directors; report the disclosed facts only, and suggest professional advice.

## Methods and decision criteria

| Area | Evidence of alignment | Evidence of concern |
|---|---|---|
| Control | One vote per share; or controlling holder with a long record of fair treatment | Voting control far above economic ownership |
| Board | Majority independent; separate chair | Long-tenured "independent" directors; combined roles without a lead independent director |
| Pay measures | Returns on capital, per-share value over several years | Revenue or adjusted EPS alone; targets lowered mid-period |
| Ownership | Material holdings relative to pay | Large sales by insiders around results |
| Reporting | Stable auditor, clean opinion | Restatements, auditor resignations, frequent finance-director change |
| Track record | Guidance mostly met | Repeated misses explained by "one-offs" |

*Synthetic example:* a pay plan rewarding adjusted operating profit that
excludes restructuring and share-based pay rewards a measure that, in the
worked example, is 13.7% above reported operating profit.

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- **Evidence types.** Mark every statement as *Reported fact*, *Reported
  figure* (as published: document, period, publication date, currency,
  units), *Calculated*, *Assumption*, *Forecast* (whose, and dated),
  *Interpretation* or *Unknown*.
- Governance codes differ by country; state which applies.
- Quote documents only briefly and with their location; never paraphrase a
  statement into a stronger claim.
- Media reports are not disclosures; label them and seek confirmation.

## Output

1. **Summary:** control, alignment, main concern.
2. **Control and ownership table.**
3. **Board table.**
4. **Pay structure** and measures, with targets.
5. **Related parties, audit and reporting history.**
6. **Track record** against guidance.
7. **Concerns with evidence,** and what would resolve them.
8. **Unknowns and limitations.**

## Limitations and failure conditions

- Good governance on paper does not guarantee good decisions.
- Much of what matters (culture, informal power) is not disclosed.
- Record of past managers may not apply to new ones.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `capital-allocation`, `company-overview`, `earnings-quality`,
  `investment-thesis`
