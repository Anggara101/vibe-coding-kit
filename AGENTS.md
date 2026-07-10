# AGENTS.md — Agent Configuration

This document describes the agent configuration for the Vibe SDLC Pipeline.

## Agent Definitions

All agents are defined in `opencode.json` and implemented as markdown files in `.opencode/agents/`.

### Primary Agent

#### vibe-manager
- **File:** `.opencode/agents/vibe-manager.md`
- **Mode:** primary
- **Model:** Inherits from global config
- **Permissions:** edit + bash
- **Role:** Orchestrates the entire SDLC pipeline, manages state machine, handles human interaction at approval gates.

### Pipeline Agents

#### vibe-architect
- **File:** `.opencode/agents/vibe-architect.md`
- **Mode:** subagent
- **Model:** Inherits from primary agent
- **Permissions:** edit
- **Role:** Generates technical specifications from user requirements.

#### vibe-planner
- **File:** `.opencode/agents/vibe-planner.md`
- **Mode:** subagent
- **Model:** Inherits from primary agent
- **Permissions:** edit
- **Role:** Translates tech specs into step-by-step implementation plans.

#### vibe-builder
- **File:** `.opencode/agents/vibe-builder.md`
- **Mode:** subagent
- **Model:** Inherits from primary agent
- **Permissions:** edit + bash
- **Role:** Implements code exactly as defined in the implementation plan.

#### vibe-reviewer
- **File:** `.opencode/agents/vibe-reviewer.md`
- **Mode:** subagent
- **Model:** Inherits from primary agent
- **Permissions:** bash only
- **Role:** Reviews code, runs tests, checks build, lint, and type-check.

#### vibe-documenter
- **File:** `.opencode/agents/vibe-documenter.md`
- **Mode:** subagent
- **Model:** Inherits from primary agent
- **Permissions:** edit
- **Role:** Documents pipeline runs and project state. Updates README, AGENTS.md, OpenAPI specs.

### Standalone Agents

#### vibe-diff-reviewer
- **File:** `.opencode/agents/vibe-diff-reviewer.md`
- **Mode:** subagent
- **Model:** Inherits from primary agent
- **Permissions:** bash only
- **Role:** Reviews diffs — PRs/MRs, uncommitted changes, branch comparisons.

#### vibe-publisher
- **File:** `.opencode/agents/vibe-publisher.md`
- **Mode:** subagent
- **Model:** Inherits from primary agent
- **Permissions:** edit + bash
- **Role:** Creates PRs/MRs, manages publishing flow. Auto or draft mode.

## Skills

### vibe-pipeline
- **File:** `.opencode/skills/vibe-pipeline/SKILL.md`
- **Description:** Automated SDLC pipeline using multi-agent orchestration.

## Commands

| Command | Agent | Description |
|---------|-------|-------------|
| `/vibe-pipeline` | vibe-manager | Start SDLC pipeline with a prompt |
| `/vibe-review` | vibe-diff-reviewer | Review a PR/diff |
| `/vibe-publish` | vibe-publisher | Publish code as PR/MR |
| `/vibe-docs` | vibe-documenter | Document current project state |
| `/vibe-config` | vibe-manager | View/update pipeline config |

## Permission Matrix

| Agent | Edit | Bash | Read |
|-------|------|------|------|
| vibe-manager | ✅ | ✅ | ✅ |
| vibe-architect | ✅ | ❌ | ✅ |
| vibe-planner | ✅ | ❌ | ✅ |
| vibe-builder | ✅ | ✅ | ✅ |
| vibe-reviewer | ❌ | ✅ | ✅ |
| vibe-documenter | ✅ | ❌ | ✅ |
| vibe-diff-reviewer | ❌ | ✅ | ✅ |
| vibe-publisher | ✅ | ✅ | ✅ |

## Model Configuration

Agents inherit models from the primary agent that invokes them:
- **Primary agents** (vibe-manager): Use the globally configured model
- **Subagents** (all others): Inherit the model from the primary agent

No hardcoded models — agents use whatever model is currently selected.
