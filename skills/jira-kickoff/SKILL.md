---
name: jira-kickoff
description: Use when starting work on a Jira issue — "kick off WU-1951", "start jira task", "pick up this ticket", "take PROJ-12", or a pasted Jira /browse/ URL. Fetches the issue via the Atlassian MCP, asks whose work to take (all children of an Epic/Story for that person), forks a convention-named branch from a chosen base, moves the issues to In Progress, then builds the task from the Jira description or the user's own instructions.
argument-hint: <ISSUE-KEY or Jira URL>
---

# Jira Kickoff

Take one Jira issue from "assigned" to "being built": branch first, statuses second, code last. Questions with choices go through `AskUserQuestion` (max 4 options; it always lets the user type their own answer, so free-text questions use it too). Never commit, push, or open a PR/MR.

## 0. Preflight — stop here if anything fails

1. Argument: an issue key (`WU-1951`) or a URL containing `/browse/<KEY>`. Missing → ask for it. Extract `KEY` (uppercase letters/digits, dash, number).
2. Atlassian MCP: find the Jira tools (names vary by install, e.g. `mcp__…Atlassian…__getJiraIssue`, `searchJiraIssuesUsingJql`, `getTransitionsForJiraIssue`, `transitionJiraIssue`, `atlassianUserInfo`, `getAccessibleAtlassianResources`). If they're deferred, load them with ToolSearch. If none exist, or only an `authenticate` tool exists, **stop before running anything else**: tell the user to connect the Atlassian connector (`/mcp`, or claude.ai → Settings → Connectors) and re-run. Do not call an `authenticate` tool yourself.
3. `git rev-parse --show-toplevel` — must be inside a git repo. If not, stop: "Run this from the project's repo."
4. Get the `cloudId` from `getAccessibleAtlassianResources` if the tools require it; if several sites, ask which.

## 1. Fetch the issue

`getJiraIssue(KEY)` → keep: summary, issue type, status, assignee, description, parent, subtasks. Not found → say so and stop.

Children: always run JQL `parent = KEY ORDER BY key` (fields: summary, issuetype, status, assignee, description). "Has children" means it returned at least one issue. For an Epic, also fetch one level deeper (`parent in (<child keys>)`) subtasks of its stories are included. Each issue (child or grandchild) belongs to its own assignee, and grandchild assignees appear in the step-2 list too. Keep key, summary, type, status, status category, assignee.

## 2. Pick whose work

- **Has children** → collect distinct child assignees, current user first (`atlassianUserInfo`), plus "Unassigned" if any. More than 4 options → show the current user, the 2 people with the most open children, and let the user type another name. Ask: "Whose tasks under KEY should I start?" The chosen set = children assigned to that person, excluding status category Done.
  - Chosen set empty → say "No open children of KEY for <person>." Ask: start the parent KEY itself, pick someone else, or stop.
- **No children** (task, bug, subtask, childless story) → the set is just KEY. Don't ask.

The branch is always named after **KEY** (the issue the user gave), not the children.

## 3. Pick the base branch

```bash
git fetch origin --prune
git branch -r --format='%(refname:short)'
```

Candidates, in this order, offered only if `origin/<name>` exists: `dev`, `development`, `develop`, `staging`, `master`, `main`, `production`. Mark the first existing one of `dev`/`development`/`develop` as recommended, else `main`/`master`. The user can always type another branch. If more than 4 exist, show the recommended one plus the first 3 others in list order.

Typed branch: strip a leading `origin/`. Resolve it as `origin/<name>` first, then local `<name>`. Neither exists → list up to 3 branches whose name contains the last path segment (e.g. `2.3` for `release/2.3`) and ask again, always with a "Stop" option.

No remote, or `git fetch` fails (offline, no credentials) → warn that remote refs may be stale and offer existing `origin/*` refs and local branches.

Remember the resolved base ref exactly (`origin/<name>` or local `<name>`).

## 4. Create the branch

### Name: `<type>/<KEY>_<title>`

| Jira issue type | `<type>` |
|---|---|
| Story | `story` |
| Bug, Sprint Bug, Regression Bug | `bug` |
| Epic | `epic` |
| Task, Sub-task, Improvement, anything else | `task` |

Title from the issue summary:
1. If the summary starts with department tags in square brackets (`[BE]`, `[FE]`, `[QA]`, `[iOS]`, several in a row like `[BE][API]` or `[BE] [FE]`), drop them all with the spaces/separators (`-`, `:`, `|`) right after them; they never go into the branch name. Only leading tags: brackets later in the summary are ordinary text. Then, if the summary starts with user-story boilerplate, strip it: leading "As a/an <role>," and "I want (to) / I need (to) / I'd like to / be able to", and any trailing "so that …" clause. Keep the action part.
2. Lowercase. Transliterate accents to ASCII where obvious (`é`→`e`); replace any other non-ASCII character with a space (not nothing, so words stay apart).
3. Every run of characters outside `[a-z0-9]` becomes a single `_`.
4. Trim leading/trailing `_`.
5. KEY keeps its case.
6. Whole name must be < 80 characters: drop whole words from the end (never cut mid-word), then trim `_`, and drop a trailing filler word (`and`, `or`, `to`, `the`, `a`, `of`, `for`, `with`).
7. Title empty after this (e.g. a non-Latin summary) → ask the user for a short English slug.

Examples:
- Story `WU-1951` "Delete users from the system" → `story/WU-1951_delete_users_from_the_system`
- Bug `AB-7` `Fix "login" — 2FA & SSO!` → `bug/AB-7_fix_login_2fa_sso`
- Story `LP-12` "As an administrator I want to bulk export user activity logs to CSV" → `story/LP-12_bulk_export_user_activity_logs_to_csv`
- Task `WU-2040` "[BE] Update invoice info" → `task/WU-2040_update_invoice_info`
- Sub-task `WU-2041` "[FE][Admin] - Fix [beta] badge colour" → `task/WU-2041_fix_beta_badge_colour`
- Sub-task `CRM-88` "API: add /v2/users endpoint (pagination)" → `task/CRM-88_api_add_v2_users_endpoint_pagination`

Ask: "Use this branch name?" with options "Yes" / "Edit" (typed). For an edited name, keep `<type>/<KEY>_` as given and re-apply rules 2–7 to the title part only.

### Name already exists

Check `git rev-parse --verify -q refs/heads/<branch>` and `refs/remotes/origin/<branch>`. Exists → ask:
- "Switch to the existing branch" → `git switch <branch>` (tracks origin if remote-only). Tell the user the chosen base is not used. Skip to the working tree check, then step 5.
- "Create `<branch>_2`" → increment `_N` until free, re-checking the 80-char limit (drop words to fit).
- "Stop".

Never overwrite, reset or force an existing branch.

### Working tree check

`git status --porcelain` not empty → ask: "Stash them (Recommended if unrelated)" (`git stash push -u -m "pre-<final-branch-name>"`) / "Bring them onto the new branch" / "Stop". Never discard changes. Remember the stash ref for the final report.

### Create

```bash
git switch --no-track -c <branch> <resolved-base-ref>
```

`--no-track` keeps `git pull` from pulling the base into the feature branch. If this command — or `git switch <branch>` on the switch path — fails (conflict with carried changes, etc.), show the error, restore any stash you made (`git stash pop`), and **stop without changing any Jira status.**

## 5. Move statuses (only after the branch exists)

For each issue in the chosen set (and the parent KEY if it is itself in the set):
- Status category already In Progress or Done → skip.
- `getTransitionsForJiraIssue` → pick the transition whose target is named "In Progress" (case-insensitive). None → ask which one means "started", listing transitions whose target status category is In Progress first (first one marked Recommended); reuse that answer for the rest of the set.
- `transitionJiraIssue`. On failure (e.g. required fields on the transition screen), note the error and continue with the others.
- Do not reassign issues; the picked person keeps them.

Report a short table: key, summary, old → new status, or "skipped (already …)" / "failed: …". Statuses stay moved even if the user stops later; say so if they stop.

## 6. Choose what to build from

- Description has content → ask: "Build from the Jira description" (show a 3–5 line summary of it) or "I'll describe what to do".
- Description empty (nothing but whitespace, headings or an unfilled template) → say so and go straight to asking the user what to do.

For a parent with several children, the work is the chosen children; read each child's description too and treat them as a checklist.

## 7. Build it

1. Read the repo enough to understand where the change goes (CLAUDE.md, README, related code).
2. Post a short plan: files to touch, steps, how you'll verify. Ask anything that is genuinely ambiguous in the task, once.
3. Implement on the new branch. Follow the project's conventions and run its tests/linters if it has them.
4. Stop before committing. Final report:
   - branch name and base, and any stash ref to restore
   - Jira status table from step 5
   - what changed (files) and how it was verified
   - anything left open or needing review
