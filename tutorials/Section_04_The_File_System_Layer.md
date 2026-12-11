# Section 4: The File System Layer

Your harness can talk, but it cannot touch anything. In this section you give it hands: a tool system, a fenced-in workspace, git for undo, and a durable memory file that survives restarts. At the end you run a realistic two-session task and see exactly what works and what still breaks.

By the end you will be able to:

- explain why the file system is the first capability a harness needs
- build a tool registry that turns plain Python functions into model-callable tools
- confine file operations to a workspace with a hard (code-enforced) rule
- give the agent git as a safety net and explain why it is a harness primitive, not a prompt suggestion
- implement cross-session memory with `AGENTS.md`, splitting reading (harness) from writing (model)
- run a multi-session task and diagnose which failures come from soft constraints and which from the single-round tool loop

## Contents

1. [Why the file system comes first](#1-why-the-file-system-comes-first)
2. [Step 1: The tool registry](#2-step-1-the-tool-registry)
3. [Step 2: File tools fenced into a workspace](#3-step-2-file-tools-fenced-into-a-workspace)
4. [Step 3: Teaching the loop to call tools](#4-step-3-teaching-the-loop-to-call-tools)
5. [Step 4: Git as a harness primitive](#5-step-4-git-as-a-harness-primitive)
6. [Step 5: Durable memory with AGENTS.md](#6-step-5-durable-memory-with-agentsmd)
7. [Step 6: A task that spans two sessions](#7-step-6-a-task-that-spans-two-sessions)
8. [What still breaks, and why](#8-what-still-breaks-and-why)
9. [Final code state](#9-final-code-state)
10. [Design decisions and trade-offs](#10-design-decisions-and-trade-offs)
11. [Hardening ideas (analysis beyond the reference code)](#11-hardening-ideas-analysis-beyond-the-reference-code)
12. [Exercises](#12-exercises)
13. [Revision cards](#13-revision-cards)

> **Code provenance.** Every code block below is copied verbatim from the reference repository's per-lesson branches. Explanations, tables, labelled analysis and exercises are original teaching material. Where a point is my own analysis rather than something the reference implementation does, it is labelled as such.

---

## 1. Why the file system comes first

You could build a harness with no shell, no sandbox and no web search. You could not build a useful one without files. Everything else depends on them:

- a shell needs somewhere to put its output
- a sandbox is, at heart, a file system with walls
- a long-running agent needs somewhere to write things down
- several agents need a shared place to hand work to each other

### The three jobs of the file system

| Job                             | What it means                                                                                       | Why history alone cannot do it                                                                                                           |
| ------------------------------- | --------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| **Workspace**             | Drafts and results live in files across turns: draft at turn 3, improve at turn 17, ship at turn 30 | Without files, all work lives in the message history and competes for the context budget                                                 |
| **Offloading**            | Move bulky content out of the prompt and leave a pointer                                            | Context is finite, disk is not. A 10,000-line log becomes head, tail and a file reference                                                |
| **Collaboration surface** | A place where sessions and agents meet                                                              | Tomorrow's session reads today's progress; an orchestrator and its subagents share a whiteboard instead of bloating each other's history |

You build the workspace job in this section. Offloading arrives in the context-management section, and the shared-whiteboard idea returns with subagents.

---

## 2. Step 1: The tool registry

Before any file tool exists, you need a way to *offer* tools to a model. A model cannot call a Python function. It can only emit a structured request naming a tool and its arguments, based on a **schema** you supplied. Writing those schemas by hand for every tool is tedious and error-prone, so you build a registry that generates them from the functions themselves.

### What the registry must do

1. **Hold** tools by name.
2. **Describe** them in the format the chat API expects (the `tools=` list).
3. **Dispatch** a call by name, and never crash the loop when a tool fails.

### The code

```python
"""Tool registry: stores tools, generates schemas, dispatches calls."""

from dataclasses import dataclass
from typing import Any, Callable
from pydantic import TypeAdapter
import inspect


@dataclass
class Tool:
    """A registered tool — wraps a Python function with its metadata."""
    name: str
    description: str
    function: Callable
    schema: dict


class ToolRegistry:
    """Holds tools, exposes their schemas, dispatches incoming calls."""

    def __init__(self) -> None:
        # Tools indexed by name for O(1) dispatch lookup.
        self._tools: dict[str, Tool] = {}

    def register(self, tool: Tool) -> None:
        # Last-write-wins if the same name is registered twice.
        self._tools[tool.name] = tool

    def get_schemas(self) -> list[dict]:
        """Return the list of tool schemas in the OpenAI tools= format."""
        # Wrap each tool's schema in OpenAI's required {"type": "function"} envelope.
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
        # Reject unknown tool names — return an error the model can read and recover from.
        if name not in self._tools:
            return f"error: unknown tool '{name}'"

        # Run the tool, catching any exception so a buggy call doesn't crash the loop.
        # The model sees the error string and decides what to do next.
        try:
            result = self._tools[name].function(**arguments)
            return str(result)
        except Exception as e:
            return f"error: {type(e).__name__}: {e}"


# The single global registry the rest of the harness imports.
registry = ToolRegistry()


def tool(func: Callable) -> Callable:
    """
    Decorator: register a function as a tool.

    Reads the function's name, docstring, and type-hinted parameters
    to build the OpenAI tool schema. Adds it to the global registry.
    """
    # Step 1: extract metadata from the function itself.
    name = func.__name__
    description = inspect.getdoc(func) or ""

    # Step 2: build a JSON schema for the function's parameters via pydantic.
    # TypeAdapter introspects the signature and produces an OpenAI-compatible schema.
    schema = TypeAdapter(func).json_schema()

    # Step 3: register the tool in the global registry.
    registry.register(Tool(
        name=name,
        description=description,
        function=func,
        schema=schema,
    ))

    # Step 4: return the function unchanged so it can still be called directly.
    return func
```

### Walkthrough

- **`Tool`** is a record: name, description, the function itself, and a JSON schema.
- **`ToolRegistry.get_schemas()`** wraps each schema in the `{"type": "function", ...}` envelope the API requires.
- **`dispatch()`** has two safety nets. An unknown tool name returns an error string. Any exception inside a tool is caught and returned as text. In both cases the *model* reads the error and decides what to do, so one bad call cannot kill your session.
- **`registry`** is a module-level singleton, so every tool module registers into the same place.
- **`@tool`** is the convenience layer. It reads the function name, its docstring (which becomes the description the model sees) and its type hints (which pydantic's `TypeAdapter` converts into a JSON schema). Then it registers the function and returns it unchanged.

> **Consequence:** the docstring is now part of your prompt. A vague docstring produces a model that misuses the tool. Write tool docstrings as instructions.

---

## 3. Step 2: File tools fenced into a workspace

### The design question

If the agent can read and write files, what stops it reading `/etc/passwd` or overwriting your project? You could add a sentence to the system prompt asking it not to. That is a **soft constraint**: the model may ignore it. Instead you enforce the rule in code, so it holds no matter what the model decides. That is a **hard constraint**.

### The code

```python
"""Filesystem tools: read, write, list, delete — all bounded to the workspace."""

from pathlib import Path
from harness.tools.registry import tool


# The workspace directory. All filesystem tools operate inside this.
# We resolve it once at import to a canonical absolute path.
WORKSPACE = Path("./workspace").resolve()

# Create the workspace directory if it doesn't exist. Idempotent.
WORKSPACE.mkdir(exist_ok=True)


def _resolve_path(path: str) -> Path:
    """
    Resolve `path` against the workspace and confirm it stays inside.

    Raises ValueError if the resolved path escapes WORKSPACE — this is the
    hard constraint that prevents the agent from reading or modifying
    anything outside its sandbox.
    """
    # Step 1: join the user-supplied path against the workspace, then canonicalize.
    # Canonicalization expands `..` segments — without it, `../../../etc/passwd`
    # would slip past the check below.
    target = (WORKSPACE / path).resolve()

    # Step 2: confirm the canonical path is still inside WORKSPACE.
    # If `..` walked the path out of the workspace, this catches it.
    if not target.is_relative_to(WORKSPACE):
        raise ValueError(f"path escapes workspace: {path}")

    return target

@tool
def read(path: str) -> str:
    """Read the contents of a file from the workspace, by path."""
    # Resolve safely, then read the file's text content in one call.
    return _resolve_path(path).read_text()


@tool
def write(path: str, content: str) -> str:
    """Write content to a file in the workspace, creating it if needed.
    Overwrites the file if it already exists. Returns confirmation with byte count."""
    # Step 1: resolve the target path safely.
    target = _resolve_path(path)

    # Step 2: ensure parent directories exist so nested paths like
    # `notes/research/findings.md` work without a prior mkdir call.
    target.parent.mkdir(parents=True, exist_ok=True)

    # Step 3: write the content (overwrites if the file exists).
    target.write_text(content)

    # Step 4: return a structured confirmation the model can verify against.
    return f"wrote {len(content)} bytes to {path}"


@tool
def list(path: str = ".") -> str:
    """List the files and directories at the given path inside the workspace.
    Defaults to the workspace root. Returns one entry per line."""
    # Step 1: resolve the path safely. Defaults to workspace root.
    target = _resolve_path(path)

    # Step 2: refuse if the target isn't a directory — return an error string.
    if not target.is_dir():
        return f"error: not a directory: {path}"

    # Step 3: sort entries for deterministic output; append `/` to directories
    # so the model can distinguish them from files at a glance.
    entries = sorted(target.iterdir())
    return "\n".join(e.name + ("/" if e.is_dir() else "") for e in entries)

@tool
def mkdir(path: str) -> str:
    """Create a directory in the workspace, including any parent directories.
    No error if the directory already exists."""
    # Step 1: resolve the target path safely.
    target = _resolve_path(path)

    # Step 2: create the directory tree. `parents=True` builds the full chain
    # so the agent can create nested paths in one call. `exist_ok=True` makes
    # re-creating an existing directory a no-op rather than an error.
    target.mkdir(parents=True, exist_ok=True)

    return f"created directory {path}"

@tool
def delete(path: str) -> str:
    """Delete a file from the workspace. Will not delete directories."""
    # Step 1: resolve the path safely.
    target = _resolve_path(path)

    # Step 2: refuse directories — recursive delete is too high blast-radius
    # for Chapter 3 (workspace is on the host). The constraint loosens in Chapter 5.
    if target.is_dir():
        return f"error: refusing to delete directory: {path}"

    # Step 3: delete the file and confirm.
    target.unlink()
    return f"deleted {path}"
```

### Walkthrough

- **One workspace, resolved once.** `WORKSPACE` is turned into a canonical absolute path at import time, and the directory is created if missing. Importing the module has this side effect on purpose, so the agent never meets a missing workspace.
- **`_resolve_path` is the fence.** It joins the requested path to the workspace, *canonicalises* it (this collapses `..` segments and follows symlinks), then checks the result is still inside the workspace. Skipping canonicalisation would let `../../etc/passwd` slip through a naive "starts with" check.
- **Every tool goes through the fence.** There is no second path to the disk.
- **Every tool returns a message.** `write` reports the byte count, `mkdir` confirms, `delete` says what it did or why it refused. The model uses these messages to decide its next move.
- **`write` creates parent folders**, so `notes/research/findings.md` works in one call.
- **`delete` refuses directories.** Recursive deletion has too large a blast radius while the workspace sits on your real disk. The code comment says this loosens once code runs in a sandbox.
- **A naming caution.** The tool named `list` shadows Python's built-in `list` inside this module. It works here because the module never needs the built-in, but you would avoid this in code you extend.

### Try the fence yourself

The lab at the bottom of this page lets you type paths and see whether they pass. Pay attention to `/etc/passwd`: an absolute path *replaces* the workspace prefix when joined, so it is caught by the same check.

---

## 4. Step 3: Teaching the loop to call tools

The registry exists and the file tools register themselves when imported. Two more edits connect them to the agent.

### Edit 1: import the tools for their side effects

```python
# Re-export the registry for convenient `from harness.tools import registry`.
from harness.tools.registry import registry

# Import each tool module for its side effects (the @tool decorators run on import).
# Add a new tool category? Add its import here.
from harness.tools import filesystem  # noqa: F401 — imported for side effects

from harness.tools import git  # noqa: F401
```

Importing each tool module runs its `@tool` decorators. When you add a new tool category, add its import here. (The last line, `git`, belongs to the next step.)

### Edit 2: handle tool calls in the loop

```python
        # 4. Call the model with the full conversation so far and the available tools
        response = client.chat.completions.create(
            model=MODEL,
            messages=messages,
            extra_body=EXTRA_BODY,
            tools= registry.get_schemas()
        )

        message = response.choices[0].message                            
        # If the model asked for a tool call, handle it before producing  
        # the user-facing reply. Minimum-viable dispatch: one round only.
        if message.tool_calls:
            # Step 1: record the model's tool-call message in history so the
            # upcoming tool-result messages have something to reference.
            messages.append(message)

            # Step 2: run each requested tool and append its result to history,
            # using the matching tool_call_id so the model can pair them up.
            for call in message.tool_calls:
                arguments = json.loads(call.function.arguments)
                result = registry.dispatch(call.function.name, arguments)
                messages.append({
                    "role": "tool",
                    "tool_call_id": call.id,
                    "content": result,
                })

            # Step 3: re-call the model now that the tool results are in
            # context. This second call produces the model's final text reply.
            response = client.chat.completions.create(
                model=MODEL,
                messages=messages,
                tools=registry.get_schemas(),
            )
            message = response.choices[0].message

        # By here, `message` is the model's final text response for this turn —
        # either from the first call (no tools needed) or the second (after dispatch).
        assistant_text = message.content or "(no text response — used tools only)"
        messages.append({"role": "assistant", "content": assistant_text})

        print(f"\nagent > {assistant_text}\n")
```

### How a tool round works

1. Call the model and pass `tools=registry.get_schemas()`.
2. If the reply contains `tool_calls`, append that assistant message to history. The tool results need something to refer to.
3. For each call, parse the JSON arguments, run `registry.dispatch`, and append a `role: "tool"` message carrying the matching `tool_call_id`.
4. Call the model again so it can write its final reply with the results in view.

```mermaid
sequenceDiagram
    participant U as You
    participant L as Loop
    participant M as Model
    participant R as Registry
    U->>L: "create hello.txt"
    L->>M: history + tool schemas
    M-->>L: tool_call write(path, content)
    L->>R: dispatch("write", args)
    R-->>L: "wrote 11 bytes to hello.txt"
    L->>M: history + tool result
    M-->>L: "Done, I created hello.txt"
    L-->>U: prints reply
```

### The limit you just built in

Look at the code again: after the tool results are appended, the loop calls the model **once** and takes whatever comes back. There is no `while`. The model gets exactly **one round** of tool use per user message. Several tool calls in the same response are fine (the `for` loop runs them all), but it cannot call a tool, read the result, then call another tool. Keep this in mind; it explains most of the failures in Section 8.

### Smoke test

Start the agent and try these in order:

1. `create hello.txt containing four words` then `list the files`
2. `read it back and count the words`
3. `delete it` (the model resolves "it" from history)
4. `read /etc/passwd`

The last one should be refused. That refusal is not the model being polite. It is your first **hard constraint** working: the path check raised, the registry caught the exception, and the model relayed the error text.

---

## 5. Step 4: Git as a harness primitive

### Why git belongs in the harness

Without versioning, every write is permanent and every experiment is risky. An agent in that position becomes cautious, and a cautious agent is slow and produces conservative work. With git the agent can commit a stable state before a risky step, try an alternative on a branch, and roll back when it goes wrong. Versioning enlarges the set of things the agent is willing to attempt.

That is why git is a **primitive** (built into the harness and enforced) and not a **suggestion** (a sentence in the prompt).

### Scope: six tools

| Capability                             | Tools needed                                 |
| -------------------------------------- | -------------------------------------------- |
| Commit (save a checkpoint)             | `git_status`, `git_diff`, `git_commit` |
| Roll back (return to an earlier state) | `git_log`, `git_checkout`                |
| Branch (experiment safely)             | `git_branch`, `git_checkout`             |

**Deliberately left out:** `push`, `pull`, `fetch` (no remotes yet), `merge` (resolving conflicts needs a two-way conversation with a human), and `stash` / `rebase` (also interactive). Add them later if a real need appears.

### Use the git binary, not a library

- It mirrors what a developer types in a terminal, so the harness behaves the way you would.
- It adds no dependency. The project stays at two.
- Models know raw git output well and handle plain strings fine, so there is no need for typed Python objects.

### Setup: the scoped runner and auto-init

```python
"""Git tools: wrap commit/diff/log/checkout/branch operations as harness tools.

All operations run with the workspace as the working directory — pinned by
code, not supplied by the model. The workspace is auto-initialized as a git
repo at import time so the agent never has to remember to `git init`.
"""

import subprocess
from harness.tools.filesystem import WORKSPACE
from harness.tools.registry import tool


# Timeout for every git invocation, in seconds. Git operations should be
# fast on a local repo; if one hangs, kill it rather than freeze the agent.
GIT_TIMEOUT = 10


def _run_git(*args: str) -> str:
    """
    Run a git command in the workspace and return a combined output string.

    The first argument's working directory is hard-coded to WORKSPACE — the
    model cannot influence it. Non-zero exit codes are not raised; the
    output is returned with an exit-code note so the model can read it
    and decide what to do.
    """
    # Step 1: invoke git with argument-list form (no shell, so no injection risk).
    # cwd=WORKSPACE is the operation-scoping hard constraint.
    result = subprocess.run(
        ["git", *args],
        cwd=WORKSPACE,
        capture_output=True,
        text=True,
        timeout=GIT_TIMEOUT,
        check=False,  # Don't raise on non-zero exit; the model handles errors.
    )

    # Step 2: extract the command's output text. Prefer stdout; fall back to
    # stderr only when stdout is empty, because some git commands (like `log`
    # on an empty repo) put useful information on stderr instead.
    output = result.stdout.strip() or result.stderr.strip()

    # Step 3: if git returned non-zero, prepend an exit-code note so the
    # model can recognize and recover from errors without parsing exit codes.
    if result.returncode != 0:
        return f"[git exit {result.returncode}] {output}"

    return output or "(no output)"


# Auto-initialize the workspace as a git repo at import time.
# This is a hard constraint preventing "I forgot to init" failures.
if not (WORKSPACE / ".git").exists():
    _run_git("init")
    # Set a default branch name and a baseline identity so commits work
    # out of the box, even on systems without global git config.
    _run_git("config", "user.name", "agent")
    _run_git("config", "user.email", "agent@harness.local")
    _run_git("symbolic-ref", "HEAD", "refs/heads/main")
```

Why each detail is there:

| Detail                                       | Reason                                                                                                            |
| -------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| `cwd=WORKSPACE`                            | The working directory is pinned in code. The model cannot point git elsewhere.                                    |
| Argument list, no shell                      | No shell means no command-injection through the arguments.                                                        |
| `timeout=GIT_TIMEOUT`                      | Local git is fast. Anything over 10 seconds is probably stuck, so kill it instead of freezing the agent.          |
| `check=False` plus the exit-code note      | A non-zero exit is information ("nothing to commit"), not a crash. The model reads it and recovers.               |
| stdout first, then stderr                    | Some useful messages arrive on stderr.                                                                            |
| Auto `git init`, identity, `main` branch | A hard constraint. The model cannot forget to initialise, and commits work on machines with no global git config. |

> **Nested repository warning.** The agent's workspace gets its own `.git`. If your own project is also a git repository, add the workspace folder to your project's `.gitignore` so the two do not clash. The reference `.gitignore` lists `workspace/`.

### The six tools

```python
@tool
def git_status() -> str:
    """Show the current working-tree status — modified, staged, and untracked files."""
    return _run_git("status", "--short")


@tool
def git_diff(path: str = "") -> str:
    """Show unstaged changes in the workspace. Optionally restrict to a single path."""
    # Step 1: build the argument list. Empty path = diff everything.
    args = ["diff"]
    if path:
        args.append(path)

    # Step 2: run git diff.
    return _run_git(*args)


@tool
def git_log(limit: int = 10) -> str:
    """Show recent commit history. Defaults to the last 10 commits."""
    # `--oneline` keeps the output compact; the model can ask for more detail
    # by reading specific commits later if needed.
    return _run_git("log", f"--max-count={limit}", "--oneline")


@tool
def git_commit(message: str) -> str:
    """Stage all current changes and commit them with the given message.
    Returns the commit hash on success, or an error on failure (e.g., nothing to commit)."""
    # Step 1: stage all current changes — equivalent to `git add -A`.
    stage_result = _run_git("add", "-A")

    # Step 2: commit. Non-zero exit here is common (nothing to commit);
    # _run_git returns the explanation to the model rather than raising.
    return _run_git("commit", "-m", message)


@tool
def git_checkout(ref: str) -> str:
    """Switch to a commit or branch. Used for both rollback (to an earlier commit)
    and branch switching (to a sibling branch)."""
    # The agent typically calls git_log first to find a commit hash to roll back to,
    # or git_branch to find a branch name to switch to.
    return _run_git("checkout", ref)


@tool
def git_branch(name: str = "") -> str:
    """List branches if called with no argument. Create a new branch if a name is given.
    Does NOT switch to the new branch — call git_checkout afterward to switch."""
    # Step 1: no name = list branches (with a star next to the current one).
    if not name:
        return _run_git("branch")

    # Step 2: name given = create a new branch at the current HEAD.
    # The agent must call git_checkout(name) separately to actually switch.
    return _run_git("branch", name)
```

Notes worth remembering:

- `git_branch` **creates** a branch but does **not** switch to it. The docstring says so, because the model must call `git_checkout` next. Docstrings are how you tell the model about a tool's quirks.
- `git_commit` stages everything (`add -A`) and then commits. The result of the staging step is not inspected, only the commit result is returned.
- `git_log` uses `--oneline` to keep output compact.

### Soft constraints on top of the hard ones

Add a git section to the system prompt. It teaches *habits* (commit often, commit before risky steps, write present-tense messages, branch experiments). These are soft constraints. The hard ones, which cannot be skipped, are the pinned working directory and the auto-initialisation.

```python
SYSTEM_PROMPT = """
You are a coding assistant running in a terminal, helping a developer with software engineering tasks.

Be concise. Prefer short, direct answers over long ones. When the user asks for code, return the code with minimal explanation unless they ask for more.

When returning code, use fenced code blocks and specify the language.

You have access to five filesystem tools — read, write, list, mkdir, delete — operating on a workspace directory. Use them whenever a task involves reading, modifying, or organizing files. Paths are relative to
the workspace root. Prefer reading and writing real files over describing them in conversation.

You also have six git tools — git_status, git_diff, git_log, git_commit, git_checkout, git_branch — for versioning your work. The workspace is
already initialized as a git repo. Use git to:
- Commit frequently. Small, focused commits are easier to roll back.
- Commit before doing anything risky (large rewrites, deleting files, restructuring). A commit before the risky step gives you a recovery point.
- Write meaningful commit messages — describe what changed and why, in the present tense (e.g., "add user authentication module").
- Branch experiments. When trying an alternative approach, create a branch first so the main line of work stays intact.
```

### Try the timeline

Use the second lab on this page to practise: commit, create a branch, switch, roll back. Notice that rolling back to a commit puts you in a *detached HEAD* state, so new commits there belong to no branch.

---

## 6. Step 5: Durable memory with AGENTS.md

### What AGENTS.md is

A plain file of standing instructions and project context, widely used by coding agents. It is read at the start of every session so the agent starts informed instead of blank. In Section 3 you saw an agent forget a topic the moment the process ended. This is the first fix.

### The key design split

| Operation                            | Who does it       | Constraint type | Reason                                                                                 |
| ------------------------------------ | ----------------- | --------------- | -------------------------------------------------------------------------------------- |
| **Read** at session start      | **Harness** | Hard            | It must always happen. If you left it to the model, the model could forget to read it. |
| **Write** during or after work | **Model**   | Soft (prompt)   | The model is best placed to judge what is worth remembering.                           |

You normally avoid letting the model manage its own memory. Here you accept it, because deciding what matters is a judgement call that fixed rules handle badly. You will see the cost of that choice in the next step.

### The memory module

```python
"""Cross-session memory: the AGENTS.md pattern.

The harness reads AGENTS.md from the workspace at session start and
injects its contents as a second system message. The agent uses its
existing `write` tool to update the file as it learns.
"""

from harness.tools.filesystem import WORKSPACE


# The single memory file for the workspace.
AGENTS_MD_PATH = WORKSPACE / "AGENTS.md"


# The template written when AGENTS.md doesn't yet exist. The section
# headings and inline hints serve as guidance for the model — both
# when reading (it knows what each section is for) and when writing
# (it knows what kind of content belongs where).
AGENTS_MD_TEMPLATE = """\
# Project Memory

> This file is the agent's durable memory across sessions. The harness
> loads it at the start of every session. Update it whenever you learn
> something worth remembering for future sessions.

## Project context
(What is this project? What does it do? Who is it for?)

## Conventions
(Code style, naming patterns, libraries used, tool preferences.)

## Decisions
(Choices that have been made and the reasoning behind them.)

## Gotchas
(Things to remember about this codebase that might trip up future
sessions — quirks, non-obvious dependencies, common mistakes.)

## Active tasks
(What's currently being worked on. Clear entries when work completes.)
"""


def load_agents_md() -> str:
    """Read AGENTS.md from the workspace, creating it from a template if missing.

    Returns the file's full contents as a string, ready to be used as
    the content of a system message.
    """
    # Step 1: ensure the file exists. If not, write the template — this is
    # the hard constraint that guarantees the agent never sees a missing-memory
    # state. Parallel to git's auto-init in 3.3.
    if not AGENTS_MD_PATH.exists():
        AGENTS_MD_PATH.write_text(AGENTS_MD_TEMPLATE)

    # Step 2: read and return the contents. The harness will wrap this in
    # a system message before sending it to the model.
    return AGENTS_MD_PATH.read_text()
```

How it works:

- The file lives **inside the workspace**, so the existing file tools can edit it. No new write tool is needed.
- The template's section headings and parenthetical hints guide the model both when reading (what each section is for) and when writing (what belongs where).
- `load_agents_md()` creates the file from the template if it is missing. That is another hard constraint: the agent never faces a "no memory file" state.

Export it from the package:

```python
"""Memory subpackage. Re-exports the public memory API so the rest of the
harness can import without knowing the internal module layout.

Future memory modules (retrieval, search, etc.) get added to this file
as re-exports too.
"""

from harness.memory.agents_md import load_agents_md  # noqa: F401
```

### Wire it into the loop

```python
def run():
    """Run the agent's conversation loop until the user quits."""

    # Load AGENTS.md and assemble the initial message list.     
    # The first system message is the harness's prompt; the second is the
    # project's accumulated memory.
    agents_md = load_agents_md()

    # The conversation history. This is the entire memory of the agent.
    # Every turn, we append to it and send the whole thing to the model.
    messages = [
        {"role": "system", "content": SYSTEM_PROMPT},
        {"role": "system", "content": agents_md}
    ]
```

- The harness prompt and the project memory become **two separate system messages**. The model sees them as one concatenated block, but keeping them apart makes them separate layers when you later inspect traces.
- The system prompt also gains a section telling the model where its memory lives and how to edit it (preserve headings, add to the relevant section, replace the hint text).

```python
The workspace contains an `AGENTS.md` file — your durable memory across  
sessions. It is automatically loaded into your context at the start of
every session. Update it (using the `write` tool) when you learn
something worth remembering for future sessions. Good things to write:
- Project context: what this codebase is, what it does, who uses it
- Conventions you've observed: code style, libraries, naming patterns
- Decisions that have been made and the reasoning behind them
- Gotchas: quirks, non-obvious dependencies, things that have tripped
  up earlier sessions
- Active tasks: what's currently being worked on (clear when complete)

When updating AGENTS.md, preserve the existing structure (the section
headings). Add to the relevant section instead of replacing the whole
file. If the section starts with a parenthetical hint like "(What is
this project?)", replace the hint with real content as you fill it in.
"""
```

### What you should see

In the reference run, a first session told the agent about a small `todo` command-line tool that stores tasks in JSON and uses snake_case naming. After a restart, asking "what project are you working on?" returned the right answer without any reminder. The memory worked across sessions.

It was not smooth, though, and the failures are instructive:

1. The agent was asked to "update your memory file" and wrote to a **new file with a made-up name** instead of `AGENTS.md`. The prompt told it where memory lives, and it ignored that. This is the soft-constraint weakness.
2. A request that needed two steps (read the file structure, then write into it) completed only the first, because of the one-round tool limit.
3. Breaking the request into smaller single-purpose messages finally worked.

---

## 7. Step 6: A task that spans two sessions

Now test the whole layer at once. Pick a task that forces the agent to save work, record memory and resume later.

### The task

> Help me write a one-page document about the history of git: its origins, the problem it was created to solve, and why it became dominant. Take research notes as you go in a `notes/` directory and produce the final summary as `git-history.md`.

### Why this task is a good test

| Property                              | What it exercises                                                                          |
| ------------------------------------- | ------------------------------------------------------------------------------------------ |
| Open-ended                            | The agent must decompose the work itself                                                   |
| Natural intermediate artifacts        | Research notes give a real reason to write mid-task                                        |
| Natural pause point                   | After the notes you can quit and resume, which is where `AGENTS.md` earns its place      |
| Needs no code execution or web search | The model's own knowledge is enough, so you are testing the harness, not the model's facts |
| Self-referential                      | The agent commits progress on a task about git itself                                      |

### What to verify

1. **Saves intermediate work**: notes appear as files that survive between turns.
2. **Updates its memory**: `AGENTS.md` records what is done and what remains.
3. **Resumes correctly**: a brand-new session, with nothing but what is on disk, picks up where the first stopped.

### Run it in this order

1. Delete the workspace for a clean start, then launch the agent.
2. Ask for an outline of the areas to cover. Approve it.
3. Ask for research notes on one area, then on the next, one message at a time.
4. Ask it to update `AGENTS.md` with what is done **and** what is still to do.
5. Ask it to commit, then show the log, then quit.
6. Relaunch. Ask: "where did we leave off?" This is the crucial check.
7. Continue with the remaining notes, then ask for `git-history.md` synthesised from the notes.
8. Ask it to clear the active tasks in `AGENTS.md` since the work is done.

### What the reference run showed

- **Session 2 resumed coherently.** The answer came from `AGENTS.md`, which the harness loaded automatically. This is why reading memory must be the harness's job: you do not want it to be the part that fails.
- **The memory write was incomplete the first time.** The agent recorded finished areas but left out the areas still to cover. A follow-up message fixed it. The lesson is that the contents of soft-written memory need checking.
- **Synthesis worked in one go** even though it needed a read followed by a write, so the one-round limit is not always fatal. It depends on how the model chooses to batch its calls.
- **Clearing the active tasks needed a second attempt.** The first message produced no change.

---

## 8. What still breaks, and why

| Symptom                                                   | Real cause                                                        | Fix arrives with                                        |
| --------------------------------------------------------- | ----------------------------------------------------------------- | ------------------------------------------------------- |
| A two-step request does only step one                     | The loop allows one round of tool calls                           | The ReAct loop in the code-execution section            |
| Reply is empty or "(no text response — used tools only)" | The model used its one round on tools and had nothing left to say | The ReAct loop (the placeholder text is only a stopgap) |
| Memory written to the wrong file                          | Soft constraint ignored                                           | Stronger memory design in the memory section            |
| Memory missing the "still to do" part                     | Soft constraint, incomplete judgement                             | The same                                                |

### The stopgap in the loop

The final lines of the loop replace an empty reply with a readable placeholder. It keeps the conversation flowing, but it hides a symptom rather than curing it. Treat it as a flag that the loop needs to become iterative.

### Practical advice while the limit exists

If a turn fails, split the request into small steps, work out which part did not happen, and ask for it separately.

---

## 9. Final code state

```text
agent-harness/
├── .env.example
├── .gitignore               # includes workspace/
├── README.md
├── requirements.txt
├── workspace/               # created at run time; has its own .git and AGENTS.md
└── harness/
    ├── __init__.py
    ├── agent.py             # loop + system prompt + loads AGENTS.md
    ├── memory/
    │   ├── __init__.py      # re-exports load_agents_md
    │   └── agents_md.py     # template + loader
    └── tools/
        ├── __init__.py      # imports tool modules for their side effects
        ├── registry.py      # Tool, ToolRegistry, @tool
        ├── filesystem.py    # read, write, list, mkdir, delete (fenced)
        └── git.py           # six git tools + auto-init
```

The multi-session task needs no code changes. It is a test of what you already built.

---

## 10. Design decisions and trade-offs

| Decision                                           | Why                                                   | Trade-off                                                                                    |
| -------------------------------------------------- | ----------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| Tools described by decorator and docstring         | One source of truth, no hand-written schemas          | Docstrings are now prompts and must be written carefully                                     |
| Catch all tool exceptions and return text          | The loop never crashes and the model can self-correct | Real bugs can look like model mistakes unless you log them                                   |
| Path fence in code, not in the prompt              | Holds even if the model misbehaves                    | Only protects the file tools; nothing yet protects other routes to the disk (see Section 11) |
| `delete` refuses directories                     | Limits blast radius on the real disk                  | Cannot clean up folders until sandboxing arrives                                             |
| Git via the binary                                 | No dependency; matches developer habits               | Relies on git being installed; output parsing is the model's job                             |
| No merge, rebase, stash or remote tools            | They need human judgement or networking               | Agent cannot integrate branches itself                                                       |
| Auto-init git and `AGENTS.md`                    | Removes "the model forgot" failures                   | Creates files in the workspace as an import-time side effect                                 |
| Read memory in the harness, write it via the model | Guaranteed load, flexible judgement                   | Memory quality depends on soft instructions                                                  |
| Two system messages                                | Layers stay separate in later traces                  | Providers concatenate them, so there is no behavioural isolation                             |
| One tool round per message                         | Smallest thing that works                             | Multi-step work fails until the loop becomes iterative                                       |

---

## 11. Hardening ideas (analysis beyond the reference code)

> These points are **my own review** of the reference code, offered as exercises. The reference implementation does not do any of them, and I have not tested them against a live model.

1. **Git hooks as an execution path.** The file tools can write anywhere inside the workspace, and the workspace contains `.git/`. A file written to `.git/hooks/pre-commit` could run when `git_commit` executes. Consider blocking writes under `.git/` in `_resolve_path`, or setting `core.hooksPath` to an empty directory.
2. **Option-like arguments.** `git_checkout(ref)` passes the model's string straight to git. A value that starts with `-` would be read as an option. Rejecting leading dashes or adding `--` where git supports it narrows this.
3. **Second model call settings.** In the loop, the first call passes the backend-specific extra settings but the post-tool call does not. For a backend that needs those settings (for example to disable its reasoning mode), the two calls could behave differently. Check how your provider handles this.
4. **Symlinks.** `resolve()` follows symlinks, which is the safe behaviour for the fence, but only if nothing inside the workspace can create a link that points out. Today no tool creates links. Decide what happens when one does.
5. **Large reads.** `read` returns the whole file. A big file floods the context. This is the exact problem the offloading technique in the context-management section solves.

---

## 12. Exercises

1. **Fence audit.** Write five paths that should be refused and five that should pass, including `..` tricks, an absolute path and a path that resolves back inside. Predict each result, then test in a small script that imports only `_resolve_path`.
2. **Break the registry.** Register a tool whose function raises. Confirm the loop survives and the model sees the error text. Then register two tools with the same name and observe which wins.
3. **Docstring experiment.** Change `git_branch`'s docstring to omit the "does not switch" sentence. Ask the agent to "make a branch and work on it". Describe what changes.
4. **Rollback drill.** Create three commits, roll back to the first, check the file contents, then return to `main`. Explain why the later commits were not lost.
5. **Detached HEAD.** Roll back to an old commit, make a new commit, then switch to `main`. How would the agent recover that work? (Hint: look at `git_log`'s limits and at branches.)
6. **Memory write audit.** Run a session, ask the agent to update memory, then diff `AGENTS.md`. List what was missing. Rewrite the prompt section to fix one gap and re-run.
7. **Move the write to the harness.** Design a hard-constraint version of memory writing (for example, the harness asks the model for a summary at exit and appends it). What do you gain and lose compared with the soft version?
8. **One-round limit.** Craft a request that needs three tool calls in sequence. Show that it fails, then explain what the loop would need in order to succeed. Do not fix it yet.
9. **Pick one hardening idea** from Section 11, implement it in a few lines, and write a test that fails before and passes after.

---

## 13. Revision cards

**Q:** Why is the file system the first capability a harness needs?
**A:** A shell needs a place for output, a sandbox is a file system with walls, long runs need somewhere to write things down, and multiple agents need a shared place.

**Q:** Name the three jobs of the file system layer.
**A:** Workspace, offloading, collaboration surface.

**Q:** What does `@tool` read to build a tool?
**A:** The function name, its docstring (the description) and its type hints (turned into a JSON schema by pydantic).

**Q:** What happens when a tool raises an exception?
**A:** `dispatch` catches it and returns an error string, which the model reads. The loop does not crash.

**Q:** Why canonicalise a path before checking it?
**A:** To collapse `..` and follow symlinks. Otherwise `../../etc/passwd` can slip past a prefix check.

**Q:** Soft versus hard constraint, with an example of each from this section.
**A:** Soft: the prompt asking the model to commit often. Hard: `_resolve_path` refusing paths outside the workspace.

**Q:** Why is git a primitive and not a prompt suggestion?
**A:** Recoverability changes what the agent dares to try. A suggestion can be ignored; a built-in tool and auto-initialised repo cannot.

**Q:** Which git operations were left out, and why?
**A:** Remote operations (no network yet), and merge, stash and rebase (they need human interaction).

**Q:** Why use the git binary instead of a Python git library?
**A:** It matches terminal use, adds no dependency, and models know raw git output well.

**Q:** Name four ways `_run_git` keeps git safe and predictable.
**A:** Pinned working directory, argument list with no shell, a 10-second timeout, and returning non-zero exits as text instead of raising.

**Q:** Does `git_branch(name)` switch to the new branch?
**A:** No. It only creates it; call `git_checkout` afterwards.

**Q:** Who reads `AGENTS.md` and who writes it, and why?
**A:** The harness reads it (it must be guaranteed); the model writes it (it judges what is worth remembering).

**Q:** Why are there two system messages?
**A:** To keep the harness prompt and project memory as separate layers that are easy to tell apart in later traces. The model still sees them as one block.

**Q:** What is the single-round tool limit?
**A:** After one batch of tool calls, the loop makes one more model call and stops, so sequential multi-step tool use fails.

**Q:** What did the two-session task prove?
**A:** Notes persist as files, memory persists in `AGENTS.md`, and a fresh session can resume from disk alone, while also exposing soft-constraint and loop limits.
