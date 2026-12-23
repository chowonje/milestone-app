---
name: plan
description: Inspect Milestone goals, or draft a new goal or work plan for review in the Milestone Mac app. Use when the person asks to see goals or plan work in Milestone.
---

# Milestone goals and plans

Call `devmap.status` with `{"targetAgent": "claude_code"}` and `devmap.goals`
on the connected `devmap` MCP server. Check the local project, editable project
and data store. Stop if they disagree with the open folder, a tool is missing
or the scope is hosted, and point the person to Settings → Connections in the
Milestone app. Never run a fallback command or change settings.

To inspect, only read. Resolve a goal number to its canonical ID in this
project.

To draft, use the latest scoped project revision as `expectedRevision` and
follow the live tool schema:

- New goal: `devmap.goal_change_draft` with `goal.create`.
- Work steps: `devmap.plan_draft` with a summary and explicit tasks, each with
  a key, title, description, acceptance criteria and dependencies.

Start with `dryRun: true` and show the draft. Save only when asked, with
`dryRun: false` and a fresh UUID request ID. Reuse that ID only for an exact
retry. On a revision conflict, refresh and show the difference before proposing
another save.

Preview a saved proposal with `devmap.change_preview` or
`devmap.plan_draft_preview` and the exact returned ID. Check the project, target
and revision, and summarize the changes. The person decides in the Mac app.
Never apply changes, create executable tasks, approve Context, accept results or
write to GitHub.
