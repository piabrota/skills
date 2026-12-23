---
name: gha-pipeline-triage
description: "Use when a GitHub Actions cron pipeline stops updating."
disable-model-invocation: true
license: MPL-2.0
---

# gha-pipeline-triage

## When to use it

A site or dataset fed by a scheduled GitHub Actions workflow looks stale ("why were the alerts not
updated"), or you must judge whether a GitHub App can write to a repository. Complements the
`github` skill: it covers failing runs; this covers runs that never appear or succeed "without
doing anything".

## Three failure classes — check in this order

```bash
gh run list -R OWNER/REPO --workflow FILE.yml --limit 5      # are runs created at all?
gh api repos/OWNER/REPO/actions/workflows --jq \
  '.workflows[] | "\(.name) \(.state) \(.next_run_at)"'      # is cron being queued?
gh run list -R OWNER/REPO --status queued --status in_progress
```

1. **Runs created, succeed, output unchanged.** Read the first steps' logs: a skip guard usually
   compares a date in the source's local timezone (`TZ=... date +%F`), so a delayed scheduled run
   legitimately skips. Not an outage — wait for the next slot.
2. **No new runs anywhere, nothing queued, `next_run_at=null` for every active workflow.** Confirm
   on a second repo or org: if all are null, GitHub's scheduler stopped enqueuing crons. This
   outlives Actions incidents even when githubstatus reads operational. Do not "fix" the YAML:
   unblock now with a manual `workflow_dispatch` (needs the workflow permission; a bot token
   without it gets 403 — ask the owner), and report the platform cause.
   When asked to fix without waiting: check what you may write. The agent gateway's own deny list
   blocks `gh api` with a write verb (dispatches included) and `gh repo fork` — do not chain
   workarounds around a guardrail. If the bot has push rights to the target repo, replicate the
   workflow locally instead: run the same binary with the same args and the same cwd, verify the
   output the workflow would verify, and deliver it as the normal `hermes/*` PR. If it has none,
   hand the owner the exact button (repo → Actions → workflow → Run workflow) and the one-click
   App install that would let you do it yourself. For the marola-site CEMADEN commands, see
   `references/marola-alerts-replay.md`.
3. **Run created, jobs stay queued or waiting.** The matching self-hosted runner label has no
   online runner. First rule the label in: read the last good run's jobs
   (`gh api repos/OWNER/REPO/actions/runs/<id>/jobs --jq '.jobs[] | "\(.runner_name) \(.labels | join(","))"'`)
   — if it ran on a GitHub-hosted runner, dead self-hosted runners cannot explain the stall.
   Listing runners needs admin (App token gets 403) — the owner reads
   `<org>/settings/actions/runners`.

Before blaming the updater, check the upstream published at all: fetch the source's index page or
probe the expected URL's status. Source URL slugs change shape day to day (collision suffixes like
`-1` appear and disappear); a healthy fetcher scrapes the index, so a hard-coded URL template
returning 404 proves nothing.

## App installation token scope

With a GitHub App installation token, the repository JSON's `.permissions` reads `false` even for
repos the bot pushes to daily — never conclude "no access" from it. Reliable checks:

- `gh api installation/repositories --paginate --jq '.repositories[].full_name'` — a repo absent
  here is not installed on the App.
- `gh api apps/<slug>` answers for public apps: it gives owner and `html_url`; the owner then
  installs via `https://github.com/apps/<slug>/installations/new`, choosing the account and
  "Only select repositories".

Prove write access by the actual push or PR, not by the permissions field.

- The box's token-minting unit states the cause in its own log: `journalctl -u
  hermes-github-token.service` prints "the App is not installed there" per owner, and the runtime
  token dir lists only the owners with an installation. A missing token file there is why
  `git push` falls back to "could not read Username", then 403.
