# jira-kickoff — design

Approved 2026-12-13.

## Intent

Take a Jira issue from "assigned" to "being built" in one command (`/jira-kickoff WU-1951`), with branch names matching the team convention, Jira statuses kept in sync, and Claude starting the implementation.

## Goals

- Fetch the issue via the Atlassian (Jira) MCP — key or URL.
- Let the user choose whose work to pick up; for parent issues (Epic / Story) handle all children assigned to that person.
- Let the user choose the base branch from the ones that really exist in the repo, or type one.
- Create the branch `type/KEY_title_words`.
- Move the relevant issues to In Progress — only after the branch exists.
- Ask whether to work from the Jira description or a manual instruction, then build it.

## Non-goals

- Committing, pushing, opening PRs/MRs.
- Talking to Jira via REST/API tokens (MCP only).
- Publishing the repo (the user pushes it to GitHub).

## Anti-goals

- Issues marked In Progress when no branch was created.
- Branch names diverging from the team `create-branch` convention.
- Silently carrying unrelated uncommitted changes onto the new branch.

## Approaches considered

1. **Plugin repo** (marketplace + plugin manifest + `skills/jira-kickoff/SKILL.md`) — installable/updatable via `/plugin`. **Picked**: matches how the team ships `tms-skills`, cost is two small JSON files.
2. Bare skill folder copied into `~/.claude/skills/` — simpler, no install/update story.
3. Plugin + REST helper scripts — works without MCP but needs tokens and more code; user asked for MCP.

## Flow (decided)

1. **Fetch issue** via Atlassian MCP. If MCP is missing/unauthenticated, stop and explain how to connect.
2. **Pick assignee.**
   - Parent (Epic / Story with children): list distinct assignees of the children, current user first; user picks.
   - Single task / subtask: that issue only.
3. **Pick base branch.** `git fetch`, then offer only existing candidates among `dev`, `development`, `develop`, `staging`, `master`, `main`, `production`, plus manual input.
4. **Create branch** `<type>/<KEY>_<title>`:
   - type: Story→`story`; Bug, Sprint Bug, Regression Bug→`bug`; Epic→`epic`; anything else→`task`.
   - title lowercased, `[a-z0-9_]` only, words joined by single `_`, whole name < 80 chars, key keeps its case.
   - Example: `story/WU-1951_delete_users_from_the_system`.
   - Dirty working tree → ask first (bring along / stash / abort).
5. **Move statuses** to In Progress for the picked person's children (or the single issue). Skip ones already In Progress or Done. Report moved/skipped.
6. **Choose source:** Jira description, or manual input. Empty description → go straight to manual input.
7. **Build:** short plan, then implement on the new branch. Stop before committing; report what changed.

## Left to the builder

- Exact MCP tool names and transition lookup (transition names differ per workflow — match "In Progress" case-insensitively, ask if not found).
- How the description (ADF / markdown) is rendered to Claude.
- README wording and manifest metadata.
