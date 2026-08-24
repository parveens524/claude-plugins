---
name: git-conventions
description: Branch naming, base-branch selection, commit message format, and git notes for ticketed work. Use before creating a branch for a ticket, before committing changes on such a branch, or when the user asks how to name a branch or write a commit message.
---

# Git Conventions

## Branch

```
<type>/<TICKET-ID>-<short-slug>
```

`type` is `feature`, `bugfix`, `hotfix`, `chore`, or `refactor`. Slug is 3–5
lowercase words from the summary, hyphen-separated. Total length under ~60 chars.

```
bugfix/PORTAL-482-sso-session-expiry
feature/PORTAL-511-bulk-document-upload
```

**Match the repo, not this document.** Run `git branch -a --sort=-committerdate |
head -20` first. If the repo clearly uses another convention (`PORTAL-482-fix`,
`ps/portal-482`), follow the repo. A branch that looks foreign to the team's
tooling can break their CI filters and branch protections.

## Base branch

Determine it, never assume `main`:

```bash
git remote show origin | sed -n '/HEAD branch/s/.*: //p'
```

Hotfixes for production may branch from a release branch instead — ask if the repo
has one and the work is a hotfix.

Before branching, check for uncommitted work with `git status`. If the tree is
dirty, stash (`git stash -u`) or ask — never discard someone's in-progress work to
get a clean branch point.

```bash
git fetch origin
git switch -c bugfix/PORTAL-482-sso-session-expiry origin/<base>
```

## Commits

Conventional Commits, with the ticket in the footer:

```
<type>(<scope>): <imperative subject, <=72 chars, no trailing period>

<body: why this change, what it affects — wrap at 72. Omit for trivial changes.>

Refs: PORTAL-482
```

Types: `feat`, `fix`, `refactor`, `perf`, `test`, `docs`, `chore`, `build`, `ci`.
Use `fix` only for actual defects — not for "fixing" an unfinished feature.

Subject says what the change does, not what you did: `fix(auth): reject expired
SSO sessions at the boundary`, not `fixed the auth bug`.

Breaking changes get `!` after the scope and a `BREAKING CHANGE:` footer.

If the repo has `commitlint.config.*`, its rules win over this file — read it.

### Granularity

One logical change per commit. A refactor that enables the fix is its own commit
before the fix. Do not bundle unrelated cleanups into a ticket's commits — that is
what makes review expensive and reverts dangerous.

### Never

- `--no-verify` or `--no-gpg-sign`. If a hook fails, fix the cause. A failing hook
  means the commit did not happen — create a new commit after fixing, never
  `--amend` in that situation.
- `git add -A` / `git add .` — stage by path, then run `git status` and look at
  what is actually staged before committing. This is how `.env` files reach
  remotes.
- Amending or force-pushing anything already pushed, unless the author explicitly
  asks.

## Git notes

Notes carry context that does not belong in the permanent commit message —
review decisions, deferred work, why an assumption was made.

```bash
git notes add -m "Reviewer flagged N+1 on the list query; deferred to PORTAL-490
after confirming the page caps at 50 rows." HEAD
git notes show HEAD
```

Notes are not pushed by default. If the team uses them, push explicitly:

```bash
git push origin refs/notes/commits
```

Only use notes if the repo already has them (`git notes list | head`) or the
author asks. An unpushed note nobody reads is not documentation — put anything the
reviewer must see in the PR description instead.
