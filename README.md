# Claude Code Cheat Sheet

Quick decisions and minimal recipes for customizing Anthropic's Claude Code without turning your repo into prompt soup.

This is the Claude Code counterpart to the GitHub Copilot cheat sheet. The concepts map closely, but the file locations, frontmatter, and activation rules are different. Everything here is based on the official Claude Code documentation at <https://code.claude.com/docs> and the cheatsheets listed under Docs To Bookmark.

New here? Read [Daily Driver](#daily-driver-cli-and-session) first for the commands and shortcuts you will use every day, then come back for the customization recipes.

## Pack Contents

- `examples/` contains worked examples referenced by this cheat sheet.
- `templates/` contains starter files for each customization type covered here.

## Use This, Not That

| Need | Use | Create it in | Activation | Main gotcha |
| --- | --- | --- | --- | --- |
| Broad rules that should apply almost every time | Project memory | `CLAUDE.md` or `.claude/CLAUDE.md` | Automatic, loaded in full every session | Keep it under ~200 lines or adherence drops |
| Rules that only apply to some files or folders | Project rules | `.claude/rules/*.md` | Automatic when `paths` glob matches | Add `paths` frontmatter, or the rule loads on every session |
| Personal rules across all your projects | User memory or user rules | `~/.claude/CLAUDE.md`, `~/.claude/rules/*.md` | Automatic | Local to your machine, not shared with the team |
| Private project notes you do not commit | Local memory | `CLAUDE.local.md` | Automatic | Add it to `.gitignore`; it is not shared |
| A reusable one-off task you invoke on demand | Slash command or skill | `.claude/commands/<name>.md` or `.claude/skills/<name>/SKILL.md` | Manual with `/name`, or auto when a skill description matches | Commands and skills both produce `/name`; skills add auto-invocation and bundled files |
| A selectable specialist with its own tools and prompt | Subagent | `.claude/agents/<name>.md` | Auto-delegated, or `/agents` to manage | Restrict `tools` on purpose; omitting `tools` inherits everything |
| A reusable workflow with bundled scripts or assets | Skill | `.claude/skills/<name>/SKILL.md` | Automatic when the `description` matches, or `/name` | Write a precise `description` or Claude will not pick it reliably |
| Guaranteed automation before or after actions | Hook | `.claude/settings.json` (`hooks` block) | Automatic at lifecycle events | Deterministic shell commands, not behavior policy; matchers are case-sensitive |
| Access to Jira, GitHub, Playwright, docs, or internal APIs | MCP server | `.mcp.json` (project), or `claude mcp add` | Automatic once connected, or explicit tool use | The key is `mcpServers`, not `servers` |
| Learnings Claude records itself across sessions | Auto memory | `~/.claude/projects/<project>/memory/` | Automatic; Claude writes it | Machine-local; not committed and not shared |

## Do Not Mix These Up

- `CLAUDE.md` and rules are policy that loads into context.
- Slash commands and skills are reusable task templates that load on demand.
- Subagents are named specialists with scoped tools and an isolated context.
- Skills are just-in-time playbooks that Claude loads when relevant.
- Hooks are deterministic shell automations at fixed lifecycle events.
- MCP servers give Claude external tools and data.
- Auto memory is what Claude chooses to remember for itself.

## Recommended Adoption Order

1. Start with a project `CLAUDE.md` (run `/init` to generate a first draft).
2. Add `.claude/rules/*.md` only when `CLAUDE.md` gets noisy or needs path scoping.
3. Add slash commands or skills for repeated on-demand tasks.
4. Add skills for repeatable multi-step workflows with scripts or assets.
5. Add subagents when you need a selectable specialist or tighter tool access.
6. Add MCP servers when Claude needs external systems or live data.
7. Add hooks only when execution must be guaranteed or enforced.

## Minimal Recipes

### 1. Project memory with `CLAUDE.md`

Use this for rules that should apply to almost every task in the repository.

Create:

```md
# Project guidance

- Use Java 25 and Spring Boot 4.x.
- Prefer minimal coherent diffs.
- Run `mvn test` before closing a task.
- API handlers live in `src/api/handlers/`.
```

- File: `CLAUDE.md` at the repo root, or `.claude/CLAUDE.md`.
- Loaded in full at the start of every session.
- Best for coding standards, build and test commands, architecture notes, and conventions.
- Bad for long procedures, one-off tasks, or narrow file-type rules.
- Target under 200 lines; longer files consume more context and reduce adherence.
- This pack example: [`examples/CLAUDE.md`](examples/CLAUDE.md)

#### Locations and precedence

CLAUDE.md files load from broad to specific, and all discovered files are concatenated:

1. Managed policy (`/Library/Application Support/ClaudeCode/CLAUDE.md`, `/etc/claude-code/CLAUDE.md`, or `C:\Program Files\ClaudeCode\CLAUDE.md`)
2. User instructions (`~/.claude/CLAUDE.md`)
3. Project instructions (`./CLAUDE.md` or `./.claude/CLAUDE.md`)
4. Local instructions (`./CLAUDE.local.md`, add to `.gitignore`)

You can pull in other files with `@path/to/file.md` imports. Imported files load at launch alongside the importing file.

#### Already using `AGENTS.md`?

Claude Code reads `CLAUDE.md`, not `AGENTS.md`. If your repo already has `AGENTS.md`, create a `CLAUDE.md` that imports it:

```md
@AGENTS.md

## Claude Code

Use plan mode for changes under `src/billing/`.
```

### 2. Path-specific rules

Use this when a rule only matters for part of the repo.

Create:

```md
---
paths:
  - "src/test/**/*.java"
---

- Keep tests deterministic.
- Prefer existing fixtures over new custom setup.
```

- File: `.claude/rules/<name>.md`
- With a `paths` glob, the rule loads only when Claude works with matching files.
- Without `paths`, the rule loads every session at the same priority as `.claude/CLAUDE.md`.
- One topic per file (for example `testing.md`, `api-design.md`).
- User-level equivalents live in `~/.claude/rules/`.
- This pack example: [`examples/.claude/rules/testing.md`](examples/.claude/rules/testing.md)

### 3. Slash commands and skills

Use a slash command for a repeated task you want to run on demand.

Create:

```md
---
description: Review the current change for regressions and missing tests
argument-hint: "[optional scope]"
---

Review $ARGUMENTS.

Focus on:
- regressions
- missing tests
- risky assumptions
```

- File: `.claude/commands/<name>.md` produces `/<name>`.
- Custom commands have merged into skills; a `.claude/commands/deploy.md` and a `.claude/skills/deploy/SKILL.md` both create `/deploy`.
- Skills add a directory for supporting files, auto-invocation, and more frontmatter control.
- `$ARGUMENTS`, `$ARGUMENTS[N]`, and `$N` substitute the values you pass after the command.
- This pack example: [`examples/.claude/commands/review.md`](examples/.claude/commands/review.md)

### 4. Subagents

Use this when you want a named specialist with its own prompt and scoped tools, running in an isolated context.

Create:

```md
---
name: implementation-planner
description: Creates implementation plans and technical task breakdowns. Use proactively before large changes.
tools: Read, Grep, Glob
model: sonnet
---

You are a planning specialist.

- Analyze requirements before proposing changes.
- Produce structured implementation steps.
- Focus on planning, not coding.
```

- File: `.claude/agents/<name>.md` (project) or `~/.claude/agents/<name>.md` (personal).
- Best for selectable specialists like planner, reviewer, test specialist, or documentation agent.
- `tools` is optional; omit it to inherit all tools, or list a comma-separated subset to restrict access.
- `model` is optional: `sonnet`, `opus`, `haiku`, or `inherit`.
- Write the `description` to say when Claude should delegate to it; add "use proactively" for automatic delegation.
- Manage them interactively with `/agents`.
- This pack example: [`examples/.claude/agents/story-orchestrator.md`](examples/.claude/agents/story-orchestrator.md)

### 5. Skills

Use this for a reusable workflow that should load only when relevant.

Create a folder like:

```text
.claude/skills/release-notes/
├── SKILL.md
└── template.md
```

Create `SKILL.md`:

```md
---
name: release-notes
description: Draft release notes from commits and pull requests. Use when asked to write release notes.
---

1. Read the release-notes template.
2. Summarize the included commits and pull requests.
3. Group changes by user impact.
```

- File: `.claude/skills/<skill-name>/SKILL.md`. The directory name becomes the `/command` name.
- Best for multi-step workflows, especially with bundled scripts, templates, or reference files.
- The `description` drives auto-invocation; put the key use case first.
- Use `allowed-tools` to pre-approve tools while the skill is active.
- Use `disable-model-invocation: true` for side-effecting workflows you only want to trigger manually.
- Inject live data with `` !`command` `` syntax, which runs before Claude sees the content.
- This pack example: [`examples/.claude/skills/doc-coauthoring/SKILL.md`](examples/.claude/skills/doc-coauthoring/SKILL.md)

### 6. Hooks

Use this when something must run at a specific lifecycle point.

Add to `.claude/settings.json`:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/check-dangerous-command.sh"
          }
        ]
      }
    ]
  }
}
```

- File: `.claude/settings.json` (project), `~/.claude/settings.json` (personal), or `.claude/settings.local.json` (gitignored).
- Best for formatting after edits, blocking dangerous commands or protected files, audit logging, and policy enforcement.
- Hooks are deterministic; `CLAUDE.md` and skills are not.
- Events are PascalCase: `PreToolUse`, `PostToolUse`, `UserPromptSubmit`, `SessionStart`, `Notification`, `Stop`, and more.
- A command hook that exits with code 2 blocks the action and feeds stderr back to Claude.
- Matchers filter by tool name and are case-sensitive (`Edit|Write`, `Bash`, `mcp__.*`).
- Beyond `command`, hooks can be `http`, `prompt`, `agent`, or `mcp_tool`.
- Browse configured hooks with `/hooks`.
- This pack template: [`templates/.claude/settings.hooks.template.json`](templates/.claude/settings.hooks.template.json)

### 7. MCP servers

Use this when Claude needs external systems, APIs, or live data.

Create `.mcp.json` at the repo root:

```json
{
  "mcpServers": {
    "context7": {
      "command": "npx",
      "args": ["-y", "@upstash/context7-mcp"]
    }
  }
}
```

- Project-shared file: `.mcp.json` at the repo root (key is `mcpServers`).
- Add servers from the CLI with `claude mcp add`, scoped `local`, `project`, or `user`.
- Remote servers use `"type": "http"` or `"type": "sse"` with a `url` instead of `command`/`args`.
- Best for GitHub, Jira, Playwright, documentation fetchers, internal APIs, and data services.
- MCP changes what Claude can access, not how Claude reasons.
- Treat each MCP server like code you are trusting; inspect `/mcp` to see what connected.
- This pack example: [`examples/.mcp.json`](examples/.mcp.json)

### 8. Subagents for delegated work

Use this when part of the task should run in isolated context.

- Built-in agents `Explore`, `Plan`, and `general-purpose` are available out of the box via the Task tool.
- Custom subagents defined in `.claude/agents/` can also be delegated to automatically.
- Best for codebase exploration, planning, targeted review, or isolated execution.
- Use subagents to split work, not to store policy.
- A skill with `context: fork` runs its content as a one-shot subagent task.
- This pack template: [`templates/subagents/subagent-brief.template.md`](templates/subagents/subagent-brief.template.md)

### 9. Auto memory

Use this to let Claude accumulate learnings across sessions without you writing anything.

- No file you author; Claude writes notes to `~/.claude/projects/<project>/memory/`.
- `MEMORY.md` is the index; the first 200 lines (or 25KB) load every session.
- Topic files load on demand when Claude needs them.
- Machine-local and shared across worktrees of the same repo, but not across machines.
- Toggle it with the `/memory` command or `"autoMemoryEnabled": false`.
- Ask Claude to "remember" something and it saves to auto memory; ask it to "add this to CLAUDE.md" for shared, committed rules.

## High-Value Rules You Will Forget

### Instruction precedence

CLAUDE.md and rules load broad to specific and are concatenated, not overridden:

1. Managed policy CLAUDE.md
2. User CLAUDE.md and `~/.claude/rules/`
3. Project CLAUDE.md and `.claude/rules/`
4. Local `CLAUDE.local.md`

Within a directory, `CLAUDE.local.md` is appended after `CLAUDE.md`. If two rules conflict, Claude may pick one arbitrarily, so keep them consistent.

### Surface gotchas

- `CLAUDE.md` is context, not enforced configuration. If something must always happen, use a hook.
- Custom commands and skills both create `/name`; if both exist with the same name, the skill wins.
- Omitting `tools` on a subagent inherits every tool, which makes the agent less specialized.
- The MCP config key is `mcpServers`. Using `servers` (the VS Code key) will not work.
- Hook matchers are case-sensitive and match tool names, not file paths.
- Skill `description` text is truncated in the listing, so put the key use case first.

### Fast decision rules

- If it should always apply, use `CLAUDE.md` or a rule.
- If you must run it on demand, use a slash command or skill.
- If you need a named specialist, use a subagent.
- If Claude should pick it only when relevant, use a skill.
- If execution must happen before or after a lifecycle event, use a hook.
- If Claude needs external tools or data, use MCP.
- If a task should be isolated from the parent context, delegate to a subagent.

## Daily Driver: CLI and Session

The essentials for working in a Claude Code session, before any customization.

### Install and launch

| Action | Command |
| --- | --- |
| Install (Windows PowerShell) | `irm https://claude.ai/install.ps1 \| iex` |
| Install (macOS/Linux) | `curl -fsSL https://claude.ai/install.sh \| bash` |
| Install (npm, Node 18+) | `npm install -g @anthropic-ai/claude-code` |
| Start in a project | `cd your-project && claude` |
| Update | `claude update` |
| One-shot, non-interactive | `claude -p "your prompt"` |
| Pick a model on launch | `claude --model opus` |

### Built-in slash commands you will reach for

Type `/` on an empty prompt to see every command in your setup (built-in, custom, plugin, and MCP).

| Command | What it does |
| --- | --- |
| `/init` | Explore the codebase and generate a starter `CLAUDE.md`. |
| `/clear` | Wipe conversation history; project memory stays. |
| `/compact [focus]` | Summarize the conversation to free up context. |
| `/context` | Show what is loaded into the context window and where it is spent. |
| `/cost` and `/usage` | Token spend for the session, and your plan's rate-limit status. |
| `/model` | View or switch the active model. |
| `/rewind` | Roll the conversation and/or code back to a checkpoint (also `Esc Esc`). |
| `/memory` | View or edit the `CLAUDE.md` files in scope and toggle auto memory. |
| `/agents` | List, create, or edit subagents. |
| `/skills` | List the skills available this session. |
| `/hooks` | View hook configuration for tool events. |
| `/mcp` | Manage MCP server connections and authentication. |
| `/permissions` | View or change which tools require approval. |
| `/review [PR]` | Review a pull request locally. |
| `/btw <question>` | Ask a side question without consuming the main context. |
| `/doctor` | Diagnose install and environment issues. |

### Keyboard shortcuts

| Key | Action |
| --- | --- |
| `Shift+Tab` | Cycle permission mode: default to acceptEdits to plan. |
| `Esc` | Interrupt Claude mid-response. |
| `Esc Esc` | Open the rewind/checkpoint menu. |
| `!` (prefix) | Run a bash command directly. |
| `@` + path | Reference a file or directory in your prompt. |
| `\` + Enter | Insert a newline. |
| `Ctrl+R` | Reverse-search prompt history. |
| `Ctrl+O` | Expand to the full verbose transcript. |
| `Ctrl+C` | Cancel input, or exit on an empty prompt. |
| `?` | Show the exact shortcuts for your terminal or IDE. |

Shortcuts vary slightly by terminal and IDE; press `?` in a session for your exact list.

### Permission modes

Cycle with `Shift+Tab`. Modes control how much Claude can do without asking.

- default: asks before anything that touches your machine.
- acceptEdits: auto-approves file edits; shell commands still prompt.
- plan: read-only; Claude explores and proposes but will not edit or run commands. Enter directly with `/plan`.

Tune per project with `/permissions` or a `permissions` block in `.claude/settings.json` (`allow`, `ask`, `deny`).

### Headless mode (automation and CI)

Use `-p`/`--print` for scripts, CI, and bots.

| Command | Purpose |
| --- | --- |
| `claude -p "query"` | Run once, print result, exit. |
| `claude -p --output-format json "query"` | Structured output with cost, duration, session id. |
| `claude -c -p "query"` | Continue the most recent conversation. |
| `claude --resume <id> -p "query"` | Resume a specific session. |
| `claude --max-turns 3 -p "query"` | Cap agentic turns. |

### Checkpointing and rewind

Claude Code auto-tracks file edits so you can roll back. Open the menu with `Esc Esc` or `/rewind`, then choose to restore the conversation, the code, or both. Caveat: changes made by bash commands (`rm`, `mv`, `cp`) and manual edits outside Claude Code are not tracked. Checkpoints complement Git; they do not replace it.

### Plugins and git worktrees (when you scale up)

- Plugins bundle commands, agents, skills, hooks, and MCP servers. Manage with `/plugin`; add a marketplace with `/plugin marketplace add <url-or-path>` and install with `/plugin install <name>@<marketplace>`.
- Git worktrees let you run parallel Claude sessions on different branches with no `git stash` churn: `git worktree add ../app-feature -b feature/x main`, then `cd ../app-feature && claude`. Good for hotfix-while-developing and isolated experiments.

## Choosing a Model

Balance three things: capability, speed, and cost. Switch anytime with `/model` or `claude --model <name>`.

| Model | Best for |
| --- | --- |
| Opus | Long-horizon agentic coding, large refactors, complex system design, multi-hour autonomous tasks. Highest capability and cost. |
| Sonnet | Day-to-day coding, data analysis, content, visual understanding, agentic tool use. The balanced default. |
| Haiku | Real-time and high-volume tasks, cost-sensitive work, and subagent tasks that still need solid reasoning. Fastest and cheapest. |

Two ways to start:

- Start cheap (Haiku), test your use case, and upgrade only where you hit capability gaps. Best for prototyping, tight latency, and high-volume simple tasks.
- Start capable (Opus), then optimize down to cheaper models over time. Best for complex reasoning and advanced coding where accuracy beats cost.

Per-customization model control:

- Subagents and skills accept a `model` field (`opus`, `sonnet`, `haiku`, or `inherit`).
- A slash command or skill can pin a model in frontmatter for one task.
- Pick `inherit` to follow whatever the main session is using.

## Repo Examples In This Pack

- Project memory: [`examples/CLAUDE.md`](examples/CLAUDE.md)
- Path-specific rule: [`examples/.claude/rules/testing.md`](examples/.claude/rules/testing.md)
- Subagent: [`examples/.claude/agents/story-orchestrator.md`](examples/.claude/agents/story-orchestrator.md)
- Slash command: [`examples/.claude/commands/review.md`](examples/.claude/commands/review.md)
- Skill: [`examples/.claude/skills/doc-coauthoring/SKILL.md`](examples/.claude/skills/doc-coauthoring/SKILL.md)
- MCP config: [`examples/.mcp.json`](examples/.mcp.json)

## Starter Templates In This Pack

- Project memory: [`templates/CLAUDE.template.md`](templates/CLAUDE.template.md)
- Nested subtree memory: [`templates/subtree-CLAUDE.template.md`](templates/subtree-CLAUDE.template.md)
- Path-specific rule: [`templates/.claude/rules/path-specific.template.md`](templates/.claude/rules/path-specific.template.md)
- Slash command: [`templates/.claude/commands/task-template.md`](templates/.claude/commands/task-template.md)
- Subagent: [`templates/.claude/agents/specialist-template.md`](templates/.claude/agents/specialist-template.md)
- Skill: [`templates/.claude/skills/example-skill/SKILL.md`](templates/.claude/skills/example-skill/SKILL.md)
- Hooks: [`templates/.claude/settings.hooks.template.json`](templates/.claude/settings.hooks.template.json)
- MCP config: [`templates/.mcp.template.json`](templates/.mcp.template.json)
- Subagent brief: [`templates/subagents/subagent-brief.template.md`](templates/subagents/subagent-brief.template.md)

## Docs To Bookmark

- Claude Code overview: <https://code.claude.com/docs/en/overview>
- Memory and CLAUDE.md: <https://code.claude.com/docs/en/memory>
- Skills: <https://code.claude.com/docs/en/skills>
- Subagents: <https://code.claude.com/docs/en/sub-agents>
- Hooks guide: <https://code.claude.com/docs/en/hooks-guide>
- MCP: <https://code.claude.com/docs/en/mcp>
- The `.claude` directory: <https://code.claude.com/docs/en/claude-directory>
- Official cheatsheet (glossary, commands, shortcuts): <https://support.claude.com/en/articles/14553413-claude-code-cheatsheet>
- Community cheat sheet (kept current per release): <https://cc.storyfox.cz/>
- Awesome Claude Code cheatsheet (install, plugins, MCP catalog): <https://awesomeclaude.ai/code-cheatsheet>
- Choosing a model: <https://platform.claude.com/docs/en/about-claude/models/choosing-a-model>

*Produced on June 1, 2026.*
