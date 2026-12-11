# Section 9 hands-on: long-horizon execution

**Build, in three parts:** a plan file, the Ralph loop, and subagents. Run each part before you start the next.

## 1. See the gap first

Send the Section 8 agent the `textkit` prompt. It writes everything in one go, makes no plan, and runs no tests.

## 2. Part A: planning

**Edit `harness/config.py`**

```diff
@@ ... @@
 OFFLOAD_THRESHOLD_TOKENS: int = 1_000
 OFFLOAD_HEAD_TOKENS: int = 300
 OFFLOAD_TAIL_TOKENS: int = 300
+
+# -- Planning --
+PLAN_FILENAME: str = "plan.md"
+PLAN_REMINDER_INTERVAL: int = 2
+PLAN_INJECTION_MAX_CHARS: int = 5000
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

# -- Planning --
PLAN_FILENAME: str = "plan.md"
PLAN_REMINDER_INTERVAL: int = 2
PLAN_INJECTION_MAX_CHARS: int = 5000
```

</details>

**Create `harness/planning.py`** (1 TODO)

```python
"""Planning support: a persistent plan.md file that the agent maintains via the dedicated update_plan tool."""

from datetime import datetime, timezone
from pathlib import Path

from harness.config import (
    PLAN_FILENAME,
    PLAN_REMINDER_INTERVAL,
    PLAN_INJECTION_MAX_CHARS,
    WORKSPACE,
)
from harness.tools.registry import tool

VALID_STATUSES = {"todo", "done", "blocked"}

_CHECKBOX = {
    "todo": "[ ]",
    "done": "[x]",
    "blocked": "[ ]",
}


def _plan_path() -> Path:
    """Absolute path to workspace/plan.md."""
    return WORKSPACE / PLAN_FILENAME


def _now_iso() -> str:
    """UTC timestamp in ISO-8601 for log entries."""
    return datetime.now(timezone.utc).strftime("%Y-%m-%dT%H:%M:%SZ")


def _empty_plan(goal: str = "New task") -> str:
    """The initial plan.md content when the file is created for the first time."""
    return (
        f"# Plan: {goal}\n\n"
        f"## Status: in progress\n\n"
        f"## Tasks\n\n"
        f"## Log\n"
        f"- {_now_iso()} — Plan created\n"
    )


def _parse_tasks(plan_text: str) -> list[dict]:
    """Extract the task list from plan.md."""
    tasks = []
    in_tasks_section = False

    for line in plan_text.splitlines():
        stripped = line.strip()

        if stripped.startswith("## Tasks"):
            in_tasks_section = True
            continue
        if stripped.startswith("## ") and in_tasks_section:
            in_tasks_section = False
            continue

        if not in_tasks_section:
            continue

        if stripped.startswith("- [x] "):
            tasks.append({"text": stripped[6:], "status": "done", "notes": None})
        elif stripped.startswith("- [ ] "):
            text = stripped[6:]
            status = "blocked" if text.endswith(" (blocked)") else "todo"
            if status == "blocked":
                text = text[: -len(" (blocked)")]
            tasks.append({"text": text, "status": status, "notes": None})
        elif stripped.startswith("- Notes: ") and tasks:
            tasks[-1]["notes"] = stripped[9:]

    return tasks


def _render_plan(goal: str, tasks: list[dict], log_entries: list[str]) -> str:
    """Render the plan.md file from its components."""
    lines = [f"# Plan: {goal}", "", "## Status: in progress", "", "## Tasks", ""]

    for task in tasks:
        marker = _CHECKBOX[task["status"]]
        suffix = " (blocked)" if task["status"] == "blocked" else ""
        lines.append(f"- {marker} {task['text']}{suffix}")
        if task.get("notes"):
            lines.append(f"  - Notes: {task['notes']}")

    lines.extend(["", "## Log"])
    for entry in log_entries:
        lines.append(f"- {entry}")

    return "\n".join(lines) + "\n"


def _extract_goal(plan_text: str) -> str:
    """Extract the goal from the plan's first heading. Falls back to 'New task'."""
    for line in plan_text.splitlines():
        if line.startswith("# Plan: "):
            return line[len("# Plan: "):].strip()
    return "New task"


def _extract_log(plan_text: str) -> list[str]:
    """Extract log entries from the plan. Falls back to empty list."""
    entries = []
    in_log = False
    for line in plan_text.splitlines():
        if line.strip() == "## Log":
            in_log = True
            continue
        if in_log and line.strip().startswith("- "):
            entries.append(line.strip()[2:])
    return entries


def has_open_items() -> bool:
    """True if plan.md exists and has at least one non-done task."""
    path = _plan_path()
    if not path.exists():
        return False
    tasks = _parse_tasks(path.read_text())
    return any(t["status"] != "done" for t in tasks)


def load_plan_for_injection() -> str | None:
    """Return the plan.md content for session-start injection, or None if no plan."""
    path = _plan_path()
    if not path.exists():
        return None

    content = path.read_text()
    if len(content) > PLAN_INJECTION_MAX_CHARS:
        truncated = content[:PLAN_INJECTION_MAX_CHARS]
        return truncated + f"\n\n[Truncated at {PLAN_INJECTION_MAX_CHARS} chars]"
    return content


def build_reminder_message() -> str:
    """The system message the harness injects when the reminder fires."""
    return (
        "[Planning reminder] You have open items in plan.md. "
        "If you've made progress on any of them, call `update_plan` now "
        "before continuing."
    )


@tool
def update_plan(task: str, status: str, notes: str | None = None) -> str:
    """Update the plan.md file for the current session.

    Creates plan.md if it doesn't exist. Adds the task if it isn't already
    in the plan. Updates status if it is. Optionally attaches notes.

    Use this for EVERY state change on plan.md — creating a new task,
    marking one done, marking one blocked. Do NOT use write() on plan.md
    directly; that call will be refused.

    Args:
        task: The task text. If a matching task already exists in the plan,
            its status is updated. If not, the task is added with the given
            status.
        status: One of "todo", "done", or "blocked".
        notes: Optional notes to attach to the task. Overwrites any previous
            notes on the same task.

    Returns:
        A short confirmation string.
    """
    if status not in VALID_STATUSES:
        return (
            f"error: invalid status {status!r}. "
            f"Valid statuses: {sorted(VALID_STATUSES)}"
        )

    path = _plan_path()

    if path.exists():
        existing_text = path.read_text()
        goal = _extract_goal(existing_text)
        tasks = _parse_tasks(existing_text)
        log_entries = _extract_log(existing_text)
    else:
        goal = task
        tasks = []
        log_entries = [f"{_now_iso()} — Plan created"]

    # TODO: find the task in `tasks` whose "text" equals `task`.
    # Found: set its "status" (and "notes" if given). Not found: append
    # {"text", "status", "notes"}. Either way insert a line at the front of
    # log_entries (start it with _now_iso()) and set `action` to a short summary.
    raise NotImplementedError("TODO")

    path.write_text(_render_plan(goal, tasks, log_entries))

    return f"[update_plan] {action}"
```

<details>
<summary>Solution</summary>

TODO 1:

```python
matching = next((t for t in tasks if t["text"] == task), None)

if matching is not None:
    prev_status = matching["status"]
    matching["status"] = status
    if notes is not None:
        matching["notes"] = notes
    log_entries.insert(0, f"{_now_iso()} — Task {task!r} moved {prev_status} → {status}")
    action = f"updated task {task!r} to {status}"
else:
    tasks.append({"text": task, "status": status, "notes": notes})
    log_entries.insert(0, f"{_now_iso()} — Task {task!r} added as {status}")
    action = f"added task {task!r} as {status}"
```

</details>

**Edit `harness/tools/filesystem.py`**

```diff
@@ ... @@
 
 from pathlib import Path
 from harness.tools.registry import tool
-from harness.config import WORKSPACE
+from harness.config import WORKSPACE, PLAN_FILENAME
 
 
 def _resolve_path(path: str) -> Path:
@@ ... @@
 
     Cannot be used to write AGENTS.md — that file is memory-managed
     via the `remember` tool. Use `remember(category, entry)` instead.
+
+    Cannot be used to write plan.md — that file is plan-managed via
+    the `update_plan` tool. Use `update_plan(task, status)` instead.
     """
     if path == "AGENTS.md" or path.endswith("/AGENTS.md"):
         return (
             "[write] AGENTS.md is memory-managed. Use the `remember` tool "
             "with a category and entry instead of write()."
+        )
+
+    if path == PLAN_FILENAME or path.endswith(f"/{PLAN_FILENAME}"):
+        return (
+            f"[write] {PLAN_FILENAME} is plan-managed. Use the `update_plan` "
+            f"tool with task and status arguments instead of write()."
         )
 
     resolved = _resolve_path(path)
```

<details>
<summary>Full file after this change</summary>

```python
"""Filesystem tools: read, write, list, delete — all bounded to the workspace."""

from pathlib import Path
from harness.tools.registry import tool
from harness.config import WORKSPACE, PLAN_FILENAME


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

    Cannot be used to write plan.md — that file is plan-managed via
    the `update_plan` tool. Use `update_plan(task, status)` instead.
    """
    if path == "AGENTS.md" or path.endswith("/AGENTS.md"):
        return (
            "[write] AGENTS.md is memory-managed. Use the `remember` tool "
            "with a category and entry instead of write()."
        )

    if path == PLAN_FILENAME or path.endswith(f"/{PLAN_FILENAME}"):
        return (
            f"[write] {PLAN_FILENAME} is plan-managed. Use the `update_plan` "
            f"tool with task and status arguments instead of write()."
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

**Edit `harness/tools/__init__.py`**

```diff
@@ ... @@
 from harness.tools import bash  # noqa: F401
 from harness.tools import web_search  # noqa: F401
 from harness.rag import recall  # noqa: F401
+from harness.planning import update_plan  # noqa: F401
```

**Edit `harness/prompts/system.txt`**

```diff
@@ ... @@
   or reason from the head/tail snippet already in your context.
 - NEVER use write() to write tool results anywhere. Tool results are
   managed by the harness; you consume them, you don't write them.
+- ALWAYS call update_plan(task, status) when you complete a step or   
+  subtask on a multi-step task. This is how the harness knows work has
+  progressed. Skipping this call leaves the plan stale and misleading.
+- NEVER use write() on plan.md directly. That call will be refused.
+  Use update_plan(task, status[, notes]) for every plan state change.
+- For any multi-step task, create the initial plan on your first turn
+  of work by calling update_plan for each initial subtask (status="todo"
+  by default). Don't wait to be prompted.
 
 When returning code, use fenced code blocks and specify the language.
 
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
- ALWAYS call update_plan(task, status) when you complete a step or   
  subtask on a multi-step task. This is how the harness knows work has
  progressed. Skipping this call leaves the plan stale and misleading.
- NEVER use write() on plan.md directly. That call will be refused.
  Use update_plan(task, status[, notes]) for every plan state change.
- For any multi-step task, create the initial plan on your first turn
  of work by calling update_plan for each initial subtask (status="todo"
  by default). Don't wait to be prompted.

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

**Edit `harness/agent.py`**

```diff
@@ ... @@
     STEP_BUDGET,
     COMPACTION_THRESHOLD,
     COMPACTION_KEEP_RECENT,
+    PLAN_REMINDER_INTERVAL,
 )
 from harness.context import Compactor
 from harness.memory import (
@@ ... @@
     save_agents_md,
     validate_agents_md_structure,
 )
+from harness.planning import (
+    load_plan_for_injection,
+    has_open_items,
+    build_reminder_message,
+)
 from harness.sandbox import Sandbox
 from harness.tools import registry
 from harness.tools.bash import set_sandbox
@@ ... @@
         f"[Context compacted at {before:,} tokens → ~{approximate_after:,} tokens. "
         f"Full history: .harness/context_log.jsonl]"
     )
+
+
+def _build_initial_messages() -> list[dict]:
+    """Build the messages list for a fresh session."""
+    agents_md = load_agents_md()
+
+    messages = [
+        {"role": "system", "content": SYSTEM_PROMPT},
+        {"role": "system", "content": agents_md},
+    ]
+
+    plan_content = load_plan_for_injection()
+    if plan_content is not None:
+        messages.append({
+            "role": "system",
+            "content": f"## Current plan (from workspace/plan.md)\n\n{plan_content}",
+        })
+        print(f"[Loaded plan.md into context: {len(plan_content):,} chars]")
+
+    return messages
 
 
 def _run_react_loop(client, messages: list, compactor: Compactor):
@@ ... @@
     compactor = Compactor(client)
 
     try:
-        messages = [
-            {"role": "system", "content": SYSTEM_PROMPT},
-            {"role": "system", "content": load_agents_md()},
-        ]
+        messages = _build_initial_messages()
+        turns_since_reminder = 0
 
         print("Agent ready. Type 'quit' or 'exit' to leave.\n")
 
@@ ... @@
                 continue
 
             messages.append({"role": "user", "content": user_input})
+            turns_since_reminder += 1
+            if turns_since_reminder >= PLAN_REMINDER_INTERVAL and has_open_items():
+                messages.append({"role": "system", "content": build_reminder_message()})
+                print(f"[Planning reminder injected — {turns_since_reminder} turns since last]")
+                turns_since_reminder = 0
+
             message = _run_react_loop(client, messages, compactor)
             if not message.content:
                 raise RuntimeError(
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
    PLAN_REMINDER_INTERVAL,
)
from harness.context import Compactor
from harness.memory import (
    load_agents_md,
    save_agents_md,
    validate_agents_md_structure,
)
from harness.planning import (
    load_plan_for_injection,
    has_open_items,
    build_reminder_message,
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


def _build_initial_messages() -> list[dict]:
    """Build the messages list for a fresh session."""
    agents_md = load_agents_md()

    messages = [
        {"role": "system", "content": SYSTEM_PROMPT},
        {"role": "system", "content": agents_md},
    ]

    plan_content = load_plan_for_injection()
    if plan_content is not None:
        messages.append({
            "role": "system",
            "content": f"## Current plan (from workspace/plan.md)\n\n{plan_content}",
        })
        print(f"[Loaded plan.md into context: {len(plan_content):,} chars]")

    return messages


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
        messages = _build_initial_messages()
        turns_since_reminder = 0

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
            turns_since_reminder += 1
            if turns_since_reminder >= PLAN_REMINDER_INTERVAL and has_open_items():
                messages.append({"role": "system", "content": build_reminder_message()})
                print(f"[Planning reminder injected — {turns_since_reminder} turns since last]")
                turns_since_reminder = 0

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

Check:

```bash
mkdir -p workspace && rm -f workspace/plan.md && python - <<'EOF'
from harness.tools import registry as r
print(r.dispatch("write", {"path": "plan.md", "content": "x"}))
print(r.dispatch("update_plan", {"task": "A", "status": "doing"}))
print(r.dispatch("update_plan", {"task": "A", "status": "todo"}))
print(r.dispatch("update_plan", {"task": "A", "status": "done", "notes": "ok"}))
EOF
grep "A" workspace/plan.md | head -2; rm workspace/plan.md
```

Expected:

```text
[write(path="plan.md", content="x")]
[write] plan.md is plan-managed. Use the `update_plan` tool with task and status arguments instead of write().
[update_plan(task="A", status="doing")]
error: invalid status 'doing'. Valid statuses: ['blocked', 'done', 'todo']
[update_plan(task="A", status="todo")]
[update_plan] added task 'A' as todo
[update_plan(task="A", status="done", notes="ok")]
[update_plan] updated task 'A' to done
# Plan: A
- [x] A
```

Run it on a clean workspace (`rm -rf workspace && python -m harness.agent`):

```text
I want to build a Python package called textkit in textkit/ with: slugify, word_count, truncate, title_case, and reverse_words, each in its own module, a CLI, a README, and a pytest file per module. Before writing any code, draw up a detailed plan in plan.md, one task per meaningful piece of work, so I can review it. Don't start executing yet.
```

| Then | Expected |
|---|---|
| Read the output | Many `[update_plan(...)]` lines. My run made 13 tasks |
| `quit`, then start again | `[Loaded plan.md into context: ...]` |
| `go ahead` | It does one step (a few folders in my run), then asks `What's next?` |
| `what is left?` | `[Planning reminder injected — 2 turns since last]`, then the open tasks |

**Must not work yet:** finishing the plan alone. After every chunk it stops and waits for you. Part B fixes that.

```bash
git add -A && git commit -m "section 9a: planning"
```

## 3. Part B: the Ralph loop

**Edit `harness/config.py`**

```diff
@@ ... @@
 PLAN_FILENAME: str = "plan.md"
 PLAN_REMINDER_INTERVAL: int = 2
 PLAN_INJECTION_MAX_CHARS: int = 5000
+
+# -- Ralph loop --
+RALPH_MAX_CONTINUATIONS: int = 10
+RALPH_CONTINUATION_PROMPT: str = "continue"
+RALPH_EVAL_MODEL: str = MODEL
+RALPH_EVAL_PROMPT: str = """You are evaluating whether an agent has completed a user's task.
+
+Original user goal:
+{goal}
+
+Current plan state (from plan.md):
+{plan}
+
+Recent conversation summary:
+{recent_summary}
+
+Has the goal been met? Answer with exactly one of:
+- "DONE: <one-sentence reason>" if the goal is fully satisfied
+- "NOT_DONE: <one-sentence reason>" if meaningful work remains
+
+Be strict — if the agent's work is partial, incomplete, unverified, or if
+there are open plan items that haven't been addressed, answer NOT_DONE."""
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

# -- Planning --
PLAN_FILENAME: str = "plan.md"
PLAN_REMINDER_INTERVAL: int = 2
PLAN_INJECTION_MAX_CHARS: int = 5000

# -- Ralph loop --
RALPH_MAX_CONTINUATIONS: int = 10
RALPH_CONTINUATION_PROMPT: str = "continue"
RALPH_EVAL_MODEL: str = MODEL
RALPH_EVAL_PROMPT: str = """You are evaluating whether an agent has completed a user's task.

Original user goal:
{goal}

Current plan state (from plan.md):
{plan}

Recent conversation summary:
{recent_summary}

Has the goal been met? Answer with exactly one of:
- "DONE: <one-sentence reason>" if the goal is fully satisfied
- "NOT_DONE: <one-sentence reason>" if meaningful work remains

Be strict — if the agent's work is partial, incomplete, unverified, or if
there are open plan items that haven't been addressed, answer NOT_DONE."""
```

</details>

**Create `harness/ralph.py`** (1 TODO)

```python
"""Ralph loop: detect polite agent stops mid-task, evaluate whether the goal is met, force continuation in a fresh context if work remains."""

from harness.config import (
    RALPH_MAX_CONTINUATIONS,
    RALPH_EVAL_MODEL,
    RALPH_EVAL_PROMPT,
)
from harness.planning import has_open_items, load_plan_for_injection


def _summarize_recent(messages: list, max_chars: int = 2000) -> str:
    """Produce a compact summary of the last few turns for Ralph's semantic check."""
    assistant_texts = []
    for msg in reversed(messages):
        role = msg.get("role") if isinstance(msg, dict) else getattr(msg, "role", None)
        content = msg.get("content") if isinstance(msg, dict) else getattr(msg, "content", None)
        if role == "assistant" and content:
            assistant_texts.append(content)
            if len(assistant_texts) >= 3:
                break

    combined = "\n---\n".join(reversed(assistant_texts))
    if len(combined) > max_chars:
        combined = combined[:max_chars] + "\n[truncated]"
    return combined or "(no recent assistant messages)"


def _semantic_check(client, goal: str, messages: list) -> tuple[bool, str]:
    """Ask the model whether the goal has been met."""
    plan = load_plan_for_injection() or "(no plan)"
    recent_summary = _summarize_recent(messages)

    prompt = RALPH_EVAL_PROMPT.format(
        goal=goal,
        plan=plan,
        recent_summary=recent_summary,
    )

    response = client.chat.completions.create(
        model=RALPH_EVAL_MODEL,
        messages=[{"role": "user", "content": prompt}],
    )

    answer = (response.choices[0].message.content or "").strip()

    if answer.startswith("DONE:"):
        return True, answer[len("DONE:"):].strip()
    if answer.startswith("NOT_DONE:"):
        return False, answer[len("NOT_DONE:"):].strip()

    print(f"[Ralph] Unexpected eval response format: {answer[:200]!r}. Treating as DONE.")
    return True, "eval response malformed"


def is_goal_met(client, goal: str, messages: list) -> tuple[bool, str]:
    """Two-stage evaluation: plan-check first, semantic check second."""
    # TODO: two stages, cheap one first. Open items in plan.md: return
    # (False, "plan.md has open items") with no model call. Otherwise return the
    # result of _semantic_check().
    raise NotImplementedError("TODO")


def should_fire(goal: str | None) -> bool:
    """Ralph fires only when explicitly invoked via /ralph AND when a substantive user goal has been captured."""
    return goal is not None


def build_no_plan_refusal() -> str:
    """Message shown when /ralph is invoked but plan.md doesn't exist."""
    return (
        "[Ralph] No plan.md exists — invoke /ralph only after a plan has "
        "been created. Ask the agent to draw up a detailed plan first, "
        "then re-invoke."
    )


def build_no_goal_refusal() -> str:
    """Message shown when /ralph is invoked with no prior substantive input."""
    return (
        "[Ralph] No task in flight — send the agent a real task first, "
        "then invoke /ralph to have it drive the task to completion."
    )


def build_continuation_notice(iteration: int, reason: str) -> str:
    """The user-visible message printed when Ralph forces a continuation."""
    return (
        f"[Ralph continuation #{iteration}] Agent stopped but work remains. "
        f"Reason: {reason}. Restarting session with fresh context and continuing."
    )


def build_cap_hit_notice(max_continuations: int) -> str:
    """The user-visible message printed when Ralph hits the continuation cap."""
    return (
        f"[Ralph] Continuation cap ({max_continuations}) reached. Work still "
        f"appears to remain — please investigate before continuing. The agent "
        f"may be stuck in a loop it can't resolve, or the goal may be "
        f"underspecified. Check plan.md and recent output."
    )
```

<details>
<summary>Solution</summary>

TODO 1:

```python
if has_open_items():
    return False, "plan.md has open items"

return _semantic_check(client, goal, messages)
```

</details>

**Edit `harness/agent.py`** (1 TODO)

```diff
@@ ... @@
     COMPACTION_THRESHOLD,
     COMPACTION_KEEP_RECENT,
     PLAN_REMINDER_INTERVAL,
+    RALPH_MAX_CONTINUATIONS,
+    RALPH_CONTINUATION_PROMPT,
 )
 from harness.context import Compactor
 from harness.memory import (
@@ ... @@
     load_plan_for_injection,
     has_open_items,
     build_reminder_message,
+)
+from harness.ralph import (
+    should_fire as ralph_should_fire,
+    is_goal_met,
+    build_continuation_notice,
+    build_cap_hit_notice,
+    build_no_plan_refusal,
+    build_no_goal_refusal,
 )
 from harness.sandbox import Sandbox
 from harness.tools import registry
@@ ... @@
         step_count += 1
 
 
+def _run_ralph(client, messages, compactor, goal, continuation_prompt):
+    """Run Ralph until the goal is met or the continuation cap is hit."""
+    continuation_count = 0
+    while True:
+        message = _run_react_loop(client, messages, compactor)
+
+        if not message.content:
+            raise RuntimeError(
+                "Loop terminated but message.content is empty. "
+                "This shouldn't happen — check the API response and the "
+                "termination logic."
+            )
+
+        assistant_text = message.content
+        messages.append({"role": "assistant", "content": assistant_text})
+        print(f"\nagent > {assistant_text}\n")
+
+        # TODO: decide whether to continue. Call is_goal_met(client, goal, messages);
+        # if done, print the reason and return. Otherwise add 1 to continuation_count;
+        # past RALPH_MAX_CONTINUATIONS print build_cap_hit_notice() and return.
+        # Otherwise print build_continuation_notice(), empty `messages` in place,
+        # refill it from _build_initial_messages(), append continuation_prompt as a
+        # user message. Those resets are what give Ralph a fresh context.
+        raise NotImplementedError("TODO")
+
+
 def run():
     """Run the agent's conversation loop until the user quits."""
     sandbox = Sandbox()
@@ ... @@
     try:
         messages = _build_initial_messages()
         turns_since_reminder = 0
+        last_substantive_input: str | None = None
 
         print("Agent ready. Type 'quit' or 'exit' to leave.\n")
 
@@ ... @@
                 _run_compaction(compactor, messages)
                 continue
 
+            if user_input == "/ralph" or user_input.startswith("/ralph "):
+                if load_plan_for_injection() is None:
+                    print(build_no_plan_refusal())
+                    continue
+
+                if not ralph_should_fire(last_substantive_input):
+                    print(build_no_goal_refusal())
+                    continue
+
+                if user_input == "/ralph":
+                    continuation_prompt = RALPH_CONTINUATION_PROMPT
+                else:
+                    continuation_prompt = user_input[len("/ralph "):].strip()
+                    if not continuation_prompt:
+                        continuation_prompt = RALPH_CONTINUATION_PROMPT
+
+                _run_ralph(
+                    client,
+                    messages,
+                    compactor,
+                    goal=last_substantive_input,
+                    continuation_prompt=continuation_prompt,
+                )
+                continue
+
+            last_substantive_input = user_input
             messages.append({"role": "user", "content": user_input})
             turns_since_reminder += 1
             if turns_since_reminder >= PLAN_REMINDER_INTERVAL and has_open_items():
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
    PLAN_REMINDER_INTERVAL,
    RALPH_MAX_CONTINUATIONS,
    RALPH_CONTINUATION_PROMPT,
)
from harness.context import Compactor
from harness.memory import (
    load_agents_md,
    save_agents_md,
    validate_agents_md_structure,
)
from harness.planning import (
    load_plan_for_injection,
    has_open_items,
    build_reminder_message,
)
from harness.ralph import (
    should_fire as ralph_should_fire,
    is_goal_met,
    build_continuation_notice,
    build_cap_hit_notice,
    build_no_plan_refusal,
    build_no_goal_refusal,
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


def _build_initial_messages() -> list[dict]:
    """Build the messages list for a fresh session."""
    agents_md = load_agents_md()

    messages = [
        {"role": "system", "content": SYSTEM_PROMPT},
        {"role": "system", "content": agents_md},
    ]

    plan_content = load_plan_for_injection()
    if plan_content is not None:
        messages.append({
            "role": "system",
            "content": f"## Current plan (from workspace/plan.md)\n\n{plan_content}",
        })
        print(f"[Loaded plan.md into context: {len(plan_content):,} chars]")

    return messages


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


def _run_ralph(client, messages, compactor, goal, continuation_prompt):
    """Run Ralph until the goal is met or the continuation cap is hit."""
    continuation_count = 0
    while True:
        message = _run_react_loop(client, messages, compactor)

        if not message.content:
            raise RuntimeError(
                "Loop terminated but message.content is empty. "
                "This shouldn't happen — check the API response and the "
                "termination logic."
            )

        assistant_text = message.content
        messages.append({"role": "assistant", "content": assistant_text})
        print(f"\nagent > {assistant_text}\n")

        # TODO: decide whether to continue. Call is_goal_met(client, goal, messages);
        # if done, print the reason and return. Otherwise add 1 to continuation_count;
        # past RALPH_MAX_CONTINUATIONS print build_cap_hit_notice() and return.
        # Otherwise print build_continuation_notice(), empty `messages` in place,
        # refill it from _build_initial_messages(), append continuation_prompt as a
        # user message. Those resets are what give Ralph a fresh context.
        raise NotImplementedError("TODO")


def run():
    """Run the agent's conversation loop until the user quits."""
    sandbox = Sandbox()
    sandbox.start()
    set_sandbox(sandbox)
    compactor = Compactor(client)

    try:
        messages = _build_initial_messages()
        turns_since_reminder = 0
        last_substantive_input: str | None = None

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

            if user_input == "/ralph" or user_input.startswith("/ralph "):
                if load_plan_for_injection() is None:
                    print(build_no_plan_refusal())
                    continue

                if not ralph_should_fire(last_substantive_input):
                    print(build_no_goal_refusal())
                    continue

                if user_input == "/ralph":
                    continuation_prompt = RALPH_CONTINUATION_PROMPT
                else:
                    continuation_prompt = user_input[len("/ralph "):].strip()
                    if not continuation_prompt:
                        continuation_prompt = RALPH_CONTINUATION_PROMPT

                _run_ralph(
                    client,
                    messages,
                    compactor,
                    goal=last_substantive_input,
                    continuation_prompt=continuation_prompt,
                )
                continue

            last_substantive_input = user_input
            messages.append({"role": "user", "content": user_input})
            turns_since_reminder += 1
            if turns_since_reminder >= PLAN_REMINDER_INTERVAL and has_open_items():
                messages.append({"role": "system", "content": build_reminder_message()})
                print(f"[Planning reminder injected — {turns_since_reminder} turns since last]")
                turns_since_reminder = 0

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

<details>
<summary>Solution</summary>

TODO 1:

```python
is_done, reason = is_goal_met(client, goal, messages)
if is_done:
    print(f"[Ralph] Goal met: {reason}")
    return

continuation_count += 1
if continuation_count > RALPH_MAX_CONTINUATIONS:
    print(build_cap_hit_notice(RALPH_MAX_CONTINUATIONS))
    return

print(build_continuation_notice(continuation_count, reason))

messages.clear()
messages.extend(_build_initial_messages())
messages.append({"role": "user", "content": continuation_prompt})
```

</details>

Run it on a clean workspace:

| You type | Expected |
|---|---|
| `/ralph` | `[Ralph] No plan.md exists [...]` |
| The `textkit` plan prompt from Part A | A plan, then it stops |
| `/ralph now execute the plan, run the tests with python3 -m pytest, do not ask for confirmation between tasks` | Several `[Ralph continuation #N] [...]` lines, then `[Ralph] Goal met: [...]` |

My run took six continuations and about four minutes. Afterwards, run the tests yourself. Do not trust the report:

```bash
docker run --rm -v "$PWD/workspace":/w -w /w agent-harness:0.1 sh -c "pip -q install pytest 2>/dev/null; python -m pytest -q"
```

My run: `5 passed`.

**Expect this oddity:** the text after `/ralph` reaches the model only after the first reset. The first cycle runs without it, so the agent often stops once before it starts working. The answer key behaves the same way.

**Must not work yet:** keeping independent tasks apart. All the work happens in one context.

```bash
git add -A && git commit -m "section 9b: ralph loop"
```

## 4. Part C: subagents

**Edit `harness/config.py`**

```diff
@@ ... @@
 
 Be strict — if the agent's work is partial, incomplete, unverified, or if
 there are open plan items that haven't been addressed, answer NOT_DONE."""
+
+# -- Subagents --
+SUBAGENT_STEP_BUDGET: int = 15
+SUBAGENT_DEFAULT_TOOLS: list[str] = [
+    "read", "write", "list", "mkdir", "delete",
+    "git_status", "git_diff", "git_add", "git_commit", "git_log", "git_checkout",
+    "bash",
+    "web_search",
+    "recall",
+]
+SUBAGENT_LOG_DIR: Path = Path(".harness/subagents").resolve()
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

# -- Planning --
PLAN_FILENAME: str = "plan.md"
PLAN_REMINDER_INTERVAL: int = 2
PLAN_INJECTION_MAX_CHARS: int = 5000

# -- Ralph loop --
RALPH_MAX_CONTINUATIONS: int = 10
RALPH_CONTINUATION_PROMPT: str = "continue"
RALPH_EVAL_MODEL: str = MODEL
RALPH_EVAL_PROMPT: str = """You are evaluating whether an agent has completed a user's task.

Original user goal:
{goal}

Current plan state (from plan.md):
{plan}

Recent conversation summary:
{recent_summary}

Has the goal been met? Answer with exactly one of:
- "DONE: <one-sentence reason>" if the goal is fully satisfied
- "NOT_DONE: <one-sentence reason>" if meaningful work remains

Be strict — if the agent's work is partial, incomplete, unverified, or if
there are open plan items that haven't been addressed, answer NOT_DONE."""

# -- Subagents --
SUBAGENT_STEP_BUDGET: int = 15
SUBAGENT_DEFAULT_TOOLS: list[str] = [
    "read", "write", "list", "mkdir", "delete",
    "git_status", "git_diff", "git_add", "git_commit", "git_log", "git_checkout",
    "bash",
    "web_search",
    "recall",
]
SUBAGENT_LOG_DIR: Path = Path(".harness/subagents").resolve()
```

</details>

**Create `harness/prompts/subagent.txt`**

```text
You are a focused worker agent. You've been delegated one specific task
by an orchestrating parent agent. Your job is to complete the task and
return a concise summary of what you did.

## Your task

The task will be given to you as the first (and only) user message.
Read it carefully, then execute. Do not ask for clarification — if
the task is ambiguous, make a reasonable interpretation and proceed.
The parent agent will handle any correction needed.

## Tool usage

You have a subset of the full toolset — enough for the task at hand.
If you find yourself wishing for a tool you don't have (like
`update_plan` or `spawn_subagent`), that's a signal your task was
scoped too broadly. Complete what you can and report the limitation
in your summary.

Tool output handling:
- Large tool outputs may be offloaded to `.tool_outputs/*.txt` files.
  Use `read()` on the marker path when you need the full content.
- Do NOT use `recall()` to look up information from a previous tool
  call in this session. `recall()` only searches the project knowledge
  corpus.

## Finishing

When your task is complete, produce a concise summary as your final
response. The parent will use your summary as the tool result — so
be specific about what you accomplished, what files you touched, and
any decisions you made that the parent should know about. Keep it
under a paragraph unless the task genuinely needs more.

Do not offer to do more work, ask for the next task, or wait for
confirmation. Complete → summarize → done.
```

**Create `harness/subagents.py`** (1 TODO)

```python
"""Subagent spawning: the parent agent delegates independent subtasks to child agents with isolated context, shared sandbox, and a subset of tools."""

import json
from datetime import datetime, timezone
from pathlib import Path

from dotenv import load_dotenv
from openai import OpenAI

load_dotenv()

from harness.config import (
    MODEL,
    SUBAGENT_STEP_BUDGET,
    SUBAGENT_DEFAULT_TOOLS,
    SUBAGENT_LOG_DIR,
)
from harness.tools import registry
from harness.tools.registry import tool

SUBAGENT_SYSTEM_PROMPT = (
    Path(__file__).parent / "prompts" / "subagent.txt"
).read_text()

SUBAGENT_BUDGET_HIT_MESSAGE = """\
You've reached the step budget for this subagent task ({budget} tool
calls). Do not make any more tool calls. Instead, produce your summary
now: describe what you accomplished, what files you touched, and what
remains incomplete. Your summary will be returned to the parent agent.
"""


def _now_iso() -> str:
    """UTC timestamp in ISO-8601 for log entries and filenames."""
    return datetime.now(timezone.utc).strftime("%Y-%m-%dT%H-%M-%SZ")


def _slugify(text: str, max_len: int = 30) -> str:
    """Turn arbitrary task text into a filesystem-safe slug."""
    safe = "".join(c if c.isalnum() or c.isspace() else " " for c in text)
    safe = "-".join(safe.split())
    return safe[:max_len].lower() or "task"


def _write_execution_log(task: str, messages: list) -> Path:
    """Write the subagent's full messages list to .harness/subagents/{...}.jsonl."""
    SUBAGENT_LOG_DIR.mkdir(parents=True, exist_ok=True)
    filename = f"{_now_iso()}_{_slugify(task)}.jsonl"
    path = SUBAGENT_LOG_DIR / filename

    with path.open("w") as f:
        for msg in messages:
            if isinstance(msg, dict):
                f.write(json.dumps(msg) + "\n")
            else:
                f.write(json.dumps(msg.model_dump()) + "\n")

    return path


def _get_subagent_tool_schemas(tool_names: list[str]) -> list[dict]:
    """Filter the full registry down to only the specified tool names."""
    # TODO: return only the schemas whose ["function"]["name"] is in tool_names.
    # A tool missing from this list is invisible to the subagent.
    raise NotImplementedError("TODO")


def _run_subagent_react_loop(
    client: OpenAI,
    messages: list,
    tool_schemas: list[dict],
    tool_names: set[str],
) -> str:
    """Run the ReAct loop for a subagent. Returns the final summary text."""
    step_count = 0
    while True:
        response = client.chat.completions.create(
            model=MODEL,
            messages=messages,
            tools=tool_schemas,
        )
        message = response.choices[0].message

        if not message.tool_calls:
            summary = message.content or ""
            messages.append({"role": "assistant", "content": summary})
            return summary

        if step_count >= SUBAGENT_STEP_BUDGET:
            messages.append({
                "role": "system",
                "content": SUBAGENT_BUDGET_HIT_MESSAGE.format(
                    budget=SUBAGENT_STEP_BUDGET
                ),
            })
            summary_response = client.chat.completions.create(
                model=MODEL,
                messages=messages,
                tools=tool_schemas,
                tool_choice="none",
            )
            summary = summary_response.choices[0].message.content or ""
            messages.append({"role": "assistant", "content": summary})
            return summary

        messages.append(message)
        for call in message.tool_calls:
            if call.function.name not in tool_names:
                messages.append({
                    "role": "tool",
                    "tool_call_id": call.id,
                    "content": (
                        f"[error] Tool '{call.function.name}' is not "
                        f"available to subagents. Available tools: "
                        f"{sorted(tool_names)}"
                    ),
                })
                continue

            arguments = json.loads(call.function.arguments)
            result = registry.dispatch(call.function.name, arguments)
            messages.append({
                "role": "tool",
                "tool_call_id": call.id,
                "content": result,
            })
        step_count += 1


_client = OpenAI()


@tool
def spawn_subagent(task: str, tools: list[str] | None = None) -> str:
    """Delegate a scoped subtask to a subagent with isolated context.

    The subagent runs in the same sandbox and workspace as the parent
    (so files, git state, and environment are shared) but with its own
    conversation context. The subagent completes the task and returns
    a summary string, which becomes this tool's result.

    Use this for plan tasks that are genuinely independent — no shared
    state with other subtasks, no ordering constraints. For tasks that
    need integrated context (e.g., "given what you learned from the
    previous task, now do X"), execute them yourself instead.

    Args:
        task: A scoped description of what the subagent should do.
            This becomes the subagent's initial user message and its
            entire knowledge of the goal — be specific and complete.
        tools: Optional list of tool names to expose to the subagent.
            Defaults to the standard working subset (filesystem, git,
            bash, web_search, recall). Override when a task needs a
            narrower set — e.g., ["web_search", "recall"] for pure
            research subtasks.

    Returns:
        The subagent's final summary as a plain string.
    """
    tool_names = tools if tools is not None else SUBAGENT_DEFAULT_TOOLS
    tool_schemas = _get_subagent_tool_schemas(tool_names)

    messages = [
        {"role": "system", "content": SUBAGENT_SYSTEM_PROMPT},
        {"role": "user", "content": task},
    ]

    print(f"[Subagent spawning: {_slugify(task, max_len=60)}]")

    try:
        summary = _run_subagent_react_loop(
            _client, messages, tool_schemas, set(tool_names)
        )

        log_path = _write_execution_log(task, messages)

        step_count = sum(
            1 for m in messages
            if (isinstance(m, dict) and m.get("role") == "tool")
               or (not isinstance(m, dict) and getattr(m, "role", None) == "tool")
        )
        print(f"[Subagent completed: {step_count} tool calls, log at {log_path}]")

        return summary

    except Exception as e:
        print(f"[Subagent failed: {e}]")
        return f"[error] Subagent failed with exception: {e}"
```

<details>
<summary>Solution</summary>

TODO 1:

```python
all_schemas = registry.get_schemas()
return [s for s in all_schemas if s["function"]["name"] in tool_names]
```

</details>

**Edit `harness/tools/__init__.py`**

```diff
@@ ... @@
 from harness.tools import web_search  # noqa: F401
 from harness.rag import recall  # noqa: F401
 from harness.planning import update_plan  # noqa: F401
+from harness.subagents import spawn_subagent  # noqa: F401
```

**Edit `harness/prompts/system.txt`**

```diff
@@ ... @@
 - For any multi-step task, create the initial plan on your first turn
   of work by calling update_plan for each initial subtask (status="todo"
   by default). Don't wait to be prompted.
+- For plan tasks that are genuinely independent (no shared state with   
+  other subtasks, no ordering constraints, no cross-task dependencies),
+  spawn a subagent to handle each rather than doing them sequentially
+  in your own context. This keeps your context lean and lets each task
+  run with fresh attention. For tasks that DO have dependencies (e.g.,
+  "given what you learned from the previous task..."), execute them
+  yourself in-context.
 
 When returning code, use fenced code blocks and specify the language.
 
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
- ALWAYS call update_plan(task, status) when you complete a step or   
  subtask on a multi-step task. This is how the harness knows work has
  progressed. Skipping this call leaves the plan stale and misleading.
- NEVER use write() on plan.md directly. That call will be refused.
  Use update_plan(task, status[, notes]) for every plan state change.
- For any multi-step task, create the initial plan on your first turn
  of work by calling update_plan for each initial subtask (status="todo"
  by default). Don't wait to be prompted.
- For plan tasks that are genuinely independent (no shared state with   
  other subtasks, no ordering constraints, no cross-task dependencies),
  spawn a subagent to handle each rather than doing them sequentially
  in your own context. This keeps your context lean and lets each task
  run with fresh attention. For tasks that DO have dependencies (e.g.,
  "given what you learned from the previous task..."), execute them
  yourself in-context.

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

Check that a subagent cannot spawn another subagent, edit the plan, or write memory:

```bash
python - <<'EOF'
import harness.memory
from harness.tools import registry as r
from harness.subagents import _get_subagent_tool_schemas
from harness.config import SUBAGENT_DEFAULT_TOOLS
all_tools = {s["function"]["name"] for s in r.get_schemas()}
sub = {s["function"]["name"] for s in _get_subagent_tool_schemas(SUBAGENT_DEFAULT_TOOLS)}
print(len(all_tools), len(sub))
print(sorted(all_tools - sub))
EOF
```

Expected:

```text
17 13
['git_branch', 'remember', 'spawn_subagent', 'update_plan']
```

`git_branch` is missing because the answer key's default list leaves it out. That list also names a `git_add` tool that does not exist, which does no harm.

Run it on a clean workspace:

```text
I need three technical evaluations, one each for: (1) whether we should adopt Kubernetes, (2) whether we should adopt GraphQL, (3) whether we should adopt event sourcing. These are three independent evaluations — no shared context between them. Draw up a plan first — one task per evaluation — so I can review. Don't start executing yet.
```

```text
/ralph now execute the plan. Each evaluation is independent. Save each as a markdown file. Do not ask for confirmation.
```

| Look for | Expected |
|---|---|
| Output | `[Subagent spawning: ...]` and `[Subagent completed: N tool calls, log at ...]`, three times or more |
| `ls workspace/*.md` | Three evaluation files, plus `plan.md` and `AGENTS.md` |
| `ls .harness/subagents` | One `.jsonl` log for each subagent |
| `[Context: ...]` at the end | Stays near 5,000 tokens, because the parent sees only the summaries |

## 5. What must not work yet

| Try | Result | Missing |
|---|---|---|
| Check the quality of a subagent's work | My GraphQL subagent wrote its evaluation after **one** tool call, the `write` itself. It did no research, and the final report did not say so | Visibility |
| Ask why a run was slow or what it cost | You have only terminal text | Traces |

## 6. What the next section fixes

[Section 10](Section_10_Observability.md) records every model and tool call, so you can see that a subagent skipped its research.

## Checkpoint

```bash
git add -A && git commit -m "section 9: planning, ralph, subagents" && git tag section-09
```

## Practice (optional)

Do this after the checkpoint. Undo each code change with `git restore .` before you start the next section, because its diffs expect the checkpoint code.

### Workshop: an e-commerce API

Start clean (`rm -rf workspace .harness`). Send as one message:

```text
I want to build an e-commerce API. Requirements: (Users) registration, login with JWT auth, get/update own profile, delete own account. (Inventory) admins create/update/delete products; anyone can list and view; each product has name, description, price, stock count. (Orders) authenticated users place orders of products and quantities; check inventory, deduct stock atomically, record the order; users can view their own history. No payment integration. Framework: Flask + SQLAlchemy + Flask-JWT-Extended, SQLite for storage. Structure: separate modules for models, auth, users, products, orders. Tests: pytest covering happy paths plus at least 4 edge cases (unauthenticated access, insufficient stock, non-admin modifying products, ordering a nonexistent product). Docs: requirements.txt with pinned versions, README with setup and usage. Before writing any code, draw up a detailed plan in plan.md — one task per meaningful piece of work — so I can review. Don't start executing yet.
```

Read `workspace/plan.md`. Aim for 8 to 12 tasks, and ask for changes if needed. Then:

```text
/ralph now execute — several tasks are independent of each other
```

When Ralph says `Goal met`, **check before you believe it**:

```bash
find workspace -name "*.py" -not -path "*/.git/*"
docker run --rm -v "$PWD/workspace":/w -w /w agent-harness:0.1 sh -c "pip -q install -r requirements.txt pytest 2>/dev/null; python -m pytest -q"
```

Then run two variations. For each, start clean and use the same plan prompt:

| Variation | Second message |
|---|---|
| No subagents | `/ralph now execute — do all the work yourself in this session, do not spawn subagents` |
| No Ralph | `go ahead`, then `continue` up to ten times. Count your messages |

**Expect this to fail.** I made six runs and none built a working API:

| Run | Ralph said | What was on disk |
|---|---|---|
| Main prompt | `Goal met`, 17 of 17 tasks ticked | **No code at all** |
| Main prompt, again | Stopped at the limit of 10 | No code |
| No subagents | `Goal met`, 12 of 12 tasks ticked | Code for most modules, no tests |
| No Ralph, 11 messages | Not used | Code and tests, but the tests crash on import. It ticked "Deploy application to a cloud platform" |
| Main prompt, `MODEL = "gpt-4.1-mini"` | Stopped at the limit of 10 | Code and tests, but the tests crash on import. It reset finished tasks to `todo` |

The agent ticks its own tasks and Ralph trusts the ticks. No run compacted its context, and none of the `gpt-4o-mini` runs used subagents. More specific wording (`Write every file to disk, then run the tests`) did not fix it: a sixth run, with exercise 1 applied, wrote placeholder files and one test that asserts nothing useful. My runs used the same requirements as a bulleted list.

### Exercises

1. **Make Ralph run the tests.** Goal met should require passing tests, and the agent should be told why it was restarted.

<details>
<summary>Solution</summary>

In `config.py`:

```python
RALPH_VERIFY_COMMAND: str = "python3 -m pip install -q pytest && python3 -m pytest -q"
```

In `ralph.py`, import it from config, add `from harness.tools import registry`, and replace the last line of `is_goal_met`. Every bash failure starts with `[`:

```python
    done, reason = _semantic_check(client, goal, messages)
    if not done:
        return False, reason

    result = registry.dispatch("bash", {"command": RALPH_VERIFY_COMMAND})
    if result.startswith("["):
        return False, f"verification failed: {result[-500:]}"
    return True, reason
```

In `_run_ralph` in `agent.py`, replace the last `messages.append(...)`:

```python
        messages.append({
            "role": "user",
            "content": f"{continuation_prompt}\n\nWhy you were restarted: {reason}",
        })
```

</details>

Check: put a failing `test_x.py` in the workspace and mark every plan task done. `is_goal_met` must return `False` with `verification failed`.

This check runs only after the plan looks finished. In the sixth e-commerce run, the plan never closed, so the check never ran. It stops a false `Goal met`, but it does not make the agent do the work.

2. **Send the `/ralph` text at once.** It reaches the model only after the first reset. Fix that.

<details>
<summary>Solution</summary>

In `run()`, directly before the `_run_ralph(` call:

```python
                messages.append({"role": "user", "content": continuation_prompt})
```

</details>

3. **Close the subagent bypass.** `spawn_subagent(task, tools=["update_plan"])` gives a subagent a tool it must not have.

<details>
<summary>Solution</summary>

In `config.py`:

```python
SUBAGENT_FORBIDDEN_TOOLS: set[str] = {"spawn_subagent", "update_plan", "remember"}
```

In `subagents.py`, import it and replace the `tool_names = ...` line:

```python
    requested = tools if tools is not None else SUBAGENT_DEFAULT_TOOLS
    tool_names = [t for t in requested if t not in SUBAGENT_FORBIDDEN_TOOLS]
```

</details>

4. **Run subagents in parallel.** When every call in one reply is `spawn_subagent`, run up to three at once.

<details>
<summary>Solution</summary>

In `_run_react_loop`, replace the `for call in message.tool_calls:` loop. Import `ThreadPoolExecutor` from `concurrent.futures`:

```python
        calls = message.tool_calls
        all_subagents = all(c.function.name == "spawn_subagent" for c in calls)
        with ThreadPoolExecutor(max_workers=3 if all_subagents else 1) as pool:
            results = list(pool.map(
                lambda c: registry.dispatch(
                    c.function.name, json.loads(c.function.arguments)
                ),
                calls,
            ))
        for call, result in zip(calls, results):
            messages.append({
                "role": "tool",
                "tool_call_id": call.id,
                "content": result,
            })
```

</details>

I tested this with three fake one-second subagents: 1.0 second in total. Real ones share a workspace, so two that edit the same file or commit at the same time will collide. From Section 10 on, use `ContextThreadPoolExecutor` from `langsmith.utils`, or the traces lose their parent.

5. **Plan status.** `## Status` always says `in progress`. Make it say `done` when every task is ticked.

<details>
<summary>Solution</summary>

In `_render_plan`, replace the first `lines = ...`:

```python
    all_done = bool(tasks) and all(t["status"] == "done" for t in tasks)
    status = "done" if all_done else "in progress"
    lines = [f"# Plan: {goal}", "", f"## Status: {status}", "", "## Tasks", ""]
```

</details>

6. **What can the plan parser read?** Under `## Tasks`, put `- [ ] A`, `* [ ] B`, `- [X] C` and `- [x] D`. Predict what `_parse_tasks` returns. Answer: only A and D.
7. **Predict Ralph.** Ten tasks, two done per cycle, each cycle ending in a polite stop. How many continuations? Answer: four, because the first cycle is not a continuation.
