---
name: next
description: Show the current Milestone project, its next action and the reason for it. Use when the person asks what to work on next in Milestone or wants to check the connection. Read-only.
---

# Milestone next action

Call `devmap.status`, then `devmap.next_action`, on the connected `devmap` MCP
server, each with `{"targetAgent": "claude_code"}`. Check that the project ID,
selected editable project and workspace match the open folder. If the tools are
missing or the projects disagree, stop and point the person to
Settings → Connections in the Milestone app. Never install a runtime, try
another data store or fall back to a shell command.

Report the project name, the goal and one next action from
`currentWork.primaryAction`, with its reason. Explain any blocker or human
decision briefly and name the screen in the Mac app that owns it. If the action
is missing or contradictory, refresh once, then say what is uncertain. Do not
infer an approval from a task status or a suggested command.

This check is read-only. Do not claim a task, pull Context, write proposals,
send progress, submit results, make decisions or change GitHub.
