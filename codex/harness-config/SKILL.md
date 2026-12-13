---
name: harness-config
description: "Use when a skill names harness-config, when changing Codex settings, skills or
  instructions, or when bootstrapping a repository AGENTS.md in Codex."
metadata:
  type: guideline
---

# Find the active home

- Codex reads `config.toml` under `$CODEX_HOME`, normally `~/.codex`. In T3 Code check the
  provider's CODEX_HOME path. The desktop app and a T3 thread can use different homes.
- Check which layer sets the value: the user's config, a trusted project's `.codex/config.toml`,
  the selected profile or a launch override. Change the owning source. Keep login state, tokens
  and session files out of the repository.

# Skills and instructions

- QStack links `<name>/SKILL.md` directories under the active home's `skills/`. Follow the link
  to edit the QStack checkout. For project skills, check `.agents/skills/` from the working
  directory up to the repository root. Check discovery in a fresh session with `/skills` or the
  app server's `skills/list`.
- Codex reads the first nonempty global `AGENTS.override.md` or `AGENTS.md`, then local rules
  from the repository root down to the working directory. QStack owns only its marked block in
  the global file. Update that block from the checkout with `bin/qstack install codex` targeting
  the same home.
- When asked to bootstrap project guidance, inspect the repository first. Use `/init` if the
  interactive client offers it, or draft `AGENTS.md` from the repository's own commands and
  conventions. Follow `agent-repo-guidance` for the review and checks.
