# Section 8 hands-on: context management

**Build:** compaction (summarize old turns) and offloading (move large tool outputs to disk).

## 1. See the gap first

The 87 KB `app.log` from Section 7 costs about 21,800 tokens per `cat`, on every later call.

## 2. Code changes

```bash
mkdir -p harness/context
echo ".harness/" >> .gitignore
```

### Step 1: settings

`WORKSPACE` moves here, because the offloader needs it and importing it from the file tools would be circular.

**Edit `harness/config.py`**

```diff
@@ ... @@
 """Runtime configuration: knobs you change without editing behaviour code."""
+
+from pathlib import Path
+
+# -- Workspace (lives here so the offloader can import it without a cycle) --
+WORKSPACE: Path = Path("./workspace").resolve()
+WORKSPACE.mkdir(exist_ok=True)
 
 # -- Model and loop --
 MODEL: str = "gpt-4o-mini"
@@ ... @@
 RAG_CHUNK_SIZE: int = 500
 RAG_CHUNK_OVERLAP: int = 50
 RAG_DEFAULT_RESULTS: int = 5
+
+# -- Context management --
+COMPACTION_THRESHOLD: int = 60_000
+COMPACTION_KEEP_RECENT: int = 3
+
+# -- Tool-output offloading --
+OFFLOAD_THRESHOLD_TOKENS: int = 1_000
+OFFLOAD_HEAD_TOKENS: int = 300
+OFFLOAD_TAIL_TOKENS: int = 300
```

<details>
<summary>Full file after this change</summary>

```python
"""Runtime configuration: knobs you change without editing behaviour code."""

from pathlib import Path

# -- Workspace (lives here so the offloader can import it without a cycle) --
WORKSPACE: Path = Path("./workspace").resolve()
WORKSPACE.mkdir(exist_ok=True)

# -- Model and loop --
MODEL: str = "gpt-4o-mini"
STEP_BUDGET: int = 25

# -- Tool timeouts (seconds) --
BASH_TIMEOUT: int = 60
GIT_TIMEOUT: int = 10

# -- Bash command policy --
# Empty allow-list = anything not denied may run. Deny always wins.
ALLOW_LIST: set[str] = {
    "python", "python3", "pip", "pip3",
    "ls", "cat", "wc", "grep", "find", "head", "tail",
    "curl",
    "which", "echo", "pwd",
    "git",
}
DENY_LIST: set[str] = {"rm", "sudo", "dd", "mkfs", "mv"}

# -- Sandbox --
SANDBOX_IMAGE: str = "agent-harness:0.1"
SANDBOX_WORKSPACE_PATH: str = "/workspace"
SANDBOX_STARTUP_TIMEOUT: int = 30
SANDBOX_CONTAINER_PREFIX: str = "agent-harness-"

# -- Web search --
WEB_SEARCH_MAX_RESULTS: int = 5

# -- RAG --
RAG_CORPUS_PATH: str = "knowledge"
RAG_INDEX_PATH: str = ".rag_index"
RAG_EMBEDDING_MODEL: str = "text-embedding-3-small"
RAG_CHUNK_SIZE: int = 500
RAG_CHUNK_OVERLAP: int = 50
RAG_DEFAULT_RESULTS: int = 5

# -- Context management --
COMPACTION_THRESHOLD: int = 60_000
COMPACTION_KEEP_RECENT: int = 3

# -- Tool-output offloading --
OFFLOAD_THRESHOLD_TOKENS: int = 1_000
OFFLOAD_HEAD_TOKENS: int = 300
OFFLOAD_TAIL_TOKENS: int = 300
```

</details>

**Edit `harness/tools/filesystem.py`**

```diff
@@ ... @@
 """Filesystem tools: read, write, list, delete — all bounded to the workspace."""
 
 from pathlib import Path
-
 from harness.tools.registry import tool
-
-WORKSPACE: Path = Path("./workspace").resolve()
-WORKSPACE.mkdir(exist_ok=True)
+from harness.config import WORKSPACE
 
 
 def _resolve_path(path: str) -> Path:
```

<details>
<summary>Full file after this change</summary>

```python
"""Filesystem tools: read, write, list, delete — all bounded to the workspace."""

from pathlib import Path
from harness.tools.registry import tool
from harness.config import WORKSPACE


def _resolve_path(path: str) -> Path:
    """Resolve `path` against the workspace and confirm it stays inside."""
    target = (WORKSPACE / path).resolve()

    if not target.is_relative_to(WORKSPACE):
        raise ValueError(f"path escapes workspace: {path}")

    return target

@tool
def read(path: str) -> str:
    """Read the contents of a file from the workspace, by path."""
    return _resolve_path(path).read_text()


@tool
def write(path: str, content: str) -> str:
    """Write content to a file in the workspace.

    Overwrites the file if it exists; creates it (and any parent
    directories) if it doesn't. Path is relative to the workspace root.

    Cannot be used to write AGENTS.md — that file is memory-managed
    via the `remember` tool. Use `remember(category, entry)` instead.
    """
    if path == "AGENTS.md" or path.endswith("/AGENTS.md"):
        return (
            "[write] AGENTS.md is memory-managed. Use the `remember` tool "
            "with a category and entry instead of write()."
        )

    resolved = _resolve_path(path)
    resolved.parent.mkdir(parents=True, exist_ok=True)
    resolved.write_text(content)
    return f"wrote {path}"


@tool
def list(path: str = ".") -> str:
    """List the files and directories at the given path inside the workspace.
    Defaults to the workspace root. Returns one entry per line."""
    target = _resolve_path(path)

    if not target.is_dir():
        return f"error: not a directory: {path}"

    entries = sorted(target.iterdir())
    return "\n".join(e.name + ("/" if e.is_dir() else "") for e in entries)

@tool
def mkdir(path: str) -> str:
    """Create a directory in the workspace, including any parent directories.
    No error if the directory already exists."""
    target = _resolve_path(path)

    target.mkdir(parents=True, exist_ok=True)

    return f"created directory {path}"

@tool
def delete(path: str) -> str:
    """Delete a file from the workspace. Will not delete directories."""
    target = _resolve_path(path)

    if target.is_dir():
        return f"error: refusing to delete directory: {path}"

    target.unlink()
    return f"deleted {path}"
```

</details>

### Step 2: compaction

**Create `harness/prompts/compaction.txt`**

```text
You are being asked to compact a conversation's history. Below is the
older portion of an ongoing session between a user and an autonomous
coding agent. The most recent turns are NOT included here — they will
be preserved verbatim after compaction.

Produce a concise summary that captures what the agent needs to know
to continue the session coherently. Include:

1. What tasks were undertaken and their outcomes (completed, in-progress,
   failed with reason).
2. Key decisions made and the reasoning briefly.
3. Files created, modified, or deleted, with their paths.
4. Any environment state the agent should remember (e.g., "installed
   pandas in the sandbox", "created a virtual env at ./venv").
5. Unresolved issues or open questions the agent may need to return to.

Skip:
- Verbatim tool inputs and outputs (unless a specific value matters
  and would be forgotten)
- Small talk or one-off exchanges
- Content that only mattered momentarily (a directory listing the
  agent used once and moved on)

Format the summary as terse prose, not as a bulleted list. Aim for
under 500 tokens. This summary will be injected into the model's
context as a system message titled "Compacted Summary" — write it as
notes-to-self from an earlier version of the agent.

Output ONLY the summary text. No preamble, no explanation, no wrapping
in code fences.
```

**Create `harness/context/compactor.py`** (2 TODOs)

```python
"""Compaction: summarize older turns, offload full history, restart lean."""

import json
from datetime import datetime, timezone
from pathlib import Path

from openai import OpenAI

from harness.config import (
    MODEL,
    COMPACTION_THRESHOLD,
    COMPACTION_KEEP_RECENT,
)


def _log_path() -> Path:
    """Absolute path to the context log; at project root under .harness/."""
    return Path(__file__).parent.parent.parent / ".harness" / "context_log.jsonl"


SUMMARIZATION_PROMPT = (
    Path(__file__).parent.parent / "prompts" / "compaction.txt"
).read_text()


def _msg_get(msg, field: str, default=None):
    """Read a field from a message, whether it's a dict or a pydantic object."""
    if isinstance(msg, dict):
        return msg.get(field, default)
    return getattr(msg, field, default)


def _msg_role(msg) -> str:
    """Return the role of a message ('' if missing)."""
    return _msg_get(msg, "role", "") or ""


def _msg_content(msg) -> str:
    """Return the content of a message ('' if missing or None)."""
    return _msg_get(msg, "content", "") or ""


def _msg_tool_calls(msg):
    """Return the tool_calls list of a message, or None if absent."""
    return _msg_get(msg, "tool_calls", None)


def _split_system_head(messages: list) -> tuple[list, list]:
    """Split the leading run of system messages from the rest."""
    for i, msg in enumerate(messages):
        if _msg_role(msg) != "system":
            return messages[:i], messages[i:]
    return messages, []


def _split_recent(
    conversation: list, keep_recent_exchanges: int
) -> tuple[list, list]:
    """Split conversation into (recent, older) preserving message groupings."""
    # TODO: return (recent, older). Find the indices of the user messages (use
    # _msg_role). With keep_recent_exchanges or fewer, return (conversation, []).
    # Otherwise cut at the Nth-from-last user message. Cutting anywhere else can
    # split a tool call from its result, and the API rejects that.
    raise NotImplementedError("TODO")


def _format_messages_for_summary(messages: list) -> str:
    """Render messages as text for the summarization prompt."""
    lines = []
    for msg in messages:
        role = _msg_role(msg).upper()
        content = _msg_content(msg)
        tool_calls = _msg_tool_calls(msg)

        if role == "ASSISTANT" and tool_calls:
            for tc in tool_calls:
                fn = _msg_get(tc, "function", {})
                fn_name = _msg_get(fn, "name", "")
                fn_args = _msg_get(fn, "arguments", "")
                lines.append(f"ASSISTANT (tool_call): {fn_name}({fn_args})")
            if content:
                lines.append(f"ASSISTANT: {content}")
        elif role == "TOOL":
            display = content[:2000]
            if len(content) > 2000:
                display += "\n...[truncated]"
            lines.append(f"TOOL: {display}")
        else:
            lines.append(f"{role}: {content}")

    return "\n\n".join(lines)


def _offload(messages: list, summary: str) -> None:
    """Append the pre-compaction messages + summary to the on-disk log."""
    log_path = _log_path()
    log_path.parent.mkdir(parents=True, exist_ok=True)

    def _to_dict(msg):
        if isinstance(msg, dict):
            return msg
        if hasattr(msg, "model_dump"):
            return msg.model_dump(exclude_none=True)
        return {"role": _msg_role(msg), "content": _msg_content(msg)}

    entry = {
        "timestamp": datetime.now(timezone.utc).isoformat(),
        "message_count": len(messages),
        "summary": summary,
        "messages": [_to_dict(m) for m in messages],
    }

    with log_path.open("a") as f:
        f.write(json.dumps(entry, default=str) + "\n")


class Compactor:
    """Owns the compaction lifecycle: threshold check, summarize, offload, rebuild."""

    def __init__(self, client: OpenAI):
        self._client = client
        self._last_token_count: int = 0

    def record_token_usage(self, prompt_tokens: int) -> None:
        """Called by agent.py after every model completion."""
        self._last_token_count = prompt_tokens

    def get_last_token_count(self) -> int:
        """Return the last-seen prompt_tokens count."""
        return self._last_token_count

    def should_compact(self) -> bool:
        """True when the last-seen token count exceeded the threshold."""
        return self._last_token_count >= COMPACTION_THRESHOLD

    def approximate_char_count(self, messages: list) -> int:
        """Approximate token count of messages via character length / 4."""
        return sum(len(_msg_content(m)) for m in messages) // 4

    def compact(self, messages: list) -> list | None:
        """Run one compaction pass."""
        system_head, conversation = _split_system_head(messages)
        recent, older = _split_recent(conversation, COMPACTION_KEEP_RECENT)

        if not older:
            return None

        older_as_text = _format_messages_for_summary(older)
        summarization_messages = [
            {"role": "system", "content": SUMMARIZATION_PROMPT},
            {"role": "user", "content": older_as_text},
        ]

        response = self._client.chat.completions.create(
            model=MODEL,
            messages=summarization_messages,
        )
        summary_text = (response.choices[0].message.content or "").strip()

        if not summary_text:
            print("[compactor] Summarization returned empty text. Skipping compaction.")
            return None

        try:
            _offload(messages, summary_text)
        except Exception as e:
            print(f"[compactor] Offload failed: {type(e).__name__}: {e}. Continuing anyway.")

        # TODO: build `rebuilt`: system_head, then one system message whose content is
        # "## Compacted Summary\n\n" + summary_text, then recent.
        raise NotImplementedError("TODO")
        self._last_token_count = 0

        return rebuilt
```

<details>
<summary>Solution</summary>

TODO 1:

```python
user_indices = [i for i, msg in enumerate(conversation) if _msg_role(msg) == "user"]

if len(user_indices) <= keep_recent_exchanges:
    return conversation, []

split_index = user_indices[-keep_recent_exchanges]
return conversation[split_index:], conversation[:split_index]
```

TODO 2:

```python
summary_message = {
    "role": "system",
    "content": f"## Compacted Summary\n\n{summary_text}",
}
rebuilt = system_head + [summary_message] + recent
```

</details>

**Create `harness/context/__init__.py`**

```python
"""Context management: compaction and (in later lessons) offloading."""

from harness.context.compactor import Compactor
```

### Step 3: offloading

**Create `harness/context/offloader.py`** (1 TODO)

```python
"""Tool call offloading: intercept oversized tool outputs, keep only a head/tail in context, write the full output to disk inside the workspace."""

from datetime import datetime, timezone
from pathlib import Path

from harness.config import (
    OFFLOAD_THRESHOLD_TOKENS,
    OFFLOAD_HEAD_TOKENS,
    OFFLOAD_TAIL_TOKENS,
    WORKSPACE
)

CHARS_PER_TOKEN = 4

OFFLOAD_SUBDIR = ".tool_outputs"

NEVER_OFFLOAD_TOOLS = {"read"}


def _offload_dir() -> Path:
    """Absolute path to workspace/.tool_outputs/."""
    return WORKSPACE / OFFLOAD_SUBDIR


def _tokens_of(text: str) -> int:
    """Approximate token count via characters. Same conversion as elsewhere."""
    return len(text) // CHARS_PER_TOKEN


def _make_offload_path(tool_name: str) -> Path:
    """Build a unique path for one offload event."""
    timestamp = datetime.now(timezone.utc).strftime("%Y%m%d_%H%M%S_%f")
    return _offload_dir() / f"{tool_name}_{timestamp}.txt"


def _workspace_relative(path: Path) -> str:
    """Convert an absolute offload path to a workspace-relative string."""
    return str(path.relative_to(WORKSPACE))


def maybe_offload(tool_name: str, result: str) -> str:
    """Apply the offload policy to one tool result."""
    if tool_name in NEVER_OFFLOAD_TOOLS:
        return result

    # TODO: set total_tokens with _tokens_of(result). At or under
    # OFFLOAD_THRESHOLD_TOKENS, return `result` untouched. Otherwise set `head` and
    # `tail` to the first and last slices (token settings x CHARS_PER_TOKEN).
    raise NotImplementedError("TODO")

    try:
        offload_path = _make_offload_path(tool_name)
        offload_path.parent.mkdir(parents=True, exist_ok=True)
        offload_path.write_text(result)
    except Exception as e:
        print(f"[offloader] Write failed: {type(e).__name__}: {e}. Passing result through.")
        return result

    relative_path = _workspace_relative(offload_path)
    offloaded_tokens = total_tokens - _tokens_of(head) - _tokens_of(tail)
    print(
        f"[Offloaded {offloaded_tokens:,} tokens from {tool_name} output "
        f"→ {relative_path}]"
    )

    marker = (
        f"\n...[TRUNCATED: {offloaded_tokens:,} tokens of output offloaded. "
        f"Full output at {relative_path}. "
        f"Call read() on this path to fetch the missing content.]...\n"
    )
    return head + marker + tail
```

<details>
<summary>Solution</summary>

TODO 1:

```python
total_tokens = _tokens_of(result)
if total_tokens <= OFFLOAD_THRESHOLD_TOKENS:
    return result

head_chars = OFFLOAD_HEAD_TOKENS * CHARS_PER_TOKEN
tail_chars = OFFLOAD_TAIL_TOKENS * CHARS_PER_TOKEN
head = result[:head_chars]
tail = result[-tail_chars:]
```

</details>

**Edit `harness/tools/registry.py`** (1 TODO)

```diff
@@ ... @@
 from typing import Any, Callable
 from pydantic import TypeAdapter
 import inspect
+
+from harness.context.offloader import maybe_offload
 
 
 @dataclass
@@ ... @@
 
     def dispatch(self, name: str, arguments: dict[str, Any]) -> str:
         """Call the named tool with the given arguments. Returns its string output."""
-        if name not in self._tools:
-            return f"error: unknown tool '{name}'"
-
-        print(_format_tool_call(name, arguments))
-
-        try:
-            result = self._tools[name].function(**arguments)
-            return str(result)
-        except Exception as e:
-            return f"error: {type(e).__name__}: {e}"
+        # TODO: look `name` up in self._tools, call its .function(**arguments),
+        # return str(result). An unknown name or any exception must come back as an
+        # "error: ..." string; it must never raise, or one bad call kills the loop.
+        raise NotImplementedError("TODO")
 
 
 registry = ToolRegistry()
```

<details>
<summary>Full file after this change</summary>

```python
"""Tool registry: stores tools, generates schemas, dispatches calls."""

from dataclasses import dataclass
from typing import Any, Callable
from pydantic import TypeAdapter
import inspect

from harness.context.offloader import maybe_offload


@dataclass
class Tool:
    """A registered tool — wraps a Python function with its metadata."""
    name: str
    description: str
    function: Callable
    schema: dict


def _format_tool_call(name: str, arguments: dict) -> str:  
    """Format a tool call for terminal display, matching demo convention."""
    formatted_args = []
    for key, value in arguments.items():
        if isinstance(value, str):
            display_value = value.replace("\n", "\\n")
            if len(display_value) > 80:
                display_value = display_value[:77] + "..."
            formatted_args.append(f'{key}="{display_value}"')
        else:
            formatted_args.append(f"{key}={value!r}")

    args_str = ", ".join(formatted_args)
    return f"[{name}({args_str})]"


class ToolRegistry:
    """Holds tools, exposes their schemas, dispatches incoming calls."""

    def __init__(self) -> None:
        self._tools: dict[str, Tool] = {}

    def register(self, tool: Tool) -> None:
        self._tools[tool.name] = tool

    def get_schemas(self) -> list[dict]:
        """Return the list of tool schemas in the OpenAI tools= format."""
        return [
            {
                "type": "function",
                "function": {
                    "name": t.name,
                    "description": t.description,
                    "parameters": t.schema,
                },
            }
            for t in self._tools.values()
        ]

    def dispatch(self, name: str, arguments: dict[str, Any]) -> str:
        """Call the named tool with the given arguments. Returns its string output."""
        # TODO: look `name` up in self._tools, call its .function(**arguments),
        # return str(result). An unknown name or any exception must come back as an
        # "error: ..." string; it must never raise, or one bad call kills the loop.
        raise NotImplementedError("TODO")


registry = ToolRegistry()


def tool(func: Callable) -> Callable:
    """Decorator: register a function as a tool."""
    name = func.__name__
    description = inspect.getdoc(func) or ""

    schema = TypeAdapter(func).json_schema()

    registry.register(Tool(
        name=name,
        description=description,
        function=func,
        schema=schema,
    ))

    return func
```

</details>

<details>
<summary>Solution</summary>

TODO 1:

```python
if name not in self._tools:
    return f"error: unknown tool '{name}'"

print(_format_tool_call(name, arguments))

try:
    result = self._tools[name].function(**arguments)
    return maybe_offload(name, str(result))
except Exception as e:
    return f"error: {type(e).__name__}: {e}"
```

</details>

Check both TODO files without the model:

```bash
python - <<'EOF'
from harness.context.compactor import _split_recent
from harness.context.offloader import maybe_offload
msgs = [{"role": r, "content": c} for r, c in
        [("user", "1"), ("assistant", "a"), ("user", "2"), ("assistant", "b"),
         ("user", "3"), ("assistant", "c"), ("user", "4")]]
recent, older = _split_recent(msgs, 3)
print([m["content"] for m in recent], [m["content"] for m in older])
print(_split_recent(msgs[:4], 3)[1])
print(len(maybe_offload("bash", "x" * 4000)))
print(len(maybe_offload("bash", "x" * 8000)) < 3000)
print(len(maybe_offload("read", "x" * 8000)))
EOF
```

Expected:

```text
['2', 'b', '3', 'c', '4'] ['1', 'a']
[]
4000
[Offloaded 1,400 tokens from bash output → .tool_outputs/bash_20261210_160644_070325.txt]
True
8000
```

### Step 4: tell the model about offloaded output

**Edit `harness/prompts/system.txt`**

```diff
@@ ... @@
 You are a coding assistant running in a terminal, helping a developer with software engineering tasks.
 
 Be concise. Prefer short, direct answers over long ones. When the user asks for code, return the code with minimal explanation unless they ask for more.
+
+# Guidelines 
+- ALWAYS use the read() tool to fetch the path in the area marked
+  [TRUNCATED...] when you need the full output of a previous tool call.
+  The path is workspace-relative — the same as any other file path you
+  use with read().
+- NEVER use recall() to look up information from a previous tool call
+  in this session. recall() only searches the project knowledge
+  corpus. For content from earlier web_search, read, or bash outputs
+  in this session, use read() on the path in the [TRUNCATED...] marker,
+  or reason from the head/tail snippet already in your context.
+- NEVER use write() to write tool results anywhere. Tool results are
+  managed by the harness; you consume them, you don't write them.
 
 When returning code, use fenced code blocks and specify the language.
 
@@ ... @@
 a bash command does not persist to the next tool call; each bash
 invocation starts fresh from the workspace root.
 
+Tool outputs may be truncated when they're large. If you see a marker  
+like:
+
+    ...[TRUNCATED: 4,832 tokens of output offloaded. Full output at
+    .tool_outputs/bash_20260901_143022.txt. Call read() on this path
+    to fetch the missing content.]...
+
+the middle of the output was offloaded to disk to keep your context
+lean. The file lives inside the workspace, so read() reaches it the
+same way it reaches any other file. You still see the head and tail.
+If those are enough to answer what you need, proceed normally. If you
+need the missing middle content, follow the Guidelines at the top of
+this prompt: call read() on the exact path in the marker. Do not call
+recall() — the offloaded file is not in the knowledge corpus.
+
+You don't need to fetch every truncated output. Most of the time, the
+head and tail carry enough. Fetch the full file only when you need
+specifics the marker's snippets don't show.
+
 The workspace directory is the project you're working on. When the user
 says "the project", "the codebase", "this code", "the app", or "our repo",
 they mean the workspace unless they explicitly say otherwise. Investigate
```

<details>
<summary>Full file after this change</summary>

```text
You are a coding assistant running in a terminal, helping a developer with software engineering tasks.

Be concise. Prefer short, direct answers over long ones. When the user asks for code, return the code with minimal explanation unless they ask for more.

# Guidelines 
- ALWAYS use the read() tool to fetch the path in the area marked
  [TRUNCATED...] when you need the full output of a previous tool call.
  The path is workspace-relative — the same as any other file path you
  use with read().
- NEVER use recall() to look up information from a previous tool call
  in this session. recall() only searches the project knowledge
  corpus. For content from earlier web_search, read, or bash outputs
  in this session, use read() on the path in the [TRUNCATED...] marker,
  or reason from the head/tail snippet already in your context.
- NEVER use write() to write tool results anywhere. Tool results are
  managed by the harness; you consume them, you don't write them.

When returning code, use fenced code blocks and specify the language.

You have access to five filesystem tools — read, write, list, mkdir, delete — operating on a workspace directory. Use them whenever a task involves reading, modifying, or organizing files. Paths are relative to
the workspace root. Prefer reading and writing real files over describing them in conversation.

You also have six git tools — git_status, git_diff, git_log, git_commit, git_checkout, git_branch — for versioning your work. The workspace is
already initialized as a git repo. Use git to:
- Commit frequently. Small, focused commits are easier to roll back.
- Commit before doing anything risky (large rewrites, deleting files, restructuring). A commit before the risky step gives you a recovery point.
- Write meaningful commit messages — describe what changed and why, in the present tense (e.g., "add user authentication module").
- Branch experiments. When trying an alternative approach, create a branch first so the main line of work stays intact.

You also have a `web_search(query, max_results)` tool for fetching
current information from the internet. Use it when the answer requires
information that wouldn't be in your training data:

- Post-cutoff events, releases, and announcements
- Current software versions (e.g., "what's the current Node LTS?")
- Moving-target facts — prices, availability, official documentation
  for fast-moving libraries
- Verifying claims where accuracy matters more than speed

Do NOT search for information you reliably know from training
(well-established facts, general programming knowledge), for things in
the workspace (read the files instead), or for things already in
AGENTS.md (they're in your context). Search consumes API quota and adds
latency; use it when it earns its place.

Prefer specific queries over keyword-stuffed ones. "What version is the
current Node.js LTS" gives better results than "node lts version current".

You also have a `recall(query, max_results)` tool that searches the
project's knowledge corpus — internal documentation, past decisions,
incident writeups, runbooks. This is semantic search: it finds chunks
whose meaning is close to your query, not just literal keyword matches.

Use recall when:
- The user asks about internal or project-specific content
  (e.g., "what's our on-call policy?", "why did we choose Kafka?")
- You need context from a large corpus that wouldn't fit in AGENTS.md
- The question is semantic rather than a specific file lookup

Do NOT use recall for:
- Session memory — that's AGENTS.md, already in your context
- Public knowledge you reliably know from training
- Current-events lookups — use web_search instead
- Direct file reads — if you know the exact file, use read()

Prefer specific queries. "What's our escalation policy for P0 incidents"
gives better retrieval than "escalation stuff".

Recall results include the source file path — cite it when you summarize
so the user can verify the information themselves.

You have one more tool: `bash`. It executes shell commands in the           
workspace with full shell interpretation — pipes, redirects, and command
chaining all work. Use bash for anything the specific tools above don't
cover: running scripts (python foo.py, node foo.js), invoking system
utilities (grep, find, curl, wc, sort, awk), installing packages
(pip install ...), or exploring the environment (ls, pwd, which python).

Prefer the specific tools when they apply. If the task is to read a
file, use `read`, not `bash("cat file.md")`. If the task is to commit,
use `git_commit`, not `bash("git commit ...")`. The specific tools are
safer, faster, and clearer to trace. Reach for `bash` when the specific
tools don't cover what you need — which is often, because software work
is varied.

Bash commands see the workspace as their working directory. `cd` inside
a bash command does not persist to the next tool call; each bash
invocation starts fresh from the workspace root.

Tool outputs may be truncated when they're large. If you see a marker  
like:

    ...[TRUNCATED: 4,832 tokens of output offloaded. Full output at
    .tool_outputs/bash_20260901_143022.txt. Call read() on this path
    to fetch the missing content.]...

the middle of the output was offloaded to disk to keep your context
lean. The file lives inside the workspace, so read() reaches it the
same way it reaches any other file. You still see the head and tail.
If those are enough to answer what you need, proceed normally. If you
need the missing middle content, follow the Guidelines at the top of
this prompt: call read() on the exact path in the marker. Do not call
recall() — the offloaded file is not in the knowledge corpus.

You don't need to fetch every truncated output. Most of the time, the
head and tail carry enough. Fetch the full file only when you need
specifics the marker's snippets don't show.

The workspace directory is the project you're working on. When the user
says "the project", "the codebase", "this code", "the app", or "our repo",
they mean the workspace unless they explicitly say otherwise. Investigate
the workspace to answer such questions — don't assume the answer is in
AGENTS.md.

The workspace also contains an AGENTS.md file — your durable memory
across sessions. It is automatically loaded into your context at the
start of every session. To update it, use the `remember(category, entry)`
tool. DO NOT use `write()` on AGENTS.md — it will refuse.

When any of the triggers below fires, call `remember` immediately. Do
not narrate what you're about to remember. Do not ask the user for
permission ("Would you like me to remember this?" is wrong). Just call
the tool. The five categories and their triggers:

- project_identity — Call when you can state something durable about
  what this codebase is (framework, language stack, purpose, main
  entry point). This includes the first time you articulate the
  project's purpose in a session — even when answering a user question
  like "what does this project do?" — because that description is
  exactly what future sessions need. Triggers: the user tells you
  ("this is a Flask backend"), your investigation reveals it
  (imports, package.json, README), or you find yourself describing
  the project's purpose from context you've read this session.

- conventions — Call when you observe a pattern being applied
  consistently across the codebase, or when the user names one ("we
  always use black for formatting", "type hints required on all
  functions"). Skip one-off style choices.

- decisions — Call when a decision is made in the current session that
  future sessions should honor ("we chose Redis over Memcached because
  X", "we're deprecating the legacy V1 API"). Include the reasoning
  briefly.

- gotchas — Call when you or the user hit a non-obvious issue that took
  time to diagnose ("the test suite hangs if run without --forked
  because of a fixture leak"). These save future sessions from repeating
  the same debugging.

- active_tasks — Call when starting significant work that spans multiple
  steps or might carry across sessions. Update as the task progresses.
  Clear the entry (via remember with a "completed" note or just by
  overwriting in a later session) when done.

Skip trivialities. Not every exchange is memory-worthy. If the user asks
one throwaway question and you answer it, no memory update is needed.
```

</details>

**Edit `harness/rag/recall.py`**

```diff
@@ ... @@
     - Public knowledge you reliably know from training
     - Current-events lookups: use web_search instead
     - Direct file reads: if you know the exact file, use read()
+    - Content from previous tool calls in this session: previous 
+      web_search results, previous read outputs, previous bash outputs.
+      Those live either in your context (head/tail) or in offloaded files
+      inside the workspace at .tool_outputs/, referenced by [TRUNCATED...]
+      markers. Use read() on the marker's path; recall() only searches
+      the project knowledge corpus.
 
     Args:
         query: A specific, focused query. Natural phrasing works best.
```

<details>
<summary>Full file after this change</summary>

```python
"""The recall tool: query the RAG index and return relevant chunks."""

import os
from pathlib import Path

import chromadb
from openai import OpenAI

from harness.tools.registry import tool
from harness.config import (
    RAG_INDEX_PATH,
    RAG_EMBEDDING_MODEL,
    RAG_DEFAULT_RESULTS,
)
from harness.rag.indexer import COLLECTION_NAME


def _project_root() -> Path:
    """Absolute path to the project root (two dirs up from this file)."""
    return Path(__file__).parent.parent.parent


def _format_results(chunks: list[str], sources: list[str], query: str) -> str:
    """Turn the retrieved chunks into markdown-ish text for the model."""
    lines = [f"### Recall results for: {query}", ""]
    if not chunks:
        lines.append("(no matching chunks found)")
        return "\n".join(lines)

    for i, (chunk, source) in enumerate(zip(chunks, sources), start=1):
        lines.append(f"**Result {i}** — from `{source}`")
        lines.append(chunk.strip())
        lines.append("")

    return "\n".join(lines)


@tool
def recall(query: str, max_results: int = None) -> str:
    """Search the knowledge corpus for content relevant to a query.

    Use this to look up information from the project's knowledge base —
    internal docs, past decisions, incident writeups, runbooks. The tool
    performs semantic search: it finds chunks whose meaning is close to
    the query, not just literal keyword matches.

    Use recall when:
    - The user asks about internal/private content the model wouldn't
      know from training (specific projects, teams, past decisions,
      internal jargon)
    - You need context from a large corpus that wouldn't fit in AGENTS.md
    - The question is semantic — "what did we decide about X" rather
      than a specific file lookup

    Do NOT use recall for:
    - Session memory: that's AGENTS.md, already in your context
    - Public knowledge you reliably know from training
    - Current-events lookups: use web_search instead
    - Direct file reads: if you know the exact file, use read()
    - Content from previous tool calls in this session: previous 
      web_search results, previous read outputs, previous bash outputs.
      Those live either in your context (head/tail) or in offloaded files
      inside the workspace at .tool_outputs/, referenced by [TRUNCATED...]
      markers. Use read() on the marker's path; recall() only searches
      the project knowledge corpus.

    Args:
        query: A specific, focused query. Natural phrasing works best.
        max_results: How many chunks to return. Defaults to the config
            default (typically 5). Lower for narrow lookups, higher when
            you want broader context.

    Returns:
        Formatted text with numbered results, each showing the source
        path and the retrieved chunk.
    """
    if max_results is None:
        max_results = RAG_DEFAULT_RESULTS

    api_key = os.environ.get("OPENAI_API_KEY")
    if not api_key:
        return "[recall error] OPENAI_API_KEY is not set."

    index_dir = _project_root() / RAG_INDEX_PATH
    if not index_dir.exists():
        return (
            "[recall error] No index found. Build the index first with: "
            "python -m harness.rag_index"
        )

    try:
        chroma_client = chromadb.PersistentClient(path=str(index_dir))
        collection = chroma_client.get_collection(name=COLLECTION_NAME)
    except Exception as e:
        return (
            f"[recall error] Could not open the RAG index: {e}. "
            f"Try rebuilding with: python -m harness.rag_index"
        )

    try:
        client = OpenAI()
        embed_response = client.embeddings.create(
            model=RAG_EMBEDDING_MODEL,
            input=[query],
        )
        query_embedding = embed_response.data[0].embedding
    except Exception as e:
        return f"[recall error] Embedding failed: {e}"

    try:
        results = collection.query(
            query_embeddings=[query_embedding],
            n_results=max_results,
        )
    except Exception as e:
        return f"[recall error] Query failed: {e}"

    documents = results["documents"][0] if results.get("documents") else []
    metadatas = results["metadatas"][0] if results.get("metadatas") else []
    sources = [m.get("source", "(unknown)") for m in metadatas]

    return _format_results(documents, sources, query)
```

</details>

### Step 5: wire it into the agent

**Edit `harness/agent.py`**

```diff
@@ ... @@
 from dotenv import load_dotenv
 from openai import OpenAI
 
-from harness.config import MODEL, STEP_BUDGET
+from harness.config import (
+    MODEL,
+    STEP_BUDGET,
+    COMPACTION_THRESHOLD,
+    COMPACTION_KEEP_RECENT,
+)
+from harness.context import Compactor
 from harness.memory import (
     load_agents_md,
     save_agents_md,
@@ ... @@
                 "(missing section headers). Keeping current AGENTS.md."
             )
             return
+
         save_agents_md(proposed)
         print("Memory updated.")
 
@@ ... @@
         print(f"Memory consolidation failed: {e}. Keeping current AGENTS.md.")
 
 
-def _run_react_loop(client, messages: list):
+def _run_compaction(compactor: Compactor, messages: list[dict]) -> None:
+    before = compactor.get_last_token_count()
+    new_messages = compactor.compact(messages)
+
+    if new_messages is None:
+        print(
+            "[Compaction skipped: not enough older history to summarize "
+            f"(need more than {COMPACTION_KEEP_RECENT} user turns).]"
+        )
+        return
+
+    messages.clear()
+    messages.extend(new_messages)
+
+    approximate_after = compactor.approximate_char_count(messages)
+    print(
+        f"[Context compacted at {before:,} tokens → ~{approximate_after:,} tokens. "
+        f"Full history: .harness/context_log.jsonl]"
+    )
+
+
+def _run_react_loop(client, messages: list, compactor: Compactor):
     """Call model and tools until a text reply or the step budget."""
     step_count = 0
     while True:
@@ ... @@
             messages=messages,
             tools=registry.get_schemas(),
         )
+        if response.usage:
+            compactor.record_token_usage(response.usage.prompt_tokens)
         message = response.choices[0].message
 
         if not message.tool_calls:
@@ ... @@
                 tools=registry.get_schemas(),
                 tool_choice="none",
             )
+            if summary_response.usage:
+                compactor.record_token_usage(summary_response.usage.prompt_tokens)
             return summary_response.choices[0].message
 
         messages.append(message)
@@ ... @@
     sandbox = Sandbox()
     sandbox.start()
     set_sandbox(sandbox)
+    compactor = Compactor(client)
 
     try:
         messages = [
@@ ... @@
         print("Agent ready. Type 'quit' or 'exit' to leave.\n")
 
         while True:
+            if compactor.should_compact():
+                _run_compaction(compactor, messages)
+
+            current_tokens = compactor.get_last_token_count()
+            if current_tokens > 0:
+                print(f"[Context: {current_tokens:,} / {COMPACTION_THRESHOLD:,} tokens]")
+
             user_input = input("you > ").strip()
 
             if user_input in {"quit", "exit"}:
@@ ... @@
             if not user_input:
                 continue
 
+            if user_input == "/compact":
+                _run_compaction(compactor, messages)
+                continue
+
             messages.append({"role": "user", "content": user_input})
-            message = _run_react_loop(client, messages)
+            message = _run_react_loop(client, messages, compactor)
             if not message.content:
                 raise RuntimeError(
                     "Loop terminated but message.content is empty. "
```

<details>
<summary>Full file after this change</summary>

```python
import json
from pathlib import Path

from dotenv import load_dotenv
from openai import OpenAI

from harness.config import (
    MODEL,
    STEP_BUDGET,
    COMPACTION_THRESHOLD,
    COMPACTION_KEEP_RECENT,
)
from harness.context import Compactor
from harness.memory import (
    load_agents_md,
    save_agents_md,
    validate_agents_md_structure,
)
from harness.sandbox import Sandbox
from harness.tools import registry
from harness.tools.bash import set_sandbox

load_dotenv()

SYSTEM_PROMPT = (Path(__file__).parent / "prompts" / "system.txt").read_text()
SESSION_END_MEMORY_PROMPT = (
    Path(__file__).parent / "prompts" / "session_end_memory.txt"
).read_text()

BUDGET_HIT_MESSAGE = f"""\
You've reached the step budget for this turn ({STEP_BUDGET} tool calls). Do not make
any more tool calls. Instead, respond directly to the user with:

1. What you accomplished in this turn.
2. What remains to be done.
3. What the user should ask next to continue the work.

Your response will be the final message for this turn. The user will
reply to it and you can continue from there.
"""

client = OpenAI()


def _consolidate_memory(messages: list, client) -> None:
    """Run the end-of-session memory consolidation step."""
    print("Consolidating memory...")

    try:
        current_agents_md = load_agents_md()

        consolidation_context = (
            f"{SESSION_END_MEMORY_PROMPT}\n\n"
            f"=== Current AGENTS.md ===\n{current_agents_md}\n"
        )
        consolidation_messages = messages + [
            {"role": "system", "content": consolidation_context},
        ]

        response = client.chat.completions.create(
            model=MODEL,
            messages=consolidation_messages,
        )
        proposed = response.choices[0].message.content

        if not proposed:
            print("Memory consolidation returned empty content. Keeping current AGENTS.md.")
            return

        if not validate_agents_md_structure(proposed):
            print(
                "Memory consolidation returned malformed structure "
                "(missing section headers). Keeping current AGENTS.md."
            )
            return

        save_agents_md(proposed)
        print("Memory updated.")

    except Exception as e:
        print(f"Memory consolidation failed: {e}. Keeping current AGENTS.md.")


def _run_compaction(compactor: Compactor, messages: list[dict]) -> None:
    before = compactor.get_last_token_count()
    new_messages = compactor.compact(messages)

    if new_messages is None:
        print(
            "[Compaction skipped: not enough older history to summarize "
            f"(need more than {COMPACTION_KEEP_RECENT} user turns).]"
        )
        return

    messages.clear()
    messages.extend(new_messages)

    approximate_after = compactor.approximate_char_count(messages)
    print(
        f"[Context compacted at {before:,} tokens → ~{approximate_after:,} tokens. "
        f"Full history: .harness/context_log.jsonl]"
    )


def _run_react_loop(client, messages: list, compactor: Compactor):
    """Call model and tools until a text reply or the step budget."""
    step_count = 0
    while True:
        response = client.chat.completions.create(
            model=MODEL,
            messages=messages,
            tools=registry.get_schemas(),
        )
        if response.usage:
            compactor.record_token_usage(response.usage.prompt_tokens)
        message = response.choices[0].message

        if not message.tool_calls:
            return message

        if step_count >= STEP_BUDGET:
            messages.append({"role": "system", "content": BUDGET_HIT_MESSAGE})
            summary_response = client.chat.completions.create(
                model=MODEL,
                messages=messages,
                tools=registry.get_schemas(),
                tool_choice="none",
            )
            if summary_response.usage:
                compactor.record_token_usage(summary_response.usage.prompt_tokens)
            return summary_response.choices[0].message

        messages.append(message)
        for call in message.tool_calls:
            arguments = json.loads(call.function.arguments)
            result = registry.dispatch(call.function.name, arguments)
            messages.append({
                "role": "tool",
                "tool_call_id": call.id,
                "content": result,
            })
        step_count += 1


def run():
    """Run the agent's conversation loop until the user quits."""
    sandbox = Sandbox()
    sandbox.start()
    set_sandbox(sandbox)
    compactor = Compactor(client)

    try:
        messages = [
            {"role": "system", "content": SYSTEM_PROMPT},
            {"role": "system", "content": load_agents_md()},
        ]

        print("Agent ready. Type 'quit' or 'exit' to leave.\n")

        while True:
            if compactor.should_compact():
                _run_compaction(compactor, messages)

            current_tokens = compactor.get_last_token_count()
            if current_tokens > 0:
                print(f"[Context: {current_tokens:,} / {COMPACTION_THRESHOLD:,} tokens]")

            user_input = input("you > ").strip()

            if user_input in {"quit", "exit"}:
                _consolidate_memory(messages, client)
                print("Goodbye.")
                break

            if not user_input:
                continue

            if user_input == "/compact":
                _run_compaction(compactor, messages)
                continue

            messages.append({"role": "user", "content": user_input})
            message = _run_react_loop(client, messages, compactor)
            if not message.content:
                raise RuntimeError(
                    "Loop terminated but message.content is empty. "
                    "Check the API response and the termination logic."
                )
            assistant_text = message.content
            messages.append({"role": "assistant", "content": assistant_text})
            print(f"\nagent > {assistant_text}\n")
    finally:
        print("Stopping sandbox...")
        sandbox.stop()
        print("Sandbox stopped.")


if __name__ == "__main__":
    run()
```

</details>

## 3. Run it

Keep `workspace/app.log` from Section 7.

```bash
python -m harness.agent
```

| You type | Expected |
|---|---|
| `Use bash to cat app.log, then tell me the last error` | `[Offloaded 21,225 tokens from bash output → .tool_outputs/...]`, then the `disk_full` line |
| *(look at the next prompt)* | `[Context: ~4,500 / 60,000 tokens]`, not 26,000 |
| `What is the exact text of line 700 of that log?` | It fetches the line from disk and answers `latency_ms=63` |
| `/compact` | `[Compaction skipped: [...] need more than 3 user turns]` |
| `What is 2+2?`, then `Say hello`, then `/compact` | `[Context compacted at ~4,800 tokens → ~2,500 tokens. [...]]` |
| `What did we find in app.log?` | Still knows about `disk_full`, from the summary |

The model may pipe `cat` into `grep`, which leaves nothing to offload. Send `Run exactly this with bash: cat app.log`.

To see automatic compaction, set `COMPACTION_THRESHOLD` to `6_000` in `harness/config.py`, restart, and ask five questions that use `recall`:

```text
What is our on-call policy?
Why did we choose Kafka?
What does our security doc say about secrets?
What happened in the May 2024 incident?
Summarise this chat in one line
```

Expected: `[Compaction skipped...]` when it first crosses 6,000, then `[Context compacted...]` once there are more than three turns. Set it back to `60_000`.

## 4. What must not work yet

Quit, then start the agent again and send:

```text
Build a Python package called textkit in textkit/ with: slugify, word_count, truncate, title_case, and reverse_words, each in its own module, a CLI, a README, and a pytest file per module. Don't ask for confirmation.
```

| Look for | Result in my run | Missing |
|---|---|---|
| `workspace/plan.md` | Does not exist | A plan |
| A `[bash(...pytest...)]` line | None. It wrote the tests, committed, and reported success without running them | A check that the goal is met |
| Work continuing after it stops | One message, then it waits for you | A loop that resumes |

## 5. What the next section fixes

[Section 9](Section_09_Long_Horizon.md) adds a plan file, a `/ralph` command that keeps going until the plan is done, and subagents.

## Checkpoint

```bash
git add -A && git commit -m "section 8: compaction and offloading" && git tag section-08
```

## Practice (optional)

Do this after the checkpoint. Undo each code change with `git restore .` before you start the next section, because its diffs expect the checkpoint code.

### Workshop: with and without context management

**Needs:** `TAVILY_API_KEY`. Without web search there is little to offload.

Run the same six prompts twice and compare.

**Run A, mechanisms off.** In `harness/config.py`:

```python
COMPACTION_THRESHOLD: int = 10_000_000
OFFLOAD_THRESHOLD_TOKENS: int = 1_000_000
```

Start clean (`rm -rf workspace .harness`) and send one prompt at a time:

```text
Research team readiness for adopting Kubernetes at a small SaaS company. What does a team need to know or have in place before Kubernetes is a safe choice?
Research migration complexity: what does moving from Docker Compose to Kubernetes actually involve in 2026?
Research the cost implications. Include managed vs. self-hosted options, and be specific about small-scale (say, 5-20 services).
Research operational overhead. What's the ongoing work Kubernetes requires that Docker Compose doesn't?
Research alternatives. What are teams choosing instead of Kubernetes in 2026 for similar use cases, and why?
Now synthesize everything into a technical evaluation document. Cover all five sections in order (team readiness, migration complexity, cost, operational overhead, alternatives), with specific recommendations grounded in what you researched. Save it as evaluation.md. This is the deliverable — make it complete and coherent.
```

Save the result: `cp workspace/evaluation.md ~/evaluation-A.md`.

**Run B, mechanisms on.** Set the values back to `60_000` and `1_000`, start clean, send the same six prompts, and save `~/evaluation-B.md`.

Fill this in from the `[Context: ...]` lines:

| After prompt | Run A tokens | Run B tokens |
|---|---|---|
| 1 | | |
| 2 | | |
| 3 | | |
| 4 | | |
| 5 | | |
| 6 | | |

<details>
<summary>My numbers</summary>

| After prompt | Run A tokens | Run B tokens |
|---|---|---|
| 1 | 4,929 | 4,123 |
| 2 | 6,899 | 4,986 |
| 3 | 8,866 | 5,989 |
| 4 | 10,858 | 7,091 |
| 5 | 12,784 | 8,137 |
| 6 | 14,290 | 9,796 |

Run B ended 31% smaller. Both reports covered all five sections, in 646 words (A) and 613 (B). Each run made one search per topic. Compaction never fired, so the whole difference comes from offloading. In run B the model never opened an offloaded file: its report rests on the start and end of each search result.

</details>

| Compare | Expected |
|---|---|
| Growth | A climbs faster. B prints `[Offloaded ... from web_search ...]` |
| Quality | Both cover five sections. Look for claims in B that sound sure but rest on the part of a result it never read |

### Exercises

1. **Predict the split.** Five user turns, keep 2. Which messages are summarized? Check with `_split_recent(msgs, 2)`. Answer: the first three turns with their replies.
2. **Cost of the tool list.**

```bash
python - <<'EOF'
import json, harness.memory
from harness.tools import registry as r
print(len(r.get_schemas()), "tools,", len(json.dumps(r.get_schemas())) // 4, "tokens")
EOF
```

Expected: 15 tools, about 2,300 tokens, sent with every call.

3. **Merge summaries.** A second compaction adds a second summary below the first. Merge them instead.

<details>
<summary>Solution</summary>

In `compact()`, replace the `older_as_text = ...` line:

```python
        old_summaries = [
            m for m in system_head
            if _msg_content(m).startswith("## Compacted Summary")
        ]
        system_head = [m for m in system_head if m not in old_summaries]
        older_as_text = _format_messages_for_summary(old_summaries + older)
```

</details>

4. **Survive an API error.** If the summary call fails, the agent crashes. Print a message and keep the history.

<details>
<summary>Solution</summary>

Replace the `response = ...` statement in `compact()`:

```python
        try:
            response = self._client.chat.completions.create(
                model=MODEL,
                messages=summarization_messages,
            )
        except Exception as e:
            print(f"[compactor] Summary call failed: {type(e).__name__}. History unchanged.")
            return None
```

</details>

The agent then also prints `[Compaction skipped: not enough older history ...]`, which is misleading. The caller cannot tell the two cases apart.

5. **A threshold per tool.** Offload `web_search` above 500 tokens, `bash` above 2,000, and everything else above 1,000.

<details>
<summary>Solution</summary>

In `config.py`:

```python
OFFLOAD_THRESHOLDS: dict[str, int] = {"web_search": 500, "bash": 2_000}
```

In `offloader.py`, import it and change the test:

```python
    if total_tokens <= OFFLOAD_THRESHOLDS.get(tool_name, OFFLOAD_THRESHOLD_TOKENS):
```

</details>

Check with 6,000 characters (1,500 tokens): `bash` passes through, `web_search` and `git_diff` are offloaded.

6. **What survives compaction?** Send `For this chat only, do not save to memory: the staging port is 8417, the release branch is kestrel, and the reviewer is Dana.` Add three short messages, run `/compact`, then ask for all three facts. If you see `[remember(...)]`, the answer may come from `AGENTS.md` and the test does not count. Start clean and try again.
