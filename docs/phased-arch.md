# pipy: Phased Architecture Document

> Consolidated architecture decisions from pi-mono analysis, pydantic-ai internals review, and design interviews.

---

## 1. What pipy Is

**pipy** is a Python coding agent SDK inspired by [pi-mono](https://github.com/badlogic/pi-mono)'s `pi-coding-agent`. It builds on **pydantic-ai** as its foundation for LLM interaction and agent orchestration, adding the coding-agent-specific layers on top: session persistence, skills (including codegen self-extension), extensions, built-in coding tools, cascading settings, and system prompt assembly.

pipy is **not** a port of pi-mono. It is a new implementation that takes pi-mono's core ideas and re-implements them idiomatically in Python, using pydantic-ai primitives wherever possible.

---

## 2. Core Ideas from Pi-Mono

### 2.1 The Minimal Tool Philosophy

Pi-mono starts with four core tools — `read`, `write`, `edit`, `bash` — and the thesis that these are sufficient for a coding agent to accomplish virtually any task. Rather than baking in dozens of specialized features, pi provides the mechanism for the agent to build its own.

### 2.2 Skills as Progressive Disclosure

Skills are directories containing a `SKILL.md` file (YAML frontmatter + markdown instructions). Only skill **descriptions** enter the system prompt. The full content is loaded **on-demand** when the agent decides to use a skill, minimizing token consumption.

### 2.3 Codegen Self-Extension

The agent can create new skills by writing `SKILL.md` files to disk (using the `write` tool or a dedicated `create_skill` tool). These skills persist across sessions and are immediately available. This creates a virtuous cycle: encounter a pattern, codify it as a skill, reuse it forever.

### 2.4 "Omit to Discover, Provide to Override"

The `create_agent_session()` factory auto-discovers skills, extensions, settings, and context files from standard filesystem locations. Every parameter is overridable — pass a value to replace discovery.

### 2.5 Extension Lifecycle Events

Extensions hook into the agent's lifecycle via an event bus. They can intercept tool calls (block dangerous commands), modify tool results, transform user input, and register new tools — all without modifying the core agent.

### 2.6 Session Persistence with Tree Structure

Sessions are stored as append-only JSONL files where each entry has `id`/`parentId` forming a tree. This enables branching (go back to turn 3, try a different approach), forking (split a session into parallel explorations), and compaction (summarize old messages to stay within context limits).

---

## 3. How Pydantic-AI Fits

Pydantic-ai is the **foundation** pipy builds on — not a replacement for pi-mono's layers, but the set of primitives our harness uses.

### What pydantic-ai provides:
- **Agent class**: Stateless graph executor with automatic tool-call looping
- **`agent.run()`**: Batch execution — runs until the model stops calling tools
- **`agent.iter()`**: Streaming/iterative execution — yields nodes (ModelRequestNode, CallToolsNode, End) for fine-grained control
- **`message_history`**: Conversation continuity — pass `list[ModelMessage]` to continue a conversation across runs
- **`FunctionToolset`**: Reusable, composable tool collections
- **`RunContext[DepsType]`**: Typed dependency injection into tools
- **`instructions`**: System prompt that is regenerated fresh each run (old instructions stripped from history)
- **Message serialization**: `all_messages_json()` / `new_messages_json()` for persistence
- **Model strings**: `"anthropic:claude-sonnet-4-5"`, `"openai:gpt-4o"`, etc.
- **Usage tracking**: Token counts, request counts, configurable limits
- **`history_processors`**: Transform message history before each model call

### What pipy builds on top:
- **SessionManager**: Persistent tree-structured JSONL storage wrapping pydantic-ai's `ModelMessage` format
- **Skills system**: Discovery, progressive disclosure, codegen self-extension
- **Extensions system**: Event bus + registerTool for lifecycle hooks
- **Built-in tools**: read, write, edit, bash, grep, find, ls as FunctionToolsets
- **Settings**: Cascading configuration (global > project > runtime)
- **System prompt assembly**: Base instructions + skill descriptions + AGENTS.md hierarchy
- **AgentSession**: Orchestrator wrapping pydantic-ai's Agent with session persistence, events, and compaction

### Key pydantic-ai integration points:

| Concern | Pydantic-AI Primitive | pipy Usage |
|---|---|---|
| Agent loop | `agent.run()` / `agent.iter()` | AgentSession.prompt() uses run(), prompt_stream() uses iter() |
| Conversation state | `message_history` param | SessionManager builds list[ModelMessage] from tree, passes to each run |
| Tool definitions | `FunctionToolset` | CodingToolset, ReadOnlyToolset, SkillToolset |
| Dependencies | `RunContext[AgentDeps]` | AgentDeps dataclass with cwd, skill_registry, session, settings, event_bus |
| System prompt | `instructions` (not system_prompt) | build_system_prompt() returns string passed as instructions= |
| Persistence | `all_messages_json()` / `new_messages_json()` | SessionManager stores serialized ModelMessages in JSONL |
| Compaction | `history_processors` + custom LLM call | LLM-driven summarization stored as compaction entries in session tree |
| Streaming | `agent.iter()` + `node.stream()` | prompt_stream() yields events via iter(), emits to event bus |

---

## 4. Architecture Decisions

All decisions made during the design interview, for reference.

### 4.1 Run Modes
**Decision**: SDK-first, modes later.
Focus on `create_agent_session()` and the SDK. ACP server, headless CLI, and RPC modes are later phases.

### 4.2 Extensions Scope
**Decision**: Core only — `registerTool` + lifecycle event subscription (`on`/`emit`).
Skip commands, shortcuts, flags, UI methods. Those are TUI-specific; ACP clients handle UI.

### 4.3 Skill Creation
**Decision**: Both approaches.
Provide a dedicated `create_skill` tool with validation, but also allow raw `write_file` to skills directories.

### 4.4 Session Storage Format
**Decision**: Native pydantic-ai format.
Store `ModelMessage` objects (serialized via `all_messages_json()`) directly. Session tree entries wrap them with `id`/`parentId`/`timestamp` metadata. No format conversion needed.

### 4.5 Session Tree Structure
**Decision**: Full tree structure from the start.
`id`/`parentId` tree with branching, forking, and tree navigation. Full pi-mono parity.

### 4.6 Context Compaction
**Decision**: LLM-driven compaction.
Use the LLM itself to summarize old messages into a compaction entry. Store the summary in the session tree.

### 4.7 Python Version
**Decision**: `>= 3.14`.
Targeting the cutting edge.

### 4.8 ACP Approach (Future)
**Decision**: Official `agent-client-protocol` PyPI SDK when we get to that phase.

### 4.9 Path Sandboxing
**Decision**: Full filesystem access (pi-mono style).
No sandboxing. Absolute paths as-is, relative paths from cwd. Agent can access anything the process user can.

### 4.10 Context Files (AGENTS.md)
**Decision**: Full hierarchy.
Discover AGENTS.md from `~/.pipy/agent/`, parent directories, and project root. Merge all found files into the system prompt.

### 4.11 Skill Discovery Paths
**Decision**: Own namespace only.
`~/.pipy/agent/skills/` (global) and `.pipy/skills/` (project-local). No cross-compatibility with pi-mono paths.

### 4.12 Bash Permissions
**Decision**: Event bus hook.
The bash tool emits a `tool_call` event before execution. Extensions (or ACP layer later) can intercept and block. Default: allow all.

### 4.13 Extension Discovery & Loading
**Decision**: Both filesystem + entry_points.
Discover `.py` files from `~/.pipy/agent/extensions/` and `.pipy/extensions/` (dynamic import). Also support `setuptools` entry_points for packaged extensions.

### 4.14 Tool Implementation
**Decision**: FunctionToolset.
Built-in tools are `CodingToolset` (read, write, edit, bash) and `ReadOnlyToolset` (grep, find, ls). Reusable, composable, swappable at runtime. Aligns with pydantic-ai idioms.

### 4.15 Factory API
**Decision**: Flat parameters with optional loader.
`create_agent_session(cwd=..., skills=..., model=...)` with each parameter overriding discovery. Accept an optional `resource_loader` for advanced users who want full control.

### 4.16 Tool Descriptions in System Prompt
**Decision**: Let pydantic-ai handle it.
Don't manually include tool descriptions in the system prompt. Pydantic-ai auto-generates them from tool function signatures and docstrings. Our prompt only has base instructions + skill descriptions + context files.

### 4.17 Settings System
**Decision**: Full cascading from the start.
Global `~/.pipy/agent/settings.json` > project `.pipy/settings.json` > runtime overrides.

### 4.18 Authentication
**Decision**: Pydantic-ai native (environment variables).
No auth.json, no AuthStorage class. Pydantic-ai reads from ANTHROPIC_API_KEY, OPENAI_API_KEY, etc. automatically.

### 4.19 Testing Strategy
**Decision**: Test-driven from the start.
Write tests alongside every module. Use pydantic-ai's `TestModel` for unit tests. Integration tests with real APIs gated behind env vars.

### 4.20 Default Model
**Decision**: `anthropic:claude-sonnet-4-5`.

### 4.21 Package Layout
**Decision**: Keep architecture doc structure.
Subpackages: `session/`, `settings/`, `tools/`, `skills/`, `extensions/`, `prompt/`, `acp/`.

### 4.22 Dev Tooling
**Decision**: pytest + ruff + ty.
pytest for testing, ruff for linting/formatting, ty (Astral) for type checking.

### 4.23 Execution API
**Decision**: Both batch and streaming via separate methods.
`AgentSession.prompt()` uses `agent.run()` for batch execution. `AgentSession.prompt_stream()` uses `agent.iter()` for streaming with node-by-node control. Caller chooses.

---

## 5. Package Structure

```
pipy/
├── __init__.py                # Public API: create_agent_session + key types
│
├── session/
│   ├── __init__.py
│   ├── manager.py             # SessionManager: JSONL tree storage, branching, forking
│   ├── types.py               # SessionEntry, SessionInfo (wraps ModelMessage with tree metadata)
│   └── compaction.py          # LLM-driven context compaction
│
├── settings/
│   ├── __init__.py
│   ├── manager.py             # SettingsManager: cascading config resolution
│   └── types.py               # Settings, SkillsSettings, ToolSettings (Pydantic models)
│
├── tools/
│   ├── __init__.py
│   ├── coding.py              # CodingToolset: read_file, write_file, edit_file, bash
│   ├── readonly.py            # ReadOnlyToolset: grep, find_files, ls
│   └── helpers.py             # Shared utilities (path resolution, output truncation)
│
├── skills/
│   ├── __init__.py
│   ├── types.py               # Skill, SkillMetadata (Pydantic models)
│   ├── discovery.py           # discover_skills(): filesystem scanning
│   ├── loader.py              # Parse SKILL.md: YAML frontmatter + markdown body
│   ├── registry.py            # SkillRegistry: runtime registry
│   └── tools.py               # SkillToolset: load_skill, create_skill
│
├── extensions/
│   ├── __init__.py
│   ├── types.py               # ExtensionAPI protocol, ExtensionFactory, event types
│   ├── event_bus.py           # EventBus: typed pub/sub for lifecycle events
│   ├── discovery.py           # Discover .py modules + entry_points
│   └── runner.py              # Load and execute extensions, register tools
│
├── prompt/
│   ├── __init__.py
│   ├── system_prompt.py       # build_system_prompt(): base + skills + context files
│   ├── context_files.py       # discover_context_files(): AGENTS.md hierarchy
│   └── templates.py           # discover_prompt_templates(): reusable prompts
│
├── acp/                       # Phase 3+ (deferred)
│   ├── __init__.py
│   ├── server.py              # ACP server implementation
│   └── bridge.py              # AgentSession events <-> ACP notifications
│
├── sdk.py                     # create_agent_session() factory + AgentSession class
└── cli.py                     # Entry points (future): pipy acp, pipy run
```

---

## 6. Core Types

### AgentDeps (Dependency Injection)

```python
@dataclass
class AgentDeps:
    """Injected into every tool via RunContext[AgentDeps]."""
    cwd: Path
    skill_registry: SkillRegistry
    session: SessionManager
    settings: SettingsManager
    event_bus: EventBus
```

### SessionEntry (Tree Node)

```python
class SessionEntry(BaseModel):
    """A node in the append-only session JSONL tree.
    Wraps pydantic-ai ModelMessages with tree metadata."""
    id: str
    parent_id: str | None
    timestamp: datetime
    entry_type: Literal[
        "messages",        # Wraps list[ModelMessage] from a single run
        "compaction",      # LLM-generated summary replacing older messages
        "config_change",   # Settings/model change mid-session
        "branch_point",    # Marker for where a branch was created
    ]
    data: dict[str, Any]   # For "messages": serialized ModelMessages via new_messages_json()
```

### Skill

```python
class SkillMetadata(BaseModel):
    name: str  # lowercase, hyphens, max 64 chars
    description: str  # max 1024 chars
    tools: str | None = None  # space-delimited pre-approved tools
    disable_model_invocation: bool = False
    model_config = {"extra": "ignore"}

class Skill(BaseModel):
    metadata: SkillMetadata
    file_path: Path
    base_dir: Path
    source: Literal["global", "project", "agent-created"]
```

### Settings

```python
class Settings(BaseModel):
    model: str = "anthropic:claude-sonnet-4-5"
    thinking_level: str | None = None
    skills: SkillsSettings = SkillsSettings()
    tools: ToolSettings = ToolSettings()
    compaction: CompactionSettings = CompactionSettings()
```

---

## 7. Key Interaction Patterns

### 7.1 Session ↔ Pydantic-AI Flow

```
User prompt arrives
    │
    ▼
SessionManager.build_message_history()
    │  Walk tree from leaf to root
    │  Collect all "messages" entries
    │  Deserialize into list[ModelMessage]
    │  Insert compaction summaries where they appear
    │
    ▼
agent.run(prompt, deps=agent_deps, message_history=history)
  OR
agent.iter(prompt, deps=agent_deps, message_history=history)
    │  Pydantic-ai handles the tool loop internally
    │  Tools access deps via RunContext[AgentDeps]
    │  Tools emit events via deps.event_bus
    │
    ▼
result.new_messages_json()
    │  Serialize only THIS run's messages
    │
    ▼
SessionManager.append("messages", serialized_data)
    │  Create new tree entry with id/parent_id
    │  Append to JSONL file
    │
    ▼
Check compaction threshold
    │  If approaching context limit → LLM-driven summarization
    │  Store compaction entry in tree
```

### 7.2 Event Bus Flow (Tool Execution)

```
Model returns ToolCallPart(name="bash", args={"command": "rm -rf /"})
    │
    ▼
event_bus.emit("tool_call", {tool: "bash", args: {...}})
    │  Extensions can return {block: True, reason: "..."}
    │
    ├─ If blocked → return error to model as ToolReturnPart
    │
    ├─ If not blocked → execute tool
    │
    ▼
event_bus.emit("tool_result", {tool: "bash", result: "...", is_error: False})
    │  Extensions can modify the result
    │
    ▼
ToolReturnPart sent back to model
```

### 7.3 Skill Progressive Disclosure

```
System prompt includes:
    "## Available Skills
     Load a skill's full instructions with load_skill(name) before using it.
       - deploy-staging: Deploy the app to staging environment
       - run-tests: Run the test suite with coverage"

Model decides it needs deploy-staging
    │
    ▼
Model calls load_skill(name="deploy-staging")
    │
    ▼
SkillRegistry.get("deploy-staging") → Skill object
    │
    ▼
skill.load_content() → reads full SKILL.md from disk
    │  Replaces {baseDir} with actual path
    │
    ▼
Returns full instructions to model as tool result
    │
    ▼
Model follows the instructions using read/write/edit/bash
```

---

## 8. Execution API

### AgentSession

```python
class AgentSession:
    """Orchestrates the agent lifecycle. Wraps pydantic-ai's Agent
    with session persistence, event hooks, and compaction."""

    agent: Agent
    deps: AgentDeps
    session_manager: SessionManager
    settings_manager: SettingsManager
    event_bus: EventBus

    async def prompt(self, message: str, images: list[bytes] | None = None) -> str:
        """Batch execution. Runs agent to completion, returns final output."""
        # 1. Emit before_agent_start
        # 2. Build message_history from session tree
        # 3. agent.run(message, deps=self.deps, message_history=history)
        # 4. Append result.new_messages_json() to session tree
        # 5. Emit agent_end
        # 6. Check compaction threshold
        # 7. Return result.output

    async def prompt_stream(self, message: str) -> AsyncIterator[StreamEvent]:
        """Streaming execution. Yields events node-by-node."""
        # 1. Emit before_agent_start
        # 2. Build message_history from session tree
        # 3. async with agent.iter(...) as run:
        #        async for node in run:
        #            - ModelRequestNode: stream text deltas, yield to caller
        #            - CallToolsNode: emit tool_call/tool_result events, yield to caller
        #            - End: capture final result
        # 4. Append to session tree
        # 5. Emit agent_end

    async def set_model(self, model_str: str) -> None:
        """Switch models mid-session."""

    async def compact(self, custom_instructions: str | None = None) -> None:
        """Manually trigger LLM-driven context compaction."""
```

---

## 9. Dependencies

```toml
[project]
name = "pipy"
requires-python = ">=3.14"
dependencies = [
    "pydantic-ai",          # LLM abstraction + agent loop + tool validation
    "pydantic>=2.0",        # Data models (transitive via pydantic-ai, but explicit)
    "pyyaml",               # SKILL.md frontmatter parsing
]

[project.optional-dependencies]
dev = [
    "pytest",
    "pytest-asyncio",
    "ruff",
]

# Note: agent-client-protocol will be added when ACP phase begins
# Note: ty is installed separately (cargo install ty or pipx install ty)
```

---

## 10. What's Next

This document captures the **what** and **why**. The next step is a **phase-by-phase implementation plan** that specifies the **how** and **when** — which modules to build first, what tests to write, and how each phase builds on the previous one.
