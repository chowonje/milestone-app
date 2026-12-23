---
name: session
description: Check the current Milestone work session, its latest progress and any blocker. Use when the person asks how work tracked in Milestone is going. Read-only.
---

# Milestone work session

Call `devmap.status`, then `devmap.next_action`, on the connected `devmap` MCP
server, each with `{"targetAgent": "claude_code"}`. Check the local project,
editable project, data store and active work step. Stop if the project differs
from the open folder, an ID is ambiguous or the tools are missing, and point the
person to Settings → Connections in the Milestone app. Do not run commands or
change the active project.

If a run is active, call `devmap.run_status` with its exact run ID. Check that
the task, agent and branch match the request. Summarize the recorded progress
and the next action, and say when evidence is stale or missing. For a pending
review or recovery, point to Agent Work in the Mac app and keep the existing run.

This skill only reads. Do not begin or resume work, claim another run, read
packet files, send progress, submit a result, decide a review or change GitHub.
