# Trading Research Skills

*Universal AI skills for quantitative trading and investment research.*

Trading Research Skills is a collection of written instructions ("skills")
that you add to an AI assistant. Each skill teaches the assistant a careful,
repeatable way to do one research task, such as checking the quality of a
price file, reviewing a backtest or analysing a company's cash flow.

You bring your AI assistant and your data. The bundle provides the research
methods, checklists, report structures and worked examples.

> **Status:** v0.15.0, **ready with documented limitations.** 114 skills
> cover the 60 core research areas, with 14 specialist roles, 20 strategy
> definitions, 12 report templates and 15 worked examples. The final
> content, research and safety audit (milestone 15) found no safety or
> formula errors and fixed eight minor defects. Limits you should know:
> that audit was a separate AI review pass, not an independent human
> review; no AI platform has been tested; no strategy has been tested on
> real data; and every version is below 1.0.0. See
> [ROADMAP.md](ROADMAP.md#final-audit-milestone-15) for the verdict and
> the known limitations.

## What this is, and what it is not

| This bundle **is** | This bundle **is not** |
|---|---|
| Plain-text Markdown instructions for AI assistants | An app, website, server or desktop program |
| Research workflows, checklists and report templates | An installer, command-line tool or Python package |
| Strategy definitions written as testable rules | A trading platform or broker connection |
| Usable with files and information you supply | A data feed: it supplies no prices or news |
| Provider-independent | Tied to one AI company or a separate paid API key |

It never places trades. Paper-trading workflows record hypothetical trades
only.

## How it is organised

| Folder | Contains | Read more |
|---|---|---|
| `skills/` | Reusable task workflows, one `SKILL.md` per skill | [skills/README.md](skills/README.md) |
| `strategies/` | Explicit, testable strategy rule definitions | [strategies/README.md](strategies/README.md) |
| `agents/` | Specialist role instructions (e.g. Risk Manager) that use skills | [agents/README.md](agents/README.md) |
| `references/` | Detailed methods and background knowledge | [references/README.md](references/README.md) |
| `templates/` | Report and analysis outlines to fill in | [templates/README.md](templates/README.md) |
| `examples/` | Worked demonstrations with labelled data | [examples/README.md](examples/README.md) |

These are different kinds of content and are counted separately. A strategy
or a role is not a skill.

## How to use it

How you add a skill depends on your assistant. In general you copy one skill
folder (the folder that holds `SKILL.md`) into the place your assistant reads
skills from, or upload it. [COMPATIBILITY.md](COMPATIBILITY.md) lists what is
documented for each assistant and what has not been verified.

If your assistant has no skill support, you can paste a `SKILL.md` into the
conversation as instructions. Results will vary between assistants.

## Principles

1. **No mandatory API keys.** Core skills work with information and files you provide.
2. **No separate AI key.** You use the assistant you already have.
3. **Provider independence.** No skill assumes one AI vendor or model.
4. **Data honesty.** Skills never invent prices, financials, news, citations or dates.
5. **Labelled data.** Every figure is marked as user-provided, retrieved, estimated, derived, stale, synthetic or unavailable.
6. **Research first.** Analysis, strategy design, historical testing and paper trading. No autonomous live trading.
7. **No performance promises.** A backtest describes the past under assumptions. It does not predict returns.
8. **Small focused skills.** Details live in reference documents that are loaded only when needed.

## Important notice

This bundle is educational and research material. It is not financial,
investment, tax or legal advice, and its authors are not acting as your
adviser. Trading and investing can lose money. AI assistants make mistakes:
check every calculation and source before relying on it.

## Project files

- [CONTRIBUTING.md](CONTRIBUTING.md): how to add and review content, naming and versioning rules.
- [authoring/](authoring/README.md): templates and the review checklist for contributors.
- [COMPATIBILITY.md](COMPATIBILITY.md): which assistants are documented to support this format.
- [ROADMAP.md](ROADMAP.md): build plan and coverage matrix.
- [CHANGELOG.md](CHANGELOG.md): what changed in each release.
- [LICENSE](LICENSE): MIT.
