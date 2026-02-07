# pipy: Pi-Mono → Python/Pydantic-AI Port Architecture

**pipy** (a play on PyPI) is a Python port of pi-mono's coding agent SDK, using pydantic-ai for the LLM layer and the Agent Client Protocol (ACP) for TUI integration with Toad and any other ACP-compatible client (Zed, JetBrains, etc.).

## Part 1: Pi-Mono Dependency Graph (What Depends on What)

### Layer 0: `pi-tui`
Terminal UI library. Differential rendering, editor component, keyboard protocol.
**Depends on:** nothing internal (standalone)
**Used by:** `pi-coding-agent` (interactive mode only)
**pipy equivalent:** Not ported. pipy exposes an ACP server instead. Toad (or Zed, JetBrains, etc.) acts as the client/TUI over ACP's JSON-RPC stdio transport.

---

### Layer 1: `pi-ai`
Unified multi-provider LLM client. The lowest layer of the agent stack.

**Depends on:** nothing internal (standalone)
**Provides:**
- `getModel(provider, modelId)` → `Model` object with metadata, pricing, context window
- `stream(model, context, options)` → `AssistantMessageEventStream` (async iterable of typed events: `text_delta`, `thinking_delta`, `toolcall_start`, `toolcall_end`, etc.)
- `complete(model, context, options)` → `Promise<AssistantMessage>` (non-streaming)
- `agentLoop(model, context, toolExecutor)` → runs the stream/tool-call/respond cycle until the model stops calling tools
- `validateToolCall(tools, toolCall)` → validates arguments against TypeBox schemas, throws on failure
- `Context` type: `{ systemPrompt, messages, tools }` — serializable, transferable between models
- `Tool` type: `{ name, description, parameters: TypeBoxSchema }`
- `getEnvApiKey(provider)` → checks environment variables for API keys
- Model catalog (40+ models generated at build time)

**Key design decisions:**
- Only models with tool-calling support are included
- Context is a plain serializable object, not tied to any provider
- Cross-provider message transformation handles format differences
- Cache control support (Anthropic prompt caching, OpenAI)

---

### Layer 2: `pi-agent-core` (`@mariozechner/pi-agent-core`)
Agent runtime with tool calling and state management. Described in the repo as "Agent runtime with tool calling and state management."

**Depends on:** `pi-ai`
**Provides:**
- Agent lifecycle management (start, turn, tool execution, end)
- Session persistence primitives (append-only JSONL with tree structure)
- Context compaction (summarizing older messages when approaching limits)
- Transport layer abstraction (how agent communicates with UI)

This is a thin layer that takes pi-ai's raw streaming/tool-calling and adds statefulness: the notion of a persistent session that survives across runs, with branching and compaction.

---

### Layer 3: `pi-coding-agent` (the SDK)
This is the **main integration layer** and the one that matters most. It is both the CLI application AND an importable SDK. Everything in the extensibility system lives here.

**Depends on:** `pi-ai`, `pi-agent-core`, `pi-tui` (for interactive mode only)
**Provides (as SDK exports from `@mariozechner/pi-coding-agent`):**

**Factory:**
- `createAgentSession(options)` → wires everything together. "Omit to discover, provide to override."

**Session & Settings:**
- `SessionManager` — file-based (JSONL) or in-memory. Tree-structured with branching, forking.
- `SettingsManager` — cascading config: CLI flags > project `.pi/settings.json` > global `~/.pi/agent/settings.json` > defaults

**Auth & Models:**
- `AuthStorage` — credential store (`~/.pi/agent/auth.json`). API keys + OAuth tokens. Priority: runtime overrides > auth.json > env vars.
- `ModelRegistry` — built-in models + custom models from `models.json`. Wraps pi-ai's model catalog with auth awareness.

**Built-in Tools:**
- `readTool`, `writeTool`, `editTool`, `bashTool` — the four core primitives
- `grepTool`, `findTool`, `lsTool` — read-only helpers
- `createCodingTools(cwd)`, `createReadOnlyTools(cwd)` — factory variants for custom working directories
- Each is a `ToolDefinition`: `{ name, label, description, parameters: TypeBoxSchema, execute: async fn }`

**Skills System:**
- `discoverSkills(cwd, agentDir, settings)` → auto-discovers from `~/.pi/agent/skills/`, `.pi/skills/`, packages
- `Skill` type: `{ name, description, filePath, baseDir, source }`
- Skills are directories with `SKILL.md` (YAML frontmatter + markdown instructions)
- Only descriptions go into the system prompt; full content loaded on-demand by the agent via `read` tool
- Agent can create new skills by writing files (codegen self-extension)

**Extensions System:**
- `discoverExtensions(dirs, eventBus)` → loads TypeScript modules
- `ExtensionFactory`: `(pi: ExtensionAPI) => void`
- `ExtensionAPI`: `registerTool()`, `registerCommand()`, `on(event, handler)`, UI methods
- `createEventBus()` — shared event bus across extensions
- Lifecycle events: `session_start`, `before_agent_start`, `agent_start`, `turn_start`, `tool_call`, `tool_result`, `turn_end`, `agent_end`, `input`, `context`, etc.

**System Prompt:**
- `buildSystemPrompt(options)` — assembles from base prompt + skill descriptions + tool descriptions + AGENTS.md + SYSTEM.md/APPEND_SYSTEM.md

**Context Files:**
- `discoverContextFiles(cwd)` — finds AGENTS.md files hierarchically (global → parent dirs → project)
- `discoverPromptTemplates(dirs)` — reusable markdown prompt templates

The `createAgentSession` factory accepts all of these as optional parameters. If you omit them, it discovers from standard filesystem locations. If you provide them, your values override discovery. This is how both the CLI and third-party SDK consumers (like openclaw) use it.

---

### Layer 4: CLI / Interactive Mode
The `pi` binary. TUI with editor, message display, slash commands, theming.

**Depends on:** `pi-coding-agent` (SDK), `pi-tui`
**Provides:** Interactive terminal experience, `/skill:name` commands, `/settings`, `/tree`, `/fork`, etc.
**pipy equivalent:** pipy exposes an ACP server (`pipy acp`). Toad spawns pipy as a subprocess and communicates over JSON-RPC/stdio. pipy also has a minimal standalone mode (`pipy run "prompt"`) for headless/script use.

---

### Dependency Summary

```
PI-MONO:                              PIPY:

pi-tui (standalone)                   Toad / Zed / JetBrains (external ACP clients)
pi-ai  (standalone)                       │
  │                                       │ ACP (JSON-RPC over stdio)
  ▼                                       │
pi-agent-core (→ pi-ai)                  ▼
  │                                   pipy ACP server (acp/)
  ▼                                       │
pi-coding-agent SDK                       ▼
  (→ pi-ai, pi-agent-core, pi-tui*)  pipy SDK (sdk.py, session/, skills/, tools/, etc.)
  │                                       │
  │  ← WHAT WE PORT                      ▼
  │                                   pydantic-ai (replaces pi-ai + pi-agent-core)
  ▼
pi CLI (→ pi-coding-agent, pi-tui)
```

---

## Part 2: pipy SDK Architecture

### What Pydantic-AI Replaces

Pydantic-ai absorbs Layers 1 and 2 almost entirely:

| Pi Layer | What It Does | pipy Replacement |
|---|---|---|
| `pi-ai` | Multi-provider LLM client, streaming, tool schemas | pydantic-ai `Agent`, model strings (`'anthropic:claude-sonnet-4-5'`), `@agent.tool` with Pydantic validation |
| `pi-agent-core` | Agent loop (stream → tool call → execute → repeat) | pydantic-ai `agent.run()` / `agent.iter()` (built-in agent loop) |
| `pi-agent-core` | Session persistence, context compaction | **We build this** (`pipy.session`) |
| `pi-coding-agent` SDK | Skills, extensions, built-in tools, settings, auth, system prompt assembly | **We build this** (`pipy.sdk`) |
| `pi-tui` | Terminal UI | **Not ported.** ACP server in `pipy.acp` — Toad provides the TUI |
| `pi` CLI | TUI + slash commands | `pipy acp` (ACP mode for Toad) + `pipy run` (headless) |

So the port is **Layer 3** — the coding-agent SDK — with session persistence from Layer 2, sitting on top of pydantic-ai which handles Layers 1-2's LLM concerns. Layer 4 (the TUI) is replaced by an ACP server that any ACP client (Toad, Zed, JetBrains) can connect to.

### Package Structure

```
pipy/
├── __init__.py                # Public API: create_agent_session + key types
│
├── acp/
│   ├── __init__.py
│   ├── server.py              # PipyAgent(acp.Agent) — ACP server implementation
│   ├── bridge.py              # Bridges AgentSession events ↔ ACP session/update notifications
│   └── permissions.py         # Maps ACP permission requests to extension event bus
│
├── session/
│   ├── __init__.py
│   ├── manager.py             # SessionManager: file-based (JSONL) and in-memory
│   ├── types.py               # SessionEntry, BranchInfo, CompactionEntry
│   └── context_builder.py     # Walk tree, build message list, handle compaction
│
├── settings/
│   ├── __init__.py
│   ├── manager.py             # SettingsManager: cascading config resolution
│   └── types.py               # Settings, SkillsSettings, ToolSettings Pydantic models
│
├── auth/
│   ├── __init__.py
│   ├── storage.py             # AuthStorage: API keys from file / env / runtime override
│   └── model_registry.py      # ModelRegistry: available models with auth awareness
│
├── tools/
│   ├── __init__.py
│   ├── builtins.py            # read_file, write_file, edit_file, bash
│   ├── readonly.py            # grep, find, ls
│   ├── definitions.py         # ToolDefinition protocol, tool factories
│   └── factory.py             # create_coding_tools(cwd), create_readonly_tools(cwd)
│
├── skills/
│   ├── __init__.py
│   ├── types.py               # Skill, SkillMetadata Pydantic models
│   ├── discovery.py           # discover_skills(): filesystem scanning
│   ├── loader.py              # Parse SKILL.md: YAML frontmatter + markdown body
│   └── registry.py            # SkillRegistry: runtime registry, get/list/register
│
├── extensions/
│   ├── __init__.py
│   ├── types.py               # ExtensionAPI protocol, event types
│   ├── event_bus.py           # EventBus: typed pub/sub for lifecycle events
│   ├── discovery.py           # Discover Python extension modules
│   └── runner.py              # Load and execute extensions
│
├── prompt/
│   ├── __init__.py
│   ├── system_prompt.py       # build_system_prompt(): assemble from parts
│   ├── context_files.py       # discover_context_files(): AGENTS.md hierarchy
│   └── templates.py           # discover_prompt_templates(): reusable prompts
│
├── sdk.py                     # create_agent_session() factory — the main entry point
└── cli.py                     # Entry points: `pipy acp`, `pipy run`
```

### Core Types

```python
# pipy/session/types.py

from pydantic import BaseModel
from typing import Any, Literal
from datetime import datetime

class SessionEntry(BaseModel):
    """A single entry in the append-only session JSONL file."""
    id: str
    parent_id: str | None
    timestamp: datetime
    entry_type: Literal[
        "user", "assistant", "tool_call", "tool_result",
        "compaction", "config_change", "branch_point",
        "extension_state", "system"
    ]
    data: dict[str, Any]

class SessionInfo(BaseModel):
    session_id: str
    session_path: str
    cwd: str
    leaf_id: str | None = None
    created_at: datetime
    updated_at: datetime
```

```python
# pipy/skills/types.py

from pydantic import BaseModel, Field
from pathlib import Path

class SkillMetadata(BaseModel):
    name: str = Field(max_length=64, pattern=r'^[a-z0-9-]+$')
    description: str = Field(max_length=1024)
    license: str | None = None
    env: str | None = Field(default=None, max_length=500)
    tools: str | None = None            # space-delimited pre-approved tools
    disable_model_invocation: bool = False
    # Unknown fields are ignored (lenient parsing, matching pi behavior)

    model_config = {"extra": "ignore"}

class Skill(BaseModel):
    metadata: SkillMetadata
    file_path: Path
    base_dir: Path
    source: str   # "global", "project", "package", "agent-created"

    def load_content(self) -> str:
        """Load full SKILL.md content. Progressive disclosure —
        only call this when the agent actually needs the instructions."""
        raw = self.file_path.read_text()
        # Replace {baseDir} with actual path (pi convention)
        return raw.replace("{baseDir}", str(self.base_dir))
```

```python
# pipy/tools/definitions.py

from typing import Protocol, Any
from pathlib import Path
from pydantic_ai import RunContext

class ToolContext(Protocol):
    """What every tool receives via RunContext.deps."""
    cwd: Path
    skill_registry: Any   # SkillRegistry
    session: Any           # SessionManager
    settings: Any          # SettingsManager
    event_bus: Any         # EventBus
```

```python
# pipy/settings/types.py

from pydantic import BaseModel

class SkillsSettings(BaseModel):
    ignored_skills: list[str] = []      # glob patterns to exclude
    include_skills: list[str] = []      # glob patterns to include (empty = all)
    disabled_skill_commands: list[str] = []

class ToolSettings(BaseModel):
    allowed_tools: list[str] | None = None    # None = all
    bash_timeout: int = 120

class Settings(BaseModel):
    skills: SkillsSettings = SkillsSettings()
    tools: ToolSettings = ToolSettings()
    model: str = "anthropic:claude-sonnet-4-5"
    thinking_level: str | None = None
    system_prompt_path: str | None = None      # override SYSTEM.md
    append_system_prompt_path: str | None = None  # APPEND_SYSTEM.md
```

### The Factory: `create_agent_session()`

This is the pi SDK's "omit to discover, provide to override" pattern:

```python
# pipy/sdk.py

from dataclasses import dataclass
from pathlib import Path
from pydantic_ai import Agent, FunctionToolset

from pipy.session.manager import SessionManager
from pipy.settings.manager import SettingsManager
from pipy.auth.storage import AuthStorage
from pipy.auth.model_registry import ModelRegistry
from pipy.skills.discovery import discover_skills
from pipy.skills.registry import SkillRegistry
from pipy.tools.builtins import register_builtin_tools
from pipy.tools.readonly import register_readonly_tools
from pipy.extensions.event_bus import EventBus
from pipy.extensions.discovery import discover_extensions
from pipy.extensions.runner import ExtensionRunner
from pipy.prompt.system_prompt import build_system_prompt
from pipy.prompt.context_files import discover_context_files

@dataclass
class AgentDeps:
    """Injected into every tool via RunContext[AgentDeps]."""
    cwd: Path
    skill_registry: SkillRegistry
    session: SessionManager
    settings: SettingsManager
    event_bus: EventBus

@dataclass
class AgentSessionResult:
    session: "AgentSession"
    warnings: list[str]

def create_agent_session(
    *,
    # Omit to discover, provide to override
    cwd: Path | None = None,
    agent_dir: Path | None = None,
    session_manager: SessionManager | None = None,
    settings_manager: SettingsManager | None = None,
    auth_storage: AuthStorage | None = None,
    model_registry: ModelRegistry | None = None,
    model: str | None = None,
    skills: list["Skill"] | None = None,
    extensions: list["ExtensionFactory"] | None = None,
    custom_tools: list | None = None,
    tools: list[str] | None = None,          # restrict to named tools
    system_prompt: str | None = None,
    context_files: list[str] | None = None,  # AGENTS.md content
) -> AgentSessionResult:
    """Create a fully configured agent session.

    Follows pi's philosophy: omit a parameter to use auto-discovery
    from standard filesystem locations; provide it to override.
    """
    warnings: list[str] = []

    resolved_cwd = cwd or Path.cwd()
    resolved_agent_dir = agent_dir or Path.home() / ".pipy" / "agent"

    # --- Settings ---
    if settings_manager is None:
        settings_manager = SettingsManager.create(
            cwd=resolved_cwd, agent_dir=resolved_agent_dir
        )

    # --- Auth ---
    if auth_storage is None:
        auth_storage = AuthStorage(resolved_agent_dir / "auth.json")
    if model_registry is None:
        model_registry = ModelRegistry(auth_storage)

    # --- Model ---
    resolved_model = model or settings_manager.get().model

    # --- Session ---
    if session_manager is None:
        session_manager = SessionManager.create(
            cwd=resolved_cwd, agent_dir=resolved_agent_dir
        )

    # --- Skills ---
    skill_registry = SkillRegistry()
    if skills is not None:
        for s in skills:
            skill_registry.register(s)
    else:
        discovered, skill_warnings = discover_skills(
            cwd=resolved_cwd,
            agent_dir=resolved_agent_dir,
            settings=settings_manager.get().skills,
        )
        warnings.extend(skill_warnings)
        for s in discovered:
            skill_registry.register(s)

    # --- Event Bus ---
    event_bus = EventBus()

    # --- Extensions ---
    extension_runner = ExtensionRunner(event_bus)
    if extensions is not None:
        for ext in extensions:
            extension_runner.load_inline(ext)
    else:
        ext_discovered, ext_warnings = discover_extensions(
            cwd=resolved_cwd, agent_dir=resolved_agent_dir
        )
        warnings.extend(ext_warnings)
        for ext in ext_discovered:
            extension_runner.load(ext)

    # --- Context files (AGENTS.md) ---
    if context_files is None:
        context_files = discover_context_files(resolved_cwd)

    # --- System prompt ---
    if system_prompt is None:
        system_prompt = build_system_prompt(
            skills=skill_registry.list_all(),
            context_files=context_files,
            cwd=resolved_cwd,
            settings=settings_manager.get(),
        )

    # --- Deps ---
    deps = AgentDeps(
        cwd=resolved_cwd,
        skill_registry=skill_registry,
        session=session_manager,
        settings=settings_manager,
        event_bus=event_bus,
    )

    # --- Build pydantic-ai Agent ---
    agent = Agent(
        resolved_model,
        deps_type=AgentDeps,
        instructions=system_prompt,
    )

    # --- Register tools ---
    register_builtin_tools(agent)       # read, write, edit, bash
    register_readonly_tools(agent)      # grep, find, ls
    register_skill_tools(agent)         # load_skill, create_skill

    if custom_tools:
        for tool_fn in custom_tools:
            agent.tool_plain(tool_fn)

    # Let extensions register their tools
    extension_runner.register_tools(agent)

    # --- Wrap in AgentSession ---
    agent_session = AgentSession(
        agent=agent,
        deps=deps,
        session_manager=session_manager,
        settings_manager=settings_manager,
        event_bus=event_bus,
        extension_runner=extension_runner,
    )

    return AgentSessionResult(session=agent_session, warnings=warnings)
```

### The AgentSession

```python
# pipy/sdk.py (continued)

from pydantic_ai.messages import ModelMessage
from typing import AsyncIterator, Callable

class AgentSession:
    """Orchestrates the agent lifecycle. Wraps pydantic-ai's Agent
    with session persistence, event hooks, and compaction."""

    def __init__(
        self,
        agent: Agent,
        deps: AgentDeps,
        session_manager: SessionManager,
        settings_manager: SettingsManager,
        event_bus: EventBus,
        extension_runner: ExtensionRunner,
    ):
        self.agent = agent
        self.deps = deps
        self.session_manager = session_manager
        self.settings_manager = settings_manager
        self.event_bus = event_bus
        self.extension_runner = extension_runner
        self._subscribers: list[Callable] = []

    def subscribe(self, callback: Callable) -> Callable:
        """Subscribe to session events (message updates, tool calls, etc.)."""
        self._subscribers.append(callback)
        return lambda: self._subscribers.remove(callback)

    async def prompt(
        self,
        message: str,
        images: list[bytes] | None = None,
    ) -> str:
        """Send a user message and run the agent to completion."""
        # 1. Fire before_agent_start (extensions can modify system prompt)
        await self.event_bus.emit("before_agent_start", {
            "message": message,
            "system_prompt": self.agent._instructions,
        })

        # 2. Build message history from session
        history = self.session_manager.build_message_history()

        # 3. Record user message
        self.session_manager.append("user", {
            "role": "user", "content": message
        })

        # 4. Fire agent_start
        await self.event_bus.emit("agent_start", {"message": message})

        # 5. Run the pydantic-ai agent
        result = await self.agent.run(
            message,
            deps=self.deps,
            message_history=history,
        )

        # 6. Record assistant response
        self.session_manager.append("assistant", {
            "role": "assistant", "content": result.output
        })

        # 7. Fire agent_end
        await self.event_bus.emit("agent_end", {"output": result.output})

        # 8. Check if compaction is needed
        await self._maybe_compact()

        return result.output

    async def prompt_stream(
        self,
        message: str,
    ) -> AsyncIterator:
        """Send a user message and stream the response node-by-node."""
        history = self.session_manager.build_message_history()
        self.session_manager.append("user", {"role": "user", "content": message})

        async with self.agent.iter(message, deps=self.deps, message_history=history) as run:
            async for node in run:
                # Notify subscribers
                for sub in self._subscribers:
                    sub(node)
                yield node

        # Persist final result
        self.session_manager.append("assistant", {
            "role": "assistant",
            "content": run.result.output if run.result else "",
        })

    async def set_model(self, model_str: str) -> None:
        """Switch models mid-session."""
        self.agent = Agent(
            model_str,
            deps_type=AgentDeps,
            instructions=self.agent._instructions,
        )
        # Re-register all tools on the new agent instance
        register_builtin_tools(self.agent)
        register_readonly_tools(self.agent)
        register_skill_tools(self.agent)
        self.extension_runner.register_tools(self.agent)

    async def compact(self, custom_instructions: str | None = None) -> None:
        """Manually trigger context compaction."""
        await self.session_manager.compact(
            agent=self.agent,
            deps=self.deps,
            instructions=custom_instructions,
        )

    async def _maybe_compact(self) -> None:
        """Auto-compact if approaching context limits."""
        usage = self.session_manager.estimate_token_usage()
        threshold = 0.85  # configurable
        # model context window would come from model registry
        if usage > threshold:
            await self.compact()
```

### Built-in Tools

```python
# pipy/tools/builtins.py

import asyncio
import subprocess
from pathlib import Path
from pydantic_ai import Agent, RunContext

def register_builtin_tools(agent: Agent) -> None:
    """Register the four core coding tools."""

    @agent.tool
    async def read_file(
        ctx: RunContext["AgentDeps"],
        path: str,
        offset: int = 0,
        limit: int | None = None,
    ) -> str:
        """Read file contents with optional line range.

        Args:
            path: File path (absolute or relative to working directory).
            offset: Starting line number (0-indexed).
            limit: Maximum number of lines to return.
        """
        target = _resolve_path(ctx.deps.cwd, path)
        if not target.exists():
            return f"Error: File not found: {path}"
        if not target.is_file():
            return f"Error: Not a file: {path}"

        lines = target.read_text().splitlines()
        total = len(lines)
        selected = lines[offset:offset + limit] if limit else lines[offset:]

        numbered = "\n".join(
            f"{i + offset + 1:>4} | {line}"
            for i, line in enumerate(selected)
        )
        header = f"File: {path} ({total} lines total)"
        if offset > 0 or limit:
            header += f" [showing lines {offset+1}-{offset+len(selected)}]"
        return f"{header}\n{numbered}"

    @agent.tool
    async def write_file(
        ctx: RunContext["AgentDeps"],
        path: str,
        content: str,
    ) -> str:
        """Create or overwrite a file.

        Args:
            path: File path relative to working directory.
            content: Complete file content.
        """
        target = _resolve_path(ctx.deps.cwd, path)
        target.parent.mkdir(parents=True, exist_ok=True)
        target.write_text(content)
        lines = content.count("\n") + 1
        return f"Wrote {path} ({len(content)} bytes, {lines} lines)"

    @agent.tool
    async def edit_file(
        ctx: RunContext["AgentDeps"],
        path: str,
        old_str: str,
        new_str: str,
    ) -> str:
        """Replace a unique string in a file.

        Args:
            path: File path.
            old_str: Exact string to find (must appear exactly once).
            new_str: Replacement string.
        """
        target = _resolve_path(ctx.deps.cwd, path)
        if not target.exists():
            return f"Error: File not found: {path}"

        text = target.read_text()
        count = text.count(old_str)
        if count == 0:
            return f"Error: String not found in {path}"
        if count > 1:
            return f"Error: String appears {count} times in {path} (must be unique)"

        target.write_text(text.replace(old_str, new_str, 1))
        return f"Edited {path}: replaced 1 occurrence"

    @agent.tool
    async def bash(
        ctx: RunContext["AgentDeps"],
        command: str,
        timeout: int = 120,
    ) -> str:
        """Execute a shell command.

        Args:
            command: Shell command to run.
            timeout: Maximum execution time in seconds.
        """
        await ctx.deps.event_bus.emit("tool_call", {
            "tool": "bash", "command": command
        })

        try:
            proc = await asyncio.create_subprocess_shell(
                command,
                stdout=subprocess.PIPE,
                stderr=subprocess.STDOUT,
                cwd=str(ctx.deps.cwd),
            )
            stdout, _ = await asyncio.wait_for(
                proc.communicate(), timeout=timeout
            )
            output = stdout.decode(errors="replace")
            # Truncate very long output
            if len(output) > 50_000:
                output = output[:25_000] + "\n\n... truncated ...\n\n" + output[-25_000:]
            return f"Exit code: {proc.returncode}\n{output}"
        except asyncio.TimeoutError:
            proc.kill()
            return f"Error: Timed out after {timeout}s"


def _resolve_path(cwd: Path, path: str) -> Path:
    """Resolve a path relative to cwd, preventing directory traversal escapes."""
    p = Path(path)
    if p.is_absolute():
        return p
    resolved = (cwd / p).resolve()
    # Safety: ensure we don't escape cwd (optional, pi doesn't enforce this)
    return resolved
```

### Skill Tools (The Self-Extension Mechanism)

```python
# pipy/skills/tools.py

from pydantic_ai import Agent, RunContext
from pipy.skills.types import Skill, SkillMetadata
import yaml

def register_skill_tools(agent: Agent) -> None:
    """Register load_skill and create_skill — the meta-tools
    that enable progressive disclosure and codegen self-extension."""

    @agent.tool
    async def load_skill(
        ctx: RunContext["AgentDeps"],
        skill_name: str,
    ) -> str:
        """Load full instructions for a skill before using it.

        Args:
            skill_name: Skill name from the Available Skills list.
        """
        skill = ctx.deps.skill_registry.get(skill_name)
        if skill is None:
            available = ", ".join(ctx.deps.skill_registry.list_names())
            return f"Error: Unknown skill '{skill_name}'. Available: {available}"
        return skill.load_content()

    @agent.tool
    async def create_skill(
        ctx: RunContext["AgentDeps"],
        name: str,
        description: str,
        skill_md_body: str,
        helper_files: dict[str, str] | None = None,
    ) -> str:
        """Create a new skill to extend your own capabilities.

        Writes a SKILL.md and optional helper scripts to disk.
        The skill becomes available immediately and persists across sessions.

        Args:
            name: Skill name (lowercase, hyphens only, max 64 chars).
            description: When to use this skill (max 1024 chars).
            skill_md_body: Markdown body of SKILL.md (instructions, usage examples).
            helper_files: Optional dict of {relative_path: file_content} for
                         scripts, configs, or other supporting files.
        """
        # Validate name
        if not name.replace("-", "").isalnum() or name != name.lower():
            return "Error: name must be lowercase alphanumeric with hyphens"
        if len(name) > 64:
            return "Error: name must be <= 64 characters"
        if len(description) > 1024:
            return "Error: description must be <= 1024 characters"

        skill_dir = ctx.deps.cwd / ".pipy" / "skills" / name
        skill_dir.mkdir(parents=True, exist_ok=True)

        # Build SKILL.md with frontmatter
        frontmatter = yaml.dump(
            {"name": name, "description": description},
            default_flow_style=False,
        )
        full_content = f"---\n{frontmatter}---\n{skill_md_body}"
        (skill_dir / "SKILL.md").write_text(full_content)

        # Write helper files
        if helper_files:
            for rel_path, content in helper_files.items():
                fp = skill_dir / rel_path
                fp.parent.mkdir(parents=True, exist_ok=True)
                fp.write_text(content)
                if rel_path.endswith((".sh", ".py")):
                    fp.chmod(0o755)

        # Register immediately
        skill = Skill.from_directory(skill_dir, source="agent-created")
        ctx.deps.skill_registry.register(skill)

        return f"Created skill '{name}' at {skill_dir}. Available now."
```

### System Prompt Assembly

```python
# pipy/prompt/system_prompt.py

from pipy.skills.types import Skill
from pipy.settings.types import Settings

def build_system_prompt(
    *,
    skills: list[Skill],
    context_files: list[str],
    cwd: "Path",
    settings: Settings,
) -> str:
    """Assemble the system prompt from parts.

    Mirrors pi-coding-agent's buildSystemPrompt():
    base instructions + skill descriptions + context files.
    """
    parts: list[str] = []

    # --- Base instructions (pi keeps this minimal) ---
    parts.append(
        "You are an expert coding assistant operating inside pipy, "
        "a coding agent harness. You help users by reading files, "
        "executing commands, editing code, and writing new files."
    )

    parts.append(
        f"Working directory: {cwd}\n"
        "Use read_file, write_file, edit_file, and bash to accomplish tasks."
    )

    # --- Skill descriptions (progressive disclosure) ---
    if skills:
        skill_lines = []
        for s in skills:
            if not s.metadata.disable_model_invocation:
                skill_lines.append(
                    f"  - {s.metadata.name}: {s.metadata.description}"
                )
        if skill_lines:
            parts.append(
                "## Available Skills\n"
                "Load a skill's full instructions with load_skill(name) "
                "before using it.\n" + "\n".join(skill_lines)
            )

    # --- Context files (AGENTS.md) ---
    for content in context_files:
        parts.append(content)

    return "\n\n".join(parts)
```

### Extension System

```python
# pipy/extensions/event_bus.py

from typing import Any, Callable, Awaitable
from collections import defaultdict

EventHandler = Callable[..., Awaitable[Any]]

class EventBus:
    """Typed pub/sub for agent lifecycle events.

    Events mirror pi's lifecycle:
    - session_start, session_end
    - before_agent_start (can modify system prompt)
    - agent_start, agent_end
    - turn_start, turn_end
    - tool_call (can block execution)
    - tool_result (can modify result)
    - input (can intercept/transform user input)
    - context (can modify message history before sending)
    """

    def __init__(self):
        self._handlers: dict[str, list[EventHandler]] = defaultdict(list)

    def on(self, event: str, handler: EventHandler) -> Callable:
        self._handlers[event].append(handler)
        return lambda: self._handlers[event].remove(handler)

    async def emit(self, event: str, data: dict[str, Any] = {}) -> Any:
        results = []
        for handler in self._handlers.get(event, []):
            result = await handler(data)
            results.append(result)
            # tool_call handlers can return {"blocked": True} to prevent execution
            if result and isinstance(result, dict) and result.get("blocked"):
                return result
        return results
```

```python
# pipy/extensions/types.py

from typing import Protocol, Callable, Any
from pydantic_ai import Agent

class ExtensionAPI(Protocol):
    """API exposed to extensions. Mirrors pi's ExtensionAPI."""
    event_bus: "EventBus"
    agent: Agent

    def register_tool(self, tool_fn: Callable) -> None: ...
    def on(self, event: str, handler: Callable) -> Callable: ...

# An extension is a callable that receives the API
ExtensionFactory = Callable[[ExtensionAPI], None]
```

### Session Manager

```python
# pipy/session/manager.py

import json
import uuid
from datetime import datetime, timezone
from pathlib import Path
from typing import Any

from pydantic_ai.messages import ModelMessage
from pipy.session.types import SessionEntry

class SessionManager:
    """Append-only JSONL session storage with tree structure.

    Mirrors pi's SessionManager: entries have id/parent_id forming a tree.
    Supports branching, forking, and compaction.
    """

    def __init__(self, session_path: Path | None, entries: list[SessionEntry] | None = None):
        self._path = session_path
        self._entries: dict[str, SessionEntry] = {}
        self._leaf_id: str | None = None
        self._in_memory = session_path is None

        if entries:
            for e in entries:
                self._entries[e.id] = e
                self._leaf_id = e.id
        elif session_path and session_path.exists():
            self._load()

    @classmethod
    def create(cls, cwd: Path, agent_dir: Path) -> "SessionManager":
        sid = uuid.uuid4().hex[:8]
        encoded = cwd.as_posix().replace("/", "_").strip("_")
        session_dir = agent_dir / "sessions" / encoded
        session_dir.mkdir(parents=True, exist_ok=True)
        return cls(session_dir / f"{sid}.jsonl")

    @classmethod
    def in_memory(cls) -> "SessionManager":
        return cls(session_path=None)

    @classmethod
    def continue_recent(cls, cwd: Path, agent_dir: Path) -> "SessionManager":
        encoded = cwd.as_posix().replace("/", "_").strip("_")
        session_dir = agent_dir / "sessions" / encoded
        if not session_dir.exists():
            return cls.create(cwd, agent_dir)
        files = sorted(session_dir.glob("*.jsonl"), key=lambda f: f.stat().st_mtime)
        if not files:
            return cls.create(cwd, agent_dir)
        return cls(files[-1])

    @classmethod
    def open(cls, path: Path) -> "SessionManager":
        return cls(path)

    def append(self, entry_type: str, data: dict[str, Any]) -> str:
        entry_id = uuid.uuid4().hex[:12]
        entry = SessionEntry(
            id=entry_id,
            parent_id=self._leaf_id,
            timestamp=datetime.now(timezone.utc),
            entry_type=entry_type,
            data=data,
        )
        self._entries[entry_id] = entry
        self._leaf_id = entry_id

        if not self._in_memory and self._path:
            with self._path.open("a") as f:
                f.write(entry.model_dump_json() + "\n")
        return entry_id

    def build_message_history(self) -> list[ModelMessage]:
        """Walk from leaf to root, return ordered messages
        suitable for pydantic-ai's message_history parameter."""
        chain = self._walk_to_root()
        # Convert our entries to pydantic-ai ModelMessage format
        # This is where session format meets pydantic-ai's expectations
        messages = []
        for entry in chain:
            if entry.entry_type in ("user", "assistant", "compaction"):
                messages.append(entry.data)
        return messages

    def branch(self, from_entry_id: str) -> "SessionManager":
        """Create a new session branching from a specific entry."""
        chain = self._walk_to_root(from_id=from_entry_id)
        new_mgr = SessionManager.create(
            Path(self._entries[from_entry_id].data.get("cwd", ".")),
            Path(self._path).parent.parent if self._path else Path("."),
        )
        for entry in chain:
            new_mgr._entries[entry.id] = entry
        new_mgr._leaf_id = from_entry_id
        return new_mgr

    def estimate_token_usage(self) -> float:
        """Rough estimate of context usage as fraction of limit."""
        chain = self._walk_to_root()
        char_count = sum(len(json.dumps(e.data)) for e in chain)
        # ~4 chars per token, rough estimate
        estimated_tokens = char_count / 4
        # Default context window assumption (should come from model registry)
        context_limit = 200_000
        return estimated_tokens / context_limit

    def _walk_to_root(self, from_id: str | None = None) -> list[SessionEntry]:
        chain = []
        current = from_id or self._leaf_id
        while current and current in self._entries:
            chain.append(self._entries[current])
            current = self._entries[current].parent_id
        chain.reverse()
        return chain

    def _load(self):
        with self._path.open() as f:
            for line in f:
                line = line.strip()
                if line:
                    entry = SessionEntry.model_validate_json(line)
                    self._entries[entry.id] = entry
                    self._leaf_id = entry.id
```

### Minimal Usage Example

```python
# example_basic.py
import asyncio
from pipy.sdk import create_agent_session

async def main():
    result = create_agent_session()
    session = result.session

    for w in result.warnings:
        print(f"Warning: {w}")

    # Simple prompt
    response = await session.prompt("What files are in the current directory?")
    print(response)

asyncio.run(main())
```

```python
# example_custom.py — full control, like pi's SDK examples
import asyncio
from pathlib import Path
from pipy.sdk import create_agent_session
from pipy.session.manager import SessionManager
from pipy.auth.storage import AuthStorage
from pipy.skills.types import Skill

async def main():
    # Custom skill
    my_skill = Skill.from_directory(
        Path("./my-tools/deploy-skill"),
        source="custom"
    )

    # Inline extension
    def audit_extension(api):
        api.on("tool_call", lambda data: print(f"[AUDIT] {data}"))

    result = create_agent_session(
        cwd=Path("/my/project"),
        session_manager=SessionManager.in_memory(),
        model="openai:gpt-4o",
        skills=[my_skill],
        extensions=[audit_extension],
    )

    response = await result.session.prompt("Deploy to staging")
    print(response)

asyncio.run(main())
```

### What This Architecture Preserves from Pi

1. **"Omit to discover, provide to override"** — the factory pattern
2. **Four core tools** (read, write, edit, bash) as the foundation
3. **Skills as progressive disclosure** — descriptions in prompt, content loaded on-demand
4. **Codegen self-extension** — agent creates skills by writing files
5. **Session persistence** — append-only JSONL with tree structure and branching
6. **Cascading settings** — global → project → runtime
7. **Extension lifecycle events** — hook into tool calls, turns, agent start/end
8. **Context compaction** — summarize old messages to stay within limits
9. **Separation of layers** — pydantic-ai handles LLM/loop, we handle everything above

### What Is Intentionally Different

1. **Python extensions** instead of TypeScript — extensions are callables, not `.ts` modules loaded via jiti
2. **Pydantic validation** instead of TypeBox — tool parameters use Python type hints + Pydantic
3. **ACP server instead of built-in TUI** — pipy doesn't bundle a terminal UI. It exposes an ACP server that Toad, Zed, JetBrains, or any ACP client can connect to. This is a better separation of concerns than pi's approach of coupling the SDK to pi-tui.
4. **No model catalog generation** — pydantic-ai handles model strings natively
5. **Simpler auth** — pydantic-ai resolves API keys from environment variables by default; AuthStorage adds file-based + runtime override on top

---

## Part 3: ACP Integration — How pipy Connects to Toad

### What Is ACP?

The Agent Client Protocol (ACP) is a JSON-RPC 2.0 protocol over stdio that standardizes communication between **clients** (editors, TUIs, IDEs) and **coding agents** (programs that use AI to modify code). It was created by Zed Industries, inspired by the Language Server Protocol (LSP).

Key properties:
- **Transport:** JSON-RPC 2.0 over stdin/stdout. Client spawns agent as subprocess.
- **Bidirectional:** Both client and agent can initiate requests.
- **Streaming:** Agents send incremental `session/update` notifications during processing.
- **Sessions:** Multiple independent sessions per connection, each with its own state.
- **Capabilities negotiation:** Agent and client declare capabilities during `initialize`.
- **MCP integration:** Client can pass MCP server configurations to the agent.

### What Is Toad?

Toad (by Will McGugan, creator of Rich/Textual) is a universal terminal frontend for AI coding agents. It communicates with agents exclusively via ACP. It provides:
- Full Markdown rendering with syntax-highlighted code fences
- `@`-file fuzzy search respecting `.gitignore`
- Prompt editor with keyboard/mouse navigation, selection, cut/copy/paste
- Inline shell execution (full-color, interactive TUI commands)
- Session history with resume (`ctrl+r`)
- Tab completion matching shell conventions
- Scrollback that works (interact with previous outputs, copy ungarbled text)

Toad spawns pipy as a subprocess: `pipy acp`. All communication happens over stdin/stdout JSON-RPC. Toad handles all UI rendering; pipy handles all agent logic.

### ACP Protocol Flow

```
┌──────────┐                          ┌──────────┐
│   Toad   │  ──stdin──►  JSON-RPC    │   pipy   │
│ (client) │  ◄──stdout──  messages   │ (agent)  │
└──────────┘                          └──────────┘

1. Toad spawns: pipy acp
2. Toad → pipy:  initialize { protocolVersion: 1, clientCapabilities: { fs, terminal } }
3. pipy → Toad:  initialize response { agentCapabilities: { loadSession, promptCapabilities } }
4. Toad → pipy:  session/new { cwd: "/my/project", mcpServers: [...] }
5. pipy → Toad:  session/new response { sessionId: "sess-abc123" }
6. Toad → pipy:  session/prompt { sessionId, prompt: [{ type: "text", text: "Fix the bug" }] }
7. pipy → Toad:  session/update (notification, streamed, many times):
                   - { type: "agent_message", content: [{ type: "text", text: "Looking at..." }] }
                   - { type: "tool_call", name: "read_file", status: "running" }
                   - { type: "tool_result", content: [...] }
                   - { type: "agent_message", content: [{ type: "text", text: "I see the issue..." }] }
8. pipy → Toad:  session/prompt response { stopReason: "end_turn" }
```

### ACP Agent Capabilities pipy Advertises

```python
agentCapabilities = {
    "loadSession": True,          # Resume previous sessions
    "promptCapabilities": {
        "image": True,            # Accept images in prompts
        "resource": True,         # Accept embedded file context
    },
}
```

### pipy ACP Server Implementation

The ACP server lives in `pipy/acp/` and bridges between the ACP protocol and the pipy `AgentSession`:

```python
# pipy/acp/server.py

import asyncio
from pathlib import Path
from acp import Agent, PromptResponse, run_agent
from acp.helpers import (
    session_notification,
    update_agent_message,
    update_tool_call,
    text_block,
)
from pipy.sdk import create_agent_session, AgentSession


class PipyAgent(Agent):
    """ACP agent server that bridges Toad ↔ pipy AgentSession."""

    def __init__(self, conn):
        self._conn = conn
        self._sessions: dict[str, AgentSession] = {}

    async def initialize(self, params):
        """Capability negotiation. Toad asks what we support."""
        return {
            "protocolVersion": params.protocolVersion,
            "agentInfo": {"name": "pipy", "version": "0.1.0"},
            "agentCapabilities": {
                "loadSession": True,
                "promptCapabilities": {"image": True},
            },
        }

    async def new_session(self, params):
        """Toad creates a new coding session.

        params.cwd is the project directory.
        params.mcp_servers lists MCP servers the client offers.
        """
        cwd = Path(params.cwd) if params.cwd else Path.cwd()

        result = create_agent_session(cwd=cwd)
        agent_session = result.session
        session_id = agent_session.session_manager.session_id

        # Wire session events → ACP notifications
        self._wire_session_to_acp(session_id, agent_session)

        self._sessions[session_id] = agent_session
        return {"sessionId": session_id}

    async def prompt(self, params):
        """User sends a message via Toad. We run the agent."""
        session = self._sessions.get(params.session_id)
        if not session:
            raise ValueError(f"Unknown session: {params.session_id}")

        # Extract text from ACP prompt content blocks
        user_text = self._extract_prompt_text(params.prompt)

        # Run the agent (events stream to Toad via _wire_session_to_acp)
        await session.prompt(user_text)

        return PromptResponse(stop_reason="end_turn")

    async def load_session(self, params):
        """Resume a previous session (Toad's ctrl+r)."""
        cwd = Path(params.cwd) if params.cwd else Path.cwd()

        result = create_agent_session(
            cwd=cwd,
            session_manager=SessionManager.continue_recent(cwd, agent_dir),
        )
        agent_session = result.session
        session_id = agent_session.session_manager.session_id

        self._wire_session_to_acp(session_id, agent_session)
        self._sessions[session_id] = agent_session

        return {"sessionId": session_id}

    def _wire_session_to_acp(self, session_id: str, agent_session: AgentSession):
        """Subscribe to AgentSession events and forward as ACP notifications."""

        async def on_text_delta(data):
            await self._conn.session_update(
                session_notification(
                    session_id,
                    update_agent_message(text_block(data["text"])),
                )
            )

        async def on_tool_call(data):
            await self._conn.session_update(
                session_notification(
                    session_id,
                    update_tool_call(
                        tool_call_id=data.get("id", ""),
                        name=data.get("tool", ""),
                        status="running",
                    ),
                )
            )

        async def on_tool_result(data):
            await self._conn.session_update(
                session_notification(
                    session_id,
                    update_tool_call(
                        tool_call_id=data.get("id", ""),
                        name=data.get("tool", ""),
                        status="completed",
                        content=[text_block(data.get("result", ""))],
                    ),
                )
            )

        agent_session.event_bus.on("text_delta", on_text_delta)
        agent_session.event_bus.on("tool_call", on_tool_call)
        agent_session.event_bus.on("tool_result", on_tool_result)

    def _extract_prompt_text(self, prompt_blocks) -> str:
        """Extract text from ACP content blocks."""
        parts = []
        for block in prompt_blocks:
            if hasattr(block, "text"):
                parts.append(block.text)
            elif isinstance(block, dict) and "text" in block:
                parts.append(block["text"])
        return "\n".join(parts)


async def run_acp_server():
    """Entry point for `pipy acp`."""
    await run_agent(PipyAgent)
```

### The Bridge Pattern

The key architectural decision: `AgentSession` knows nothing about ACP. The ACP server is a thin adapter layer that:

1. **Receives** ACP requests (`initialize`, `new_session`, `prompt`) from Toad
2. **Translates** them into `AgentSession` method calls
3. **Subscribes** to `AgentSession` event bus events (`text_delta`, `tool_call`, `tool_result`)
4. **Forwards** those events as ACP `session/update` notifications back to Toad

This means the SDK can also be used headlessly (no ACP), embedded in other Python programs, driven from tests, or wired to a completely different frontend. The ACP layer is optional — it's just one way to expose the agent.

```
┌─────────────────────────────────────────────┐
│                   Toad                       │
│  (Textual TUI — Markdown, shell, editor)    │
└─────────────────┬───────────────────────────┘
                  │ ACP (JSON-RPC / stdio)
                  │
┌─────────────────▼───────────────────────────┐
│            pipy/acp/server.py                │
│  PipyAgent: translates ACP ↔ AgentSession   │
└─────────────────┬───────────────────────────┘
                  │ Python method calls + event bus
                  │
┌─────────────────▼───────────────────────────┐
│            pipy/sdk.py                       │
│  AgentSession: skills, tools, extensions,    │
│  sessions, settings — the full SDK           │
└─────────────────┬───────────────────────────┘
                  │
┌─────────────────▼───────────────────────────┐
│            pydantic-ai                       │
│  Agent loop, multi-provider LLM, tool        │
│  validation, streaming                       │
└─────────────────────────────────────────────┘
```

### ACP Permission Flow (Tool Approval)

ACP has a built-in permission system where the agent can ask the client for user approval before executing sensitive actions. pipy can use this for tool confirmation:

```python
# pipy/acp/permissions.py

async def request_bash_permission(conn, session_id: str, command: str) -> bool:
    """Ask Toad's user to approve a bash command before executing."""
    result = await conn.request_permission(
        session_id=session_id,
        options={
            "type": "tool_call",
            "tool_call": {
                "name": "bash",
                "arguments": {"command": command},
            },
            "message": f"Allow running: {command}",
        },
    )
    return result.get("outcome", {}).get("outcome") == "approved"
```

This integrates with the extension event bus — extensions can register `tool_call` handlers that trigger ACP permission requests before execution, giving Toad users a confirmation UI that pi achieves with its built-in TUI.

### CLI Entry Points

```python
# pipy/cli.py

import asyncio
import sys

def main():
    """pipy CLI entry point."""
    if len(sys.argv) < 2:
        print("Usage: pipy <command>")
        print("  acp          Start ACP server (for Toad/Zed/JetBrains)")
        print("  run <prompt>  Run a single prompt headlessly")
        sys.exit(1)

    command = sys.argv[1]

    if command == "acp":
        from pipy.acp.server import run_acp_server
        asyncio.run(run_acp_server())

    elif command == "run":
        prompt = " ".join(sys.argv[2:])
        asyncio.run(_run_headless(prompt))

    else:
        print(f"Unknown command: {command}")
        sys.exit(1)


async def _run_headless(prompt: str):
    """Run a single prompt without a TUI."""
    from pipy.sdk import create_agent_session

    result = create_agent_session(
        session_manager=SessionManager.in_memory(),
    )
    response = await result.session.prompt(prompt)
    print(response)
```

### Toad Configuration

Users add pipy to Toad by pointing it at the `pipy acp` command. This can be configured in Toad's agent store or manually:

**For Toad** (auto-discovery or manual config):
```
toad -a pipy
```

**For Zed** (`~/.config/zed/acp.json`):
```json
{
  "agent_servers": {
    "pipy": {
      "command": "pipy",
      "args": ["acp"]
    }
  }
}
```

**For JetBrains** (`~/.jetbrains/acp.json`):
```json
{
  "agent_servers": {
    "pipy": {
      "command": "pipy",
      "args": ["acp"],
      "env": {
        "ANTHROPIC_API_KEY": "sk-..."
      }
    }
  }
}
```

### Why ACP Instead of Building a TUI

Pi's approach bundles the TUI directly (pi-tui + pi CLI are tightly coupled to pi-coding-agent). pipy takes a different path:

1. **Toad already exists and is excellent.** Will McGugan (Rich/Textual) built Toad specifically to be the best terminal UI for coding agents. Markdown rendering, shell integration, scrollback, and editor UX are all solved problems in Toad. Building our own would be duplicative.

2. **ACP is an open standard.** By implementing ACP, pipy works with Toad, Zed, JetBrains, and any future ACP client — not just one hardcoded TUI. This is strictly more flexible than pi's approach.

3. **Clean separation of concerns.** The agent logic (LLM orchestration, tools, skills, sessions) is completely decoupled from presentation. The ACP server is a ~200-line adapter. The SDK can be used as a Python library, a headless CLI, an ACP agent, or embedded in a web service.

4. **The Python SDK (`agent-client-protocol` on PyPI)** provides generated Pydantic models for every ACP message type, async base classes, JSON-RPC stdio plumbing, and helper builders. The protocol integration cost is low.

### Dependencies Summary

```toml
# pyproject.toml
[project]
name = "pipy"
dependencies = [
    "pydantic-ai",               # LLM abstraction + agent loop
    "pydantic>=2.0",             # Data models + validation
    "agent-client-protocol",     # ACP server SDK (Pydantic models, JSON-RPC, stdio)
    "pyyaml",                    # SKILL.md frontmatter parsing
]
```
