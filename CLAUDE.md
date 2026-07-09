# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Is

A collection of Claude Code skills implementing the Research-Plan-Implement (RPI) workflow. These are not application code — each subdirectory under `skills/` contains a single `SKILL.md` file that defines a skill for Claude Code's `/skill` invocation system. Installation is `cp -r skills/ <project>/.claude/skills/`.

## Architecture

The RPI workflow is a 3-phase pipeline where automatic review gating happens during implementation:

1. **Research** (`/rpi-researching-feature`) → produces `research.md` → waits for human approval
2. **Plan** (`/rpi-planning-implementation`) → produces `plan.md` → waits for human approval
3. **Implement** (`/rpi-implementing-plan`) → produces code changes → auto-triggers `/rpi-logging-implementation` then `/rpi-reviewing-gated`

Supporting skills:
- **`/rpi-reviewing-gated`** — Polymorphic reviewer that auto-detects artifact type. Auto-invoked after implementation, and can also be run manually for research or plan artifacts. Severity-rated (High/Medium/Low). High items trigger automatic retry (max 3 attempts). No human gate.
- **`/rpi-documenting-decision`** — ADR-style decision records (`decision-*.md`). Invoked during research or planning when multiple valid approaches exist. No human gate.
- **`/rpi-logging-implementation`** — Post-implementation devlog (`devlog-NNN.md`). No human gate.
- **`/rpi-running-autonomous`** — Autonomous orchestrator that runs all phases without human gates.
- **`/rpi-archiving-artifacts`** — Collects RPI markdown artifacts into a dated folder with a one-page summary, and can optionally pull in related ad hoc docs and any other files the user names (scripts, logs, code, datasets) for a topic that never went through the RPI cycle. Manually invoked at the end of a feature, or to archive a bug investigation, for archival.

Key design decisions:
- Skills communicate through markdown artifacts in the project root (`research.md`, `plan.md`, `decision-*.md`, `devlog-NNN.md`, `*-review-NNN.md`)
- Secondary research/plan files use `research-<descriptor>.md` and `plan-<descriptor>.md` naming (e.g. `research-regressionFix.md`) when the primary files already exist for a different topic
- Dependencies between skills are soft — each skill checks for predecessor artifacts but can run independently
- The review gate is the only skill that loops (retry on High severity findings, max 3 attempts)

## Editing Skills

All skills live under `skills/`. Each skill is defined entirely by its `SKILL.md` file with YAML frontmatter (`name`, `description`) followed by markdown instructions. The frontmatter `description` field is what Claude Code uses to match user intent to skills, so it must accurately summarize the skill's purpose and trigger conditions.
