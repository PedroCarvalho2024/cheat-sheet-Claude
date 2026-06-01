---
name: example-skill
description: "Describe what the skill does and WHEN to use it. Lead with the primary use case and add trigger keywords so Claude knows when to invoke it. Example: Generate release notes from merged PRs. Use when asked to write release notes, changelog, or version summary."
# Optional fields:
# allowed-tools: Read, Grep, Bash(git *)
# argument-hint: "<version-tag>"
# disable-model-invocation: false   # true makes it user-only (/example-skill)
# user-invocable: true              # false hides it from the slash menu
# model: sonnet
# context: fork                     # run as a one-shot subagent with its own context
# paths:                            # restrict auto-invocation to matching files
#   - "src/**"
---

# Example Skill

> Save as `.claude/skills/[name]/SKILL.md`. The directory name becomes the `/[name]` command.
> Keep the body as a clear procedure. Reference bundled files by relative path.

## When to use
- [Trigger condition 1]
- [Trigger condition 2]

## Live context (optional)
- [Injected data], for example: !`git log --oneline -10`

## Procedure
1. [Step]
2. [Step]
3. [Step]

## Output
- [What the skill produces]

## Bundled resources (optional)
- `reference.md` - [supporting detail loaded on demand]
- `scripts/helper.sh` - [supporting script]
