# Agent Instructions

Home Assistant blueprints and handy scripts.

## Work tracking in GitHub Issues (HARD RULE)

GitHub Issues are the **source of truth** for planned, running and finished work: no AI session works without
a tracked issue (bot PRs, e.g. Renovate, are exempt). `GT="$HOME/gitRepos/repo-settings/tools/gh_track.py"`,
set in the same command that uses it ("permission denied": `git pull` repo-settings). Details:
`~/gitRepos/repo-settings/docs/ISSUE-TRACKING.md`. New machine or developer (also Ewa): clone
`kamkry-zz/repo-settings` there, run `$GT doctor`, then `$GT install` if it reports gaps, and restart.

- **Start:** `$GT status`; continue the matching issue, adopt an UNTRACKED one
  (`$GT adopt N --model <id> --effort <level>`), or
  `$GT open --title … --kind feature|fix|chore|experiment|task --model <id> --effort <level> [--repos a,b]`
  (`--epic`, `--parent N`). Titles: `[type] [repo, repo…] text`, every repo the work touches, this one first,
  or `[all repos]` (`$GT retitle N --repos a,b` fixes it).
- **On every model/effort switch:** `$GT model N --model <id> --effort <level> --reason "…"`.
- **Delivery (HARD RULE), don't ask "PR or local":** run the repo's local gates (named in its `AGENTS.md`) as
  `$GT run N --label local-ci -- <command>`, commit to the default branch with `Refs #N`, push,
  `$GT link N --commit SHA`. `[skip ci]` only if the local run did everything the push pipeline would.
  Isolated or parallel work: `$GT branch N slug --prefix feat|fix|chore|exp --worktree`, rebase, then
  `git push origin HEAD:<default>` (fast-forward only).
- **A PR is the absolute last resort:** only if the repo requires it (curriculumV, ha-blueprints,
  imx462-rpi-controller; repo-settings for non-owners), the local gates cannot run, or the user asks; record
  why (`$GT ref N --kind decision`). Branch `<kind>/<N>-slug`, `Refs #N` in the description (`Part of #N` if
  several PRs share the issue), `$GT link N --pr P`.
- **Parallel sessions:** each extra session or worktree runs `$GT session N --branch <b> --role <what>`;
  sessions never share a branch.
- **Record:** `$GT milestone N "…"` (plan agreed, tests green, landed or PR opened, CI result, hand-off);
  every deliverable (design, doc, diagram, screenshot, report):
  `$GT artifact N --title … (--file PATH | --url URL)`; decisions, incidents, deploy outcomes:
  `$GT ref N --kind decision|incident|deploy|doc --text …`.
- **openspec repos:** one issue per change, `$GT open … --openspec <name>` before writing the proposal
  (`$GT adopt-openspec --model … --effort …` backfills); archive the change before closing.
- **Finish:** `$GT refresh N --final`, then `$GT close N` (a direct commit never closes it; a merged PR does,
  except epics and unarchived openspec changes).
- **No helper:** keep model/effort, CI results and links by hand in one comment with `gh`; never skip the issue.

## Subagent models

Subagents default to Sonnet (`CLAUDE_CODE_SUBAGENT_MODEL`), Explore to Haiku.
When delegating design trade-offs, open-ended incident or hardware debugging,
changes that risk data loss or lockout, or code review, pass the model `opus`
and effort `high` explicitly. Everything else uses the defaults (no model, no
effort), including scoped checks of one service or diff and rollout checks;
retry on `opus` only if the default model gets stuck. Name models by alias
(`opus`, `sonnet`, `haiku`), not by version, so new releases apply by themselves.
`gh_track install` sets the defaults on every developer machine; `doctor`
checks them and that Claude Code is new enough for the current models.

## Delivery (exception: PR only)

This public repo is an exception to the cross-repo local-CI + direct-commit default: its
`main-protection` ruleset requires a pull request with the required checks (decided 2026-12-12,
kamkry-zz/krysdom-api#2342). Validate locally, then open a PR with `Refs #N`.
