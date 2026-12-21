# Compatibility

This file separates what platform documentation says from what this project
assumes. **No platform has been tested.** "Documented" means the vendor's
public documentation was read on the review date. It does not mean the
bundle was run there.

Last reviewed: 2026-12-21 (documentation review and content portability
review, milestone 14; Claude Code page re-read and checks repeated in the
final audit, milestone 15). Platform documentation changes often; re-read the
sources below before each release and update the dates.

## Skill convention used

Every skill follows the open **Agent Skills** specification
(<https://agentskills.io/specification>): a folder holding a `SKILL.md` with
YAML frontmatter, plus optional `references/` (and, if ever needed,
`scripts/` and `assets/`). Frontmatter uses only fields defined by that
specification:

| Field | Used for | Spec status |
|---|---|---|
| `name` | Equals the folder name; lowercase letters, digits, single hyphens, 1-64 characters | Required |
| `description` | What, when to use, when not to use; at most 1,024 characters | Required |
| `license` | `MIT` | Optional |
| `metadata.version` | Content version (a string) | Optional (`metadata` is a string-to-string map) |

No platform-specific field is used (no tool permissions, model choice,
invocation flags or `allowed-tools`), and no platform-specific file is
included (for example no `agents/openai.yaml`).

## Platforms

| Platform | Skill convention used | Documented support (source, read 2026-12-21) | Features required | Known limitations | Verification status | Date reviewed |
|---|---|---|---|---|---|---|
| Open Agent Skills specification | As above | Defines the folder layout and fields above. Body under 500 lines and about 5,000 tokens recommended; supporting files loaded only when needed, one level deep. Gives no install paths and does not say whether unknown fields are rejected. <https://agentskills.io/specification> | None stated; scripts are optional | Each host chooses where skills go and how strictly it validates | Documented, not tested | 2026-12-21 |
| Claude Code | Same folder, copied whole | Personal `~/.claude/skills/<name>/SKILL.md`; project `.claude/skills/<name>/SKILL.md` (also in subfolders and parent folders); plugin `skills/<name>/SKILL.md`. All frontmatter fields optional; unrecognised fields ignored without error; listing text truncated at 1,536 characters. <https://code.claude.com/docs/en/skills> (part of this long page was read only as a summary) | File access is part of the host | Category folders (`skills/<category>/<name>/`) inside a skills directory are not documented as discovered: copy the inner skill folder | Documented, not tested | 2026-12-21 |
| Claude apps (web, desktop, mobile) | Skill folder uploaded as a ZIP | Upload through the skills settings. Requires code execution to be enabled; organisation owners must enable code execution and skills. Upload fails if the folder name and `name` differ, or on invalid characters. No size figure given. <https://support.claude.com/en/articles/12512180-using-skills-in-claude> | Code execution setting on (a platform requirement, not a need of these skills) | Plan and organisation settings decide availability | Documented, not tested | 2026-12-21 |
| OpenAI Codex (CLI and IDE extension) | Same folder, copied whole | Repository `.agents/skills` from the working folder up to the repository root; user `~/.agents/skills`; admin `/etc/codex/skills`. Requires `name` and `description`; other fields not mentioned. Optional `agents/openai.yaml` for display and invocation policy. The skill list shown to the model is capped (2% of context or 8,000 characters by default), and from CLI 0.176.0 descriptions are left out of that list by default. Source: <https://learn.chatgpt.com/docs/build-skills>, to which <https://developers.openai.com/codex/skills> now redirects. `.codex/skills`, listed in an earlier version of this file, is no longer documented as a skill location | None stated | Whether `license` and `metadata` are accepted is not documented; automatic selection may rely on names alone in newer versions, so ask for a skill by name if it is not picked up | Documented, not tested | 2026-12-21 |
| ChatGPT desktop app | Same folder | The same page says standalone skills are available in the ChatGPT desktop app; it gives no separate installation details | Not stated | As for Codex | Documented, not tested | 2026-12-21 |
| Other assistants | Paste `SKILL.md` (and the reference file a step names) as instructions | Not documented here | None | Behaviour depends on the assistant; references load only if pasted | Unverified | 2026-12-21 |

## What each skill needs from the host

Nothing beyond reading instructions. Every `SKILL.md` has a "Data
requirements and alternatives" section that says what to do:

| Capability missing | What the skills do instead |
|---|---|
| File access | The user pastes the data, document or record; the skill says how much is enough and what a short paste rules out |
| Code execution | Spreadsheet formulas the user can run, hand calculation for short inputs, or a plain statement that a step was not computed |
| Browsing | Work only from what the user supplies; never fill prices, news, rates or fees from memory |
| Writing files (journals, ledgers, registers) | Output the entries for the user to save, and ask for the latest copy next session |
| Several agents | Not needed: roles and coordinators are single-assistant workflows, and "review passes" are the same assistant reading again, which each one says |

## Content portability review (milestone 14)

Build prompt 14 criteria, reviewed across all 114 skills, 14 roles, 20
strategies, 12 templates and 15 examples. This was a content review by the
assistant that wrote the bundle, not a test on any platform.

| # | Criterion | Result |
|---|---|---|
| 1 | Format follows the documented convention | Pass: all 114 skills have `name` equal to the folder, descriptions within 1,024 characters (largest 938), bodies under 500 lines, only spec fields |
| 2 | Universal content separate from platform-specific | Pass: no platform-specific fields or files anywhere; platform details live only in this file |
| 3 | No required model, vendor, API or subscription | Pass: no skill names an AI vendor or model. Product names appear only as file formats (Excel/XLSX, Parquet), as a spreadsheet keystroke tip in one reference file, and in examples' "how figures were produced" lines |
| 4 | Tools or capabilities that may not exist | Pass: browsing, code and file access are always conditional ("if available", "can run code") |
| 5 | Alternatives when capabilities are missing | Fixed: 87 skills lacked at least one explicit fallback (62 for file access, 47 for browsing, 8 for code); each gained a line specific to its data. `multi-timeframe-analysis` depended on three other skills for its readings and now gives simplified readings of its own |
| 6 | Useful when loaded alone | Fixed: both coordinators route to skills a user may not have copied, but their fallback tables covered only 25 of 54 and 20 of 43 of those skills; every routed skill now has a one-line purpose. No skill links outside its own folder; templates are named "if available" with the structure inside the skill |
| 7 | Stable repository-relative cross-references | Pass: outside-folder references are plain repository-relative paths in "Related" sections, marked optional |
| 8 | No assumption of Python, internet or local files | Pass after item 5. Examples say figures were produced with Python; that records how they were checked, not a requirement |
| 9 | No claims of unavailable data or actions | Pass: no skill claims live data, broker access or order placement; paper-trading skills forbid implying an order was sent |
| 10 | Differences documented without claiming untested compatibility | This file: every platform is *Documented, not tested* or *Unverified* |

## Final audit re-check (milestone 15, 2026-12-21)

- The structural checks were repeated on all 114 skills after the audit's
  fixes: frontmatter on line 1 with only `name`, `description`, `license`
  and `metadata`; `name` equal to the folder; descriptions at most 1,024
  characters; bodies under 500 lines; every reference file named in its
  skill exists and is used; no links that fail to resolve (one intentional
  `<placeholder>` path in `authoring/strategy-template.md`). All pass.
- The Claude Code skills page (<https://code.claude.com/docs/en/skills>) was
  re-read. The page is about 110,000 characters; the first 40,000 were read
  in full and the rest only as a summary, so gap 25 in the roadmap is
  narrowed, not closed. What it adds: `license` and `metadata` are accepted
  and not acted on; unrecognised fields are ignored without error; uploads
  outside Claude Code (Claude apps, the API) accept only `name`,
  `description`, `license`, `compatibility`, `metadata` and `allowed-tools`
  and reject any other key, and this bundle uses only keys from that set;
  every documented location has the skill folder directly inside `skills/`,
  and category folders are still not documented; folder names `synced` and
  `anthropic-skills` are reserved (none here uses them).
- No platform was tested. Every status above is unchanged.

## Non-skill content

Roles (`agents/`), strategies, templates and examples are plain Markdown read
inside the repository. They are not skills and have no frontmatter. To use a
role, paste its `ROLE.md` as instructions along with the skills it names;
templates are pasted or attached when a skill asks for one.

## Assumptions not yet verified

| Assumption | Why it matters | How to check |
|---|---|---|
| Hosts discover a skill only when its folder sits directly in the skills directory, not inside a category folder | The repository groups skills by category, so users copy the inner folder | Install a nested and a flat copy on each platform |
| Hosts accept or ignore `license` and `metadata` | Every skill uses them; Claude Code documents ignoring unknown fields, Codex does not say | Load one skill on each platform |
| A skill works with no file access, code or browsing when the user pastes data | The bundle's core promise; now stated in every skill, but not run | Run sample tasks with those features off |
| Skills are picked up from descriptions | Codex 0.176.0 and later omits descriptions from the initial list by default | Ask for a task in user words with and without naming the skill |
| A coordinator works with only itself installed | Uses its routing table's purpose lines | Install one coordinator alone and run a routed request |
| The same skill gives similar, not identical, results on different models | Results vary by model and host | Compare outputs; never promise identical behaviour |

Do not mark a platform as tested until a named person has run the checks
above on it and recorded the date and version here.
