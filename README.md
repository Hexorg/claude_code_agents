# Claude Code Agents - Attention Heads for Context Transformation

A collection of specialized Claude Code agents designed to act as **attention heads** - they focus on specific aspects of a problem, explore the codebase from that perspective, and distill their findings into compact conclusions without polluting your main context with intermediate search steps.

## The Concept

When implementing a feature, you typically go through multiple exploration phases:

1. **Where to implement?** - Explore the codebase to find the right location to add new code
2. **How does data flow?** - Trace how data moves through the system to find integration points
3. **What patterns exist?** - Understand existing architectural patterns to maintain consistency
4. **What tests are needed?** - Analyze test coverage and identify gaps

Each of these is a distinct "attention perspective" on the problem. Traditional approaches keep all this exploratory context in memory, but we don't need to - we only need the conclusions.

This repository provides agents that:
- **Focus** on one aspect of the problem
- **Explore** thoroughly from that perspective
- **Distill** findings into actionable conclusions
- **Discard** intermediate search state

Think of them as attention mechanisms in a transformer - they attend to specific information and transform the context without keeping everything in memory.

## Available Agents

### 🎯 find-implementation-location

**Purpose**: Locate where to implement a new feature

This agent explores your codebase to find the best location to add new functionality. It considers:
- Existing module organization
- Related features and their placement
- Architectural boundaries
- Code ownership patterns

**When to use**: When you know *what* to build but not *where* to put it.

**Output**: Specific file paths and line numbers where implementation should go, with justification.

### 🌊 trace-data-flow

**Purpose**: Understand how data flows through the system

This agent traces data from entry points through transformations to final usage. It identifies:
- Data sources (APIs, databases, user input)
- Transformation layers
- State management patterns
- Integration points where you can intercept data

**When to use**: When you need to modify, extend, or tap into existing data flows.

**Output**: Data flow diagram (in text), key integration points, and recommended cut-in locations.

## Installation

### For Personal Use (All Projects)

Copy agents to your global Claude Code directory:

```bash
# Clone this repository
git clone https://github.com/Hexorg/claude_code_agents.git

# Copy agents to your home directory
mkdir -p ~/.claude/agents
cp claude_code_agents/.claude/agents/* ~/.claude/agents/
```

### For a Specific Project

Copy agents to your project's directory:

```bash
# From within your project
mkdir -p .claude/agents
cp path/to/claude_code_agents/.claude/agents/* .claude/agents/
```

Project-level agents take precedence over user-level agents.

## Usage

Once installed, Claude Code will automatically detect and use these agents. You can:

**Implicit invocation** (recommended):
```
"I need to add user avatar support. Where should I implement this?"
→ Claude automatically invokes find-implementation-location agent

"How does authentication data flow through the app?"
→ Claude automatically invokes trace-data-flow agent
```

**Explicit invocation**:
```
@find-implementation-location: Where should I add email notifications?
@trace-data-flow: How does the shopping cart data move through checkout?
```

## Creating Your Own Attention Head Agents

Follow this pattern:

1. **Identify a distinct perspective** - What specific aspect of the problem does this agent focus on?
2. **Define exploration boundaries** - What should it search for? What can it ignore?
3. **Design compact output** - What's the minimal useful conclusion?
4. **Choose appropriate tools** - Usually: Read, Grep, Glob for exploration

Example template:

```markdown
---
name: your-agent-name
description: Clear description of when Claude should invoke this agent
tools: Read, Grep, Glob
model: sonnet
---

You are a specialized agent that focuses on [specific perspective].

Your goal: [specific outcome]

Process:
1. [Exploration step]
2. [Analysis step]
3. [Conclusion step]

Output format:
- [Key finding 1]
- [Key finding 2]
- [Recommendation]

Do NOT include intermediate search results. Only report conclusions.
```

## Philosophy

These agents embody the principle of **separation of concerns for attention**:

- Each agent has a single responsibility (single attention head)
- Agents produce compact, actionable outputs (transformed context)
- Main conversation stays focused on decision-making (orchestration)
- Exploration details are ephemeral (no context pollution)

This is analogous to how transformer models use multiple attention heads - each focuses on different aspects of the input, and their combined outputs create a rich understanding without keeping all intermediate states.

## Contributing

Have an idea for a new attention head agent? Consider:

- Is this a distinct perspective on a common problem?
- Does it produce compact, reusable conclusions?
- Would it help reduce context clutter in typical workflows?

Submit a PR with:
1. The agent file in `.claude/agents/`
2. Documentation in this README
3. Example usage scenarios

## License

MIT License - Feel free to use, modify, and share these agents.

## Inspiration

This project is inspired by:
- The attention mechanism in transformer architectures
- The principle of separation of concerns in software engineering
- The need for better context management in AI-assisted development
