# Section 5: The Code Execution Layer

So far your agent can read, write and version files. It still cannot *do* anything with them. In this section you give it a shell, teach it to keep working until a task is finished, and put a first safety gate in front of that shell. By the end, one sentence from you ("compute statistics from this CSV and save them") turns into a complete write, install, run, verify cycle with no hand-holding.

By the end you will be able to:

- explain why adding one tool per gap never ends, and what to do instead
- argue for a small set of general tools over many specific ones (and know when the opposite is right)
- define a meta-tool and explain runtime tool synthesis
- build a `bash` tool and justify each design choice (shell mode, timeout, output format, exit markers)
- replace the single-round tool handling with a ReAct loop that has a step budget and a graceful stop
- write an allow-list and deny-list policy, state its precedence rule, and list honestly what it cannot stop
- run an end-to-end data task and check its output yourself

## Contents

1. [The problem with pre-designed tools](#1-the-problem-with-pre-designed-tools)
2. [Two ways out: many tools or few primitives](#2-two-ways-out-many-tools-or-few-primitives)
3. [Code as a meta-tool](#3-code-as-a-meta-tool)
4. [Step 1: Build the bash tool](#4-step-1-build-the-bash-tool)
5. [Step 2: Build the ReAct loop](#5-step-2-build-the-react-loop)
6. [Step 3: Add an allow-list and deny-list](#6-step-3-add-an-allow-list-and-deny-list)
7. [Step 4: A complete data task](#7-step-4-a-complete-data-task)
8. [What is still unsolved](#8-what-is-still-unsolved)
9. [Final code state](#9-final-code-state)
10. [Design decisions and trade-offs](#10-design-decisions-and-trade-offs)
11. [Hardening ideas (analysis beyond the reference code)](#11-hardening-ideas-analysis-beyond-the-reference-code)
12. [Exercises](#12-exercises)
13. [Revision cards](#13-revision-cards)

> **Code provenance.** Every code block is copied verbatim from the reference repository's per-lesson branches. Explanations, tables, labelled analysis and exercises are original. Points marked "my analysis" come from reading the code, not from running it against a model.

---

## 1. The problem with pre-designed tools

You now have five file tools and six git tools. They cover what you thought of in advance. Real requests do not stay inside that list.

| What the user asks                                | What the agent can do today                       | What a shell would do |
| ------------------------------------------------- | ------------------------------------------------- | --------------------- |
| How many lines are in `notes/git-origins.md`?   | Read the whole file into context and count by eye | `wc -l`             |
| Which files mention a given word?                 | List the folder, read every file, scan each one   | `grep -r`           |
| What Python version is installed?                 | Guess                                             | `python --version`  |
| Fetch a page from the web                         | Nothing: no network tool                          | `curl`              |
| Run the script you just wrote and show the output | Nothing: the file just sits there                 | `python script.py`  |

The last row is the serious one. A coding assistant that cannot run what it writes cannot check its own work.

### The tempting fix, and why it fails

The obvious move is to add a tool per gap: `count_lines`, `grep`, `check_python`, `fetch_url`, `run_script`, then `unzip`, `json_to_csv`, `compile_typescript`... Each one solves one request and exposes the next. You are on a treadmill that never ends.

It also has a second cost. Every tool you register sends its schema to the model on every call. A long tool list spends context you will want for the actual work, and a long menu makes it harder for the model to choose well.

---

## 2. Two ways out: many tools or few primitives

Production agents solve this in two different ways, and both ship successfully.

|                | **Many specific tools**                                                                                               | **Few general primitives**                                                              |
| -------------- | --------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| Example        | An IDE-integrated agent with code indexing, semantic search, symbol lookup and file editing, **plus** terminal access | A terminal coding agent with a handful of tools such as read, edit, search and **bash** |
| Strength       | **Precision.** Each tool is tuned for a workflow you saw users repeat                                                 | **Completeness.** The ceiling is the ceiling of the shell, which is very high           |
| Weakness       | The ceiling keeps rising as users find new needs. Even this camp adds a shell as an escape hatch                            | The agent must work out each workflow itself instead of calling a ready-made one              |
| Choose it when | Your product has a known, repeated set of workflows or must be tightly controlled                                           | You need broad autonomy, as a general coding agent does                                       |

This course takes the second route because you are building a general coding agent. If your own product is narrow or conservative, bespoke tools with a tightly limited shell can be the better design. Neither is "correct" in the abstract.

---

## 3. Code as a meta-tool

A **meta-tool** is a tool that lets the agent *build other tools at runtime*. The agent needs a capability it was not given, writes a small piece of code that provides it, runs it, uses the result, and throws it away. Nothing is saved or registered.

This changes the design question. Stop asking "which tools should the agent have?" (the answer is an endless list). Ask instead: **what is the smallest set of general primitives from which the agent can construct anything it needs?**

### Why bash is the strongest candidate

Other meta-tools exist, such as a Python runner or a runner for any language. Bash still wins for five reasons.

| Reason                                   | Meaning                                                                                                                                           |
| ---------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Universal**                      | Every Unix-like environment has a shell: laptops, Linux VMs, containers, CI runners                                                               |
| **Free access to installed tools** | `grep`, `find`, `curl`, `awk`, `sed`, `sort`, `uniq`, `wc`, `tar` and anything installed later, built and hardened over decades |
| **Access to every language**       | If an interpreter is installed, bash can run it. A Python-only runner is a strict subset of that                                                  |
| **Composable**                     | Pipes, redirects, command substitution, chaining and background jobs turn small tools into big operations                                         |
| **Models already speak it**        | They have seen enormous amounts of shell in tutorials, manuals, answers and CI files, so you add no new syntax to teach                           |

### Runtime tool synthesis: a worked example

Request: *"How many times is the word 'Linus' mentioned across all my notes files?"*

**Without a shell** the agent has to:

1. list the notes folder
2. read file one and count
3. read file two and count
4. read file three and count
5. add the counts

That is many round trips, all file contents land in the context, and the counting itself is unreliable because a model counts the way a tired person counts a stack of notes. (Models often write a script for counting precisely because they cannot trust themselves.)

**With a shell** the agent recognises that a per-file count already exists as a standard tool, chains it with a summing step, runs one line, and gets one number. The tool it needed was never in the registry and never will be. It built it from primitives at the moment it was needed.

```mermaid
flowchart LR
    A[User request] --> B{Tool for this?}
    B -- yes --> C[Call the predefined tool]
    B -- no --> D[Compose a shell command]
    D --> E[bash runs it]
    E --> F[Observe output or error]
    F --> G{Done?}
    G -- no --> D
    G -- yes --> H[Answer]
    C --> H
```

### What changes once the agent has a shell

1. **It starts exploring.** It can write a script, run it, read the output and fix the bugs. (The *repeating* part needs the loop in Step 2. The shell only supplies the means.)
2. **Failure becomes visible.** "No such file", an error stream and an exit code come back as data, so a bad attempt turns into feedback instead of a confident wrong answer.
3. **The feedback loop can close:** act, observe, reason, act again.

---

## 4. Step 1: Build the bash tool

### Design decisions first

| Decision              | Choice                                                       | Reason                                                                                                                                                                                       |
| --------------------- | ------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| How to run the string | `subprocess.run(command, shell=True)`                      | Pipes, redirects and chaining only work if a shell interprets the string. The git tool used an argument list, which deliberately gave no shell.                                              |
| Where it runs         | `cwd=WORKSPACE`                                            | Same scoping idea as before. **Careful:** this pins the *starting directory only*. It does not stop a command from naming a path elsewhere. Section 6 and Section 11 return to this. |
| Timeout               | 60 seconds                                                   | Longer than git's 10 because installs, downloads and real computation legitimately take 30 seconds or more                                                                                   |
| Output                | stdout first, stderr appended after a marker when both exist | Commands often print useful text on both streams                                                                                                                                             |
| Failures              | Prefix `[bash exit N]`                                     | Brackets mark text written by the *harness*, not by the shell, and make failure obvious at a glance                                                                                        |
| Tool name             | `bash`                                                     | Matches how the model already thinks about shell commands                                                                                                                                    |

### The code

```python
"""Bash tool: the meta-tool that gives the agent access to the shell.
"""

import subprocess
from harness.tools.filesystem import WORKSPACE
from harness.tools.registry import tool


# Per-command timeout. Longer than git's 10s because bash covers real
# work (installs, network calls, running scripts) that legitimately
# takes 30-60 seconds.
BASH_TIMEOUT = 60


def _combine_output(stdout: str, stderr: str) -> str:
    """Combine stdout and stderr into a single string for the model.

    stdout comes first (usually the primary output). stderr is appended
    when non-empty with a marker so the model can tell them apart without
    us structuring the return as a dict.
    """
    # Step 1: normalize whitespace on both streams.
    stdout = stdout.strip()
    stderr = stderr.strip()

    # Step 2: return only what's non-empty; add a marker between them
    # so the model can distinguish output stream from error stream.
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
    """
    try:
        # Step 1: run the command with the workspace as the working directory.
        result = subprocess.run(
            command,
            shell=True,
            cwd=WORKSPACE,
            capture_output=True,
            text=True,
            timeout=BASH_TIMEOUT,
            check=False,  # non-zero exits are surfaced as text, not raised
        )
    except subprocess.TimeoutExpired:
        # Step 2a: on timeout, tell the model explicitly what happened and
        # what its next move should be.
        return (
            f"[bash timeout after {BASH_TIMEOUT}s] Command was killed. "
            f"If this was expected to take longer, consider running it "
            f"in pieces or breaking the work up."
        )

    # Step 2b: assemble the output the model will see.
    output = _combine_output(result.stdout, result.stderr) or "(no output)"

    # Step 3: prepend a failure marker on non-zero exit, so the model
    # can see success/failure at a glance without parsing exit codes.
    if result.returncode != 0:
        return f"[bash exit {result.returncode}] {output}"

    return output
```

### Walkthrough

- **`_combine_output`** returns stdout, stderr, or both joined by a `--- stderr ---` line. If both are empty the tool reports `(no output)` so the model is never handed a blank string.
- **The docstring is a usage guide.** It tells the model what bash is for and how failures are reported. Remember: tool docstrings are prompts.
- **Timeouts are reported, not raised.** The message tells the model what happened and suggests splitting the work.
- **`check=False`** keeps non-zero exits as data.

### Register it and tell the model about it

Two small edits connect the tool.

```python
# Re-export the registry for convenient `from harness.tools import registry`.
from harness.tools.registry import registry

# Import each tool module for its side effects (the @tool decorators run on import).
# Add a new tool category? Add its import here.
from harness.tools import filesystem  # noqa: F401 — imported for side effects

from harness.tools import git  # noqa: F401

from harness.tools import bash # noqa: F401
```

Then add a section to the system prompt:

```text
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
```

Three instructions in that text matter:

1. **Prefer the specific tools** when they apply (use `read`, not `cat`; use `git_commit`, not `git commit`). They are safer, faster and clearer to trace.
2. **Reach for bash when they do not cover the task**, which is often.
3. **`cd` does not persist.** Each call starts at the workspace root, so state does not carry between calls.

### What to try (single-round loop, before Step 2)

1. `run ls and tell me what is in the workspace` (there is no `ls` tool, so bash must be used)
2. `what Python version does this system have?`
3. `write grit.py that prints "hello from bash", then read it back to me`

In the reference run the third request wrote the file and then stopped, because the loop still allowed only one round of tool use. Asking `run it` in a second message worked. The agent chose the right tool each time: `write` for writing, `bash` for running. That is the prefer-specific-tools rule working. The remaining problem is that *you* are driving the act-observe cycle. Step 2 fixes that.

---

## 5. Step 2: Build the ReAct loop

**ReAct** means *reason, act, observe, repeat*. In harness terms: call the model, run whatever tools it asks for, feed the results back, and call the model again, until it answers in text.

### Two new constants

```python
# Maximum number of tool-call rounds per user turn. When hit, the harness
# forces the model to summarize what it did and hand control back to the
# user, instead of letting the loop run indefinitely.
STEP_BUDGET = 25

# The synthetic system message injected when the step budget is exceeded.
# It tells the model why it's being asked to stop and what shape its
# response should take.
BUDGET_HIT_MESSAGE = """\
You've reached the step budget for this turn (25 tool calls). Do not make
any more tool calls. Instead, respond directly to the user with:

1. What you accomplished in this turn.
2. What remains to be done.
3. What the user should ask next to continue the work.

Your response will be the final message for this turn. The user will
reply to it and you can continue from there.
"""
```

- **`STEP_BUDGET`** caps how many tool rounds one user message may trigger. Without a cap, a confused agent could loop forever and run up your bill. Tune it to your project.
- **`BUDGET_HIT_MESSAGE`** is a *synthetic system message* the harness injects when the cap is reached. It tells the model to stop calling tools and write a handover: what was done, what is left, and what you should ask next. The turn ends in a useful state instead of a crash. (Your conversation can carry several system messages, as you saw with `AGENTS.md`.) The "25" is hard-coded in the message text. In your own version, build the string from the constant.

### The new dispatch loop

```python
        # 3. Append the user's message to the history
        messages.append({"role": "user", "content": user_input})

        # Full ReAct dispatch loop — replaces the single-round dispatch   
        step_count = 0
        while True:
            response = client.chat.completions.create(
                model=MODEL,
                messages=messages,
                tools=registry.get_schemas(),
            )
            message = response.choices[0].message

            if not message.tool_calls:
                break

            if step_count >= STEP_BUDGET:
                messages.append({"role": "system", "content": BUDGET_HIT_MESSAGE})
                response = client.chat.completions.create(
                    model=MODEL,
                    messages=messages,
                    tools=registry.get_schemas(),
                    tool_choice="none",
                )
                message = response.choices[0].message
                break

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

        # After the loop: `message.content` should have real text. If it
        # doesn't, something unexpected happened (rare API edge case or a
        # bug in the loop termination logic). Raise loudly rather than
        # silently substituting a placeholder — silent fallbacks hide real
        # problems and were exactly the 3.3 None-content workaround we're
        # now removing.
        if not message.content:
            raise RuntimeError(
                "Loop terminated but message.content is empty. "
                "This shouldn't happen — check the API response and the "
                "termination logic."
            )
      
        assistant_text = message.content
        messages.append({"role": "assistant", "content": assistant_text})

        print(f"\nagent > {assistant_text}\n")
```

### How it works

1. Append your message, set `step_count = 0`, and start an inner `while True`.
2. Call the model with the full history and the tool schemas (now including `bash`).
3. **No tool calls?** The model has a text answer. Break out.
4. **Budget reached?** Inject the handover message and call the model one last time with `tool_choice="none"`, which forbids tool calls. Break out.
5. Otherwise append the assistant's tool-call message, run every requested tool, append each result, add one to `step_count`, and loop.

There are exactly two ways out: a text reply or the budget. The *outer* loop is still your chat session. The *inner* loop is the ReAct cycle.

```mermaid
flowchart TD
    U[User message] --> C[Call model with history + tools]
    C --> T{Tool calls?}
    T -- no --> A[Text answer, end of turn]
    T -- yes --> B{step_count >= budget?}
    B -- yes --> H[Inject handover message, call with tool_choice none] --> A
    B -- no --> R[Run each tool, append results, step_count + 1] --> C
```

### Fail loudly, not quietly

The old "(no text response — used tools only)" placeholder is gone. In its place:

- After the loop, if `message.content` is empty, the code **raises `RuntimeError`**.
- Reasoning: an empty final answer should now be impossible. If it happens, something real is wrong (an unusual API response, a bug in your loop logic, or exhausted credits), and hiding that behind a friendly placeholder would only delay the discovery. A silent fallback hides real problems.

### What you should see

In the reference run, requests that used to fail now completed in one turn:

| Request                                                                                                                                         | Result                                                                                                                         |
| ----------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| "Which Python packages on this system could help with JSON?"                                                                                    | One turn: the agent inspected the system and reported. Note that bash sees the **system** Python, not just your project. |
| "Write `fib.py` printing the first 10 Fibonacci numbers, run it, show the output"                                                             | One turn: write, run, reply                                                                                                    |
| "Write a script reading `config.json` and printing its keys, then run it" (the file does not exist)                                           | The agent **stopped and asked** whether to create a sample file. You said yes and it finished.                           |
| "Set up a small Python project in a `hello-world` folder with `pyproject.toml`, a source folder and a module, run it to verify, and commit" | One turn using file tools, bash and git together                                                                               |

The third row shows the right reason for a ReAct agent to pause: it needs information only you can give. It does not pause just because a step finished.

> **Silent while it works.** There is no logging yet, so a long task looks frozen until the final reply. Observability arrives in a later section.

---

## 6. Step 3: Add an allow-list and deny-list

You have given an AI a shell. That is powerful and dangerous. This step adds a first gate in front of it.

### The policy model

| List                 | Meaning when empty                      | Meaning when filled                               |
| -------------------- | --------------------------------------- | ------------------------------------------------- |
| **Allow-list** | Permissive: anything not denied may run | Only the listed commands may run                  |
| **Deny-list**  | Nothing is denied                       | Listed commands are blocked, even if also allowed |

**Precedence: deny wins.** If a command is on both lists it is rejected. This "fail closed" rule mirrors cloud permission systems, network firewalls and Linux security modules: when two rules disagree, the safer answer prevails.

**Matching.** The check looks at the **first word of every chained segment**. A command like `ls && rm -rf notes` is split on `&&`, `||`, `;` and `|`, so `rm` is inspected even though `ls` came first.

### The code

```python
# Allow-list of permitted commands (matched against the first token of
# each chain segment). Empty = permissive: any command not on the
# deny-list is allowed. Populate this to lock the agent down to a known
# set of tools.
ALLOW_LIST: set[str] = {
    # Language interpreters and package managers
    "python", "python3", "pip", "pip3",
    # Basic file inspection tools the agent may want for exploration
    "ls", "cat", "wc", "grep", "find", "head", "tail",
    # System info tools
    "which", "echo", "pwd",
    # Git — though the agent should prefer the git_* tools first
    "git",
}


# Deny-list of forbidden commands (matched against the first token of
# each chain segment). Empty = no denials. Populate this to block
# specific dangerous commands even in an otherwise-permissive setup.
#
# Precedence: DENY_LIST wins on conflict. If a command is on both lists,
# it is rejected. This "fail closed" behavior matches production security
# policy standards (AWS IAM, firewalls, SELinux, etc.).
DENY_LIST: set[str] = {
    # Destructive commands with no place in a data-processing task
    "rm", "sudo", "dd", "mkfs", "mv",
}

# Characters that separate chained commands in bash. We check the first
# token of every segment, so `pip install foo && rm -rf /` gets both
# `pip` and `rm` checked, not just `pip`.
_CHAIN_SEPARATORS = ("&&", "||", ";", "|")

def _first_token(segment: str) -> str:
    """Return the first whitespace-separated token of a command segment."""
    segment = segment.strip()
    if not segment:
        return ""
    return segment.split()[0]


def _segments(command: str) -> list[str]:
    """Split a shell command on chain separators into its segments.

    This is a first-token-checker helper, not a full shell parser. It
    won't catch every edge case (backticks, $(...), complex quoting)
    but it handles the common chain patterns.
    """
    segments = [command]
    for sep in _CHAIN_SEPARATORS:
        segments = [
            piece
            for seg in segments
            for piece in seg.split(sep)
        ]
    return segments

def _check_policy(command: str) -> str | None:
    """Check the command against the allow-list and deny-list.

    Returns None if the command is permitted, or an error string if not.
    Deny-list wins on conflict — a command on both lists is rejected.
    """
    # Step 1: extract the first token from every chain segment.
    tokens = [_first_token(s) for s in _segments(command)]
    tokens = [t for t in tokens if t]  # drop empty segments

    # Step 2: deny-list check first (deny wins).
    if DENY_LIST:
        for token in tokens:
            if token in DENY_LIST:
                return (
                    f"[policy] '{token}' is on the deny-list — refusing to run."
                )

    # Step 3: allow-list check (empty = permissive, so skip when empty).
    if ALLOW_LIST:
        for token in tokens:
            if token not in ALLOW_LIST:
                return (
                    f"[policy] '{token}' is not on the allow-list — "
                    f"refusing to run. Allow-list currently permits: "
                    f"{', '.join(sorted(ALLOW_LIST))}."
                )

    return None

```

> **About the list values.** These are the values from the final lesson branch (the data-task setup). The earlier lesson branch holds deliberately contradictory demo values (`pip` on both lists) used to prove the precedence rule. Do not copy either blindly: write the lists that fit *your* task.

### Using it inside the tool

```python
    # Policy check before touching subprocess. Fast rejection — 
    # no shell invoked, no side effects, just the error string returned
    # to the model so it can construct a different command.
    policy_error = _check_policy(command)
    if policy_error:
        return policy_error
```

The policy runs **before** any subprocess starts. A refused command has no side effects, and the model receives a short bracketed message so it can try something else. The `[policy]` prefix follows the same convention as `[bash exit N]`: it tells the model this text came from the harness.

### Test it three ways

1. **Deny-list.** Block `dd` and ask the agent to test disk write speed with it. It refuses and tells you to run it yourself.
2. **Allow-list.** Allow only a few commands (Python and some file viewers) and ask it to install a package. `pip` is not allowed, so it refuses. Asking for the Python version still works.
3. **Conflict.** Put `pip` on both lists and ask for the install again. It is refused, which proves deny wins.

### Try it

The first lab at the bottom of this page runs the same splitting logic in your browser. Edit the lists and the command, then try the last two presets.

### What this policy is, and is not

This is a **speed bump for honest mistakes and a clear policy surface**. It is not a security boundary. The code itself says it is "a first-token-checker helper, not a full shell parser" and the course defers real containment to the sandbox section. Section 11 lists specific ways around it that you should understand before trusting any command filter.

---

## 7. Step 4: A complete data task

Now run everything together: file tools, bash, ReAct, policy and git.

### Setup

1. Choose a policy for the task. The reference run allowed interpreters and package managers (`python`, `python3`, `pip`, `pip3`), file viewers (`ls`, `cat`, `wc`, `grep`, `find`, `head`, `tail`), small system tools (`which`, `echo`, `pwd`) and `git`. It denied `rm`, `sudo`, `dd`, `mkfs` and `mv`.
2. Place a small CSV in the workspace. The reference repository provides `exercise_files/sales.csv` for this. Its columns are `month`, `region`, `units_sold`, `revenue` and it has 20 data rows.
3. Clear the workspace contents (not the `.git` folder if you want history kept), start the agent.

### The request

> I've put a small CSV file at `sales.csv` in the workspace. Compute summary statistics (count, mean, median and standard deviation) for each numeric column and save the results as `summary.json`. If you need any Python libraries, install them.

### What happens

Without further input the agent should: inspect the file, decide it needs a library and install it (so `pip` must be allowed), write a script, run it, write `summary.json`, and reply. Your run may keep or delete the helper script, because you did not ask for it either way. There is no progress output, so wait for the final reply.

### Check the answer yourself

Do not trust the agent's report. Compute the expected figures independently. For the reference `sales.csv` I calculated these with Python's `statistics` module:

| Column         | Count | Mean   | Median | Std dev (sample) | Std dev (population) |
| -------------- | ----- | ------ | ------ | ---------------- | -------------------- |
| `units_sold` | 20    | 161.75 | 165.0  | 33.2959          | 32.4529              |
| `revenue`    | 20    | 6470.0 | 6600.0 | 1331.8369        | 1298.114             |

Two things to watch for when you compare:

- **Sample versus population standard deviation.** A pandas `describe()` reports the **sample** value (the first column of std figures). If the agent used a different convention, the numbers will differ in the second decimal place or earlier. Neither is "wrong", but they mean different things.
- **Rounding.** Compare to a sensible number of decimals.

> These figures are my own computation on the repository's sample file. If your copy of the CSV differs, recompute.

---

## 8. What is still unsolved

| Gap                                                    | Why it matters                                                                                                                   | Where it is addressed                        |
| ------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------- |
| Commands run **directly on your machine**        | The run above installed a library into your real Python. A mistake or a hostile instruction touches your real files and network. | The sandbox section                          |
| Policy is a **name check**, not containment      | See Section 11                                                                                                                   | The sandbox section                          |
| Policy values live **in code**                   | Changing them means editing the harness                                                                                          | A later lesson moves them into a config file |
| **No progress output**                           | The agent looks frozen during long tasks                                                                                         | The observability section                    |
| Package installs have **no isolation**           | Dependencies pile up on the host                                                                                                 | The sandbox section                          |
| Output of big commands can **flood the context** | One `cat` of a large file costs thousands of tokens                                                                            | The context-management section               |

---

## 9. Final code state

```text
agent-harness/
└── harness/
    ├── agent.py             # ReAct loop, STEP_BUDGET, BUDGET_HIT_MESSAGE, system prompt with bash guidance
    ├── memory/
    │   └── agents_md.py
    └── tools/
        ├── __init__.py      # now also imports bash
        ├── registry.py
        ├── filesystem.py
        ├── git.py
        └── bash.py          # run string in shell + policy gate + timeout + output formatting
exercise_files/
└── sales.csv                # sample input for the data task
```

---

## 10. Design decisions and trade-offs

| Decision                                    | Why                                         | Trade-off                                                                                |
| ------------------------------------------- | ------------------------------------------- | ---------------------------------------------------------------------------------------- |
| General shell tool over many specific tools | No ceiling; no per-task tool building       | The model must figure out each workflow; less predictable than a fixed tool              |
| `shell=True`                              | Pipes, redirects, chaining                  | Opens command injection by the model (and anything that steers it)                       |
| `cwd=WORKSPACE`                           | Predictable starting point                  | Does not confine paths inside commands                                                   |
| 60-second timeout                           | Room for installs and downloads             | A hung command costs a minute                                                            |
| stdout + stderr combined, with a marker     | Model sees both                             | One string, not structured data                                                          |
| `[bash exit N]` and `[policy]` prefixes | Model can tell harness text from shell text | Convention only; the model could still be confused by a command that prints similar text |
| Prefer-specific-tools in the prompt         | Safer, cheaper to trace                     | A soft constraint the model may ignore                                                   |
| Step budget with a handover message         | Bounded cost, graceful stop                 | A fixed number is crude; some tasks need more                                            |
| Raise on empty final content                | Failures are visible                        | A crash in a user-facing loop; you may prefer to log and retry in production             |
| Deny beats allow                            | Fail closed                                 | An accidental entry on the deny-list blocks a needed command                             |
| First-token matching                        | Simple and readable                         | Easy to bypass (Section 11)                                                              |

---

## 11. Hardening ideas (analysis beyond the reference code)

> These points are **my own review of the code**. I have **not executed** them against the reference implementation or a live model, so treat each as a hypothesis to test in a disposable environment, never on your real machine.

1. **An allowed interpreter is an open door.** If `python` or `python3` is on the allow-list, a single allowed command can run arbitrary code (for example through its inline-code option) and call anything, including commands you denied. A first-word list cannot see inside an interpreter.
2. **Constructs the splitter does not understand.** The code splits only on `&&`, `||`, `;` and `|`. It does not parse command substitution, backticks, newlines, background `&`, or wrapper commands that launch other commands. A denied command can in principle appear somewhere the splitter never looks.
3. **Paths are not fenced.** The file tools reject paths outside the workspace; the bash tool does not. An allowed `cat` can be pointed at any file the process can read, and redirects can write wherever the process may.
4. **The model's own settings were dropped.** In the ReAct loop version of `agent.py`, the backend-specific `EXTRA_BODY` variable is still defined but none of the model calls pass it. If your backend relied on it (for example to disable a reasoning mode), the loop silently stops sending it. Check each call against your provider's documentation.
5. **Deny-list as the main defence is the weaker design.** An allow-list that is short and specific is easier to reason about than a deny-list that must anticipate every dangerous command.
6. **Real containment belongs outside the process.** Run commands in an environment where damage is limited by construction (a container with no network and a mounted workspace). That is the next section's subject.

---

## 12. Exercises

1. **Inventory your gaps.** List five requests your current agent cannot answer well and, for each, the one shell command that would. How many different tools would you have needed to build instead?
2. **Meta-tool or not?** For each of these decide whether bash is a good fit or a specific tool is better, and justify: counting lines in a file, sending an email, querying a database, editing one line in a large file.
3. **Break the output format.** Make a command write to both streams, then one that fails. Show how each appears to the model. Why is the exit marker needed?
4. **Timeout drill.** Run a command that sleeps longer than the timeout. What does the model see? Change the message to push the model toward a better next step.
5. **Budget experiment.** Set `STEP_BUDGET = 3` and give a task needing six steps. Read the handover message. Then rewrite the budget message so the number comes from the constant.
6. **Pause on purpose.** Ask for something that needs a file you have not supplied. Confirm the agent asks you instead of inventing one. Is that always what you want?
7. **Precedence proof.** Put one command on both lists and show which wins, then flip the rule in code and describe what kind of mistake it would cause.
8. **Policy fuzzing (disposable environment only).** Write ten commands that *should* be blocked and ten that should pass. Predict the result of each from reading the code, then test them in a throwaway container. Which predictions failed?
9. **Tighten it.** Replace the deny-list approach with a short allow-list for the CSV task. What is the smallest list that still completes it?
10. **Independent verification.** Run the data task twice. Compare both `summary.json` files with your own calculation. Which standard deviation convention did each use?
11. **Config file.** Move both lists into a JSON file loaded at startup. What happens if the file is missing? Decide whether to fail open or fail closed and justify it.

---

## 13. Revision cards

**Q:** Why does "add a tool for each gap" fail?
**A:** Every task exposes a new gap, so you never catch up, and the growing list of tool schemas also consumes context and confuses selection.

**Q:** Name the two industry approaches to the tool-ceiling problem.
**A:** Many specific tools (often with a shell as an escape hatch) versus a few general primitives such as read, edit and bash.

**Q:** What is a meta-tool?
**A:** A tool that lets the agent construct other tools at runtime, using them once and discarding them.

**Q:** Give the reasons bash is a strong meta-tool.
**A:** It is universal, it gives free access to installed utilities and interpreters, it composes with pipes and chaining, and models already know it well.

**Q:** What is runtime tool synthesis?
**A:** The agent composes a shell command that provides a capability missing from its tool list, runs it, and uses the output.

**Q:** Why does the bash tool use `shell=True` while git used an argument list?
**A:** Pipes, redirects and chaining need a shell to interpret them. The cost is the risk of arbitrary commands.

**Q:** What does `cwd=WORKSPACE` protect against, and what does it not?
**A:** It sets where commands start. It does not stop a command from naming paths outside the workspace.

**Q:** Why are timeouts and exit codes returned as text?
**A:** So the model can read the failure and try something else instead of the loop crashing.

**Q:** What do the `[bash exit N]` and `[policy]` brackets mean?
**A:** The text was generated by the harness, not by the shell.

**Q:** What does ReAct stand for in a harness?
**A:** Reason, act, observe, repeat: call the model, run its tools, return the results, call again until it answers in text.

**Q:** How does a ReAct loop end?
**A:** The model replies without tool calls, or the step budget is reached.

**Q:** What happens when the step budget is hit?
**A:** The harness injects a handover system message and calls the model with `tool_choice="none"` so it summarises what was done, what remains, and what to ask next.

**Q:** Why raise an error on empty final content?
**A:** A silent placeholder would hide a real fault such as a bad API response or exhausted credits.

**Q:** What is the allow-list/deny-list precedence rule and why?
**A:** Deny wins. It fails closed, matching common security systems.

**Q:** Why is a first-token policy not a security boundary?
**A:** It checks only the first word of each split segment, so allowed interpreters, unparsed shell syntax and unfenced paths can slip past it.

**Q:** When should a ReAct agent stop and ask you something?
**A:** When it lacks information only you can supply, not merely because a step finished.
