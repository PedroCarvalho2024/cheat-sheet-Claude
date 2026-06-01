---
description: [One line describing what this slash command does. Shown in the command list.]
argument-hint: "[expected arguments, for example <JIRA-ID> or --flag=value]"
allowed-tools: [optional comma-separated allowlist, for example Read, Grep, Bash(git *)]
---

# [Command name]

> Save as `.claude/commands/[name].md`. Invoke with `/[name] [args]`.
> Use `$ARGUMENTS` for all args, `$1`/`$2` for positional, and `` !`cmd` `` to inject live output.

## Live context (optional)
- Branch: !`git rev-parse --abbrev-ref HEAD`

## Mandatory context
- Read and apply `CLAUDE.md`.
- [Other required reading, for example `.ai-env`]

## Goal
- [What the command should accomplish using $ARGUMENTS.]

## Preconditions (validate before running)
- [Condition 1]
- [Condition 2]

If any check fails, stop and report clearly.

## Steps
1. [Step]
2. [Step]
3. [Step]

## Verification gate (mandatory)
- [How to confirm success]

If verification fails, stop and report the error.
