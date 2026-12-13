# Plan: migrate local repo to SHA-256 so it can push to GitHub

**Status:** DONE: pushed 2026-12-13; `origin/main` == local HEAD `aa3a803b…e134`. `.git-sha1-backup/` still on disk.

## Goal

Make `git push` to `origin` work. The user chose to convert the local repo to SHA-256 and keep GitHub's LICENSE.

## Context

- `git push` fails with `fatal: mismatched algorithms: client sha1; server sha256`.
- Local repo: SHA-1, one commit `a776584` ("Initial commit; working basic interview."), 13 files.
- GitHub repo (`origin`): SHA-256, one commit `66089490…6f59` ("Initial commit") containing only `LICENSE`.
  It was created on GitHub with a license.
- Both sides have a different `LICENSE`:
  - local: `MIT` / `Copyright (c) 2026 Jenny Haggard`
  - GitHub: `MIT License` / `Copyright (c) 2026 TrueSavvy`
- Git has no in-place hash conversion. The workaround is `git fast-export | git fast-import` into a SHA-256 repo.
- Local `.git` has no custom hooks, a default `info/exclude` and only the `origin` remote, so a re-init loses nothing.
- Evidence: `.plans/evidence/git-sha256-migration/`

## Decisions (user, 2026-12-13)

1. Convert local to SHA-256 instead of recreating the GitHub repo as SHA-1.
2. Final `LICENSE` = GitHub's (TrueSavvy) version.
3. Linear history: rebase the local commit onto `origin/main` (no merge commit, no force-push).

## Steps

1. [x] Diagnose: confirm hash formats and remote contents (`01-diagnose.log`).
2. [x] Move `.git` to `.git-sha1-backup/` (`02-convert.log`).
3. [x] `git init --object-format=sha256 -b main`; fast-export into fast-import; `git reset` (`02-convert.log`).
   New SHA-256 commit `a333a87731139a0ec91fad91d66ade8ecf1af8deaa5e05b21730b2acf74c5222`.
4. [x] Restore `origin`; add `.plans/evidence/` and `.git-sha1-backup/` to `.git/info/exclude` (`02-convert.log`).
5. [x] Verify conversion: `RESULT: PASS`, 6 of 6 checks (`03-verify-conversion.log`).
6. [x] Fetch and rebase onto `origin/main`; the only conflict was `LICENSE` (add/add), resolved to origin's version (`04-rebase.log`).
7. [x] Verify rebase: `RESULT: PASS`, 7 of 7 checks including the push dry run `6608949..aa3a803` (`05-verify-rebase.log`).
8. [x] `git push -u origin main` -> `6608949..aa3a803  main -> main`; remote main == local HEAD
   `aa3a803b5b05615065aa05651d74e80ffba10956ba220f5faf635e73d9d3e134` (`06-push.log`).

## Rollback

`rm -rf .git && mv .git-sha1-backup .git` restores the original SHA-1 repo exactly. The working tree is never touched.
Since the push, this only undoes the local change: that repo can't push to the SHA-256 remote again.

## Open questions

- Delete `.git-sha1-backup/`? Push is confirmed, so it's only needed to undo the change. The user decides.
- `.plans/plan_git-sha256-migration.md` is untracked; only `.plans/evidence/` is excluded. Commit it, ignore it, or delete it? The user decides.
