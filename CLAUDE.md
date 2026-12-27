# sdlc-pipeline

A Claude Code plugin that takes a business use case to reviewed, tested, archived code. The agents, skills and templates are Markdown prompts; the hooks and reports are Python. `README.md` describes it, and `openspec/config.yaml` holds the product context for OpenSpec changes.

## Commands

```bash
python3 scripts/validate.py                 # static checks; CI runs it
python3 skills/session-report/selftest.py   # session-report tests
claude plugin validate .                    # plugin manifest check; CI runs it
```

Installed copies update only when the version changes, so a change that users should get bumps it in the manifests and adds a `CHANGELOG.md` entry.

## Verify

All of these must pass:

- `python3 scripts/validate.py`
- `python3 skills/session-report/selftest.py`
- `claude plugin validate .`

## Process

One backlog item at a time, on a branch `feat/<item-slug>` from an up-to-date `main`. The items are in
[`BACKLOG.md`](BACKLOG.md). The OpenSpec change is named `b-<n>-<item-slug>`.

Run all eight steps in one go, from the user's prompt to the merged PR, without pausing between steps.
Stop and ask only when you cannot go on without the user:

- a review finding is a real trade-off with no clear answer in the docs (fix the clear ones, then ask about the rest);
- the item's outcome is ambiguous, or meeting it needs a change of scope the item does not call for;
- CI or a check fails and you cannot find the cause.

A finding you choose not to fix is not a reason to stop: give the reason in the retro.

The `openspec-*` skills say to stop: `openspec-propose` ends after planning and waits for a new
request, and `openspec-update-change` asks before each edit. This process overrides both. A prompt to
do a backlog item is the user's request for all eight steps, so when propose is done, go straight on
to apply without waiting, and make update edits without asking.

1. **Propose**: the user prompts with the item from `BACKLOG.md`. Set it to **In progress**. Run
   `/openspec-propose` with it to write `openspec/changes/<change>/` (proposal, design, spec deltas,
   tasks). You choose the design, within the engineering rules and `openspec/config.yaml`.
   Every "We know it's done when" check must map to a spec scenario.
   `openspec validate <change> --strict` must pass.
2. **Apply**: run `/openspec-apply-change` to work the tasks; done when every task you can do before the
   PR is ticked, every scenario has a passing test and Verify passes.
3. **Review**: run all three on the change since `main`:
   - `/openspec-verify-change`: does the code match the change's specs, design and tasks?
   - `/ponytail:ponytail-review`: is it correct, safe, tested and minimal?
   - `/code-review`: does it follow the engineering rules, and achieve the item's outcome?
4. **Fix**: fix every finding from any review (or record in the retro why not), and rerun Verify. If a
   fix changes the behaviour, update the change's spec deltas and tasks to match
   (`/openspec-update-change`).
5. **Draft PR**: commit (Conventional Commits), push, and open a draft PR so CI runs on it. Tick the change's CI
   task once the PR's checks are green; archive needs every task ticked.
6. **Archive**: run `/openspec-archive-change` so the spec deltas merge into `openspec/specs/` and the
   change moves to `openspec/changes/archive/`.
7. **Retro**: run `/ponytail:ponytail-debt`, then write `retrospectives/b-<n>-<item-slug>.md` with the
   five sections in [`retrospectives/README.md`](retrospectives/README.md).
8. **PR**: set the backlog item to **Done** with its PR, commit the archived change, the updated specs
   and the retro, push, fill in the PR body from `.github/pull_request_template.md` and mark the PR
   ready. For a change plugin users should get, bump the version in both manifests and add a
   `CHANGELOG.md` entry. Once the checks are green on
   the last commit, squash-merge it (`gh pr merge --squash`). Check before merging; never merge on red.

A change that alters no behaviour (docs, dependencies, tooling) needs no backlog item: use a `chore/` or
`docs/` branch and a PR, and pass Verify.

## Engineering rules

Follow the engineering rules, loaded here from `docs/rules/`. Say so before deviating.

@docs/rules/rules/core.md
@docs/rules/rules/security.md
@docs/rules/rules/testing.md
@docs/rules/rules/docs.md
@docs/rules/rules/python.md

`docs/rules/` is vendored from github.com/prule/engineering-rules. **Never edit it here.** Change it upstream, then pull with `git subtree pull --prefix docs/rules https://github.com/prule/engineering-rules.git main --squash`. A PR that pulls it gets a merge commit, not a squash, so the `git-subtree-split` line survives for the next pull.

## Deviations from the rules

- The scripts use only the standard library and run on Python 3.8+ with plain `python3`, because the plugin runs on its users' machines. So there is no uv, `pyproject.toml` or lockfile.

## Not yet aligned with the rules

These predate the engineering rules. They are gaps to close, not choices; do not copy them.

- No `./run` script, `.editorconfig`, `renovate.json` or `sonar-project.properties`; CI calls the checks directly.
- No Python or Markdown formatter, linter, type checker or coverage report.
- Actions are pinned by tag, not digest.
