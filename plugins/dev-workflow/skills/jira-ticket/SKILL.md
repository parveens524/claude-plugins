---
name: jira-ticket
description: Create a well-formed Jira issue from an analysed requirement using the Atlassian MCP tools - resolves cloudId, asks for the project key, picks the right issue type from what the project actually offers, and confirms before creating. Use when a requirement or bug needs a Jira ticket, or when the user asks to file/raise/create a ticket, story, bug, or task.
---

# Jira Ticket Creation

Every Atlassian MCP call requires a `cloudId`. Resolve it first or every call
fails.

## 1. Resolve the site

Call `getAccessibleAtlassianResources` to get the `cloudId`. If more than one site
comes back, ask which one — do not guess. Cache it for the rest of the session.

## 2. Get the project key

Ask the author for the project key (e.g. `PORTAL`). If they don't know it, call
`getVisibleJiraProjects` with a `searchString` and offer the matches.

Never invent a key. A ticket in the wrong project is worse than no ticket.

## 3. Pick an issue type that actually exists

Call `getJiraProjectIssueTypesMetadata` for the project and map your
classification onto what that project really offers:

| Classification | Preferred | Fallback |
|---|---|---|
| Bug | `Bug` | `Defect`, else `Task` |
| Story | `Story` | `Task` |
| Enhancement | `Improvement` / `Enhancement` if present | `Story` + label `enhancement` |

Most projects have no `Enhancement` type — that is why the fallback exists. Do not
pass a type name you have not seen in the metadata response; the create call will
be rejected.

## 4. Compose the issue

**Summary** — imperative, specific, under ~80 chars, no ticket prefix, no
"Fix issue where". `Session expires early for SSO users`, not `Login bug`.

**Description** — pass `contentFormat: "markdown"`.

Bug:
```md
## Summary
## Steps to reproduce
1.
## Expected
## Actual
## Root cause
<the actual defective code path, file:line — if known>
## Environment
## Acceptance criteria
- [ ]
```

Story / enhancement:
```md
## Context
<why this is worth doing>
## Requirement
## Scope
In: / Out:
## Acceptance criteria
- [ ]
## Assumptions
## Out of scope
```

Carry over the acceptance criteria from the analysis phase verbatim. Do not
re-summarise them into something vaguer.

## 5. Confirm, then create

Show the author the summary, type, project, and description before creating.
Ticket creation is visible to the whole team and awkward to undo — one
confirmation is cheap.

```
mcp__plugin_atlassian_atlassian__createJiraIssue
  cloudId, projectKey, issueTypeName, summary,
  description, contentFormat: "markdown",
  additional_fields: { labels: [...], priority: { name: "High" } }
```

`additional_fields` is the only way to set labels, priority, components, fix
versions, or custom fields — they are not top-level parameters.

Only set priority, assignee, sprint, or epic link if the author asked for them or
your project instructions require them. Guessing priority on someone else's board
is how you start an argument.

## 6. Report back

Return the issue key and browse URL, and state the type and labels used. If you
had to fall back on issue type (e.g. `Story` + `enhancement` label because the
project has no `Enhancement` type), say so — the author may want to correct it.

If creation fails, report the Jira error verbatim. Do not retry with mutated
fields more than once, and never silently downgrade the issue type to make the
call succeed.
