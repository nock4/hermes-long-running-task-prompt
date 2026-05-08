# Long-Running Task Prompt Playbook

A practical prompt playbook for turning rough task ideas into strong prompts for long-running autonomous agent work: overnight Codex `/goal` sessions, Claude Code lanes, scheduled agent jobs, tmux-backed workers, and multi-hour implementation/research runs.

Inspired by [BOOTOSHI’s X post on mastering overnight workflows with Codex `/goal` mode](https://x.com/kingbootoshi/status/2052510026535936157): use a detailed PRD, a concrete stop condition, code-enforced guardrails, layered tests, and durable progress reports so an agent can keep working productively without supervision.

The playbook helps builders create prompts with:

- PRD-style mission statements
- mechanical “done means” acceptance criteria
- explicit allowed/forbidden scope
- guardrails against fake tests, skipped verification, and broad drift
- durable checkpoints and progress logs
- layered verification expectations
- final report contracts
- clarification questions when critical context is missing

## Who this is for

Builders using autonomous coding agents who want to wake up to reviewable results instead of vague self-reports.

## Files

- `SKILL.md` - the reusable prompt-building playbook
- `.gitignore` - minimal ignore rules
- `GITHUB_BLURB.md` - suggested GitHub metadata
- `LICENSE` - MIT license

## Use it

Read `SKILL.md`, then ask your agent to apply it to a task. Example prompts:

```text
Use the long-running task prompt playbook to create a Codex goal-mode prompt for this refactor.
```

```text
Generate an overnight Claude lane prompt for this repo. Ask me for anything missing that would improve the result.
```

```text
Turn this project idea into a long-running autonomous task prompt with checkpoints and verification.
```

## Core pattern

1. Write a concrete PRD-style mission.
2. Define what “done” means mechanically.
3. Set scope boundaries: allowed paths, forbidden paths, risky actions.
4. Add guardrails the agent should not bypass.
5. Require layered verification: unit, integration, end-to-end where relevant.
6. Checkpoint progress to disk so the run can survive interruption.
7. End with a final report that includes changed files, commands run, results, risks, and next steps.

## Notes

This is a recipe/playbook, not a code package. It is intentionally tool-agnostic: use it with Codex, Claude Code, local agent harnesses, scheduled jobs, or any autonomous coding workflow.
