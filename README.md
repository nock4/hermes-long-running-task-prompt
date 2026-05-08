# Hermes Long-Running Task Prompt Skill

A standalone Hermes skill for turning rough task ideas into strong prompts for long-running autonomous agent work: overnight Codex `/goal` sessions, Claude Code lanes, Hermes cron jobs, tmux-backed workers, and multi-hour implementation/research runs.

The skill helps builders create prompts with:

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

- `SKILL.md` - the Hermes skill
- `.gitignore` - minimal ignore rules
- `GITHUB_BLURB.md` - suggested GitHub metadata
- `LICENSE` - MIT license

## Install

Clone this repo into your Hermes skills folder:

```bash
git clone https://github.com/nock4/hermes-long-running-task-prompt.git ~/.hermes/skills/autonomous-ai-agents/long-running-task-prompt
```

Or copy `SKILL.md` into any Hermes skill directory:

```text
~/.hermes/skills/autonomous-ai-agents/long-running-task-prompt/SKILL.md
```

Then start a new Hermes session so the skill loader picks it up.

## Usage examples

Ask Hermes:

```text
Use long-running-task-prompt to create a Codex goal-mode prompt for this refactor.
```

```text
Generate an overnight Claude lane prompt for this repo. Ask me for anything missing that would improve the result.
```

```text
Turn this project idea into a long-running autonomous task prompt with checkpoints and verification.
```

## Notes

This is a recipe skill, not a code package. It teaches Hermes how to produce better long-running task prompts.
