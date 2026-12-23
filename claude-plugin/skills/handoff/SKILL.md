---
name: handoff
description: Check whether a Milestone work step is ready to hand off to Claude Code and explain what still needs the person's approval in the Mac app. Read-only.
---

# Milestone handoff readiness

Call `devmap.status`, then `devmap.next_action`, on the connected `devmap` MCP
server, each with `{"targetAgent": "claude_code"}`. Check the local project,
editable project, data store and requested work step. On a mismatch or a missing
tool, stop and point the person to Settings → Connections in the Milestone app.
Never switch to another server or run a shell command.

Use `currentWork.primaryAction` to tell apart a missing plan, a missing
approval, an active run, a pending review and a ready handoff. Name the goal,
exact work step, branch and target agent where available. If a run already
exists, inspect it with `devmap.run_status` and its exact run ID, and avoid a
second claim. For a human decision, point to Agent Work in the Mac app.

This skill only checks readiness. When the step is ready, the person approves it
in the app and pastes the handoff command from there. Never pull a packet, start
the work, expose private context, write to GitHub or decide for the person.
