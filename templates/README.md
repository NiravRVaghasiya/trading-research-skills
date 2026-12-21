# Templates

**Templates** are fill-in outlines for reports and records, such as a
backtest report or trade journal. Skills tell the assistant which template
to use; the template fixes the structure so reports are consistent and
nothing important is left out.

## Layout

`templates/<report-type>.md`

| Report type | Template | Filled in mainly by |
|---|---|---|
| Market analysis | [`market-analysis`](market-analysis.md) | `market-regime-analysis`, `cross-asset-analysis` |
| Technical analysis | [`technical-analysis`](technical-analysis.md) | technical-analysis skills |
| Strategy research | [`strategy-research`](strategy-research.md) | strategy-research skills |
| Backtest results | [`backtest-report`](backtest-report.md) | `backtest-reporting` |
| Statistical validation | [`statistical-validation`](statistical-validation.md) | statistical-validation skills |
| Company research | [`company-research`](company-research.md) | fundamental-analysis skills |
| Macro outlook | [`macro-outlook`](macro-outlook.md) | macro-analysis skills |
| Portfolio analysis | [`portfolio-report`](portfolio-report.md) | portfolio-management skills |
| Risk assessment | [`risk-report`](risk-report.md) | risk-management skills |
| Investment thesis | [`investment-thesis`](investment-thesis.md) | `investment-thesis` |
| Trade journal | [`trade-journal`](trade-journal.md) | paper-trading skills |
| Research audit | [`research-audit`](research-audit.md) | `research-audit`, `backtest-audit` |

Skill `research-report-writing` chooses the template and fills it; its own
`references/report-types.md` holds the same section lists, so it works when
copied without this folder.

## Every report template includes, where relevant

Date and scope; data sources and provenance; data period and freshness;
methodology; assumptions; results; limitations; risks; missing information;
citations; and a data-label column or note (see
[CONTRIBUTING.md](../CONTRIBUTING.md#2-content-rules)).

Backtest and paper-trading templates state clearly that results are
historical simulations or hypothetical trades, not live performance.
