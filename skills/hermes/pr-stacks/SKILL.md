---
name: pr-stacks
description: "Arrange several open PRs into a conflict-free merge stack."
disable-model-invocation: true
license: MPL-2.0
---

# pr-stacks

## When to use it

Several open PRs touch the same files, or the owner says "make a stack / fix the conflicts" over a
set of PRs. If the repository ships its own stack command (check its AGENTS.md / `scripts/`), use
that; this is the manual fallback with plain `git` + `gh`. The `github` skill covers single-PR
flow; this covers the set.

## Stack sibling PRs that touch the same files

Merge the lower PR's branch into the upper PR's branch (a normal merge commit — no force-push, so a
token restricted to non-destructive pushes still works), resolve the conflicts once, push, then
repoint the upper PR:

```bash
git checkout -B upper origin/<upperBranch>
git merge origin/<lowerBranch>        # resolve here
git push origin upper:<upperBranch>
gh pr edit <upperPR> --base <lowerBranch>
```

Both PRs then report MERGEABLE: the lower's diff is unchanged, the upper's diff shrinks to only its
own changes. After the lower is squash-merged into main, retarget the upper back to `main` — equal
content on both sides makes the merge clean. Give the owner the merge ORDER and post it as a comment
on the stack's base PR; with squash merges the chain never resolves itself.

## Resurrect a PR that is far behind main

When main rewrote the same docs the PR touches, do not hand-merge every hunk:

1. `git merge origin/main`; for churned doc files take main wholesale (`git checkout --theirs -- <f>`).
2. Re-verify the PR's own claims against current reality BEFORE re-adding them (versions, upstream
   facts, repo rules written after the PR) — a stale payload re-applied verbatim ships wrong docs.
3. Re-apply the payload (its new section, table row, notes) as one follow-up commit on top.

## Conflicting dictionary JSON (locale files)

Three-way key-level merge, not line-level: for each key, if ours differs from the merge base take
ours (that side edited this key), else take theirs. Extract sides with `git show :1:<f>`, `:2:`,
`:3:`. Assert every locale file ends with an identical key set. Line-level diff3 markers are
useless for reordering inside one JSON object.

## Push and permissions gotchas

- `git push origin <name>` while HEAD sits on a different local branch pushes the stale LOCAL ref
  `<name>` and prints a misleading 'Everything up-to-date'. Always push an explicit `local:remote`
  pair.
- `git push --dry-run` to test write permission must run AFTER the merge commit exists; with the
  merge uncommitted the ref already equals the remote and the dry-run proves nothing.
- `gh pr ready <n>` (unmark draft) and `gh pr edit --base` are metadata writes — not merges — and
  stay allowed under agent deny lists that block merge/close.
- A push the App must not make (non-`hermes/*` branches, or repos outside the App's installation)
  fails 403 or falls back to "could not read Username": stop and report, per the no-bypass rule.
