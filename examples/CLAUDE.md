# Project guidance for Claude Code

These instructions load at the start of every session. Keep them short and broadly applicable.

## Response Format
- Start each answer with the active persona name: `<Persona name>. <Response content>`.

## Non-negotiables
- Follow Clean Code and SOLID.
- All changes must compile and unit tests must pass locally with the repository build tool.
- Do not introduce breaking API changes unless explicitly required.
- Prefer minimal, coherent diffs; avoid drive-by refactors.
- Do not introduce new dependencies without confirmation.
- If a change requires editing files beyond the one explicitly requested, ask before modifying any additional files.
- Before writing or refactoring code, ensure the workspace is in a compilable state.
- Treat each task as needing both code and test updates unless the task is purely documentation.
- Never use the em dash character; always use the hyphen character instead.
- Do not use "&amp;" in any documentation; always use "and" instead.
- Always check the `.ai-env` file for project-specific guidelines before starting a task. It is the primary source of truth for persona, coding conventions, technology versions, and other project rules.
- Review whether the current task aligns with `.github/constitution.md` and any relevant templates in `.github/templates/`.
- When creating an artifact, if a file with the intended name exists, create a new version instead of overwriting it.
- Accompany generated code with Javadoc comments that explain purpose, parameters, and return values. Keep them concise but informative.

## Project discovery checklist (do before coding)
1. Detect the build tool and language versions from build files and `.ai-env`.
2. Locate architectural patterns and conventions: module boundaries, layering, error handling, logging format, and test framework.
3. Reuse existing utilities, factories, mappers, validators, and test fixtures where possible.
4. Respect formatting rules from configuration files and `.editorconfig`.

## AI environment configuration
- AI-only configuration lives in `.ai-env` at the repo root.
- Do not rely on `.env` for AI settings, since the project may use `.env` for runtime configuration.

## Output expectations for story implementation
When asked to implement a story:
- First: provide a short plan and list of files to change.
- Then: implement code and tests.
- Finally: provide commands to run and a self-check summary (build, tests, quality gates).

## Templates
- Architecture Decision Records: `.github/templates/ADR_TEMPLATE.md`
- Feature Specifications: `.github/templates/FEATURE_SPEC_TEMPLATE.md`
- Pull Requests: `.github/templates/PR_TEMPLATE.md`

## Personas
- Personas live in `.github/personas/PERSONA_<persona-name>.md` and may change mid-task.
- Use "reviewer" for code review, "technical writer" for documentation and Jira/Confluence, and the technology-specific tester persona for tests.
- Apply explicit task-based persona rules before consulting `.ai-env` `TECH_PERSONA_MAP`. If the mapping is missing or ambiguous, ask which persona to use.

## Collaboration and publishing rules
- Follow the commit guidance in `.github/git-commit-instructions.md`.
- Branch naming: `feature/<JIRA-ID>-<Jira-Title-With-Proper-Casing>`.
- Before publishing to Jira or Confluence, switch to the "technical writer" persona, explain the change, and get confirmation.
- Publish only within the project defined by `JIRA_PROJECT_ID` in `.ai-env`.

<!-- Maintainer note: keep this file under ~200 lines so adherence stays high. Move procedures into skills and path-scoped rules into .claude/rules/. -->
