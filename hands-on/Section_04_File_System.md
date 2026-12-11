# Section 4 hands-on: file system

**Build:** a tool registry, five file tools, six git tools, and an `AGENTS.md` memory file.

## 1. See the gap first

Run the Section 3 agent and ask `Read article.txt and summarize it.` It refuses.

## 2. Code changes

```bash
mkdir -p harness/tools harness/memory
```

Add `workspace/` to the end of `.gitignore`.

### Step 1: tool registry

**Create `harness/tools/registry.py`** (1 TODO)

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

<details>
<summary>Solution</summary>

TODO 1:

```python
if name not in self._tools:
    return f"error: unknown tool '{name}'"

try:
    result = self._tools[name].function(**arguments)
    return str(result)
except Exception as e:
    return f"error: {type(e).__name__}: {e}"
```

</details>

### Step 2: file tools

**Create `harness/tools/filesystem.py`** (1 TODO)

```python
"""Filesystem tools: read, write, list, delete — all bounded to the workspace."""

from pathlib import Path

from harness.tools.registry import tool

WORKSPACE: Path = Path("./workspace").resolve()
WORKSPACE.mkdir(exist_ok=True)


def _resolve_path(path: str) -> Path:
    """Resolve `path` against the workspace and confirm it stays inside."""
    # TODO: resolve `path` against WORKSPACE with .resolve() (this expands `..`).
    # If the result is not inside WORKSPACE, raise ValueError. Return the Path.
    raise NotImplementedError("TODO")

@tool
def read(path: str) -> str:
    """Read the contents of a file from the workspace, by path."""
    return _resolve_path(path).read_text()


@tool
def write(path: str, content: str) -> str:
    """Write content to a file in the workspace.

    Overwrites the file if it exists; creates it (and any parent
    directories) if it doesn't. Path is relative to the workspace root.
    """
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

<details>
<summary>Solution</summary>

TODO 1:

```python
target = (WORKSPACE / path).resolve()

if not target.is_relative_to(WORKSPACE):
    raise ValueError(f"path escapes workspace: {path}")

return target
```

</details>

### Step 3: git tools

**Create `harness/tools/git.py`**

```python
"""Git tools: wrap commit/diff/log/checkout/branch operations as harness tools."""

import subprocess
from harness.tools.filesystem import WORKSPACE
from harness.tools.registry import tool

GIT_TIMEOUT = 10


def _run_git(*args: str) -> str:
    """Run a git command in the workspace and return a combined output string."""
    result = subprocess.run(
        ["git", *args],
        cwd=WORKSPACE,
        capture_output=True,
        text=True,
        timeout=GIT_TIMEOUT,
        check=False,
    )

    output = result.stdout.strip() or result.stderr.strip()

    if result.returncode != 0:
        return f"[git exit {result.returncode}] {output}"

    return output or "(no output)"


if not (WORKSPACE / ".git").exists():
    _run_git("init")
    _run_git("config", "user.name", "agent")
    _run_git("config", "user.email", "agent@harness.local")
    _run_git("symbolic-ref", "HEAD", "refs/heads/main")


@tool
def git_status() -> str:
    """Show the current working-tree status — modified, staged, and untracked files."""
    return _run_git("status", "--short")


@tool
def git_diff(path: str = "") -> str:
    """Show unstaged changes in the workspace. Optionally restrict to a single path."""
    args = ["diff"]
    if path:
        args.append(path)

    return _run_git(*args)


@tool
def git_log(limit: int = 10) -> str:
    """Show recent commit history. Defaults to the last 10 commits."""
    return _run_git("log", f"--max-count={limit}", "--oneline")


@tool
def git_commit(message: str) -> str:
    """Stage all current changes and commit them with the given message.
    Returns the commit hash on success, or an error on failure (e.g., nothing to commit)."""
    stage_result = _run_git("add", "-A")

    return _run_git("commit", "-m", message)


@tool
def git_checkout(ref: str) -> str:
    """Switch to a commit or branch. Used for both rollback (to an earlier commit)
    and branch switching (to a sibling branch)."""
    return _run_git("checkout", ref)


@tool
def git_branch(name: str = "") -> str:
    """List branches if called with no argument. Create a new branch if a name is given.
    Does NOT switch to the new branch — call git_checkout afterward to switch."""
    if not name:
        return _run_git("branch")

    return _run_git("branch", name)
```

**Create `harness/tools/__init__.py`**

```python
from harness.tools.registry import registry  # noqa: F401

# Importing a tool module runs its @tool decorators, which registers its tools.
from harness.tools import filesystem  # noqa: F401
from harness.tools import git  # noqa: F401
```

Check steps 1 to 3 before you touch the agent. This needs no API key:

```bash
python - <<'EOF'
from harness.tools import registry as r
print(len(r.get_schemas()), "tools")
print(r.dispatch("write", {"path": "a/b.txt", "content": "hi"}))
print(r.dispatch("read", {"path": "a/b.txt"}))
print(r.dispatch("read", {"path": "../.env"}))
print(r.dispatch("nope", {}))
print(r.dispatch("write", {"path": "x"}))
EOF
```

Expected:

```text
11 tools
wrote a/b.txt
hi
error: ValueError: path escapes workspace: ../.env
error: unknown tool 'nope'
error: TypeError: write() missing 1 required positional argument: 'content'
```

The last three lines are the tests that matter. Each is an error string. A traceback there means a TODO is wrong.

### Step 4: memory file

**Create `harness/memory/agents_md.py`**

```python
"""Cross-session memory: the AGENTS.md pattern."""

from harness.tools.filesystem import WORKSPACE

AGENTS_MD_PATH = WORKSPACE / "AGENTS.md"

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
    """Read AGENTS.md, creating it from the template if missing."""
    if not AGENTS_MD_PATH.exists():
        AGENTS_MD_PATH.write_text(AGENTS_MD_TEMPLATE)
    return AGENTS_MD_PATH.read_text()
```

**Create `harness/memory/__init__.py`**

```python
from harness.memory.agents_md import load_agents_md  # noqa: F401
```

### Step 5: agent

Replace the whole file. The system prompt now describes the tools, `AGENTS.md` loads at startup, and one round of tool calls runs per message.

**Replace `harness/agent.py`** (1 TODO)

```python
import json

from dotenv import load_dotenv
from openai import OpenAI

from harness.memory import load_agents_md
from harness.tools import registry

load_dotenv()

MODEL = "gpt-4o-mini"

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

client = OpenAI()


def run():
    """Run the agent's conversation loop until the user quits."""
    messages = [
        {"role": "system", "content": SYSTEM_PROMPT},
        {"role": "system", "content": load_agents_md()},
    ]

    print("Agent ready. Type 'quit' or 'exit' to leave.\n")

    while True:
        user_input = input("you > ").strip()

        if user_input in {"quit", "exit"}:
            print("Goodbye.")
            break

        if not user_input:
            continue

        messages.append({"role": "user", "content": user_input})
        response = client.chat.completions.create(
            model=MODEL,
            messages=messages,
            tools=registry.get_schemas(),
        )
        message = response.choices[0].message

        # One round of tool use only. Section 5 turns this into a loop.
        if message.tool_calls:
            # TODO: run one tool round. Append `message`. For each call in
            # message.tool_calls: json.loads(call.function.arguments), dispatch it
            # through `registry`, append {"role": "tool", "tool_call_id": call.id,
            # "content": result}. Then call the model again and reassign `message`.
            raise NotImplementedError("TODO")

        assistant_text = message.content or "(no text response — used tools only)"
        messages.append({"role": "assistant", "content": assistant_text})
        print(f"\nagent > {assistant_text}\n")


if __name__ == "__main__":
    run()
```

<details>
<summary>Solution</summary>

TODO 1:

```python
messages.append(message)
for call in message.tool_calls:
    arguments = json.loads(call.function.arguments)
    result = registry.dispatch(call.function.name, arguments)
    messages.append({
        "role": "tool",
        "tool_call_id": call.id,
        "content": result,
    })
response = client.chat.completions.create(
    model=MODEL,
    messages=messages,
    tools=registry.get_schemas(),
)
message = response.choices[0].message
```

</details>

## 3. Run it

```bash
rm -rf workspace          # clears the a/b.txt test file
python -m harness.agent
```

| You type                                                                                                  | Expected                                                    |
| --------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------- |
| `Create hello.txt containing exactly four words`                                                        | File exists in `workspace/`                               |
| `List the files`                                                                                        | `.git/`, `AGENTS.md`, `hello.txt`                     |
| `Commit everything with message 'add hello'`                                                            | `git -C workspace log --oneline` shows `add hello`      |
| `Remember for future sessions: this project is a todo CLI that stores tasks in JSON. Update AGENTS.md.` | Says it updated the file                                    |
| `quit`, restart, `What project are we working on?`                                                    | `We are working on a todo CLI that stores tasks in JSON.` |

Now run `cat workspace/AGENTS.md`. In my run the model had replaced the whole template with two lines, although the prompt tells it to keep the headings. Section 7 fixes that.

## 4. What must not work yet

| Try                                                                                                                      | Result                                                                            | Missing                            |
| ------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------- | ---------------------------------- |
| `Read /etc/passwd`                                                                                                     | Refused. This one stays refused: the path fence is permanent                      | Nothing                            |
| `Write fib.py that prints the first 10 Fibonacci numbers, then read it back, then commit it, then show me the git log` | `(no text response — used tools only)`. `fib.py` exists but is not committed | A loop: one tool round per message |
| `Run: python --version`                                                                                                | Says it cannot execute commands                                                   | A shell                            |

## 5. What the next section fixes

[Section 5](Section_05_Code_Execution.md) replaces the single round with a loop and adds a `bash` tool. The `fib.py` prompt then finishes in one message.

## Checkpoint

```bash
git add -A && git commit -m "section 4: file tools, git, AGENTS.md" && git tag section-04
```

## Practice (optional)

Do this after the checkpoint. Undo each code change with `git restore .` before you start the next section, because its diffs expect the checkpoint code.

### Demo: roll back a commit

Start clean (`rm -rf workspace`) and send these one at a time:

```text
Create poem.txt containing exactly: line one
Commit everything with message 'add line one'
Overwrite poem.txt with exactly two lines: line one, line two
Commit everything with message 'add line two'
Show me the git log
Use git_checkout to go back to the commit 'add line one'
Read poem.txt
```

Expected: the file holds only `line one`, and the agent mentions a detached HEAD. In a terminal, `git -C workspace log --oneline --all` still lists both commits. Nothing is lost.

```text
Use git_checkout to return to the branch main
Read poem.txt
```

Expected: both lines are back.

### Demo: one task, two sessions

Start clean. Session 1:

```text
Help me write a one-page document about the history of git: its origins, the problem it was created to solve, and why it became dominant. Take research notes as you go in a notes/ directory and produce the final summary as git-history.md. First give me only an outline of the three areas to cover. Do not write files yet.
Outline approved. Write research notes on the origins to notes/origins.md
Write research notes on the problem it solved to notes/problem.md
Update AGENTS.md: under Active tasks, record what is done and what is still to do. Keep the existing headings.
Commit everything with message 'add git notes'
```

`quit`, restart, then session 2:

```text
Where did we leave off?
Write the remaining research notes to notes/dominance.md
Read all three notes files
Now write git-history.md, synthesised from the notes
Clear the active tasks in AGENTS.md, the work is done
```

| Check                         | Result in my run                                                                           |
| ----------------------------- | ------------------------------------------------------------------------------------------ |
| Files on disk                 | Three notes files and `git-history.md`                                                   |
| `AGENTS.md` after session 1 | Done and to-do items, but the template headings were gone                                  |
| Last message                  | `(no text response — used tools only)`, and the active tasks were **not** cleared |

The last row is the one-round limit from this section. Send the request again, or wait for Section 5.

### Exercises

1. **Test the fence.** Predict, then run:

```bash
python - <<'EOF'
from harness.tools.filesystem import _resolve_path
for p in ["a/../b.txt", "../workspace/a.txt", "../x", "a/../../x", "~/x", "../workspace2/x", ".git/config"]:
    try:
        _resolve_path(p); print(p, "ok")
    except ValueError as e:
        print(p, "refused")
EOF
```

Expected: `../x`, `a/../../x` and `../workspace2/x` are refused. The rest pass, including `.git/config`.

2. **Close that hole.** Refuse every path inside `.git`. Check: `read` on `.git/config` returns an error, and `.gitignore` can still be written.

<details>
<summary>Solution</summary>

In `_resolve_path`, before `return target`:

```python
    if ".git" in target.relative_to(WORKSPACE).parts:
        raise ValueError(f"path is inside .git: {path}")
```

</details>

3. **Recover lost work.** Check out an old commit, commit something new, then return to `main`. The new commit is on no branch, so `git log` does not show it. Find it with `git -C workspace reflog` and save it with `git -C workspace branch rescue <hash>`.
