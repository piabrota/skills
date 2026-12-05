---
name: skills-export-fix
description: "Use when export-skills fails with a repository-check error."
disable-model-invocation: true
license: MPL-2.0
---

# skills-export-fix

## When to use it

Use when `export-skills.sh` or the skills-export cron job fails with a repository-check
error, or when the daily export stops opening a PR.

`export-skills.sh` (the daily job) runs `piabrota export-skills`. When it prints
`skills export failed: the checks of the repository fail`, the ERROR line is hidden:
`runCheck` in `scala/hermes/ExportSkills.scala` prints only the last 5 lines of the checker.

## Find the real error

The export stops after the checks, so the failing candidate tree stays uncommitted in
`REPO_DIR` (default `/var/lib/hermes/workspace/skills-src`). Run the checker on it directly
from that directory (no python3 on the terminal PATH; use execute_code with runpy on
`skills/dev-flow/agentskills-checker/scripts/agentskills_check.py`, argv `['x','skills']`).

## Causes seen

- Source A of the export walks `~/.hermes/skills`. A leftover test directory with dots in
  its name (for example `github.rollback-broken`) becomes `name: <folder>` after normalize,
  and the checker allows only a-z, 0-9 and hyphens. Move such a directory out
  (`chmod -R u+w` first: store-copied dirs are 555). Scratch dirs in
  `~/.hermes/cache/scratch` are also 555 for entries: pick a writable target.
- Plugin skills under `~/.hermes/plugins/*/skills/` are exported only when their name is
  new; the `nix-managed-` prefix is stripped from the origin, never from the name.
- ww3 `scripts/*` missing-file lines are WARN only; they never fail the export.

## Verify

Rerun `bash ~/.hermes/scripts/export-skills.sh`; success prints
`skills export: opened https://github.com/piabrota/skills/pull/N`. Confirm with
`gh pr view N -R piabrota/skills --json state,url`.