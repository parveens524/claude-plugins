# dev-plugins

Personal Claude Code plugin marketplace.

## Install

```

```

Then restart or run `/plugin` to confirm it loaded.

## dev-workflow

One entry point: `/ship <issue or requirement>`. It runs eight gated phases and
stops rather than proceeding on a failed gate.

| Phase | Handled by | Kind | Model | Writes |
|---|---|---|---|---|
| 1. Analyse the issue or requirement | `requirement-analyst` | agent | `opus` | `requirement.md` |
| 2. Create the Jira ticket | `jira-ticket` | skill | `sonnet` | |
| 3. Create the branch | `git-conventions` | skill | `sonnet` | |
| 4. Design the change | `system-designer` | agent | `opus` | `design.md` |
| 5. Break it into slices | `implementation-planner` | agent | `opus` | `plan.md` |
| 6. Implement | `backend-implementer`, `frontend-implementer` | agents | `sonnet` | |
| 7. Review, max 2 fix rounds | `change-reviewer` | agent | `opus` | |
| 8. Push and open the PR | `pr-conventions` | skill | `sonnet` | |

### Models

Only agents can declare a model. Skills have no `model:` field — they execute in
the calling context and inherit whatever it is on. So the split is structural:

- **`/ship` is pinned to `sonnet`.** Orchestration is following a gated script, and
  the three phases that stay skills — ticket, branch, PR — are mechanical
  derivation. They inherit Sonnet from the command.
- **The three specification phases are agents on `opus`.** Classifying a
  requirement, choosing an approach, and slicing work are the judgment calls that
  the rest of the pipeline is stuck with, so they get the better model.
- **Implementers are `sonnet`** — they execute an approach that was already decided.
- **`change-reviewer` is `opus`**, because it is the only thing checking them.

Cheap orchestrator, expensive specialists. Aliases rather than pinned IDs
(`claude-opus-5`, `claude-sonnet-5`) so the plugin follows the current top of each
tier instead of rotting at a version.

The cost of the split: phases 1, 4 and 5 run in subagents, so their reasoning is
not visible in your transcript — only their report and the file they wrote. That is
also why they write files rather than talking: the three documents are the handoff.
Phases 1 and 4 carry `AskUserQuestion`, so they can still reach you; phase 5
cannot, and reports gaps back for you to resolve instead.

### Where things live

The three specification documents live **outside** the repo, one folder per
feature:

```
<docs-root>/
  <repo>/<service>/<feature>/
    requirement.md    phase 1 — problem, scope, acceptance criteria
    design.md         phase 4 — approach, alternatives rejected, failure modes
    plan.md           phase 5 — ordered slices, owners, AC coverage
```

`<docs-root>` is never hardcoded into the plugin. `requirement-analyst` resolves
it from `$SHIP_FEATURE_DOCS_ROOT`, falling back to `$HOME/Services-features` only
if that's unset — set the env var to move the whole tree somewhere else.
`<service>` is the `apps/` or `libs/` workspace being changed, and is omitted for
repos with no workspace layout. `<feature>` is a slug from the requirement, not
the ticket — phase 1 runs before the ticket exists.

Because these are outside git, they are not versioned and no teammate sees them.
`pr-conventions` therefore summarises them into the PR body and never links to
them.

Pipeline state stays in the repo at `.claude/ship/<TICKET>.md` — ticket, branch,
base, decisions, review log, and a pointer to the feature folder. It holds no
copy of the acceptance criteria; `requirement.md` is the single source. `/ship`
resumes from it, using which of the three documents exist to tell how far it got.

Everything also works on its own, without `/ship` — ask for a branch name or a PR
and the relevant skill loads; ask for a design or a plan and the matching agent is
dispatched. Run standalone, the skills inherit your session's model rather than
Sonnet, and the agents keep their own either way.

### Requires

- Atlassian MCP connected, for phase 2.
- `gh` authenticated, for phase 6.
- `frontend-plugin`, for frontend work in phases 6 and 7.
  `frontend-implementer` and `change-reviewer` load
  `frontend-plugin:frontend-best-practices` for React and TypeScript conventions,
  and `frontend-plugin:lisa` for the Mona Lisa design system. Skills are referenced
  by their plugin-qualified names.
- `ponytail@ponytail`, for the over-engineering pass in phase 7
  (`ponytail:ponytail-review`).

`/frontend-plugin:review` reviews a file, directory or PR against the same
conventions, but it is a command rather than a skill, so no agent can invoke it —
run it yourself when you want that review outside the pipeline.

### Tune per repo

Branch and commit conventions default to `<type>/<TICKET>-<slug>` and
Conventional Commits, but each skill checks the target repo first (existing
branches, `commitlint.config.*`, `.github/pull_request_template.md`) and follows
the repo when it differs. Edit the skills to change the defaults.
