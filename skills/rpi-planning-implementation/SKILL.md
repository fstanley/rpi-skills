---
name: rpi-planning-implementation
description: Creates a structured implementation plan (plan.md) for a feature or task, detailing technical design, approach, and alternatives. Checks for research.md to build upon. Best invoked after research is complete or when jumping straight to planning without prior research. Triggers self-review automatically.
---

# Planning Implementation

Creates a structured implementation plan. Produces `plan.md` in the project root.

## Workflow

1. **Check for research** — Look for `research.md` in the project root.
   - **Found:** Read it. Summarize: "I found research.md covering [topic]. I'm about to plan implementation for [feature]. Proceed?" Wait for approval.
   - **Not found:** Inform the user: "No research.md found. I'm about to plan implementation for [feature] without prior research. Proceed? (Consider running `/rpi-researching-feature` first.)" Wait for approval.

2. **Check for decisions** — Read any `decision-*.md` files for context that should inform the plan.

3. **Write plan.md** — Use the template below. Ground the plan in the research findings and decisions if available.

4. **Document decisions** — If planning surfaces new decision points, invoke `/rpi-documenting-decision`.

5. **Trigger review** — When plan.md is complete, invoke `/rpi-reviewing-gated`. Do not ask the user before triggering the review.

## Template

ALWAYS use this structure for plan.md:

```markdown
# Plan: [Feature Name]

**Status:** Draft | In Review | Approved | Implemented
**Author:** [Name]
**Created:** [Date]

## Summary
[One paragraph]

## Motivation
[Why is this needed?]

## Goals
- [What this achieves]

## Non-Goals
- [What this does not address]

## Technical Design
[Detailed approach]

## Implementation Approach
[Step-by-step implementation plan, key files to modify, order of operations]

## Alternatives Considered
[Other approaches and why not chosen]
```

## Notes

- `research.md` is a soft dependency. The skill works without it but produces better plans with it.
- The Implementation Approach section should be specific enough that `/rpi-implementing-plan` can follow it step by step.
- Do not over-plan. Match plan detail to task complexity.
