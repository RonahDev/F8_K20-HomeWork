# Student Harness Kit

A trimmed-down kit for learning the basic building blocks of "harness
engineering" in agentic coding: skills, agents, hooks.

## What's in the kit

**9 skills** (`.agents/skills/<name>/SKILL.md`): `hs-backend-development`, `hs-brainstorm`, `hs-build`, `hs-code-review`, `hs-devops`, `hs-frontend-development`, `hs-plan`, `hs-ship`, `hs-test`.

**5 specialized agents** (`.agents/agents/*.md`, `subagent: true`): `code-reviewer`, `fullstack-developer`, `planner`, `researcher`, `tester`.

**3 hooks** (`.agents/hooks.json` + `.agents/kit-hooks/*.mjs`): `privacy-block` and `scout-block` on `PreToolUse`, plus `language-prompt` on `PreInvocation` to inject language guidance as an ephemeral system message before each model invocation. `SessionStart`/`session-init` and `descriptive-name` are not wired.

Commands are not ported in this pass - Antigravity's workflow file path under `.agents/` is not confirmed by official docs beyond UI-driven creation, so no workflow files are shipped rather than guessing a path.

## Working rules

- Do not write or modify implementation code until a plan exists and has
  been reviewed, or the user has explicitly requested implementation
  directly. A user may say "just code it" to skip planning for a trivial
  task, but never skip a required safety, privacy, or confirmation guard.
- Follow the plan; if reality forces a deviation, say so and why, don't
  silently diverge.
- Write a test for logic whose correct behavior isn't obvious from reading
  it; never claim "done" without having actually run a check that proves it.
- Commit each finished task locally only under a commit policy the user
  approved at the start of the build. Treat push, opening a pull request,
  and merge as separately confirmed steps - never chain them automatically.
