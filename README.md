# RepoSwarm Prompts Submodule

> Prompt library for deep repository analysis, ported from RepoSwarm.

## Overview

This submodule contains analysis prompts that SPEC-OS agents use to understand codebases.
The prompts are organized by repository type and can be discovered dynamically via `index.json`.

## Structure

```
repo-swarm/
├── index.json          # Master discovery index
└── prompts/
    ├── backend/        # Backend/API service prompts
    ├── frontend/       # Frontend/UI prompts
    ├── libraries/      # Library/SDK prompts
    ├── mobile/         # Mobile app prompts
    ├── generic/        # Fallback prompts
    └── shared/         # Universal prompts (all types)
```

## Discovery Pattern

Agents discover prompts by:

1. **Type Detection**: Classify the repository (backend, frontend, etc.)
2. **Index Query**: Read `index.json` to get permitted prompts
3. **Manifest Load**: Read category-specific `prompts.json` for step order
4. **Prompt Execution**: Apply prompts in sequence with context chaining

## Agent Permissions

| Agent | Access Level |
|-------|--------------|
| Repo-Importer | Full (`*`) |
| Architect | Shared architecture prompts |
| Dev | Data/API mapping prompts |
| Validator | None |
| Navigator | None |

## Context Chaining

Prompts are designed to be executed in sequence, with each prompt receiving:
- Repository structure (file tree)
- Previous prompt's output (context chain)

This enables progressive, deep analysis.

## Source

Originally ported from `repo-swarm-main`.
See TSK-0001 analysis report for full mapping.

## Related

- PLAN-0002: Master integration plan
- TSK-0003: Integration design document
- UPG-0030: This upgrade plan
