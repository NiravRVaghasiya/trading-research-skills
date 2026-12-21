# Source hierarchy for company research

| Field | Value |
|---|---|
| Scope | Which documents to prefer, what each contains, how to record them |
| Used by | `company-overview` |
| Version | 0.1.1 |
| Last reviewed | 2026-12-21 |

## Order of preference

| Rank | Source | Typical contents | Cautions |
|---|---|---|---|
| 1 | Audited annual report or annual filing with the regulator | Audited statements, notes, segment data, risk factors, auditor's report | Up to a year old; audit covers the statements, not the narrative |
| 2 | Interim reports and other regulatory filings | Quarterly or half-year figures, material events, share capital changes | Usually unaudited or only reviewed |
| 3 | Shareholder-meeting documents | Board, pay, votes, related-party transactions | Pay figures follow local rules |
| 4 | Company investor-relations material | Presentations, results releases, guidance | Selective; adjusted measures are the company's own |
| 5 | Exchange and regulator databases | Listing details, announcements, holdings notifications | Check the entity identifier |
| 6 | Independent data providers | Standardised financials, estimates | Standardisation differs from the filing; record the provider and date |
| 7 | News and commentary | Context, events not yet filed | Not a disclosure; confirm against ranks 1-5 |

Examples by jurisdiction differ. In the United States the annual filing is the
Form 10-K, quarterly the 10-Q, material events the 8-K, and the meeting proxy
the DEF 14A, all on the SEC's EDGAR database. Elsewhere, use the national
regulator or exchange.

## Recording a source

| Field | Example |
|---|---|
| Document | Annual report |
| Entity | Legal name as on the document |
| Period covered | Fiscal year ended (date) |
| Publication date | Date filed or released |
| Audited | Yes / reviewed / no |
| Location | Page or note number; address if retrieved |
| Access date | When it was read |

## Accounting basis to note

- **Standard:** IFRS, US GAAP or a national standard. Lease accounting, for
  example, differs: under IFRS 16 nearly all lease costs appear as depreciation
  and interest, which raises EBITDA; under US GAAP operating-lease cost stays
  in operating expenses.
- **Presentation changes:** IFRS 18, issued in 2024 and effective for annual
  periods beginning on or after 1 January 2027, changes the layout of the
  income statement and requires disclosure of management-defined performance
  measures. Comparisons across the change need care.
- **Restatements:** use restated comparatives for trends, and record that the
  originally published figures were different.

## When sources disagree

Prefer the higher-ranked source; if equal, the later one. Report both figures,
the documents and the difference. Never average conflicting figures, and never
drop the losing one silently.

## Common mistakes

- Using a data provider's figure as if it were the filed figure.
- Mixing a parent company's figures with the group's.
- Treating a results press release as audited.
