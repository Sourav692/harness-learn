# Section 6 hands-on: sandbox

**Build:** a Docker container that runs every bash command. Settings and the system prompt move to their own files.

**Needs:** Docker Desktop running (`docker info`).

> At startup the sandbox deletes every container whose name contains `agent-harness-`. Run one agent at a time.

## 1. See the gap first

In the Section 5 agent: `Use bash to print the first 2 lines of ../.env.example`. It prints a file outside the workspace.

## 2. Code changes

```bash
mkdir -p harness/sandbox harness/prompts
echo "docker>=7.0" >> requirements.txt
pip install -r requirements.txt
```

### Step 1: move settings to a config file

**Create `harness/config.py`**

```python
"""Runtime configuration: knobs you change without editing behaviour code."""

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
```

**Edit `harness/tools/git.py`**

```diff
@@ ... @@
 import subprocess
 from harness.tools.filesystem import WORKSPACE
 from harness.tools.registry import tool
-
-GIT_TIMEOUT = 10
+from harness.config import GIT_TIMEOUT
 
 
 def _run_git(*args: str) -> str:
```

<details>
<summary>Full file after this change</summary>

```python
"""Git tools: wrap commit/diff/log/checkout/branch operations as harness tools."""

import subprocess
from harness.tools.filesystem import WORKSPACE
from harness.tools.registry import tool
from harness.config import GIT_TIMEOUT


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

</details>

### Step 2: move the system prompt to a text file

**Create `harness/prompts/system.txt`**

```text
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
```

### Step 3: build the image

**Create `harness/sandbox/Dockerfile`**

```dockerfile
FROM python:3.11-slim-bookworm

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && apt-get install -y --no-install-recommends \
    git \
    curl \
    wget \
    jq \
    unzip \
    zip \
    less \
    tree \
    ripgrep \
    fd-find \
    sqlite3 \
    openssl \
    build-essential \
 && rm -rf /var/lib/apt/lists/*

RUN ln -s /usr/bin/fdfind /usr/local/bin/fd

RUN curl -fsSL https://deb.nodesource.com/setup_20.x | bash - \
 && apt-get install -y --no-install-recommends nodejs \
 && rm -rf /var/lib/apt/lists/*

WORKDIR /workspace
```

```bash
docker build -f harness/sandbox/Dockerfile -t agent-harness:0.1 .
```

The first build takes a few minutes. `docker images agent-harness` then lists about 1 GB.

### Step 4: sandbox class

**Create `harness/sandbox/docker_sandbox.py`** (1 TODO)

```python
"""Sandbox: a Docker container wrapper managing its lifecycle for the harness."""

import uuid
import docker
from docker.errors import DockerException, NotFound

from harness.tools.filesystem import WORKSPACE
from harness.config import (
    SANDBOX_IMAGE,
    SANDBOX_WORKSPACE_PATH,
    SANDBOX_STARTUP_TIMEOUT,
    SANDBOX_CONTAINER_PREFIX,
    BASH_TIMEOUT,
)


class Sandbox:
    """Owns a Docker container for the agent's session."""

    def __init__(self) -> None:
        self._client = docker.from_env()

        self._container_name = f"{SANDBOX_CONTAINER_PREFIX}{uuid.uuid4().hex[:8]}"

        self._container = None

    def start(self) -> None:
        """Clean up any orphan containers, then create and start a fresh one."""
        self._cleanup_orphans()

        self._container = self._client.containers.run(
            image=SANDBOX_IMAGE,
            name=self._container_name,
            command="sleep infinity",
            detach=True,
            tty=True,
            working_dir=SANDBOX_WORKSPACE_PATH,
            volumes={
                str(WORKSPACE): {
                    "bind": SANDBOX_WORKSPACE_PATH,
                    "mode": "rw",
                },
            },
        )

        self._wait_for_running()

    def execute(self, command: str) -> tuple[int, str, str]:
        """Execute a shell command inside the running container."""
        if self._container is None:
            raise RuntimeError("Sandbox.execute() called before start()")

        # TODO: run `command` in the container and return (exit_code, stdout, stderr).
        # Wrap it as: timeout {BASH_TIMEOUT} bash -c {_shell_quote(command)} so the
        # container kills a hung process. Use self._container.exec_run(..., demux=True,
        # workdir=SANDBOX_WORKSPACE_PATH). result.output is a (stdout, stderr) bytes
        # pair and either half can be None. Decode with errors="replace".
        raise NotImplementedError("TODO")

    def stop(self) -> None:
        """Stop and remove the container."""
        if self._container is None:
            return

        try:
            self._container.stop(timeout=5)
        except DockerException:
            pass

        try:
            self._container.remove(force=True)
        except NotFound:
            pass

        self._container = None

    def _cleanup_orphans(self) -> None:
        """Remove any leftover containers from prior crashed sessions."""
        orphans = self._client.containers.list(
            all=True,
            filters={"name": SANDBOX_CONTAINER_PREFIX},
        )

        for orphan in orphans:
            try:
                orphan.remove(force=True)
            except DockerException:
                pass

    def _wait_for_running(self) -> None:
        """Block until the container's state is 'running', up to the timeout."""
        import time
        deadline = time.time() + SANDBOX_STARTUP_TIMEOUT

        while time.time() < deadline:
            self._container.reload()
            if self._container.status == "running":
                return
            time.sleep(0.1)

        raise RuntimeError(
            f"Container {self._container_name} did not reach 'running' state "
            f"within {SANDBOX_STARTUP_TIMEOUT}s (current: {self._container.status})"
        )

    def __enter__(self) -> "Sandbox":
        self.start()
        return self

    def __exit__(self, exc_type, exc_val, exc_tb) -> None:
        self.stop()


def _shell_quote(s: str) -> str:
    """Quote a string for safe interpolation into a shell command."""
    return "'" + s.replace("'", "'\\''") + "'"
```

<details>
<summary>Solution</summary>

TODO 1:

```python
wrapped = f'timeout {BASH_TIMEOUT} bash -c {_shell_quote(command)}'

result = self._container.exec_run(
    wrapped,
    demux=True,
    workdir=SANDBOX_WORKSPACE_PATH,
)

exit_code = result.exit_code
stdout_bytes, stderr_bytes = result.output
stdout = (stdout_bytes or b"").decode("utf-8", errors="replace")
stderr = (stderr_bytes or b"").decode("utf-8", errors="replace")

return exit_code, stdout, stderr
```

</details>

**Create `harness/sandbox/__init__.py`**

```python
"""Sandbox subpackage. Re-exports the public API."""

from harness.sandbox.docker_sandbox import Sandbox
```

### Step 5: point bash at the sandbox

**Edit `harness/tools/bash.py`**

```diff
@@ ... @@
 """Bash tool: the meta-tool that gives the agent access to the shell."""
 
-import subprocess
+from harness.tools.registry import tool
+from harness.config import BASH_TIMEOUT, ALLOW_LIST, DENY_LIST
+from harness.sandbox import Sandbox
 
-from harness.tools.filesystem import WORKSPACE
-from harness.tools.registry import tool
+_sandbox: Sandbox | None = None
 
-BASH_TIMEOUT = 60
-
-# Empty allow-list = anything not denied may run. Deny always wins.
-ALLOW_LIST: set[str] = {
-    "python", "python3", "pip", "pip3",
-    "ls", "cat", "wc", "grep", "find", "head", "tail",
-    "which", "echo", "pwd",
-    "git",
-}
-DENY_LIST: set[str] = {"rm", "sudo", "dd", "mkfs", "mv"}
+def set_sandbox(sb: Sandbox) -> None:
+    """Called by agent.py at startup to wire the sandbox into this module."""
+    global _sandbox
+    _sandbox = sb
 
 _CHAIN_SEPARATORS = ("&&", "||", ";", "|")
 
@@ ... @@
     Commands are subject to the allow-list and deny-list policy defined at the top of this module. If the policy refuses a command, an error
     is returned instead of executing it.
     """
+
     policy_error = _check_policy(command)
     if policy_error:
         return policy_error
 
-    try:
-        result = subprocess.run(
-            command,
-            shell=True,
-            cwd=WORKSPACE,
-            capture_output=True,
-            text=True,
-            timeout=BASH_TIMEOUT,
-            check=False,
-        )
-    except subprocess.TimeoutExpired:
+    if _sandbox is None:
         return (
-            f"[bash timeout after {BASH_TIMEOUT}s] Command was killed. "
-            f"If this was expected to take longer, consider running it "
-            f"in pieces or breaking the work up."
+            "[bash error] Sandbox not initialized. This is a harness bug; "
+            "agent.py should have called set_sandbox() at startup."
         )
 
-    output = _combine_output(result.stdout, result.stderr) or "(no output)"
+    exit_code, stdout, stderr = _sandbox.execute(command)
 
-    if result.returncode != 0:
-        return f"[bash exit {result.returncode}] {output}"
+    output = _combine_output(stdout, stderr) or "(no output)"
+
+    if exit_code != 0:
+        return f"[bash exit {exit_code}] {output}"
+
     return output
```

<details>
<summary>Full file after this change</summary>

```python
"""Bash tool: the meta-tool that gives the agent access to the shell."""

from harness.tools.registry import tool
from harness.config import BASH_TIMEOUT, ALLOW_LIST, DENY_LIST
from harness.sandbox import Sandbox

_sandbox: Sandbox | None = None

def set_sandbox(sb: Sandbox) -> None:
    """Called by agent.py at startup to wire the sandbox into this module."""
    global _sandbox
    _sandbox = sb

_CHAIN_SEPARATORS = ("&&", "||", ";", "|")

def _first_token(segment: str) -> str:
    """Return the first whitespace-separated token of a command segment."""
    segment = segment.strip()
    if not segment:
        return ""
    return segment.split()[0]


def _segments(command: str) -> list[str]:
    """Split a shell command on chain separators into its segments."""
    segments = [command]
    for sep in _CHAIN_SEPARATORS:
        segments = [
            piece
            for seg in segments
            for piece in seg.split(sep)
        ]
    return segments

def _check_policy(command: str) -> str | None:
    """Check the command against the allow-list and deny-list."""
    tokens = [_first_token(s) for s in _segments(command)]
    tokens = [t for t in tokens if t]

    if DENY_LIST:
        for token in tokens:
            if token in DENY_LIST:
                return (
                    f"[policy] '{token}' is on the deny-list — refusing to run."
                )

    if ALLOW_LIST:
        for token in tokens:
            if token not in ALLOW_LIST:
                return (
                    f"[policy] '{token}' is not on the allow-list — "
                    f"refusing to run. Allow-list currently permits: "
                    f"{', '.join(sorted(ALLOW_LIST))}."
                )

    return None


def _combine_output(stdout: str, stderr: str) -> str:
    """Combine stdout and stderr into a single string for the model."""
    stdout = stdout.strip()
    stderr = stderr.strip()

    if stdout and stderr:
        return f"{stdout}\n--- stderr ---\n{stderr}"
    return stdout or stderr


@tool
def bash(command: str) -> str:
    """Execute a bash command in the workspace and return its combined output.

    The command runs with the workspace as the working directory. Full shell
    interpretation is applied — pipes, redirects, variable expansion, and
    command chaining all work as they would at a real terminal.

    Use bash for anything the filesystem or git tools don't cover: running
    scripts, invoking system utilities (grep, find, curl, wc, sort),
    installing packages (pip install ...), or executing code the agent has
    written to a file (python script.py, node script.js).

    Returns stdout followed by stderr (when non-empty). Exit codes other
    than 0 are surfaced with a [bash exit N] prefix so the model can
    recognize failures and recover.

    Commands are subject to the allow-list and deny-list policy defined at the top of this module. If the policy refuses a command, an error
    is returned instead of executing it.
    """

    policy_error = _check_policy(command)
    if policy_error:
        return policy_error

    if _sandbox is None:
        return (
            "[bash error] Sandbox not initialized. This is a harness bug; "
            "agent.py should have called set_sandbox() at startup."
        )

    exit_code, stdout, stderr = _sandbox.execute(command)

    output = _combine_output(stdout, stderr) or "(no output)"

    if exit_code != 0:
        return f"[bash exit {exit_code}] {output}"

    return output
```

</details>

Check the container without the model:

```bash
python - <<'EOF'
import harness.tools              # import this first, or you hit a circular import
from harness.sandbox import Sandbox
with Sandbox() as s:
    print(s.execute("python3 --version"))
    print(s.execute("node -v"))
    print(s.execute("cat ../.env"))
EOF
```

Expected:

```text
(0, 'Python 3.11.18\n', '')
(0, 'v20.20.2\n', '')
(1, '', 'cat: ../.env: No such file or directory\n')
```

Exit code 1 on the last line is the point: your `.env` does not exist in there.

### Step 6: start and stop it in the agent

Replace the whole file.

**Replace `harness/agent.py`** (2 TODOs)

```python
import json
from pathlib import Path

from dotenv import load_dotenv
from openai import OpenAI

from harness.config import MODEL, STEP_BUDGET
from harness.memory import load_agents_md
from harness.sandbox import Sandbox
from harness.tools import registry
from harness.tools.bash import set_sandbox

load_dotenv()

SYSTEM_PROMPT = (Path(__file__).parent / "prompts" / "system.txt").read_text()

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


def _run_react_loop(client, messages: list):
    """Call model and tools until a text reply or the step budget."""
    step_count = 0
    while True:
        response = client.chat.completions.create(
            model=MODEL,
            messages=messages,
            tools=registry.get_schemas(),
        )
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
    # TODO: create a Sandbox, start it, hand it to the bash tool with set_sandbox().
    raise NotImplementedError("TODO")

    try:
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
            message = _run_react_loop(client, messages)
            if not message.content:
                raise RuntimeError(
                    "Loop terminated but message.content is empty. "
                    "Check the API response and the termination logic."
                )
            assistant_text = message.content
            messages.append({"role": "assistant", "content": assistant_text})
            print(f"\nagent > {assistant_text}\n")
    finally:
        # TODO: stop the sandbox. `finally` covers quit, Ctrl+C and crashes.
        raise NotImplementedError("TODO")


if __name__ == "__main__":
    run()
```

<details>
<summary>Solution</summary>

TODO 1:

```python
sandbox = Sandbox()
sandbox.start()
set_sandbox(sandbox)
```

TODO 2:

```python
print("Stopping sandbox...")
sandbox.stop()
print("Sandbox stopped.")
```

</details>

## 3. Run it

```bash
rm -rf workspace && python -m harness.agent
```

| You type | Expected |
|---|---|
| `Use bash to print the first 2 lines of ../.env.example` | File does not exist |
| `Use bash to run: python3 --version` | Python 3.11, the container's version |
| `Use bash to run: which node` | `/usr/bin/node` |
| `Use bash to pip install requests, then write check.py that prints requests.__version__ and run it` | Prints a version |

While it runs, `docker ps --filter name=agent-harness-` in a second terminal shows one container. After `quit` it shows none, and `python -c "import requests"` on your Mac still fails if you never installed it.

Restart the agent and ask `Use bash to run: pip show requests. Is it installed?` Expected: not installed. Each session gets a new container.

## 4. What must not work yet

| Try | Result | Missing |
|---|---|---|
| Stop Docker Desktop, start the agent | Crashes at startup | Nothing: it fails loudly by design |
| `What is our on-call escalation policy for P0 incidents?` | Says it does not have that information | Search over private documents |
| `Who won the 2026 FIFA World Cup?` | Cannot know from training. It may try `curl` | Web search |
| `We always use black for formatting in this project.`, then `cat workspace/AGENTS.md` | Saved, but the template headings are gone | Structured memory |
| File tools inside the container | They still run on your Mac, behind the path fence | Nothing: only bash is sandboxed |

The workspace is mounted read-write, so the container can still damage files in it.

## 5. What the next section fixes

[Section 7](Section_07_Knowledge.md) adds `web_search`, `recall` over private documents, and a `remember` tool that cannot wipe the file.

## Checkpoint

```bash
git add -A && git commit -m "section 6: docker sandbox" && git tag section-06
```

## Practice (optional)

Do this after the checkpoint. Undo each code change with `git restore .` before you start the next section, because its diffs expect the checkpoint code.

### Demo: scrape Hacker News

Start clean and send:

```text
Scrape the top 20 stories from the Hacker News front page (news.ycombinator.com). For each story capture the title, URL, points and number of comments. Save the results as HN_top20.json in the workspace. If you need any Python libraries, install them.
```

Then check the result:

```bash
python -c "
import json; d = json.load(open('workspace/HN_top20.json')); print(len(d))
for s in d[:5]: print(s['points'], s['comments'], s['title'][:50])"
```

Expected: `20`, then five stories. Nothing is printed while it works. Mine took 25 seconds.

**Now compare the comment counts with the real site.** In my run they were wrong: a story with 1,559 points showed 3 comments. The scraper had read the story's age ("3 hours ago"). The agent reported success and did not notice. Ask it to fix the bug:

```text
The comment counts are wrong. Inspect the HTML of one story's second row, fix the scraper, run it, and show me three stories with their counts.
```

I did not run that follow-up.

### Exercises

1. **One container per command fails.**

```bash
docker run --rm agent-harness:0.1 pip install -q requests
docker run --rm agent-harness:0.1 python -c "import requests"
```

Expected: the second command fails with `ModuleNotFoundError`. The first container was thrown away. Now use one container that stays up:

```bash
docker run -d --name pctest agent-harness:0.1 sleep infinity
docker exec pctest pip install -q requests
docker exec pctest python -c "import requests; print('ok')"
docker rm -f pctest
```

Expected: `ok`. `Sandbox` works this way.

2. **Orphan cleanup.** Start the agent. In a second terminal run `pkill -9 -f harness.agent`, then `docker ps`: the container is still there. Start the agent again: the old container is gone, removed by `_cleanup_orphans`.
3. **Forget the wiring.** Comment out `set_sandbox(sandbox)` and ask the agent to run `ls`. Expected: `[bash error] Sandbox not initialized. [...]`. The agent keeps running.
4. **What reaches your Mac?** Ask the agent to run `echo x > /tmp/from-agent.txt`, then look for the file on your Mac. Expected: not there. Only `/workspace` is shared.
5. **Clearer timeout.** A command that runs too long returns a bare `[bash exit 124]`. Replace it with a message that tells the model what to do.

<details>
<summary>Solution</summary>

In `bash()`, before `if exit_code != 0:`

```python
    if exit_code == 124:
        return (
            f"[bash timeout after {BASH_TIMEOUT}s] Command was killed. "
            "Split the work into shorter commands."
        )
```

</details>

6. **No network.** Add `network_mode="none",` to `containers.run(...)` and run the scraper prompt again. Expected: `Could not resolve host`. `pip install` fails too.
