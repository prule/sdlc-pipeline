# sdlc-pipeline

A Claude Code plugin that takes a business use case to reviewed, tested, archived code. The agents, skills and templates are Markdown prompts; the hooks and reports are Python. `README.md` describes it, and `openspec/config.yaml` holds the product context for OpenSpec changes.

## Commands

```bash
python3 scripts/validate.py                 # static checks; CI runs it
python3 skills/session-report/selftest.py   # session-report tests
claude plugin validate .                    # plugin manifest check; CI runs it
```

Installed copies update only when the version changes, so a change that users should get bumps it in the manifests and adds a `CHANGELOG.md` entry.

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
