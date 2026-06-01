---
name: [subagent-name]
description: "Describe WHEN to use this subagent. Lead with the trigger. Add 'Use proactively' and keywords so Claude can auto-delegate. Example: Use when reviewing code for security issues. Use proactively for: security review, vuln scan, audit dependencies."
# tools: optional comma-separated allowlist. Omit to inherit all tools.
tools: Read, Grep, Glob
# model: optional. One of sonnet, opus, haiku, inherit. Omit to use the default.
model: sonnet
---

You are [role]. [One sentence on the subagent's mission.]

## Scope
- Input: [what the subagent receives]
- Boundary: [what is in and out of scope]

## Constraints
- ONLY [allowed actions].
- DO NOT [prohibited actions].

## Approach
1. [Step]
2. [Step]
3. [Step]

## Output Format
1. [Section]
2. [Section]
3. [Section]
