---
name: pr-conventions
description: Push a ticketed branch and open a pull request with a scannable title, standardized description, size and commit-hygiene checks, and a Jira link. Use when changes are reviewed and committed and a PR is needed, or when the user asks to raise/open/create a PR or MR.
---

# Pull Request Creation

Opening a PR is visible to the whole team. Analyze the branch, generate the
description, show it to the author, confirm, then push and open.

## PR Standards

### Title

```
[Tag] TICKET-ID: imperative summary
```

Tags: `[Feature]` new capability, `[Fix]` bug fix, `[Refactor]` restructuring with
no behaviour change, `[Chore]` maintenance/deps/CI, `[Docs]` documentation only,
`[Perf]` performance.

Under 70 characters. Details belong in the body, not the title.

```
[Fix] PORTAL-482: reject expired SSO sessions at the boundary
```

If the repo uses conventional commits for PR titles (check squash-merge history:
`git log origin/<base> --oneline -20`), use `type(scope): TICKET-ID description`
instead and drop the tag. Match the repo over this document.

### Size

- Target **50–200 lines** of changed code.
- Over **400 lines** takes materially longer to review and correlates with higher
  defect rates. Warn the author and offer to split into incremental, stackable
  PRs.
- **Single responsibility**: one problem per PR. Never combine an unrelated bug
  fix, refactor, or docs update with the ticket's work. If the diff already
  contains both, say so — that is a split, not a bigger description.
- Generated files, lock files, and snapshots do not count toward the budget. State
  the real reviewable line count when you report size.

### Commit history

```bash
git log origin/<base>..HEAD --oneline
```

Commits should be logical, granular, and imperative — `Fix login redirect` not
`wip`, `fix`, `test`, `address comments`, or `asdf`.

If the history is messy, suggest a cleanup **before** you push:

- Not yet pushed → offer to squash or reword via interactive rebase, which the
  author runs themselves (`git rebase -i` needs a real terminal).
- Already pushed → say the history is messy and stop there. Rewriting published
  commits means a force-push; do not suggest it unless the author asks, and never
  do it unprompted.

## Process

1. **Analyze** — `git status`, `git log origin/<base>..HEAD --oneline`,
   `git diff origin/<base>...HEAD --stat`, then read the actual diff.
2. **Check size** — warn and offer a split if over ~400 reviewable lines.
3. **Check commit history** — per the rules above.
4. **Preflight** — the blocking checks below.
5. **Derive, then gather** — fill every template section you can from the code and
   the spec; ask only for the rest, in one batched AskUserQuestion.
6. **Generate the description** and show it to the author for review.
7. **Confirm, push, create** — `git push -u origin <branch>` then `gh pr create`.
8. **Report** the URL and comment it back onto the Jira ticket.

## Preflight

Stop and report rather than proceeding if any of these fail:

- Every acceptance criterion in `requirement.md` is met.
- No secrets, credentials, tokens, or `.env` files in the diff. Inspect the
  contents of any suspicious filename, however innocuous it looks.
- No debug statements, commented-out blocks, `console.log` left behind, or
  `.only` / `.skip` in tests.
- Tests, lint, and typecheck pass locally. **If you did not run them, say so
  explicitly** — never let silence imply green.
- If `.github/pull_request_template.md` exists, read it. Its sections override the
  template below.

## Information Gathering Rules

Derive before you ask. Asking for something already in `requirement.md`,
`design.md`, or the diff wastes the author's time.

Derive from the code and spec:

- **Ticket** — from `requirement.md`'s `Ticket:` header, else the state file,
  else the branch name, else commit footers. Only ask if all are silent.
- **Context, changes, and risks** — from `requirement.md` and `design.md`.
  Summarise them into the body; never link to them. Those files live outside the
  repository, so a path to them is dead for every reviewer but you.
- **Tag** — from the ticket type and the diff.
- **Changes made** — from the diff, ordered by impact.
- **Test plan** — from the acceptance criteria, one line each.
- **Affected apps/packages** — from the diff paths (in a monorepo, the top-level
  workspace directories touched).
- **Negative effects** — infer the candidates: breaking API or schema changes,
  migrations, dependency bumps, performance-sensitive paths, changed defaults.

Ask the author for:

- **Manual verification actually performed** — what they exercised by hand. Do not
  invent this.
- **Screenshots or recordings** — required if the diff touches UI (components,
  templates, styles).
- **Related PRs** — if commits or comments reference other PRs, or the work is
  part of a stack.
- **Negative effects you inferred** — confirm or correct them; the author knows
  the blast radius better than the diff does.

## PR Description Template

```markdown
## [TICKET-ID] - Title

### Description

**Context (Why):** {The problem or business reason. Why does this change exist?}

**What:** {Brief technical summary of the modifications.}

**Ticket:** {Jira URL}

### Apps / Packages Affected

- [ ] {workspace or app touched by the diff}
- [ ] Other: {specify}

### Changes Made

- `path/to/file.ts` — {what changed here and why}
- {Change #2}

### Testing / Verification

Automated: {tests added or updated, and the result of running them}
Manual: {what the author exercised by hand}

Reviewer steps:
1. {Step 1}
2. {Step 2}

### Checklist

- [ ] I have performed a self-review of my own code
- [ ] My changes generate no new warnings
- [ ] I have added tests that prove my fix is effective or that my feature works
- [ ] New and existing unit tests pass locally with my changes
- [ ] Documentation has been updated (if applicable)

### Possible Negative Effects

{Risks, trade-offs, breaking changes, deliberate omissions, follow-up tickets.
Write "None identified" if genuinely none.}

- {Negative #1}

### Review Notes (if applicable)

{Findings the author adjudicated during review and why, known trade-offs a
reviewer would otherwise flag.}

### Screenshots (if applicable)

{UI screenshots or recordings, or "N/A" for non-UI changes.}

### Related PRs (if applicable)

{Links, or "None".}
```

## Create it

```bash
git push -u origin <branch>

gh pr create --base <base> \
  --title "[Fix] PORTAL-482: reject expired SSO sessions at the boundary" \
  --body "$(cat <<'EOF'
...body...
EOF
)"
```

Use the heredoc so formatting survives. Add `--draft` when review is not yet
wanted. Only pass `--reviewer` or `--label` if the author named them or CODEOWNERS
handles it automatically.

Never `--force` push to a shared branch. If the push is rejected as
non-fast-forward, report it and ask — do not force, and do not rebase published
commits unasked.

## Output Rules

- Use the exact template structure — do not skip sections. Sections marked
  "if applicable" may be `N/A`; the rest must be filled.
- Leave every checkbox unchecked (`- [ ]`). The author checks them after their own
  self-review — you do not get to self-certify on their behalf.
- Only list apps/packages the diff actually touches, and only check ones the
  author confirmed.
- Context and What: one to two sentences each. The description is reviewer-facing
  orientation, not a replay of the commit log.
- List changes in order of impact, not file order.
- Updating an already-open PR: preserve existing checked items and any reviewer
  discussion — never overwrite the body wholesale without showing the diff first.
- Output the full description for the author before creating the PR.

## After

Report the PR URL. Then add it as a comment on the Jira ticket
(`addCommentToJiraIssue`) so the trail works in both directions. Only transition
the ticket's status if the author asks.

Do not merge. Opening the PR is where your job ends.
