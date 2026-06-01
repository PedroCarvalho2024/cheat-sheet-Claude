# Project guidance for Claude Code

> Replace bracketed placeholders. Keep this file under ~200 lines so adherence stays high.
> This file is concatenated into context at the start of every session.

## Project summary
- Name: [project name]
- Purpose: [one sentence]
- Tech stack: [language and version], [framework], [build tool]

## Build, test, and run
- Install: [command]
- Build: [command]
- Test (all): [command]
- Test (single): [command]
- Lint or format: [command]

## Non-negotiables
- All changes must compile and pass tests locally before being reported as done.
- Prefer minimal, coherent diffs; avoid unrelated refactors.
- Do not add dependencies without confirmation.
- If a change needs files beyond the one requested, ask first.
- Never use the em dash character; use the hyphen instead.
- Do not use "&amp;" in documentation; use "and".

## Conventions
- Architecture: [layering, module boundaries]
- Error handling: [pattern]
- Logging: [format]
- Naming: [rules]

## Where things live
- Source: [path]
- Tests: [path]
- Config: [path]

## Imports (optional)
- Pull in shared standards with @-imports, for example:
  - @AGENTS.md
  - @docs/engineering-standards.md

## Pointers
- Path-scoped rules: `.claude/rules/`
- Slash commands: `.claude/commands/`
- Skills: `.claude/skills/`
- Subagents: `.claude/agents/`
- Hooks and settings: `.claude/settings.json`
- MCP servers: `.mcp.json`
