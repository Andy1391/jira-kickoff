# jira-kickoff

A Claude Code plugin that kicks off work on a Jira issue in one command:

```
/jira-kickoff WU-1951
```

It fetches the issue, asks whose work to pick up, forks a branch named after the issue from the base you choose, moves the issues to **In Progress**, and then starts building the task — from the Jira description or from your own instructions. It never commits, pushes, or opens a pull request: you review and commit yourself.

## Requirements

- [Claude Code](https://claude.com/claude-code)
- The **Atlassian (Jira) MCP** connector, connected and signed in (`/mcp`, or claude.ai → Settings → Connectors)
- Run it from inside the project's git repository

## Install

```
/plugin marketplace add Andy1391/jira-kickoff
/plugin install jira-kickoff@jira-kickoff
```

Update later with `/plugin marketplace update jira-kickoff`.

## Usage

```
/jira-kickoff WU-1951
/jira-kickoff https://your-site.atlassian.net/browse/WU-1951
```

Or just say "kick off WU-1951" / "start jira task WU-1951".

## What it does

1. **Fetch** the issue through the Atlassian MCP (stops if the connector is missing).
2. **Pick assignee** — for an Epic/Story with children, choose whose children to start (you first); a single task or subtask is used as is.
3. **Pick base branch** — offers only branches that exist on `origin` among `dev`, `development`, `develop`, `staging`, `master`, `main`, `production`, or type your own.
4. **Create branch** `<type>/<KEY>_<title>`:

   | Jira type | prefix |
   |---|---|
   | Story | `story` |
   | Bug, Sprint Bug, Regression Bug | `bug` |
   | Epic | `epic` |
   | everything else | `task` |

   Leading department tags like `[BE]` / `[FE]` are dropped; the title is lowercased, non-alphanumerics become `_`, max 80 characters, cut on a word boundary.
   Example: `story/WU-1951_delete_users_from_the_system`.
   Uncommitted changes and existing branch names are asked about, never overwritten.
5. **Move statuses** to In Progress — only after the branch exists. Already started or done issues are skipped; if your workflow has no "In Progress", it asks which transition to use.
6. **Choose source** — build from the Jira description, or type what to do (asked directly when the description is empty).
7. **Build** — short plan, implementation on the new branch, tests if the project has them, then a report. No commit.

## Layout

```
.claude-plugin/
  plugin.json        plugin manifest
  marketplace.json   lets this repo be added as a marketplace
skills/jira-kickoff/
  SKILL.md           the skill
```
