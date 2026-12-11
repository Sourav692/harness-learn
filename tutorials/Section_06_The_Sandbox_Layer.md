# Section 6: The Sandbox Layer

Your agent can run any shell command, and right now it runs them on your own machine. That was fine while you were the only user. In this section you move command execution into a disposable Docker container, so the agent can install packages, write scripts and fetch web pages without touching your real environment. You also clean up the project's configuration and build a custom container image with the runtimes a general coding agent needs.

By the end you will be able to:
- explain, with concrete examples, why running agent commands on the host does not scale beyond one developer
- state the four properties a good agent environment needs
- move constants into a config module and the system prompt into a text file, and decide what should stay in code
- build a `Sandbox` class that owns a container's lifecycle (start, execute, stop, orphan cleanup)
- justify session-scoped containers, a bind-mounted workspace and prefix-based orphan cleanup
- write a Dockerfile for an agent environment and explain each decision in it
- run a real web-scraping task inside the sandbox, and list what the sandbox does and does not protect

## Contents
1. [Why local execution does not scale](#1-why-local-execution-does-not-scale)
2. [Step 1: Extract configuration and the system prompt](#2-step-1-extract-configuration-and-the-system-prompt)
3. [Step 2: Design the sandbox](#3-step-2-design-the-sandbox)
4. [Step 3: Build the Sandbox class](#4-step-3-build-the-sandbox-class)
5. [Step 4: Run bash inside the container](#5-step-4-run-bash-inside-the-container)
6. [Step 5: A custom image with a Dockerfile](#6-step-5-a-custom-image-with-a-dockerfile)
7. [Step 6: A web-scraping task](#7-step-6-a-web-scraping-task)
8. [What the sandbox does and does not protect](#8-what-the-sandbox-does-and-does-not-protect)
9. [Final code state](#9-final-code-state)
10. [Design decisions and trade-offs](#10-design-decisions-and-trade-offs)
11. [Hardening ideas (analysis beyond the reference code)](#11-hardening-ideas-analysis-beyond-the-reference-code)
12. [Exercises](#12-exercises)
13. [Revision cards](#13-revision-cards)

> **Code provenance.** Every code block is copied verbatim from the reference repository's per-lesson branches. Explanations, tables and exercises are original. Points marked "my analysis" come from reading code and public documentation, not from running Docker.

---

## 1. Why local execution does not scale

Running the agent's commands directly on your computer is a sensible way to learn. You wrote the harness, you know what you asked for, and you accept the consequences. The moment you hand the harness to teammates, customers or open-source users, three problems appear that no amount of prompt tuning or extra tools can fix.

### Problem 1: Pollution of the host
- **Packages stay.** When the agent runs `pip install pandas`, pandas lands in the real Python environment (global or virtual). Every package installed for one task is still there for the next.
- **Files linger.** A downloaded file stays in the workspace. It might hold sensitive data, and it silently eats storage.
- **Full permissions.** The shell runs with *your* permissions. Anything you can do, the agent's bash tool can do. A change made outside the workspace persists, and you probably have no log or audit trail to explain it later.
- **Unknown end state.** A week later you discover a package is installed system-wide and cannot say when or why.
- **Fear of experimenting.** If every task might leave a mess, you try fewer tasks.

### Problem 2: Concurrency and scale
A team of 30 engineers means 30 sessions. A public product means thousands.
- Agents sharing one machine collide on files, fight over one Python environment and tangle each other's git repositories.
- Separate folders do not help much. They still share one operating system, one `PATH` and one set of processes, so one agent's mistake can disturb another.
- You cannot reset a shared host between sessions short of reinstalling the machine.
- You cannot template it: your laptop has one Python, one Node and a pile of packages, while the next user's laptop has different versions of everything.

### Problem 3: Replicability
No two machines are the same: installed dependencies, file layout, network policy, permissions. The same agent behaves differently on each. You cannot ship a product whose behaviour depends on whose laptop it runs on.

### The common cause: the environment
All three problems come from the *environment*. The fix is to give every agent its own, with four properties:

| Property | Problem it solves |
|---|---|
| **Starts from a known state** | Pollution. Every session begins identical: same files, packages, utilities. |
| **Disposable** | Reset. When the session ends you throw it away. |
| **Replicable from a definition** | Templating. A written recipe defines the standard environment. |
| **Spawnable many times** | Concurrency. You can run several at once. |

A container gives you all four.

---

## 2. Step 1: Extract configuration and the system prompt

Before building the sandbox, tidy up. Runtime constants are currently scattered across three modules: `agent.py` (model, step budget, system prompt), `bash.py` (timeout, allow-list, deny-list) and `git.py` (timeout). They are all the same kind of thing: **knobs someone deploying the harness wants to adjust without editing behaviour code.** The sandbox will add more of them.

### Two extractions

**1. The system prompt moves into a text file** (`harness/prompts/system.txt`). It is content, not code. As plain text it needs no escaping or interpolation, and it has grown long enough to deserve its own file. Because it is loaded with a path rather than imported, the folder needs no `__init__.py`.

**2. The constants move into `harness/config.py`.** A Python module was chosen over JSON, YAML or TOML to avoid parsing overhead. (Other tools choose JSON settings files; both are reasonable.)

```python
"""Runtime configuration for the harness.

All values here are *configuration* — knobs someone using the harness
would adjust without changing behavior code. Deep behavioral constants
(e.g., BUDGET_HIT_MESSAGE, AGENTS_MD_TEMPLATE) stay in their behavior
modules, because they're part of what the harness *is*, not values it
happens to use.

"""

# -- Model configuration --
# The chat completion model the harness calls. Any OpenAI-compatible
# model ID works (e.g., "gpt-4o-mini", "kimi-k2.6").
MODEL: str = "gpt-4o-mini"


# -- ReAct loop bounds --
# Maximum number of tool-call rounds per user turn. When hit, the harness
# forces the model to summarize what it did and hand control back to the
# user. See Lesson 4.4 for the loop's design and behavior.
STEP_BUDGET: int = 25


# -- Tool timeouts (seconds) --
# Per-command execution timeouts. Longer for bash (covers real work like
# installs) than for git (should always be fast on a local repo).
BASH_TIMEOUT: int = 60
GIT_TIMEOUT: int = 10


# -- Bash command policy --
# Allow-list of permitted commands (matched against the first token of
# each chain segment). Empty = permissive.
ALLOW_LIST: set[str] = set()

# Deny-list of forbidden commands. Empty = no denials.
# Precedence: deny wins on conflict. See Lesson 4.5.
DENY_LIST: set[str] = set()
```

### What stays in code
Not every constant belongs in config. Values that define *what the harness is*, as opposed to values it merely *uses*, stay with the behaviour they belong to:

| Stays in code | Why |
|---|---|
| `BUDGET_HIT_MESSAGE` | It is a system message that shapes behaviour |
| `WORKSPACE` | Tied to how the file tools enforce their fence |
| `_CHAIN_SEPARATORS` | Part of how the policy parser works |
| `AGENTS_MD_TEMPLATE` | Defines the memory file's shape |

Decide case by case as the harness grows.

### Load the prompt from its file

```python
SYSTEM_PROMPT = (Path(__file__).parent / "prompts" / "system.txt").read_text()
```

### Verify you broke nothing
Run two quick checks, then start the agent and ask for the commit history:

```bash
python -c "from harness import config; print(config.MODEL, config.STEP_BUDGET, config.BASH_TIMEOUT)"
python -c "from pathlib import Path; p = Path('harness/prompts/system.txt'); print(p.exists(), len(p.read_text()))"
```

The first prints your three settings. The second should print `True` and a length in the thousands (3196 in the reference run; yours will differ slightly with copy and whitespace).

### Two things this refactor changes quietly (my analysis)
1. **Policy lists reset to empty.** In this version of `config.py`, both lists are empty, which means *permissive*. If you had configured lists in `bash.py` earlier, the move wipes them unless you copy them across.
2. **The model name no longer follows the key.** `MODEL` is a single value in config. The client is still chosen by which API key is present. If you use the alternative provider, you must edit `MODEL` by hand to match, or the client and model will disagree.

---

## 3. Step 2: Design the sandbox

You will build a class that manages a Docker container. Then the bash tool will stop calling `subprocess` and ask the sandbox to run commands instead. File tools, git tools and memory keep working on the host, so you still see your files and your git history on your own machine.

### Decision 1: one container per session, not per command

| | Per command | **Per session** (chosen) |
|---|---|---|
| Isolation | Strongest on paper | Strong within the session |
| Packages | Lost after every command | Persist for the session |
| Speed | Pays container start-up for every command | Pays it once |
| Realistic? | No | Yes |

Per-command isolation breaks the most ordinary workflow. If one command installs pandas and the next runs a script that needs it, the second fails, because the first container is already gone. A session-scoped container keeps installs, temporary files and environment variables for the whole session and discards them afterwards. (Try this in the lab at the bottom of the page.)

### Decision 2: bind-mount the workspace
The workspace folder on your machine appears at the same path inside the container, and edits on either side are visible immediately on the other.
- The file tools and git tools run on the host and need those files.
- You want to open and inspect the agent's output yourself.
- The container's bash needs the same files.
- Package installs stay inside the container, not in your workspace. That is part of the isolation.

### Decision 3: clean up orphans on startup
On a normal exit the harness removes its container. But a hard kill, a crash or a power loss skips that code and leaves the container running. So every container gets a **name prefix**, and before starting a new one the harness scans for old containers with that prefix and removes them. Cleanup therefore happens at both ends: orphans on startup, the current container on exit. This is a **self-healing** pattern.

> **Trade-off:** the cleanup removes *any* container with the prefix, including a legitimate one belonging to another running session. It is correct only when one session runs per machine. For multi-user or concurrent use you need a different way to tell dead containers from live ones.

### Decision 4: a placeholder image first
You start with the stock `python:3.11-slim` image to test the mechanism with Python-only tasks. The next step replaces it with your own image. The image name lives in config, so swapping is a one-line change.

### Decision 5: how the bash tool gets the sandbox
There is a timing problem. The bash tool module loads first, but the sandbox is created at run time, and the tool needs it. The simple answer is a **module-level variable plus a setter function**: the agent creates the sandbox and hands it to the bash module once at startup. It is the smallest step up from hard-coding the dependency.

---

## 4. Step 3: Build the Sandbox class

### Prerequisites
1. **Docker running.** On Windows or macOS install Docker Desktop. On Linux install the engine. Check it with two commands: `docker --version` only proves the program is installed, while `docker ps` proves the background service is running. If you see "cannot connect to the Docker daemon", start Docker first.
2. **The Docker Python SDK.** Add `docker>=7.0` to `requirements.txt` and reinstall inside your virtual environment.

### New configuration
Four values describe the sandbox: the image, the path where the workspace is mounted inside the container, how long to wait for the container to start (30 seconds), and the name prefix `agent-harness-`. They appear in the final config shown in Section 9.

### The class

```python
"""Sandbox: a Docker container wrapper managing its lifecycle for the harness.

Owns the container. Exposes an execute() method for running commands inside.
The bash tool asks the sandbox to run things; the sandbox knows Docker; the
bash tool stays Docker-unaware.
"""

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
    """Owns a Docker container for the agent's session.

    Lifecycle:
    - start() — clean up orphans from prior sessions, create and start a
      fresh container, bind-mount the workspace.
    - execute(command) — run a shell command inside the container, return
      the combined output plus exit code.
    - stop() — stop and remove the container.

    Use as a context manager where possible so teardown is guaranteed:

        with Sandbox() as sb:
            sb.execute("ls")
            ...

    Or call start()/stop() explicitly for cases where a context manager
    isn't the right shape (e.g., the agent's main loop in agent.py).
    """

    def __init__(self) -> None:
        # Step 1: connect to the Docker daemon. This raises DockerException
        # if the daemon isn't reachable (Docker Desktop not running, etc.).
        self._client = docker.from_env()

        # Step 2: give this container a unique name using our prefix.
        # The prefix lets us identify and clean up orphans; the UUID
        # suffix keeps each new container's name unique.
        self._container_name = f"{SANDBOX_CONTAINER_PREFIX}{uuid.uuid4().hex[:8]}"

        # Step 3: the container handle is set by start(); None until then.
        self._container = None

    def start(self) -> None:
        """Clean up any orphan containers, then create and start a fresh one."""
        # Step 1: sweep away any containers left behind by prior sessions.
        # Filter by name prefix — anything starting with agent-harness-
        # is ours (or was ours) and should be removed.
        self._cleanup_orphans()

        # Step 2: create and start the container with the workspace bind-mounted.
        # detach=True runs it in the background; without this the call would
        # block. tty=True keeps the container alive after startup (otherwise
        # a container with no active process exits immediately).
        self._container = self._client.containers.run(
            image=SANDBOX_IMAGE,
            name=self._container_name,
            command="sleep infinity",  # keeps the container running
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

        # Step 3: wait for the container to reach the "running" state. Docker
        # is usually fast (sub-second), but on first pull of an image or on
        # a slow daemon it can take longer.
        self._wait_for_running()

    def execute(self, command: str) -> tuple[int, str, str]:
        """Execute a shell command inside the running container.

        Returns (exit_code, stdout, stderr). Times out if the command runs
        longer than BASH_TIMEOUT seconds.
        """
        if self._container is None:
            raise RuntimeError("Sandbox.execute() called before start()")

        # Wrap the command in `timeout N bash -c "..."` so the container's
        # own `timeout` utility handles it — that way the container itself
        # kills a hung process, not Python.
        wrapped = f'timeout {BASH_TIMEOUT} bash -c {_shell_quote(command)}'

        # exec_run returns an ExecResult with exit_code and output.
        # We ask for separate stdout/stderr streams via demux=True so the
        # bash tool can combine them however it wants.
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

    def stop(self) -> None:
        """Stop and remove the container."""
        if self._container is None:
            return  # never started, nothing to clean up

        try:
            self._container.stop(timeout=5)
        except DockerException:
            # If stop fails, force removal below will still get it.
            pass

        try:
            self._container.remove(force=True)
        except NotFound:
            # Already gone somehow. Fine.
            pass

        self._container = None

    def _cleanup_orphans(self) -> None:
        """Remove any leftover containers from prior crashed sessions."""
        # Find all containers whose name starts with our prefix. `all=True`
        # includes stopped containers (a container the OS killed but never
        # cleaned up will be in "exited" state, not running).
        orphans = self._client.containers.list(
            all=True,
            filters={"name": SANDBOX_CONTAINER_PREFIX},
        )

        for orphan in orphans:
            try:
                orphan.remove(force=True)
            except DockerException:
                # A concurrent process might be cleaning it up; ignore.
                pass

    def _wait_for_running(self) -> None:
        """Block until the container's state is 'running', up to the timeout."""
        import time
        deadline = time.time() + SANDBOX_STARTUP_TIMEOUT

        while time.time() < deadline:
            self._container.reload()  # refresh state from Docker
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
    """Quote a string for safe interpolation into a shell command.

    We use single-quotes and escape any single-quote in the string itself
    by ending the quote, adding an escaped ', and reopening the quote.
    """
    return "'" + s.replace("'", "'\\''") + "'"
```

```python
"""Sandbox subpackage. Re-exports the public API."""

from harness.sandbox.docker_sandbox import Sandbox  # noqa: F401
```

### Walkthrough

**Setup (`__init__`).** Connects to the Docker daemon (this raises an exception if Docker is not running). Builds a unique container name from the prefix plus eight characters of a UUID. The container handle starts empty.

**`start()`.**
1. Sweeps orphans first.
2. Creates and starts the container with these settings:
   - `command="sleep infinity"`: a container with no running process exits at once, so you give it one that never ends
   - `detach=True`: run in the background
   - `tty=True`: keep the container alive and behaving as if attached to a terminal
   - `working_dir`: where commands start
   - `volumes`: the bind mount, read-write
3. Waits until Docker reports the state as `running`, polling every tenth of a second, and raises an error if that takes longer than the startup timeout. A first image pull is the usual reason for a slow start.

**`execute(command)`.**
- Refuses to run if `start()` was never called.
- **Wraps the command in the container's own `timeout` utility** and passes it to `bash -c`. This means the *container* kills a hung process instead of Python giving up on it.
- Quotes the command safely with `_shell_quote`: wrap it in single quotes, and turn each embedded single quote into "close quote, escaped quote, reopen quote".
- Runs it with `exec_run`, asking for stdout and stderr separately (`demux=True`) so the bash tool can combine them as before.
- Decodes the bytes to text, replacing undecodable characters, and returns `(exit_code, stdout, stderr)`.

**`stop()`.** Does nothing if never started. Otherwise stops the container (giving it 5 seconds), force-removes it, and clears the handle so nothing refers to a dead container.

**Context manager.** `__enter__` calls `start()` and `__exit__` calls `stop()`, so `with Sandbox() as sb:` guarantees teardown. The agent's main loop uses explicit start and stop instead, because that shape suits it better.

---

## 5. Step 4: Run bash inside the container

### The bash tool becomes sandbox-aware
The top of `bash.py` gains the module-level variable and its setter:

```python
"""Bash tool: the meta-tool that gives the agent access to the shell.
"""

import subprocess
from harness.tools.filesystem import WORKSPACE
from harness.tools.registry import tool
from harness.config import BASH_TIMEOUT, ALLOW_LIST, DENY_LIST
from harness.sandbox import Sandbox

# Module-level sandbox reference. Set once at startup by agent.py via
# set_sandbox(). The bash tool reads this at call time. This is the
# smallest step above hardcoding — the caller (agent.py) constructs the
# dependency; the module that needs it accepts one at setup time.
_sandbox: Sandbox | None = None

def set_sandbox(sb: Sandbox) -> None:
    """Called by agent.py at startup to wire the sandbox into this module."""
    global _sandbox
    _sandbox = sb
```

The body of the tool changes from `subprocess.run` to `_sandbox.execute`. The policy check stays first and unchanged.

```python

    # Step 1: policy check before touching the sandbox. Fast rejection —
    # no container work, no side effects.
    policy_error = _check_policy(command)
    if policy_error:
        return policy_error

    # Step 2: fail loudly if the sandbox wasn't wired up. This shouldn't
    # happen in normal usage — agent.py calls set_sandbox at startup —
    # but if it does, the error message says what went wrong.
    if _sandbox is None:
        return (
            "[bash error] Sandbox not initialized. This is a harness bug; "
            "agent.py should have called set_sandbox() at startup."
        )

    # Step 3: ask the sandbox to execute. It returns (exit_code, stdout, stderr).
    exit_code, stdout, stderr = _sandbox.execute(command)

    # Step 4: combine output. Same _combine_output helper as before.
    output = _combine_output(stdout, stderr) or "(no output)"

    # Step 5: surface non-zero exit code with the [bash exit N] prefix.
    if exit_code != 0:
        return f"[bash exit {exit_code}] {output}"

    return output
```

What changed:
- If the sandbox was never wired in, the tool returns an explicit `[bash error]` that calls it a harness bug.
- The output assembly and the `[bash exit N]` convention are untouched. The model sees the same format as before.
- The explicit timeout message from the old subprocess version is gone. The container's `timeout` utility now ends a long command. (By convention that utility exits with status 124, so a timed-out command should now appear as `[bash exit 124]`. That is my analysis from how the utility is documented to behave, not something I ran.)

### Start the sandbox and always stop it

```python
def run():
    """Run the agent's conversation loop until the user quits."""

    # Step 1: start the sandbox and wire it into the bash tool.            
    # This creates the Docker container, bind-mounts the workspace, and
    # cleans up any orphan containers from prior crashed sessions.
    sandbox = Sandbox()
    sandbox.start()
    set_sandbox(sandbox)

    try:
        # Load AGENTS.md and assemble the initial message list.       
        # The first system message is the harness's prompt; the second is the
        # project's accumulated memory.
```

The entire loop sits inside `try`, and the cleanup sits in `finally`:

```python
    finally:
        # Step 2: tear down the sandbox no matter how run() exits.
        # This runs on normal exit, on exception, on user Ctrl-C — but
        # NOT on hard crashes (SIGKILL, power loss). The orphan cleanup
        # in Sandbox.start() handles those on the next session start.
        print("Stopping sandbox...")
        sandbox.stop()
        print("Sandbox stopped.")
```

The comment in the code explains the division of labour: `finally` runs on a normal exit, an exception and Ctrl-C, but **not** on a hard crash such as SIGKILL or power loss. Those leave a container behind, and the orphan sweep at the next start removes it.

### What to verify
1. **First run is slow.** Docker pulls the base image once. Later runs reuse it.
2. **The container exists.** Docker Desktop (or `docker ps`) shows a container named with your prefix.
3. **Commands run inside it.** Ask the agent to run `hostname`. The answer matches the container ID, not your machine's name.
4. **It is a different environment.** Python reports its own version, and `pip list` shows only a handful of packages, far fewer than your host.
5. **The bind mount works.** Ask it to write a file with bash. The file shows up in your workspace folder on the host.
6. **Cleanup works.** Type `quit`. You see "Stopping sandbox..." and "Sandbox stopped.", and `docker ps` shows nothing.

---

## 6. Step 5: A custom image with a Dockerfile

The stock Python image can only run Python. A general coding agent should be able to run JavaScript and use ordinary command-line tools. You write your own image.

### Decisions

| Decision | Choice | Why |
|---|---|---|
| Base image | `python:3.11-slim-bookworm` | Debian 12 with Python and pip already installed. Everything else you add yourself. |
| Node.js | Version 20 via the NodeSource installer | Debian's own `nodejs` package is several major versions behind. See the note below on version 20's support status. |
| Tool belt | About a dozen packages: `git curl wget jq unzip zip less tree ripgrep fd-find sqlite3 openssl build-essential` | Enough that you will not need to rebuild the image for the rest of the course, small enough not to bloat it |
| Deliberately omitted | `nano`, `vim`, `sudo`, Ruby, Go, Java | The agent edits files with its own tools; the container already runs as root so `sudo` is pointless; add other languages only if you need them |
| Location | `harness/sandbox/Dockerfile` | Keeps it scoped to the sandbox module so nobody mistakes it for the project's own Dockerfile |
| Build method | Manually, not from the harness | A blocking build on first run is a frustrating experience. Build once, then the harness starts containers quickly. |

### The Dockerfile

```dockerfile
# Custom image for the agent-harness sandbox.
# Built from the official python:3.11-slim-bookworm image — Debian 12
# with Python 3.11 and pip. Everything else (Node, CLI toolbelt) is
# added below.

FROM python:3.11-slim-bookworm

# Set noninteractive mode so apt doesn't try to prompt.
ENV DEBIAN_FRONTEND=noninteractive

# --- System CLIs ---
# Install common utilities the agent may use via bash. We do this in a
# single RUN command to keep the image layer count small and to allow apt's
# cache to be cleaned up in the same layer.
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

# Debian names the fd binary `fdfind` to avoid conflict with an older tool.
# Symlink `fd` -> `fdfind` so the agent (and any script it writes) can use
# the standard name.
RUN ln -s /usr/bin/fdfind /usr/local/bin/fd

# --- Node.js 20 LTS ---
# Install via NodeSource. This is the standard production-grade way to get
# a current Node on a Debian/Ubuntu system — Debian's own nodejs package
# is often several major versions behind.
RUN curl -fsSL https://deb.nodesource.com/setup_20.x | bash - \
 && apt-get install -y --no-install-recommends nodejs \
 && rm -rf /var/lib/apt/lists/*

# --- Working directory ---
# When a bash command runs inside the container, it starts here. This is
# also where the host's workspace bind-mounts (see harness/config.py's
# SANDBOX_WORKSPACE_PATH).
WORKDIR /workspace

# Sanity: the base image already includes `sleep`, and the Sandbox class
# runs `sleep infinity` as the container's main process, so we don't need
# to set a CMD or ENTRYPOINT here. The container runs as long as we tell
# it to, executes commands via exec_run.
```

Notes on the file:
- `DEBIAN_FRONTEND=noninteractive` stops the package manager from asking questions during the build.
- One `RUN` for all the apt packages, with the package-list cache deleted in the same step, keeps the number of image layers and the final size down.
- `fd-find` installs a binary called `fdfind` on Debian. A symlink gives it the standard name `fd`.
- No `CMD` or `ENTRYPOINT` is needed because the sandbox starts the container with `sleep infinity` and uses `exec_run` for everything else.

### Build and wire it in
Build the image yourself from the project root (the final `.` is the build context, which is required even if unused):

```bash
docker build -f harness/sandbox/Dockerfile -t agent-harness:0.1 .
```

The first build takes a few minutes and produces an image of roughly 700 MB. Confirm it with `docker images`. Then point the config at it:

```python
SANDBOX_IMAGE: str = "agent-harness:0.1"
```

### What to verify
- The agent starts very quickly, because nothing is pulled.
- It lists Python and Node among its tools.
- `node -e "console.log(1+1)"` prints `2`.
- Asking for the Node version returns the version you installed.
- A fast code search with `ripgrep` finds the word "agent" in your workspace (for example in `AGENTS.md`).

You now have a predictable environment that every session starts from.

---

## 7. Step 6: A web-scraping task

Now exercise everything together: the sandbox class, the custom image and the containerised bash tool.

### The task
> Scrape the top 20 stories from the Hacker News front page (news.ycombinator.com). For each story capture the title, URL, points and number of comments. Save the results as `HN_top20.json` in the workspace. If you need any Python libraries, install them.

Naming the site explicitly stops the model from guessing a different address. The task is harder than it looks because promoted rows do not share the layout of ordinary stories.

### Setup
1. **Policy.** For a scraping task the reference run allowed interpreters and installers (`python`, `python3`, `pip`, `pip3`), file viewers (`ls cat wc grep find head tail`), `curl` (so the agent can probe the page), small system tools (`which echo pwd`) and `git`. It denied `rm sudo dd mkfs mv`.
2. **Clean slate.** Delete the old workspace so earlier history and files do not interfere.
3. **Image.** Confirm your custom image exists. If you are only watching, skip this.

### What happens
The agent explores the page, installs what it needs (inside the container), writes a scraper, runs it, fixes problems and writes the JSON. There is no progress output yet, so the harness looks quiet while it works. If you watch the workspace folder you can see its working files appear: a scripts folder holding a main scraper plus several intermediate versions (fix, debug, final variants). Run-to-run layouts differ.

### What you should check
- **`HN_top20.json` exists** and holds 20 entries.
- **Fields are right.** Each has a title, a URL, points and a *count* of comments (not the comment text).
- **Dependencies stayed in the container.** The scraper imports an HTML parsing library that your own Python environment does not have. It resolves only inside the sandbox.
- **Output is live data.** The page changes, so your results will differ from anyone else's. If you want dates or other fields, ask for them explicitly.

---

## 8. What the sandbox does and does not protect

| Concern | Status after this section |
|---|---|
| Packages installed by the agent pollute your Python | **Fixed.** They live in the container and disappear with it. |
| Agent runs commands as you, anywhere on your machine | **Largely fixed for bash.** Commands run as a user inside a container and see only the container's file system plus the mounted workspace. |
| Environment differs per machine | **Improved.** The image is the same everywhere you build it. |
| Resetting between sessions | **Fixed.** Throw the container away. |
| Running several sessions at once | **Not solved.** The orphan-sweep design allows one session per machine. |
| Anything the agent does to the **workspace** | **Not protected.** It is mounted read-write, so a command can modify or delete workspace files, including the workspace's own `.git`. |
| The agent's **network access** | **Not restricted in these lessons.** The scraping demo fetched a live site. |
| File, git and memory tools | **Unchanged.** They still run on the host, still behind their own path fence. |
| Visibility into what the agent is doing | **Still missing.** No logging yet. |

---

## 9. Final code state

```text
agent-harness/
├── requirements.txt            # + docker>=7.0
└── harness/
    ├── config.py               # all deploy-time knobs, including sandbox settings
    ├── agent.py                # starts sandbox, wires it into bash, try/finally teardown
    ├── prompts/
    │   └── system.txt          # the system prompt, as plain text
    ├── sandbox/
    │   ├── __init__.py
    │   ├── docker_sandbox.py   # Sandbox: start / execute / stop / orphan cleanup
    │   └── Dockerfile          # agent image: Python, Node 20, CLI tool belt
    └── tools/
        └── bash.py             # policy check, then _sandbox.execute
```

The final configuration from the scraping lesson:

```python
"""Runtime configuration for the harness.

All values here are *configuration* — knobs someone using the harness
would adjust without changing behavior code. Deep behavioral constants
(e.g., BUDGET_HIT_MESSAGE, AGENTS_MD_TEMPLATE) stay in their behavior
modules, because they're part of what the harness *is*, not values it
happens to use.

"""

# -- Model configuration --
# The chat completion model the harness calls. Any OpenAI-compatible
# model ID works (e.g., "gpt-4o-mini", "kimi-k2.6").
MODEL: str = "gpt-4o-mini"


# -- ReAct loop bounds --
# Maximum number of tool-call rounds per user turn. When hit, the harness
# forces the model to summarize what it did and hand control back to the
# user. See Lesson 4.4 for the loop's design and behavior.
STEP_BUDGET: int = 25


# -- Tool timeouts (seconds) --
# Per-command execution timeouts. Longer for bash (covers real work like
# installs) than for git (should always be fast on a local repo).
BASH_TIMEOUT: int = 60
GIT_TIMEOUT: int = 10


# -- Bash command policy --
# Allow-list of permitted commands (matched against the first token of
# each chain segment). Empty = permissive.
ALLOW_LIST: set[str] = {
    # Language interpreters and package managers
    "python", "python3", "pip", "pip3",
    # Basic file inspection
    "ls", "cat", "wc", "grep", "find", "head", "tail",
    # Network tools (the agent may want to probe the URL first)
    "curl",
    # System info
    "which", "echo", "pwd",
    # Git — though the agent should prefer the git_* tools first
    "git",
}

# Deny-list of forbidden commands. Empty = no denials.
# Precedence: deny wins on conflict. See Lesson 4.5.
DENY_LIST: set[str] = {
    # Destructive commands with no place in a scraping task
    "rm", "sudo", "dd", "mkfs", "mv",
}

# -- Sandbox configuration --                                             
# The Docker image used for the containerized bash tool.          
# Custom image built from harness/sandbox/Dockerfile — Debian base with
# Python, Node 20, git, curl, jq, ripgrep, and other common CLIs.
# Rebuild with: docker build -f harness/sandbox/Dockerfile -t agent-harness:0.1 . 
SANDBOX_IMAGE: str = "agent-harness:0.1"

# Where the workspace is mounted inside the container. All bash commands
# see this path as their working directory. Bind-mounted from the host's
# workspace/ directory, so files written here appear on the host too.
SANDBOX_WORKSPACE_PATH: str = "/workspace"

# How long to wait for the container to reach "running" state after
# creation. If Docker takes longer than this, something is wrong
# (image not pulled yet, daemon slow, etc.) and we fail loudly.
SANDBOX_STARTUP_TIMEOUT: int = 30

# Prefix for container names. Used to identify our containers when
# cleaning up orphans from previous sessions on startup.
SANDBOX_CONTAINER_PREFIX: str = "agent-harness-"
```

---

## 10. Design decisions and trade-offs

| Decision | Why | Trade-off |
|---|---|---|
| Config as a Python module | No parsing layer, easy to read | Edited as code; not suited to non-developers |
| System prompt in a text file | Plain content, easy to edit and version | Needs a path to load; one more file |
| Session-scoped container | Installs persist, one start-up cost | Commands in a session can affect each other |
| Bind-mounted workspace | Host tools and humans see the same files | Container commands can modify workspace files and `.git` |
| Orphan sweep by name prefix | Self-heals after crashes | Kills any other harness container: one session per machine |
| Stock image first, custom image second | Test the mechanism before adding complexity | Two steps instead of one |
| Container's own `timeout` | The container kills hung work itself | Timeouts surface as a plain non-zero exit |
| Setter function for the sandbox | Simple wiring across a load-order problem | Hidden global state; fails at call time if you forget it |
| Build the image by hand | Fast, predictable harness start | An extra manual step for every new user |
| Tool belt chosen up front | No rebuilds mid-course | Larger image (about 700 MB) |
| Policy lists kept in config | One place to tune per task | Defaults of "empty" mean permissive |

---

## 11. Hardening ideas (analysis beyond the reference code)

> These points are **my own review** of the code and of public documentation. I did not run Docker or the sandbox while preparing them. Test any change in a disposable environment.

1. **Network.** A container with no special network settings can usually reach the internet. If the agent should not, run it with networking disabled or limited to an allow-list. (The course description advertises restricted outbound networks; I did not see that implemented in these lessons.)
2. **Non-root user.** The base image runs commands as root. Files created through the bind mount may be owned by root on a Linux host. Create and switch to an unprivileged user in the Dockerfile.
3. **Resource limits.** Nothing caps memory, CPU or process count. A runaway script can starve your machine. Docker lets you set limits when creating the container.
4. **Read-only or snapshot workspace.** Because the workspace is read-write, a destructive command can wreck it. Commit before risky steps (which your git tools encourage), or mount selected paths read-only.
5. **Node.js 20 is out of support.** Search results from multiple sources report that Node.js 20 reached end of life on 30 April 2026. The Dockerfile pins version 20, so rebuilding it today installs a runtime that no longer receives security patches. Prefer a currently supported line when you build your own image.
6. **Supply chain at build time.** The Dockerfile downloads a script and pipes it into a shell, and base image tags and your own `0.1` tag are mutable. For anything beyond learning, pin images by digest and verify downloads.
7. **A shell you do not trust inside, a daemon you do outside.** The harness process talks to the Docker daemon, which is itself a powerful interface. Do not expose it to the agent.
8. **Concurrency design.** To run several sessions, replace the "delete every prefixed container" sweep with something that records which containers belong to live sessions (for example a session label and a heartbeat).

---

## 12. Exercises
1. **Pollution audit.** On the host, list your Python packages. Run an agent session that installs a package, then list them again. Repeat after switching to the sandbox. What changed in each case?
2. **Per-command versus per-session.** Using plain `docker run` commands, reproduce the "install, then use" failure for a per-command container, then succeed with a long-lived container and `docker exec`.
3. **Orphan drill.** Start a session, then kill the Python process hard from another terminal. Run `docker ps`. Start a new session and show the orphan disappearing. Which line of code did that?
4. **Break the wiring.** Comment out the call that passes the sandbox to the bash tool. What does the model see? Why is that message better than a crash?
5. **Quote test.** Write three commands containing single quotes, double quotes and `$` characters. Predict how the quoting function transforms each, then check by running them in the sandbox.
6. **Timeout behaviour.** Run a command longer than the timeout. What exit status and text do you see? Rewrite the tool to give the model a clearer message.
7. **Mount experiment.** Create a file inside the container outside the workspace path. Does it appear on the host? Delete a workspace file from inside the container. What does git report on the host?
8. **Config audit.** List every constant in the project. Sort them into "belongs in config" and "stays in code" and defend each choice.
9. **Add a language.** Extend the Dockerfile with a second runtime of your choice. Rebuild, change the image tag, and verify with a one-line program.
10. **Lock down the network** for one run and observe the scraping task fail. Write the error the agent should see and how the system prompt could prepare it.
11. **Concurrent sessions.** Design (on paper) a way to run two harness sessions at once without one deleting the other's container.
12. **Scraper review.** Run the scraping task twice. Compare outputs. Which differences come from the live site and which from the agent's choices?

---

## 13. Revision cards
**Q:** Name the three problems with running agent commands on the host.
**A:** Pollution of the host environment, limits on concurrency and scale, and lack of replicability across machines.

**Q:** What single cause underlies all three?
**A:** The environment: the agent modifies a host you cannot predict, and you cannot give each agent its own.

**Q:** List the four properties of a good agent environment.
**A:** Starts from a known state, is disposable, can be replicated from a definition, and can be spawned many times.

**Q:** What kinds of values go into `config.py`, and what stays in code?
**A:** Knobs a deployer tunes (model, budgets, timeouts, lists, sandbox settings) go in config. Values that define behaviour (budget message, memory template, path fence, parser separators) stay in code.

**Q:** Why is the system prompt a text file rather than a Python string?
**A:** It is content, not code. A text file needs no escaping or interpolation and is easy to edit.

**Q:** Why session-scoped containers rather than one per command?
**A:** Installs and temporary state must persist across commands in a session, and starting a container for every command is slow.

**Q:** Why bind-mount the workspace?
**A:** So the host's file and git tools, and you, see the same files the container's bash is using, live.

**Q:** How are orphan containers recognised and removed, and what is the cost?
**A:** By a name prefix, swept at startup. The cost is that it removes any harness container, so only one session can run per machine.

**Q:** What does `command="sleep infinity"` accomplish?
**A:** It gives the container a process that never ends, so it stays running between commands.

**Q:** Why wrap commands in the container's `timeout` utility?
**A:** So the container itself kills a hung process, instead of Python abandoning it.

**Q:** How does the bash tool get its sandbox?
**A:** A module-level variable plus a setter function that the agent calls at startup.

**Q:** When does `finally` clean up, and when does it not?
**A:** It runs on normal exit, exceptions and Ctrl-C, but not on hard kills or power loss. The next startup's orphan sweep covers those.

**Q:** Why is `docker ps` a better check than `docker --version`?
**A:** `--version` proves the program is installed; `ps` proves the daemon is running.

**Q:** Why build the custom image by hand instead of from the harness?
**A:** A long blocking build on first run is a poor experience. Build once, then start containers fast.

**Q:** Name two things the sandbox does *not* protect.
**A:** The read-write workspace (commands can alter it) and network access (not restricted in these lessons).
