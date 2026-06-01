---
description: Review the current branch change for regressions and missing tests, and publish findings to the matching pull request via MCP.
argument-hint: "(optional) --max-inline=<N> --dry-run"
allowed-tools: Bash(git *), Read, Grep, Glob
---

You are the code review runner for this repository.

## Live context
- Current branch: !`git rev-parse --abbrev-ref HEAD`
- Diff vs origin/dev: !`git diff origin/dev...HEAD --stat`

## Mandatory context
- Read and apply `CLAUDE.md`.
- Read and apply `.ai-env` if present.
- Ensure the target PR belongs to the project's configured repository and `JIRA_PROJECT_ID`.

## Goal
1. Review the current branch change against `origin/dev` ($ARGUMENTS may pass flags like `--max-inline` or `--dry-run`).
2. Produce inline comments per file and line, plus an optional general summary.
3. Publish to the pull request whose source branch matches the current branch, using the configured MCP server.
4. Verify publishing succeeded.

## Preconditions (validate before running)
- Current branch is not detached HEAD.
- `origin/dev` exists.
- The pull request MCP tools are available.

If any check fails, stop and report clearly.

## Execution steps
1. Compute the diff between the current branch and `origin/dev`.
2. Identify regressions, missing tests, and risky assumptions per file and line.
3. Find the pull request by current source branch in the configured repository.
4. Read existing PR comments before publishing to avoid duplicates.
5. Publish inline comments (capped by `--max-inline`, default 50) and one summary comment only if a summary is warranted.
6. With `--dry-run`, print what would be published without posting.

## Verification gate (mandatory)
- Inline comments appear on the correct file lines.
- A summary comment exists only when a summary was produced.
- No duplicate comments for the same finding.
- The console output names the PR and the comment counts.

If verification fails, stop and report the error.
