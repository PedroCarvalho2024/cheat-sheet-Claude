# Subagent Brief

> Hand this brief to a delegated subagent (the Task tool, or a built-in like Explore / Plan,
> or a `context: fork` skill). Keep the task bounded and independently verifiable.

## Goal

State the bounded task the subagent should complete.

## Scope

- State the exact area the subagent is allowed to inspect or change.
- Keep the assignment independently checkable.

## Inputs

- State the files, symbols, or context it should use.

## Constraints

- State what it must not change or assume.
- State which tools it may use (it returns a single final report; it cannot ask follow-ups).

## Validation

- State the narrowest check that proves the subagent finished correctly.

## Done When

- State the success condition.

## Return Format

- State the exact output you want back in the subagent's single final message.
