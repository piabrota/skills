# Replaying the marola CEMADEN alerts refresh locally

When marola-site's `alerts.yml` has not run (dead cron or blocked dispatch), the same refresh can
be produced on the VPS. The piabrota-hermes App must have a marola-dev installation for the push
step; without it, stop before the push and tell the owner.

1. Find the pinned binary: `systemctl cat marola-wave-sync.service` shows
   `ExecStart=/nix/store/<hash>-marola-site-0.1.0/bin/marola-tools ...` — that store path is the
   binary the deployed site uses. `marola-tools --help` lists `alerts`.
2. Get a fresh marola-site checkout (`git clone --depth 1
   https://github.com/marola-dev/marola-site.git`). Old clones may be in a broken state
   (`git rev-parse --is-inside-work-tree` = false): re-clone, do not repair.
3. Run from the checkout root — `alerts` reads `site/alerts/regions.json` relative to cwd:
   `<binary> alerts --out <scratch>/alerts.json` prints `(N points, YYYY-MM-DD)`. Check the date
   is today (BRT); if not, CEMADEN has not published and there is nothing to replay.
4. Format exactly like the workflow and commit only that file:
   `nix run nixpkgs#python3 -- -m json.tool <scratch>/alerts.json site/alerts/latest.json`.
   Commit message mirrors the workflow's (`chore(site): CEMADEN alerts for <date>`) plus
   `Tested:` and `MIP: none — a data refresh from the CEMADEN bulletin` lines; no Co-Authored-By
   trailer (Hermes commits carry none; the signature goes in a PR comment).
5. Push needs the App on the repo: if `git push` asks for a username, the credential helper has no
   token for that owner — `journalctl -u hermes-github-token.service` says which org lacks the
   installation. The `marola-gh` wrapper is gh-only (pr create/view/comment), never git push, and
   the pr-bot token file it uses is deny-listed to read.
