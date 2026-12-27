# Changelog

All notable changes to this plugin. Versions follow [semver](https://semver.org/); before 1.0, a
change that requires projects to edit their profile bumps the minor version.

## [0.10.1] — 2026-12-27

The pipeline no longer needs the `/opsx:*` commands, which OpenSpec 2.x removes. Host projects need
do nothing: OpenSpec 1.x installs the same `openspec-*` skills, unless `delivery` is set to `commands`.

### Changed
- The agents invoke OpenSpec's skills by name instead of through the `/opsx:*` commands:
  `openspec-propose` (`architect`), `openspec-apply-change` (`junior-dev`, and `senior-dev` when
  implementing) and `openspec-verify-change` (`qa`).
- `init` checks for those skills, in the project or installed globally, and no longer looks for
  `.claude/commands/opsx/`.

## [0.10.0] — 2026-11-12

Session reports are safe to commit: secrets and personal data are redacted before anything is
written. The report also shows which skills were used where. Host projects need do nothing.
Reports committed before this release are not rewritten; if you are worried about one, and its
transcript is still under `~/.claude/projects`, regenerate it.

### Added
- `session-report` redacts secrets as it reads each transcript, before any text is shortened:
  private keys, common vendor API keys and tokens, JWTs, bearer and basic auth tokens, passwords
  in URLs, and values assigned to secret, token, password or key names. Each becomes
  `[REDACTED:<kind>]`. Email addresses become `[REDACTED:email]`, and home folders become `~`.
  This covers the HTML report, the summary file, `--summary` and `--compare`.
- A note such as `redacted 4 values: 1 bearer, 3 email` in the printed lines, the report's notes
  and the summary's `notes`. Counts only, never values.
- A final check on the finished report and summary. If a secret pattern still matches, the script
  writes neither file, names the kind and the section, and exits 1.
- A **Skills used** section in the report: every skill invoked and who invoked it (you by slash
  command, the orchestrator, or the agent run that called it). The summary file has the same list
  under `skills`.

### Changed
- `session-report` tells the agent never to work around a refused write.
- `README.md`, `docs/pipeline.md`, `docs/evaluating-the-pipeline.md` and the skill's README say
  the report is redacted, and what is not covered: a secret with no recognisable shape.

## [0.9.0] — 2026-11-03

An optional static-analysis scan in QA, such as SonarQube through a `sonar-check` wrapper. It is
off by default. Host projects need do nothing; to turn it on, add the setting to the profile.

### Added
- Profile setting **Static analysis** in the `## Pipeline` section of `templates/sdlc-profile.md`:
  `off` (the default, and what a missing setting means) or the command that scans the project and
  exits non-zero when the quality gate fails.
- `qa` runs that command once, after Verify passes. Each issue a failed quality gate lists is a
  defect that goes back to the implementer; an unexplained suppression comment is a defect too. A
  scan that can't run is reported once as an infra issue and doesn't decide the verdict.
- QA's report has a `Static analysis: off | passed | failed (<n> issues) | not run (<reason>)` line.

### Changed
- `build-use-case` Gate 2 shows QA's static-analysis line.
- `docs/pipeline.md` has a Static analysis section; `docs/profile.md` documents the setting.

## [0.8.0] — 2026-10-27

A recommendation ledger, so retrospective lessons get adopted instead of recurring run after run.
Host projects need do nothing; the next run creates `retrospectives/LEDGER.md` if it is missing.

### Added
- `templates/ledger.md`: the ledger's rules and empty *Open* and *Closed* tables. Each line has an
  id (`L-<n>`), the recommendation, its target, a count of the records it appears in, and a status.
  A line with 3 or more records is *due*.
- `init` creates `LEDGER.md` beside the retrospectives README in a new retrospectives folder.

### Changed
- `build-use-case` step 0 reads the ledger's open lines and briefs the architect, and later agents,
  on the lines that apply. Gate 1 lists the due lines that apply and asks, for each, whether to
  adopt it in this run or keep or close it with a reason.
- `build-use-case` step 7 matches each recommendation to a ledger line, adds 1 to its count and
  writes `· ledger: L-<n>` in the record. New open recommendations get a new line; Gate 1 answers
  move lines to *Closed*. The status line shows ledger counts, and the commit reminder names
  `LEDGER.md`.
- The ledger replaces the five-record `recurs:` scan. The scan now runs once, to seed a missing
  ledger.
- `templates/retrospective.md` and `templates/retrospectives-README.md` link recommendations to
  ledger ids. `docs/pipeline.md` describes the ledger flow.

## [0.7.0] — 2026-10-24

Choose who implements: the junior dev, as before, or the senior dev for a faster run with fewer
fix rounds. Host projects need do nothing; without the new setting the junior dev implements.

### Added
- Profile setting **Implementer** (`junior-dev` | `senior-dev`) in a new `## Pipeline` section of
  `templates/sdlc-profile.md`. A missing section means `junior-dev`.
- `build-use-case --senior` and `--junior`: override the profile for one run. The profile is not
  changed.
- `senior-dev` implement mode. It follows the junior dev's procedure (`opsx:apply`, Implementation
  rules, Verify) and still reports plan defects instead of redesigning. It now has the `Skill` tool.
- Retrospective front matter field `implementer`.

### Changed
- `build-use-case` spawns the chosen implementer at stage 3 and sends QA defects back to it. Gate 1
  shows `Implementer: <agent> (<source>)`. If the senior dev implemented, the code review is a new
  senior-dev run that sees only the change name.
- Session report: a `senior-dev` run described `Implement …` is a builder run, not a gate. Its
  QA fix loops show correctly, and the senior dev's catch rate counts code-review runs only.

## [0.6.0] — 2026-10-05

An MVP-first backlog of use cases, kept up to date as you build. Host projects need do nothing; run
`/sdlc-pipeline:plan-use-cases` once the PRD, domain and standards are in place.

### Added
- `/sdlc-pipeline:plan-use-cases`: reads the PRD and domain docs and writes `BACKLOG.md` at the
  project root. **MVP** holds the fewest use cases that let the primary actor reach the core goal
  end to end; **Increments** add value one use case at a time, most valuable first; **Later** keeps
  the rest. It asks *"Can the primary actor reach the core goal without this?"* of every MVP
  candidate. Re-runs keep ids and statuses, catch up work done outside the skills, and show a diff
  before writing.
- `templates/backlog.md`: the backlog's structure, the MVP-cut method and the entry format. Each
  entry is a checklist item (`B-<n>`), ticked when built; each section heading shows its built count.
- `docs/getting-started.md` step 6, "Plan the use cases".

### Changed
- `write-use-case` accepts a backlog entry (`B-3`, its title, or `next`) and links the saved use case
  from the entry. An idea with no entry is offered to the backlog, never added silently.
- `build-use-case` ticks the use case's backlog entry after the change is archived, and names the
  next entry. A run that stops before archive leaves `BACKLOG.md` unchanged.
- `init`, `write-domain` and `write-standards` suggest `plan-use-cases` before `write-use-case`.
- Nothing changes in a project without a `BACKLOG.md`.

## [0.5.0] — 2026-10-05

A session report you can trust for tuning the pipeline, and a summary file per run. Host projects
need do nothing; commit the new `<session>.summary.json` with each report.

### Added
- `<session>.summary.json` beside every session report: the existing `--summary` fields plus each
  run's cost, every gate finding, fix loops, the time breakdown and token counts (`schema: 1`).
  `--summary` prints the same object. A later trends report can work from these files alone.
- Report sections for tuning: gate runs and one row per finding with its status history, fix loops
  and what they cost, the time split between agents, waiting on you and the orchestrator, and
  input, cache-write, cache-read and output tokens per run, per agent and in total.
- `skills/session-report/selftest.py`: synthetic sessions that check the analysis. `validate.py`
  runs it.

### Changed
- Subagent transcripts are linked to their runs by tool-use id, with prompt matching only as a
  fallback the report notes.
- A resumed agent's work is credited to the resumed run, so fix runs show their real cost.
- Reads and writes through common shell commands (`cat`, `sed`, `grep`, redirects) count in the
  context and files panels. Claude Code's own files are left out, and paths are relative to the
  project. Docs that agents read with `cat` no longer show as "never read".
- Gate verdicts come from each gate's Run-log findings block; keyword verdicts are a marked
  fallback.
- The report leads with the use case, change and totals, then the timeline (one lane per agent,
  your waits, fix loops), findings, agents and context. Errors, tools, files and the activity feed
  are collapsed.
- `build-use-case` reminds you to commit the summary file with the report.

## [0.4.1] — 2026-10-05

Documentation of the order to set a project up in. Host projects need do nothing.

### Added
- `docs/getting-started.md`: set a project up in this order. Write a PRD with the `grill-me` skill,
  run `init`, `write-domain` and `write-standards`, then update `openspec/config.yaml` and the
  README to point at the new docs. It includes an example config and prompts for each step.

### Changed
- The README's prerequisites and Quick start follow that order. `docs/domain-and-standards.md`
  says to write the PRD first.
- `write-domain` reads the PRD before the other sources. The next step that `init`,
  `write-domain` and `write-standards` suggest follows the same order.

## [0.4.0] — 2026-10-05

An end-to-end testing template for the standards catalogue. Host projects need do nothing. To adopt
it, re-run `/sdlc-pipeline:write-standards` and pick `e2e-testing`.

### Added
- `templates/standards/concerns/e2e-testing.md`: three rules for any end-to-end suite (main flows
  only, locators by role or test id, a known starting state) and four for the Screenplay pattern
  (tests as the actor's goals, only Interactions touch the UI, assertions through Questions, tools
  through Abilities). The header defines the Screenplay terms. Tools are blanks the interview fills
  in, such as Playwright and Serenity/JS.

### Changed
- `scripts/validate.py` also rejects common end-to-end tool names in catalogue templates.

## [0.3.0] — 2026-10-05

Two skills that build the domain and standards docs with you. Host projects need do nothing; both
skills are opt-in.

### Added
- `/sdlc-pipeline:write-domain`: drafts the five domain files from the project's code and docs,
  marks what it inferred `(to confirm)`, and interviews the user in order (overview, actors,
  glossary, bounded contexts, business rules). Re-runs add to the files and keep `BR-` ids.
- `/sdlc-pipeline:write-standards`: the user picks an architecture template and any concern
  templates, then keeps, adapts or drops every rule. Kept rules are written to `standards/`,
  numbered, with stack blanks filled in. The skill then updates the profile lines that cite
  `standards/`, after showing a diff.
- Standards catalogue in `templates/standards/`: `layered` and `hexagonal` (architecture),
  `testing`, `api` and `persistence` (concerns).
- `scripts/validate.py` checks every catalogue rule has `Why`, `Check` and `Profile` lines and that
  no template names a language, build tool or framework.

### Changed
- `init` suggests `write-domain` and `write-standards` when `domain/` or `standards/` is missing,
  instead of offering a domain skeleton.
- `docs/domain-and-standards.md` and the README describe the two skills.

## [0.2.1] — 2026-10-04

Documentation only. Host projects need do nothing.

### Added
- `docs/domain-and-standards.md`: what goes in `domain/` and `standards/`, how each agent uses them,
  examples, sample prompts for drafting them, and how to tell which docs earn their place.
- A "Domain and standards" section in the README, linked from `docs/pipeline.md` and
  `docs/profile.md`.

## [0.2.0] — 2026-10-04

Records what actually ran. Agent frontmatter says `model: opus`, but that's an alias. Runs have
used other models, and transcripts are eventually deleted. Host projects need do nothing.

### Added
- `session-report` shows the effort each agent ran next to its model, and every Claude Code version
  the session used. Effort is as recorded by Claude Code, or `unknown`.
- `session-report --summary` prints one JSON object with the session id, report path, Claude Code
  version, and the model, effort and runs of the orchestrator and each agent type.
- Retrospectives record `claude_code`, `orchestrator` and `agents` (model, effort and runs) in their
  front matter. `build-use-case` fills them from `--summary`, even when a project's own
  `retrospectives/TEMPLATE.md` predates the fields.

## [0.1.0] — 2026-10-04

First release. Extracted from the `.claude/` folder of
[prule/sdlc](https://github.com/prule/sdlc) at commit `5207798`.

### Added
- `init` skill: checks OpenSpec, drafts `.claude/sdlc-profile.md`, creates the use-cases,
  retrospectives and session-reports folders, and prints the team `settings.json` snippet.
- **Project profile** (`.claude/sdlc-profile.md`, template in `templates/`): the verify and codegen
  commands, paths, git rules, implementation rules, task order and per-gate review checklists.
- `build-use-case` creates the use-case branch before planning, lists the use case's unresolved open
  questions at Gate 1, and checks that the plan covers every flow and business rule.
- `session-report`: `--out-dir` and `--context-dirs` options.
- Docs: `README.md`, `docs/pipeline.md`, `docs/profile.md`, `docs/observability.md`.
- CI: `scripts/validate.py` and `claude plugin validate` on every push.

### Changed
- `build-ticket` is now `build-use-case`, and the pipeline takes use cases only. It can't be
  triggered by the model, only run by the user.
- The agents are stack-agnostic. Java, Gradle, OpenAPI, Flyway and Testcontainers rules moved to the
  project profile.
- Observability hooks ship with the plugin (`hooks/hooks.json`) instead of each project's
  `settings.json`.
- `session-report` matches review gates on the short agent name, so namespaced plugin agents
  (`sdlc-pipeline:qa`) still count as gates. It works out the project's log folder instead of
  hard-coding it.

### Removed
- The `write-ticket` command and the `ticket-writer` agent.
