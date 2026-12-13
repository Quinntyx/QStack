---
name: harness-delegation
description: "Use when a skill names harness-delegation, or before starting, waiting for or
  cancelling a child in Codex. Choose between native agents and T3 Code delegation."
metadata:
  type: guideline
---

# Choose the route

- For a foreground child on this provider with an available model, inherited settings and the
  same checkout, use the native `spawn_agent` tool when available. Keep the agent ID and wait
  for its result with the native wait tool.
- Use T3 Code's `delegate_task` for another provider, requested settings, a separate worktree,
  background work or an explicit request for that tool. Let T3 allocate the checkout. If the
  required route or model is unavailable, say what is missing before changing the plan.

# Follow a T3 task

- Use the provider routing in `model-selection`. Keep the returned `taskId` and follow `next`.
  If it says to wait for a wake, end the turn and read the result with `task_status` after the
  wake. Use `task_cancel` to stop a task you no longer need.
- Name each T3 child by its returned `link` when reporting the result.
