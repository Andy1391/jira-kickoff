# jira-kickoff Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** A Claude Code plugin repo shipping one skill, `/jira-kickoff <KEY|URL>`, that fetches a Jira issue, creates a convention-named branch from a chosen base, moves issues to In Progress, and starts building the task.

**Architecture:** Single-plugin marketplace repo. All behavior lives in `skills/jira-kickoff/SKILL.md` as instructions; Jira via Atlassian MCP, git via Bash. No scripts, no API tokens.

**Tech Stack:** Claude Code plugins (`.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`), Markdown skill, Atlassian MCP, git.

**Spec:** `docs/superpowers/specs/2026-12-13-jira-kickoff-design.md`

## Global Constraints

- Plugin and skill name: `jira-kickoff`. Repo root: `/Users/andriymarchuk/projects/jira-kickoff`.
- Branch: `<type>/<KEY>_<title>`; Story→`story`; Bug, Sprint Bug, Regression Bug→`bug`; Epic→`epic`; else→`task`; title `[a-z0-9_]`, single `_`, key keeps case, whole name < 80 chars.
- Base candidates checked: `dev`, `development`, `develop`, `staging`, `master`, `main`, `production` + manual input.
- Statuses move only after the branch exists; skip In Progress / Done.
- Never commit, push or open PRs.
- Git can't write `.git` inside this sandbox: commit steps are done by the user after `git init`.

## Review Focus

- Atlassian MCP absent or unauthenticated → skill stops with connect instructions, touches nothing.
- Parent with zero children for the picked assignee → say so, continue with the parent issue only (ask).
- Workflow has no transition named "In Progress" (e.g. "In Development") → list available transitions and ask, don't guess.
- Branch name already exists locally/remote → offer switch to it or add suffix, never overwrite.
- Non-ASCII / punctuation-heavy titles (`Fix "login" — 2FA & SSO!`) → `fix_login_2fa_sso`, truncated on a word boundary under 80.

Each is pinned by a scenario in Task 3.

---

### Task 1: Plugin scaffold

**Files:**
- Create: `.claude-plugin/plugin.json` — `name: jira-kickoff`, `version: 0.1.0`, description, author placeholder.
- Create: `.claude-plugin/marketplace.json` — marketplace `name: jira-kickoff`, one plugin `{ "name": "jira-kickoff", "source": "./" }`.
- Create: `.gitignore` (`.DS_Store`).

**Interfaces:** Produces the plugin root that Task 2 drops `skills/jira-kickoff/SKILL.md` into.

- [ ] Step 1: Write both JSON files.
- [ ] Step 2: Verify: `python3 -m json.tool .claude-plugin/plugin.json && python3 -m json.tool .claude-plugin/marketplace.json` → both print, exit 0.
- [ ] Step 3: Verify (if CLI available): `claude plugin validate .` → no errors.

### Task 2: The skill

**Files:**
- Create: `skills/jira-kickoff/SKILL.md`

**Interfaces:** Consumes Task 1 layout. Frontmatter: `name: jira-kickoff`, `description` starting "Use when…" with triggers ("kick off WU-123", "start jira task", "pick up ticket", Jira URL), `argument-hint: <ISSUE-KEY or Jira URL>`.

- [ ] Step 1: Write sections in flow order 0–7 exactly as the spec's Flow: 0 preflight (inside a git repo, MCP reachable), 1 fetch, 2 assignee, 3 base, 4 branch (+ naming table, 3 worked examples incl. `story/WU-1951_delete_users_from_the_system`), 5 statuses, 6 source choice, 7 build + final report. Questions via AskUserQuestion.
- [ ] Step 2: Encode each Review Focus case at the step it belongs to.
- [ ] Step 3: Verify: `wc -w skills/jira-kickoff/SKILL.md` < 1500 words; frontmatter parses (`head -5`).

### Task 3: Scenario check + README

**Files:**
- Create: `README.md` — what it does, requirements (Atlassian MCP connected), install (`/plugin marketplace add <github-user>/jira-kickoff`, `/plugin install jira-kickoff@jira-kickoff`), usage, flow summary.

- [ ] Step 1: Dispatch a fresh subagent with only SKILL.md and these scenarios; ask it to narrate what it would do and the exact branch name:
  1. Story `WU-1951` "Delete users from the system", repo has `development`+`main` → offers those two + manual; `story/WU-1951_delete_users_from_the_system`; status moved after branch.
  2. Epic with children for Ann and Bob, user picks Bob → only Bob's non-Done children moved.
  3. MCP not connected → stops before any git command.
  4. Workflow transition "In Development" only → asks.
  5. Title `Fix "login" — 2FA & SSO!` type Bug key `AB-7` → `bug/AB-7_fix_login_2fa_sso`.
  6. Branch already exists → offers switch/suffix.
  7. Empty description → goes straight to manual input.
- [ ] Step 2: Fix SKILL.md wherever narration deviates; re-run failing scenarios until all match.
- [ ] Step 3: Write README.
