# AGENTS.md

Read `CONTRIBUTING.md` first. It is the canonical workflow contract for this
repository.

## Read first

| File | Purpose |
|---|---|
| `CONTRIBUTING.md` | Canonical workflow contract |
| `README.md` | Repo orientation and runtime entry points |
| `docs/DECISIONS.md` | Architectural record |
| `docs/ROADMAP.md` | Planning snapshot |
| `docs/LEGACY_PYTHON_POLICY.md` | Legacy compatibility policy |
| `docs/PROJECT_LOG.md` | Delivery history snapshot |

## Live source of truth

GitHub is the live source of truth for:

- issues and milestones
- CI and release runs
- releases

If markdown and GitHub disagree, GitHub wins.

## Before you edit

1. follow the issue rule at the end of this file
2. ensure the issue has a milestone; use `Backlog` when no thematic milestone fits
3. create a branch before editing

Do not implement non-trivial work directly on `main`.

## Repo map

- `src/`: React + TypeScript frontend
- `src-tauri/`: Tauri v2 shell and Rust backend
- `core.py` and `delete_real_duplicates.py`: legacy Python compatibility surface
- `tests/`: Python tests for the legacy compatibility layer
- `.github/`: contribution templates, guardrails, and workflows

## Hard engineering constraints

- Keep the Tauri stack, the Rust backend, and the legacy Python app explicitly separated in docs and templates.
- Keep legacy Python compatibility visible in contributor-facing workflow surfaces.
- Keep release versions synchronized across the Tauri stack files.
- Do not commit build artifacts such as `dist/`, `build/`, `src-tauri/target/`, or generated bundles.

## Useful commands

```bash
npm ci
npm run tauri dev
npm run tauri build --no-bundle
npx vitest run
npx tsc --noEmit
cargo test --manifest-path src-tauri/Cargo.toml
python -m pytest tests -v
```

## Agent execution protocol

Agent-managed issues on the owner-scope GitHub Project #3 ("Portfolio Workspace and
Site Readiness") follow the shared **agent execution protocol**: the `Agent State`
lifecycle (`Agent Todo → Agent Working → Agent Needs Input | Agent Review | Agent Done`),
idempotent receipt comments (`AGENT CLAIMED` / `AGENT BLOCKED` / `AGENT DONE`), and the
`needs-input` hard stop. Drive state with the receipt scripts, not ad-hoc project edits.

Canonical spec and tooling live in `koletsos-portfolio`:
- Protocol: https://github.com/pcoletsos/koletsos-portfolio/blob/main/docs/agent-execution-protocol.md
- Scripts: https://github.com/pcoletsos/koletsos-portfolio/tree/main/scripts
  (`github-agent-receipt.ps1`, `github-agent-needs-input.ps1`, `github-agent-queue.ps1`)

## Mandatory CI and Contribution Rules

### CI failure triage

When any CI check fails on a pull request:

1. pull the failed step logs first with `gh run view <run_id> --log-failed`
2. diagnose the root cause from those logs before changing anything
3. fix, run the relevant local quality gates, and push the fix

Do not guess at CI failures from check names or status icons alone.

### Pre-flight contribution guardrails

Before opening or updating a pull request, check locally that:

1. the branch name matches `<actor>/<type>/<scope>/<task>-<id>` using only
   the allowed values in `CONTRIBUTING.md`
2. the PR title uses `<type>(<scope>): <description>` with the same type and
   scope as the branch
3. the PR body links the issue as the issue rule at the end of this file asks
4. every commit subject on the branch uses `<type>(<scope>): <description>`

Run the guardrail check with the PR's own values:

```bash
git diff --name-only origin/main...HEAD > changed-files.txt
python scripts/check_contribution_guardrails.py --branch "$(git branch --show-current)" \
  --title "<title>" --body-file pr-body.md --changed-files-file changed-files.txt
```

<!-- issue-rule:start -->
## Issue rule: no work without an issue

This block is a pinned copy from `github-agent-execution-protocol` (`docs/issue-rule.md`). Change it there, not here.

1. **Before the first edit**, find the open GitHub issue whose scope covers the work. This applies to every feature, fix, refactor, review finding and problem noticed along the way.
2. **If none covers it, create one first**, with the outcome, the scope and how it will be checked. Creating this issue needs no further approval. Never write the issue after the work to satisfy the rule.
3. **If the work belongs to a parent issue**, create a sub-issue for this task and use that one.
4. **Every pull request links its issue** in the description: `Closes #123` when it finishes the issue, `Part of #123` when more pull requests follow. A plain mention is not a link.
5. **The only exceptions** are dependency-update bots, and small docs fixes or paths listed in `.github/issue-rule.json`; those pull requests say `No issue: <reason>`. Agent rules and workflows always need an issue.
6. **A red `issue-rule` check is a stop**, even where GitHub allows the merge. Fix the link; never weaken the check to pass it.

`close_issue_at` in `.github/issue-rule.json` says when the issue closes: `merge`, or `done` when the board closes it after the last step.

This rule approves creating issues only. Pushing, merging, publishing and deleting still follow this repository's other rules.
<!-- issue-rule:end -->
