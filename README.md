# Anggara Coding Kit — Vibe SDLC Pipeline

An automated Software Development Life Cycle (SDLC) pipeline built on OpenCode agents with human-in-the-loop approval gates.

## Overview

This project implements a multi-agent orchestration system that automates the full software development workflow: from requirements gathering and specification, through planning and implementation, to review and documentation.

## Architecture

The pipeline operates as a directed graph with 7 states:

```
START → Architect → [gate] → Planner → [gate] → Builder → [gate] → Reviewer → [gate] → Documenter → [gate] → DONE
                                    ↑                                           │
                                    └──────────── REVISION ◀────────────────────┘
```

### Agents

| Agent | Role | Model Tier |
|-------|------|------------|
| vibe-manager | Orchestrator | Strong (Claude Opus) |
| vibe-architect | Spec generator | Fast (Claude Sonnet) |
| vibe-planner | Plan generator | Fast (Claude Sonnet) |
| vibe-builder | Code implementer | Fast (Claude Sonnet) |
| vibe-reviewer | Quality gate | Fast (Claude Sonnet) |
| vibe-documenter | State tracker | Fast (Claude Sonnet) |
| vibe-diff-reviewer | Diff analyzer | Fast (Claude Sonnet) |
| vibe-publisher | Code publisher | Fast (Claude Sonnet) |

## Usage

### Start Pipeline
```bash
/vibe-pipeline "Build me a REST API with JWT auth"
```

### Standalone Commands
```bash
/vibe-review https://github.com/org/repo/pull/42   # Review PR
/vibe-publish "feat: user authentication"            # Create PR
/vibe-docs                                           # Document project
/vibe-config set models.worker "anthropic/claude-opus-4-6"  # Update config
```

## Configuration

### Pipeline Config (`.vibe/config.json`)
- `pipeline.auto_approve` - Enable/disable auto-approval
- `pipeline.require_documentation` - Require documentation stage
- `models.orchestrator` - Model for vibe-manager
- `models.worker` - Model for all worker agents
- `modes.publisher` - auto or draft
- `modes.diff_reviewer` - auto or draft

### Agent Permissions
- **Edit + Bash:** vibe-manager, vibe-builder, vibe-publisher
- **Bash Only:** vibe-reviewer, vibe-diff-reviewer
- **Edit Only:** vibe-documenter
- **Read Only:** vibe-architect, vibe-planner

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

## Design Spec

See [Vibe SDLC Pipeline Design Spec](docs/superpowers/specs/2026-07-10-vibe-sdlc-pipeline-design.md) for detailed architecture and implementation details.

## Status

- Pipeline configuration: ✅ Complete
- Agent definitions: ✅ Complete
- Runtime configuration: ✅ Set up
- Design specification: ✅ Approved
- First pipeline run: 🔄 Pending
