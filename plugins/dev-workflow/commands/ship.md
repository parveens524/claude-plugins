---
description: Run the full issue-to-PR pipeline - analyse, ticket, branch, design, plan, implement, review, PR
argument-hint: <issue description, bug report, or requirement>
model: sonnet
---

Drive this issue or requirement from raw text to an open pull request:

$ARGUMENTS

You are the orchestrator. Run the phases below **in order** and do not skip a gate.
Announce each phase in one line before starting it.

## Models

Skills have no model of their own — they execute in this context — so this command
runs on Sonnet and the phases that are mechanical run on Sonnet with it: ticket,
branch, PR.

Judgment is delegated to agents, which carry their own model. The three that
produce the specification documents — `requirement-analyst`, `system-designer`,
`implementation-planner` — run on Opus. The implementers run on Sonnet, executing
an approach that was already decided. The reviewer runs on Opus, because it is the
only thing checking them.

Cheap orchestrator, expensive specialists. Do not "upgrade" a phase by running it
yourself instead of dispatching its agent — that silently drops it to Sonnet.

## Feature docs folder

The three specification documents live outside the repo, one folder per feature:

```
<docs-root>/<repo>/<service>/<feature>/
    requirement.md    Phase 1
    design.md         Phase 4
    plan.md           Phase 5
```

`<docs-root>` is not hardcoded: it is `$SHIP_FEATURE_DOCS_ROOT` if set, otherwise
`$HOME/Services-features`. The `requirement-analyst` agent creates this folder in
Phase 1 and owns the naming rules for `<repo>`, `<service>` and `<feature>`. Take
the absolute path from its report and pass it to every later phase and every
agent dispatch — resolve it once, do not re-derive it.

These files are the specification. Do not restate their contents in the state
file below; two copies of the acceptance criteria will disagree by Phase 7.

## Handoff contract

After Phase 2 you keep pipeline state in `.claude/ship/<TICKET>.md` inside the
repo (create the directory if needed). Subagents get no conversation history, so
this file plus the absolute paths in their prompt are the only context they have.

```md
# <TICKET>: <one-line summary>
Type: bug | story | enhancement
Jira: <issue url>
Branch: <branch name>
Base: <base branch>
Feature docs: <absolute path to the feature folder>
Review round: 0

## Decisions
<choices made where the spec was silent, and by whom>

## Review log
<findings per round, and how each was resolved>
```

## Phase 1 — Analyse

Dispatch `requirement-analyst` with the raw issue text above and the repo root. It
reads the code, asks the author what the code cannot answer, creates the feature
docs folder, and writes `requirement.md`. Do not analyse it yourself and do not
write product code in this phase.

Gate: `requirement.md` exists on disk with a classification, acceptance criteria,
and affected files identified by reading the actual code. Record its absolute path.

## Phase 2 — Jira ticket

Invoke the `dev-workflow:jira-ticket` skill with the Phase 1 output. It asks for the project
key and confirms the ticket before creating it.

Gate: a real issue key exists. Write `.claude/ship/<TICKET>.md`, and record the
key in `requirement.md`'s `Ticket:` header.

## Phase 3 — Branch

Invoke the `dev-workflow:git-conventions` skill to create the branch off the correct base.

Gate: `git status` shows the new branch, clean tree.

## Phase 4 — Design

Dispatch `system-designer` with the absolute path to the feature docs folder, the
repo root, and the ticket key. It writes `design.md`.

Gate: `design.md` exists, its approach traces to the acceptance criteria, and any
new entry point has an authorization decision recorded. Depth scales to the change
— a short design for a bug fix is a pass, not a gap.

## Phase 5 — Plan

Dispatch `implementation-planner` with the same folder path, the repo root, and the
ticket key. It writes `plan.md`.

Gate: every acceptance criterion appears in the coverage table, and every slice
names an owner and an explicit file set. If it reports design gaps, resolve them
against Phase 4 before dispatching implementers.

## Phase 6 — Implement

Dispatch one agent per slice in `plan.md`, in the order the plan gives:

- server, API, data, jobs, infra → `backend-implementer`
- UI, components, pages, client state → `frontend-implementer`

Run slices concurrently only where the plan says they are parallel and their file
sets are genuinely disjoint. When in doubt, sequential.

Each agent prompt must be self-contained: absolute paths to `requirement.md`,
`design.md` and `plan.md`, the absolute path to `.claude/ship/<TICKET>.md`, the
repo root, which slice number it owns, and the instruction to follow the
`dev-workflow:git-conventions` skill when it commits.

Gate: every slice reports done and `git diff <base>...HEAD` is non-empty. If an
agent returns a `## Missing inputs` list, answer it and re-dispatch — do not
implement its slice yourself.

## Phase 7 — Review loop (max 2 fix rounds)

1. Dispatch `change-reviewer` with the paths to `requirement.md` and `design.md`,
   the state file, the repo root, and the base branch. It does not edit code.
2. No blocking findings → go to Phase 8.
3. Blocking findings → append them to `## Review log`, increment `Review round`,
   and send them back to the agent that owns the affected slice. Return to step 1.
4. **After 2 fix rounds**, stop looping. Use AskUserQuestion to put the surviving
   findings to the author: valid (fix it), invalid (drop it, record why in
   `## Decisions`), or defer (drop it and note a follow-up ticket is needed).
   Never start a third automatic round.

Gate: review passes, or the author has adjudicated every remaining finding.

## Phase 8 — PR

Invoke the `dev-workflow:pr-conventions` skill. It confirms with the author before pushing,
then opens the PR and links the Jira issue.

Gate: PR URL reported back to the author.

## Rules

- One phase at a time. If a gate fails, fix it or stop and say why — never
  proceed on a failed gate.
- Never `git push --force`, never `--no-verify`, never commit secrets.
- Anything ambiguous in Phases 1, 2 or 4 gets asked, not assumed — those three can
  reach the author. From Phase 5 on, ambiguity gets recorded in `## Decisions` with
  the assumption made. An agent that reports it could not ask is telling you to ask
  on its behalf and re-dispatch.
- If implementation contradicts the design, update `design.md` and say so — a
  design that no longer matches the code is worse than no design.
- Resuming: if `.claude/ship/<TICKET>.md` exists, read it and its
  `Feature docs:` folder, then continue from the first incomplete phase. Which
  of the three documents exist tells you how far Phases 1, 4 and 5 got.
