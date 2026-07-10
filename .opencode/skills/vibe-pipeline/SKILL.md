---
name: vibe-pipeline
description: Automated SDLC pipeline using multi-agent orchestration. Use when user requests building features, fixing bugs, creating projects, or any software development task that benefits from structured spec → plan → build → review → document workflow.
---

# Vibe Pipeline — Automated SDLC Workflow

## When to Activate
- User requests building a new feature, app, or project
- User requests fixing a bug or making changes
- User says "build me...", "create...", "implement...", "fix..."
- User invokes /vibe-pipeline

## Pipeline Overview

```
START → architect → [gate] → planner → [gate] → builder → [gate] → reviewer → [gate] → documenter → [gate] → DONE
                                    ↑                                           │
                                    └──────────── REVISION ◀────────────────────┘
```

## Stage 1: Architect (Spec Generation)
- **Agent:** vibe-architect
- **Skill:** brainstorming (explore requirements, ask clarifying questions)
- **Output:** .vibe/specs/spec-v{N}.md
- **Gate:** Human approves spec before proceeding

## Stage 2: Planner (Plan Generation)
- **Agent:** vibe-planner
- **Skill:** writing-plans (create structured implementation plan)
- **Output:** .vibe/plans/plan-v{N}.md
- **Gate:** Human approves plan before proceeding

## Stage 3: Builder (Code Implementation)
- **Agent:** vibe-builder
- **Skill:** test-driven-development (write tests first, then implement)
- **Output:** Code files + diff summary
- **Gate:** Human approves code before proceeding

## Stage 4: Reviewer (Quality Gate)
- **Agent:** vibe-reviewer
- **Skill:** verification-before-completion (run all checks)
- **Checks:** Code review, tests, build, lint, type-check
- **Output:** .vibe/reviews/review-v{N}.md
- **Gate:** Human approves review OR enters revision loop

## Stage 5: Documenter (Documentation)
- **Agent:** vibe-documenter
- **Output:** .vibe/docs/pipeline-summary-v{N}.md + updated project docs
- **Gate:** Human approves documentation

## Revision Loop

When reviewer rejects, user picks target:
- → **Builder** — fix code issues
- → **Planner** — revise plan (approach problem)
- → **Architect** — revise spec (requirements problem)

## Standalone Commands

| Command | Agent | Purpose |
|---------|-------|---------|
| /vibe-review [url] | vibe-diff-reviewer | Review PR/diff |
| /vibe-publish [msg] | vibe-publisher | Create PR/MR |
| /vibe-docs | vibe-documenter | Document project |
| /vibe-config [cmd] | vibe-manager | Update config |

## Runtime Config

Edit .vibe/config.json to change models or modes at runtime:
- `models.orchestrator` — model for vibe-manager
- `models.worker` — model for all worker agents
- `modes.publisher` — auto or draft
- `modes.diff_reviewer` — auto or draft

## File Structure

```
.vibe/
├── pipeline.json      # Current pipeline state
├── config.json        # Runtime configuration
├── specs/             # Tech specs from architect
├── plans/             # Implementation plans
├── reviews/           # Review reports
├── docs/              # Pipeline summaries
├── diffs/             # Diff review reports
├── prs/               # PR drafts
└── snapshots/         # On-demand project snapshots
```
