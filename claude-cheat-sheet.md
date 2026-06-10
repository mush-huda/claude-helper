# CLAUDE.md

1. Managed policy:
  - `/Library/Application Support/ClaudeCode/CLAUDE.md`
  - org-wide, cannot be excluded
2. User global: 
  - `~/.claude/CLAUDE.md`
  - your personal preferences across all projects
3. Project: 
  - `/project/CLAUDE.md`
  - team-shared, committed to git
4. Local override: 
  - `/project/CLAUDE.local.md`
  - personal project-specific notes, gitignored

- When a new session is opened, all files are concatenated into context in the above order.
- After `/compact`, the project-root CLAUDE.md is re-injected automatically. Nested subdirectory CLAUDE.md files are not. They reload the next time Claude accesses a file in that subdirectory.

# Context Management
- Keep the system prompt small so that it doesn't populate the context with too many information and tokens.
- `/memory`: check what is already loaded in the memory
- `/clear`: always clear the context for new tasks
- `/compact [focus]`: 
  - summarize context with a hint: `/compact keep the MyClass refactor`
- `/context`: visualize context window usage
- `/usage` or `/cost`: check the token usage (quicker than `/context`)

# Model Selection
- `/model`

# Effort Selection
- `/`

# Undo Code Change
- `/rewind` is a checkpoint system that lets you restore your codebase to how it looked at any previous point in the current conversation
- You don't like where a refactor went. Claude made a series of changes across 5 files and the approach feels wrong. Instead of manually undoing each edit or reaching for git checkout, you `/rewind` to before Claude touched anything.
-  A mid-session change broke something. Tests were passing at turn 3, failing now at turn 7. `/rewind` lets you step back to turn 3's file state without losing the conversation context. You can see what Claude did differently and steer it.
- Every time Claude edits or writes a file, Claude Code takes a snapshot. It operates on file state within a session. So it's faster than `git stash` / `git checkout` and doesn't create git history noise. It's most useful when you haven't committed yet and want to throw away Claude's work cleanly.

# Skills

# Agents
### /fork
- Spawns a copy of the current conversation to handle a side task. It inherits your full context.
- Use when: you're mid-task and want a quick parallel investigation without breaking your current flow.
- Gotcha: the fork doesn't write back to your session — it just reports. You still apply any changes yourself.
- 
### Creating Agents
- Use `/agent` to create a new agent via CL
- The CL will tool ask for agent description, permissions, tools or mcps it can access and finally generate a agent.md file (depending on the scope you selected).

- Alternatively, we can create the file by ourselves. For example: `.claude/agents/test-runner.md`

```yml
name: test-runner
description: Runs Maven tests and reports failures. Use when asked to run tests or verify code changes.
model: haiku
tools:
  - Bash
  - Read
permissionMode: acceptEdits


Run ./mvnw test and report failing test classes with their error messages. Be concise.
```
- Then just say: "use the test-runner agent to check my changes." 
- Claude picks it up by the description field — that's how it decides when to auto-invoke it.

### `/batch`

### Claude Native
- When you ask Claude to use the Agent tool (internally), it can run multiple agents simultaneously in a single turn if they're independent. You don't control this directly — you just phrase the request: "Simultaneously: check if TaskExecutor tests pass AND verify the MyClassAB has no compile errors"

- Claude will spawn both in one turn rather than sequentially.
- The main agent or the orchestration agent calls another LLM that has an isolated context window and that agent returns a summary back

# Adding MCP Servers to Claude Code:

### How to add MCP in claude code

#### Method 1: CLI command (simplest)

```bash
# HTTP/remote server
claude mcp add --transport http <name> <url>

# Example:
claude mcp add --transport http docs-langchain https://docs.langchain.com/mcp

# Local stdio server (Claude spawns the process)
claude mcp add <name> -- <command> [args...]

# Example
claude mcp add playwright -- npx -y @playwright/mcp@latest
```
  
- When we add an mcp, a file is created and the mcp info gets saved on that file.
- Where and with what name that file gets saved, depends on the `--scope` flag.

| Flag            | Where Stored   | Who can use it         |
|-----------------|----------------|------------------------|
| no flag         | ~/.claude.json | Only you, this project |
| --scope user    | ~/.claude.json | Only you, all projects |
| --scope project | .mcp.json      | Everyone on the team   |



#### Method 2: .mcp.json in project root (team-shareable)
- Add the file manually, for example, `.mcp.json` in project root (team-shareable):
```json
{
    "mcpServers": {
      "my-server": {
        "type": "http",
        "url": "https://example.com/mcp"
      }
    }
}
```

### Useful management commands

claude mcp list              # see all registered servers
claude mcp get <name>        # inspect a server's config
claude mcp remove <name>     # remove a server

Inside a session, use /mcp to check active servers and their status.