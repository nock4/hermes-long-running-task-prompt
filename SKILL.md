---
name: long-running-task-prompt
description: Use when a builder wants to design an ideal prompt for a long-running autonomous agent task, overnight run, Codex /goal mode session, Claude lane, scheduled agent run, or tmux-backed worker. Produces a self-contained prompt with PRD-style acceptance criteria, guardrails, checkpoints, verification, and clarification questions for missing inputs.
version: 1.0.0
author: Community
license: MIT
metadata:
  tags: [prompting, autonomous-agents, overnight, codex, claude, scheduled-runs, guardrails]
---

# Long-Running Task Prompt Builder

## Overview

Use this playbook to turn a rough request into a high-leverage prompt for long-running autonomous work: overnight Codex `/goal` mode runs, Claude Code lanes, scheduled agent jobs, tmux-backed workers, or any agent expected to keep making progress without supervision.

The core pattern is:

1. Define a concrete PRD-style mission.
2. Define what **done** means mechanically.
3. Give the agent guardrails it cannot bypass.
4. Force durable checkpoints and progress reports.
5. Require real verification, not self-reported completion.
6. Ask the user for any missing information that materially changes quality or risk.

This is adapted from BOOTOSHI’s X post on Codex `/goal` mode and overnight autonomous workflows: a detailed PRD, a clear stop condition, repo-enforced guardrails, layered tests, and durable reports. Source: https://x.com/kingbootoshi/status/2052510026535936157

## When to Use

Use this when the user asks for any of these:

- “Help me prompt Codex for an overnight run.”
- “Generate a goal-mode prompt.”
- “Write a Claude lane prompt.”
- “Make this autonomous.”
- “Turn this into a long-running task.”
- “I want to wake up to results.”
- “Create a prompt for a big build/research/refactor run.”
- “Set up a multi-hour agent task.”

Do **not** use this for:

- Tiny one-shot tasks that can be done in the current turn.
- Pure brainstorming with no implementation or verification target.
- Dangerous actions without explicit user confirmation.
- Unbounded prompts like “make it better” unless you first convert them into acceptance criteria.

## Required Output Shape

When using this skill, produce:

1. **Missing clarity questions** only if needed.
2. **A copy-pastable long-running prompt**.
3. **Optional launch notes** if the target runner matters, e.g. Codex `/goal`, Claude Code, scheduled agent job, tmux lane.

Keep the final prompt clean and pasteable. Avoid preambles inside the prompt unless useful to the agent.

## Clarify If Missing

Ask the user for clarification before producing the final prompt if any missing item would materially affect safety, scope, or the chance of a good result.

### Must Clarify

Ask if missing:

- **Target runner:** Codex `/goal`, Claude Code, scheduled agent job, tmux lane, or other.
- **Repo/project path:** exact directory or artifact root.
- **Objective:** what should exist or be changed by the end.
- **Done condition:** how we know the task is complete.
- **Allowed scope:** files/directories/features the agent may change.
- **Forbidden scope:** files/directories/features the agent must not touch.
- **Verification commands:** test/build/lint/typecheck/e2e commands, if the repo has them.
- **Risk tolerance:** whether the agent may refactor broadly, add deps, migrate schemas, touch auth/payments/data, push commits, deploy, or contact external APIs.
- **Output expectations:** final report path, screenshots, review site, PR, patch, branch, chat summary, etc.
- **Time budget:** overnight, N hours, max turns, or bounded phase count.

### Usually Clarify

Ask if unclear:

- Whether the run should be **single-lane** or **parallel lanes**.
- Whether external web research is allowed or needed.
- Whether the agent may install packages.
- Whether destructive commands are allowed.
- Whether to prioritize breadth of attempts or depth on one solution.
- Whether partial progress is acceptable and where it should be checkpointed.

### Do Not Over-Ask

If sensible defaults are obvious, state the assumption and proceed. Default to:

- narrow vertical slices over sprawling refactors;
- durable disk checkpoints;
- real tests/browser proof where UI is involved;
- concise final reports;
- do not push/deploy unless explicitly requested;
- do not touch secrets, credentials, or production data.

## Prompt Construction Recipe

### 1. Mission

Write a short mission statement:

```md
MISSION
Implement <specific objective> in <repo/path> so that <user-visible outcome> works reliably.
```

For research or creative runs:

```md
MISSION
Research/build/generate <specific artifact set> and package the best outputs for review at <path/url>.
```

### 2. Context

Include exact context the agent needs without relying on chat history:

```md
CONTEXT
- Repo: /absolute/path/to/repo
- Branch/worktree: <branch or worktree rule>
- Relevant docs/PRDs: <paths>
- Current known issue/request: <summary>
- User preferences: <only relevant preferences>
```

Long-running prompts must be self-contained. Cron and fresh agent sessions do not know the current chat.

### 3. Goal / Done Means

Define the end condition in checkboxes:

```md
GOAL
Complete the work described in <PRD/path>.

DONE MEANS
- [ ] Acceptance criterion 1 works.
- [ ] Acceptance criterion 2 works.
- [ ] Existing behavior X is preserved.
- [ ] Tests prove the change at the right levels.
- [ ] `npm run typecheck` passes.
- [ ] `npm test` passes.
- [ ] Browser/screenshot proof exists for UI changes.
- [ ] Final report written to <path> with changed files, verification commands, risks, and next steps.
```

Avoid “make it good.” Convert “good” into observable acceptance criteria.

### 4. Scope Boundaries

```md
ALLOWED TO CHANGE
- path/a/**
- path/b/**
- tests/**

DO NOT TOUCH
- .env*
- production credentials
- unrelated refactors
- generated vendor files
- deployment unless explicitly instructed
```

### 5. Guardrails

Use repo-enforced guardrails wherever possible:

```md
GUARDRAILS
- Keep files under ~500 lines unless there is a strong reason.
- Prefer small, composable modules over god functions.
- Do not skip, delete, or weaken tests to pass.
- Do not bypass hooks with `--no-verify`.
- Do not silence type/lint errors with broad `any`, blanket ignores, or eslint-disable unless justified in the report.
- Do not add new dependencies unless they are necessary and explained.
- Preserve existing public APIs unless the PRD explicitly allows breaking changes.
- If blocked, write a blocker note and continue with a safe adjacent task rather than spinning.
```

For TypeScript repos, add:

```md
- Strict TypeScript must pass.
- Lint/format must pass.
- Dead code should be removed or reported.
```

For UI/browser work, add:

```md
- Use browser QA and screenshots as proof, not just unit tests.
- Include before/after screenshots or exact screenshot paths in the final report.
```

### 6. Testing Ladder

Require layered verification, not shallow mocks:

```md
TESTING PHILOSOPHY
Use the highest-value test layer available:
1. Unit tests for pure logic and edge cases.
2. Integration tests for real storage/CLI/API boundaries where feasible.
3. End-to-end/browser tests for user-visible flows.

Do not write fake tests that only assert mocks were called. Tests should fail on the original bug/missing feature and pass after the implementation.
```

### 7. Checkpoints

Long-running work must survive interruption:

```md
CHECKPOINTS
Write progress to disk early and often:
- Plan: <path>/agent-plan.md
- Progress log: <path>/agent-progress.md
- Verification log: <path>/verification.md
- Final report: <path>/final-report.md

After each major phase, update the progress log with:
- completed work
- changed files
- commands run
- failures/blockers
- next action
```

For phased overnight jobs, use JSON/Markdown phase checkpoints:

```md
PHASES
1. Inspect repo and write plan/checkpoint.
2. Implement narrow vertical slice.
3. Add/adjust tests.
4. Run verification and fix failures.
5. Package final report and artifacts.

If a checkpoint indicates a phase is already complete, do not redo it. Continue from the next incomplete phase.
```

### 8. Autonomy Rules

```md
AUTONOMY RULES
- Keep going until DONE MEANS is satisfied, time budget is exhausted, or a true blocker is reached.
- If one approach fails, try another reasonable approach.
- Prefer narrow, reversible changes.
- When uncertain, inspect existing patterns and follow them.
- Do not stop after planning if implementation is allowed.
- If the task becomes larger than expected, complete the safest useful slice and document the remaining work.
```

### 9. Final Report Contract

```md
FINAL REPORT
Write <path>/final-report.md and include:
- Summary: what changed and why
- Files changed
- Acceptance criteria status
- Verification commands and results
- Screenshots/artifact paths if applicable
- Known risks or incomplete items
- Recommended next steps
```

## Copy-Pastable Template

Use this as the default structure:

```md
You are running a long autonomous implementation session. Work in the repo below and keep going until the DONE MEANS checklist is satisfied, the time budget is exhausted, or a true blocker is reached.

MISSION
<one clear paragraph>

CONTEXT
- Repo: <absolute path>
- Branch/worktree: <branch/worktree instructions>
- PRD/spec/docs: <paths or inline summary>
- Relevant constraints/preferences: <bullets>

GOAL
<specific goal>

DONE MEANS
- [ ] <acceptance criterion>
- [ ] <acceptance criterion>
- [ ] Tests/verification prove the work.
- [ ] Final report exists at <path>.

ALLOWED TO CHANGE
- <paths>

DO NOT TOUCH
- .env*
- credentials/secrets
- production data
- unrelated broad refactors
- <project-specific forbidden paths>

GUARDRAILS
- Make the smallest coherent change that satisfies the goal.
- Keep modules small and responsibilities separated.
- Follow existing project patterns before inventing new ones.
- Do not skip, delete, or weaken tests to pass.
- Do not bypass hooks with `--no-verify`.
- Do not hide errors with broad ignores or type escapes unless explicitly justified in the final report.
- Do not add dependencies unless necessary; explain any added dependency.
- If blocked, write the blocker clearly and continue with a safe adjacent task.

TESTING PHILOSOPHY
Use the highest-value available verification:
1. Unit tests for pure logic and edge cases.
2. Integration tests for real boundaries where feasible.
3. End-to-end/browser tests for user-visible behavior.
Tests should prove the feature/bug, not just assert mocks.

CHECKPOINTS
Write durable progress files:
- Plan: <path>/agent-plan.md
- Progress: <path>/agent-progress.md
- Verification: <path>/verification.md
- Final report: <path>/final-report.md

Update progress after each major phase with changed files, commands run, failures, and next action. If existing checkpoints show completed phases, continue from the next incomplete phase rather than restarting.

PHASES
1. Inspect the repo/spec and write the plan.
2. Implement the narrowest vertical slice that satisfies the goal.
3. Add or update meaningful tests.
4. Run verification commands and fix failures.
5. Produce final report and artifacts.

VERIFICATION COMMANDS
Run these before declaring done:
- `<command>`
- `<command>`
- `<command>`

FINAL REPORT
Write <path>/final-report.md with:
- Summary
- Files changed
- Acceptance criteria status
- Verification commands and results
- Screenshots/artifacts if applicable
- Known risks/incomplete items
- Recommended next steps
```

## Runner-Specific Notes

### Codex `/goal` Mode

For Codex goal mode, keep the top-level goal simple and point at the detailed PRD/prompt file:

```md
/goal Implement <path/to/PRD.md> fully. Do not stop until DONE MEANS is satisfied or a true blocker is documented in <report path>.
```

Best practice:
- Put the full prompt/PRD in the repo.
- Make Codex read it every time it compacts.
- Include concrete verification commands.
- Make the final report part of done.

### Claude Code Lane

For Claude lanes:
- Prefer one lane per narrow scope.
- Use a dedicated worktree if parallel lanes touch the same repo.
- Require a lane report file.
- If running overnight, pair lanes with a watchdog/summary process.

### Scheduled Agent Jobs

For scheduled or recurring agent jobs:
- Make the prompt completely self-contained.
- Pin model if the run matters.
- Use durable checkpoints.
- Split very large jobs into phases rather than one giant run.
- Do not rely on the final cron response as the only state.

### Research / Creative Runs

For research or generation jobs:
- Define source budget and source quality.
- Save raw sources separately from synthesis.
- Use manifests for generated artifacts.
- Preserve failures and fallbacks in checkpoint files.
- Make a review surface, not just a pile of files.

## Good Clarifying Questions

Ask only the questions that matter. Examples:

- “What runner is this for: Codex `/goal`, Claude Code, scheduled agent job, or tmux lane?”
- “What repo/path should the agent work in?”
- “What exact artifact should exist when you wake up?”
- “Can it change tests/build config, or only app code?”
- “Can it add dependencies?”
- “Should it push/commit, or stop at a local report?”
- “What verification command counts as proof?”
- “Any files or areas it must not touch?”
- “Do you want one deep lane or several parallel lanes?”

## Common Pitfalls

1. **Vague done condition.** “Improve X” is not a stop condition. Convert it to visible behavior, files, tests, or artifacts.

2. **No repo path.** Long-running agents need exact paths. Do not assume from memory if multiple projects match.

3. **No forbidden scope.** Agents may refactor unrelated code unless constrained.

4. **Trusting self-report.** Require tests, build output, screenshots, artifact paths, or a final report.

5. **One giant overnight blob.** For broad work, phase it and checkpoint.

6. **No recovery path.** A good prompt tells the agent what to do when blocked: document, continue adjacent safe work, and package partial progress.

7. **Fake tests.** Ban meaningless mocks and test weakening.

8. **Allowing bypasses.** Explicitly forbid skipped tests, deleted tests, `--no-verify`, blanket ignores, and broad type escapes.

9. **Missing final artifact.** The morning result should be easy to inspect: report, screenshots, review URL, PR, or exact paths.

## Verification Checklist For The Prompt Itself

Before giving the user the final prompt, verify:

- [ ] It is self-contained.
- [ ] It has an exact repo/artifact path or asks for one.
- [ ] It defines done mechanically.
- [ ] It has allowed and forbidden scope.
- [ ] It includes guardrails against bad code/test bypasses.
- [ ] It includes layered verification.
- [ ] It writes checkpoints to disk.
- [ ] It has a final report contract.
- [ ] It states what to do if blocked.
- [ ] It matches the intended runner.
