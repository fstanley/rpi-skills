# RPI Skills

A set of Claude Code skills implementing the Research-Plan-Implement (RPI) workflow for AI-assisted software development with human-in-the-loop checkpoints.

## Skills

| Skill | Command | Gate | Description |
|-------|---------|------|-------------|
| Researching Feature | `/researching-feature` | Human | Structured research producing `research.md` |
| Planning Implementation | `/planning-implementation` | Human | Implementation plan producing `plan.md` |
| Implementing Plan | `/implementing-plan` | Human | Executes the plan, writes code |
| Reviewing Gated | `/reviewing-gated` | Auto | Self-review with severity-rated pass/revise verdict |
| Documenting Decision | `/documenting-decision` | Auto | ADR-style decision records |
| Logging Implementation | `/logging-implementation` | Auto | Post-implementation devlog |
| Running RPI | `/running-rpi` | None | Autonomous orchestrator, runs the full chain unattended |

## Installation

Copy the `skills/` folder into your project's `.claude/` directory:

```bash
# All skills
cp -r /path/to/rpi-skills/skills/ /path/to/your-project/.claude/skills/

# Or individual skills
cp -r /path/to/rpi-skills/skills/researching-feature /path/to/your-project/.claude/skills/
```

The target structure should look like:

```
your-project/
└── .claude/
    └── skills/
        ├── researching-feature/SKILL.md
        ├── planning-implementation/SKILL.md
        ├── implementing-plan/SKILL.md
        ├── reviewing-gated/SKILL.md
        ├── documenting-decision/SKILL.md
        ├── logging-implementation/SKILL.md
        └── running-rpi/SKILL.md
```

## Usage

### Interactive (human-in-the-loop)

Run skills individually. The three major phases ask for confirmation before starting:

```
/researching-feature Add user authentication with OAuth2
/planning-implementation
/implementing-plan
```

Reviews, decisions, and devlogs trigger automatically between phases.

### Autonomous

Run the full RPI cycle without interaction:

```
/running-rpi Add user authentication with OAuth2 supporting Google and GitHub providers
```

## Workflow

```
/researching-feature ──→ /reviewing-gated ──→ human approval
                                                    │
                                                    ▼
                              /planning-implementation ──→ /reviewing-gated ──→ human approval
                                                                                    │
                                                                                    ▼
                                                              /implementing-plan ──→ /logging-implementation
                                                                                          │
                                                                                          ▼
                                                                                    /reviewing-gated
```

`/documenting-decision` can be invoked at any point during research or planning when multiple valid approaches exist.

## Artifacts

All artifacts are written to the project root:

| File | Produced by |
|------|-------------|
| `research.md` | `/researching-feature` |
| `plan.md` | `/planning-implementation` |
| `decision-*.md` | `/documenting-decision` |
| `devlog-NNN.md` | `/logging-implementation` |
| `research-review-NNN.md` | `/reviewing-gated` |
| `plan-review-NNN.md` | `/reviewing-gated` |
| `code-review-NNN.md` | `/reviewing-gated` |

## Dependencies between skills

Skills are designed to work independently but produce better results together:

- `/planning-implementation` checks for `research.md` (soft dependency)
- `/implementing-plan` checks for `plan.md` (effectively required)
- `/reviewing-gated` auto-detects the most recently modified artifact
- `/documenting-decision` reads `research.md` and `plan.md` for context if available
- `/logging-implementation` reads `plan.md` and recent git changes
