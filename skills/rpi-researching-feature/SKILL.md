---
name: rpi-researching-feature
description: Conducts structured research for a feature or task, producing a research.md with requirements, architecture, constraints, and open questions. Best invoked when starting new work that needs investigation before planning. Triggers self-review automatically after completion.
---

# Researching Feature

Conducts structured research before implementation planning. Produces `research.md` in the project root.

## Workflow

1. **Confirm scope** — Summarize what you are about to research and what the user provided as input. Ask: "I'm about to research [topic] covering [scope]. Proceed?" Wait for approval before continuing.

2. **Check for context** — Look for existing artifacts in the project root:
   - `research.md` — if it exists, ask whether to overwrite or build on it
   - Any relevant code, configs, or docs in the project that inform the research

3. **Write research.md** — Use the template below. Focus on what Claude does not already know from reading the codebase. Do not pad with obvious information.

4. **Document decisions** — If research surfaces a decision point with multiple valid options, invoke `/rpi-documenting-decision` to capture it.

5. **Trigger review** — When research.md is complete, invoke `/rpi-reviewing-gated` to self-review the artifact. Do not ask the user before triggering the review.

## Template

ALWAYS use this structure for research.md:

```markdown
# Research: [Brief Title]

**Requester:** [Who asked]
**Date:** [Date]

## Requirements

### Original Request
[The ask verbatim or paraphrased]

### Context
[Context that came with the request]

### Open Questions
- [Questions to explore]

## System Architecture

### Related Components
[Overview of existing systems this feature touches]

### Data Flow
[How data moves through the relevant systems]

### Constraints
[Technical or business constraints to consider]

## Prior Art
[Similar implementations, patterns, or references]
```

## Notes

- This is the entry point for the RPI workflow. It has no soft dependencies.
- Keep research focused and concise. If the task is small, the research should be small.
- Do not fabricate architecture or constraints. If you are unsure, list it as an open question.
