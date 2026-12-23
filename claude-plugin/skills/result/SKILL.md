---
name: result
description: Check the result and review status of a Milestone work step and point the person to the right review in the Mac app. Read-only.
---

# Milestone result review

Call `devmap.status`, then `devmap.next_action`, on the connected `devmap` MCP
server, each with `{"targetAgent": "claude_code"}`. Check the local project,
editable project, data store and requested work step. Stop if tools are missing,
the project does not match the open folder or the result is ambiguous, and point
the person to Settings → Connections in the Milestone app. Never run a fallback
command.

For a known run ID, call `devmap.run_status` and confirm that the task, agent
and run match. Report the available result summary and verification evidence, and
keep unverified work apart from a completed review. If another result comes
first, say which review owns the current action. During recovery, do not retry a
submission or decision.

Point the person to Agent Work → Result review in the Mac app. Keep this check
read-only. Do not open private files, claim work, submit a result, make a
decision, accept changes or change GitHub.
