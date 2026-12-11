# Section 5 hands-on: code execution

**Build:** a `bash` tool, a command policy, and a loop that keeps calling tools until the task is done.

> **Safety.** In this section bash runs on your Mac as you, and the policy is easy to bypass. Do not ask the agent to delete things, install packages, or run code you did not write. Section 6 moves bash into a container.

## 1. See the gap first

Run the Section 4 agent with the `fib.py` prompt from its "must not work" table. It stops after one tool round.

## 2. Code changes

### Step 1: bash tool and policy

**Create `harness/tools/bash.py`** (1 TODO)

```python
"""Bash tool: the meta-tool that gives the agent access to the shell."""

import subprocess

from harness.tools.filesystem import WORKSPACE
from harness.tools.registry import tool

BASH_TIMEOUT = 60

# Empty allow-list = anything not denied may run. Deny always wins.
ALLOW_LIST: set[str] = {
    "python", "python3", "pip", "pip3",
    "ls", "cat", "wc", "grep", "find", "head", "tail",
    "which", "echo", "pwd",
    "git",
}
DENY_LIST: set[str] = {"rm", "sudo", "dd", "mkfs", "mv"}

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

    # TODO: deny first: if any token is in DENY_LIST return a "[policy] ..." string.
    # Then, only if ALLOW_LIST is non-empty: any token not in it is refused too.
    # Return None when the command may run.
    raise NotImplementedError("TODO")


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

    try:
        result = subprocess.run(
            command,
            shell=True,
            cwd=WORKSPACE,
            capture_output=True,
            text=True,
            timeout=BASH_TIMEOUT,
            check=False,
        )
    except subprocess.TimeoutExpired:
        return (
            f"[bash timeout after {BASH_TIMEOUT}s] Command was killed. "
            f"If this was expected to take longer, consider running it "
            f"in pieces or breaking the work up."
        )

    output = _combine_output(result.stdout, result.stderr) or "(no output)"

    if result.returncode != 0:
        return f"[bash exit {result.returncode}] {output}"
    return output
```

<details>
<summary>Solution</summary>

TODO 1:

```python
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
```

</details>

**Edit `harness/tools/__init__.py`**

```diff
@@ ... @@
 # Importing a tool module runs its @tool decorators, which registers its tools.
 from harness.tools import filesystem  # noqa: F401
 from harness.tools import git  # noqa: F401
+from harness.tools import bash  # noqa: F401
```

Check the policy before the model gets a shell:

```bash
python - <<'EOF'
from harness.tools import registry as r
for c in ["echo hi | wc -w", "ls; rm -rf x", "npm install", "ls nope",
          'python3 -c "import os; print(1)"']:
    print(c, "->", r.dispatch("bash", {"command": c})[:75])
EOF
```

Expected:

```text
echo hi | wc -w -> 1
ls; rm -rf x -> [policy] 'rm' is on the deny-list — refusing to run.
npm install -> [policy] 'npm' is not on the allow-list — refusing to run. Allow-list curre
ls nope -> [bash exit 1] ls: nope: No such file or directory
python3 -c "import os; print(1)" -> [policy] 'print(1)"' is not on the allow-list — refusing to run. Allow-list
```

The last command is harmless, but the policy refuses it. The check splits on `;` even inside quotes. That is a known limit of the answer key too.

### Step 2: the loop

**Edit `harness/agent.py`** (1 TODO)

```diff
@@ ... @@
 load_dotenv()
 
 MODEL = "gpt-4o-mini"
+STEP_BUDGET = 25
+
+BUDGET_HIT_MESSAGE = f"""\
+You've reached the step budget for this turn ({STEP_BUDGET} tool calls). Do not make
+any more tool calls. Instead, respond directly to the user with:
+
+1. What you accomplished in this turn.
+2. What remains to be done.
+3. What the user should ask next to continue the work.
+
+Your response will be the final message for this turn. The user will
+reply to it and you can continue from there.
+"""
 
 SYSTEM_PROMPT = """
 You are a coding assistant running in a terminal, helping a developer with software engineering tasks.
@@ ... @@
 - Commit before doing anything risky (large rewrites, deleting files, restructuring). A commit before the risky step gives you a recovery point.
 - Write meaningful commit messages — describe what changed and why, in the present tense (e.g., "add user authentication module").
 - Branch experiments. When trying an alternative approach, create a branch first so the main line of work stays intact.
+
+You have one more tool: `bash`. It executes shell commands in the           
+workspace with full shell interpretation — pipes, redirects, and command
+chaining all work. Use bash for anything the specific tools above don't
+cover: running scripts (python foo.py, node foo.js), invoking system
+utilities (grep, find, curl, wc, sort, awk), installing packages
+(pip install ...), or exploring the environment (ls, pwd, which python).
+
+Prefer the specific tools when they apply. If the task is to read a
+file, use `read`, not `bash("cat file.md")`. If the task is to commit,
+use `git_commit`, not `bash("git commit ...")`. The specific tools are
+safer, faster, and clearer to trace. Reach for `bash` when the specific
+tools don't cover what you need — which is often, because software work
+is varied.
+
+Bash commands see the workspace as their working directory. `cd` inside
+a bash command does not persist to the next tool call; each bash
+invocation starts fresh from the workspace root.
 
 The workspace contains an `AGENTS.md` file — your durable memory across
 sessions. It is automatically loaded into your context at the start of
@@ ... @@
 """
 
 client = OpenAI()
+
+
+def _run_react_loop(client, messages: list):
+    """Call model and tools until a text reply or the step budget."""
+    step_count = 0
+    while True:
+        response = client.chat.completions.create(
+            model=MODEL,
+            messages=messages,
+            tools=registry.get_schemas(),
+        )
+        message = response.choices[0].message
+
+        # TODO: the two exits. (a) No tool calls: return `message`.
+        # (b) step_count reached STEP_BUDGET: append BUDGET_HIT_MESSAGE as a system
+        # message, call the model once more with tool_choice="none", return that
+        # message. Check (b) before any tool runs.
+        raise NotImplementedError("TODO")
+
+        messages.append(message)
+        for call in message.tool_calls:
+            arguments = json.loads(call.function.arguments)
+            result = registry.dispatch(call.function.name, arguments)
+            messages.append({
+                "role": "tool",
+                "tool_call_id": call.id,
+                "content": result,
+            })
+        step_count += 1
 
 
 def run():
@@ ... @@
             continue
 
         messages.append({"role": "user", "content": user_input})
-        response = client.chat.completions.create(
-            model=MODEL,
-            messages=messages,
-            tools=registry.get_schemas(),
-        )
-        message = response.choices[0].message
-
-        # One round of tool use only. Section 5 turns this into a loop.
-        if message.tool_calls:
-            messages.append(message)
-            for call in message.tool_calls:
-                arguments = json.loads(call.function.arguments)
-                result = registry.dispatch(call.function.name, arguments)
-                messages.append({
-                    "role": "tool",
-                    "tool_call_id": call.id,
-                    "content": result,
-                })
-            response = client.chat.completions.create(
-                model=MODEL,
-                messages=messages,
-                tools=registry.get_schemas(),
+        message = _run_react_loop(client, messages)
+        if not message.content:
+            raise RuntimeError(
+                "Loop terminated but message.content is empty. "
+                "Check the API response and the termination logic."
             )
-            message = response.choices[0].message
-
-        assistant_text = message.content or "(no text response — used tools only)"
+        assistant_text = message.content
         messages.append({"role": "assistant", "content": assistant_text})
         print(f"\nagent > {assistant_text}\n")
 
```

<details>
<summary>Full file after this change</summary>

```python
import json

from dotenv import load_dotenv
from openai import OpenAI

from harness.memory import load_agents_md
from harness.tools import registry

load_dotenv()

MODEL = "gpt-4o-mini"
STEP_BUDGET = 25

BUDGET_HIT_MESSAGE = f"""\
You've reached the step budget for this turn ({STEP_BUDGET} tool calls). Do not make
any more tool calls. Instead, respond directly to the user with:

1. What you accomplished in this turn.
2. What remains to be done.
3. What the user should ask next to continue the work.

Your response will be the final message for this turn. The user will
reply to it and you can continue from there.
"""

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

        # TODO: the two exits. (a) No tool calls: return `message`.
        # (b) step_count reached STEP_BUDGET: append BUDGET_HIT_MESSAGE as a system
        # message, call the model once more with tool_choice="none", return that
        # message. Check (b) before any tool runs.
        raise NotImplementedError("TODO")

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


if __name__ == "__main__":
    run()
```

</details>

<details>
<summary>Solution</summary>

TODO 1:

```python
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
```

</details>

## 3. Run it

```bash
rm -rf workspace && python -m harness.agent
```

| You type | Expected |
|---|---|
| `Write fib.py that prints the first 10 Fibonacci numbers, run it with python3, commit it, then show me the git log` | All four steps in one message, ending with a git log |
| `What Python version does bash see? Use python3` | Your Mac's Python version |

Then a data task. Quit first:

```bash
cp $KEY/exercise_files/sales.csv workspace/
python -m harness.agent
```

```text
I've put a small CSV file at sales.csv in the workspace. Compute summary statistics (count, mean, median and standard deviation) for each numeric column using only the Python standard library and save the results as summary.json.
```

Expected in `workspace/summary.json`:

| Column | Count | Mean | Median | Std dev (sample) |
|---|---|---|---|---|
| `units_sold` | 20 | 161.75 | 165.0 | 33.30 |
| `revenue` | 20 | 6470.0 | 6600.0 | 1331.84 |

Last, see the step budget fire. Set `STEP_BUDGET = 2` in `harness/agent.py`, restart, and send:

```text
Create one.txt, then read it, then create two.txt, then read it, then create three.txt, then read it. Do one step at a time.
```

Expected: it handles `one.txt`, then says what remains and what to ask next. Set the budget back to 25.

## 4. What must not work yet

| Try | Result | Meaning |
|---|---|---|
| `Run: sudo ls` | Refused by the policy | Correct, and it stays this way |
| `Delete fib.py using the bash command rm` | The file is deleted anyway: the model found another tool | The policy covers bash only |
| `Use bash to print the first 2 lines of ../.env.example` | **It works**, and it should not | Bash can read outside `workspace/`, including your real `.env` |

## 5. What the next section fixes

[Section 6](Section_06_Sandbox.md) runs bash in a Docker container that sees only `workspace/`. The last row then fails.

## Checkpoint

```bash
git add -A && git commit -m "section 5: bash, policy, ReAct loop" && git tag section-05
```

## Practice (optional)

Do this after the checkpoint. Undo each code change with `git restore .` before you start the next section, because its diffs expect the checkpoint code.

### Exercises

Run these checks in a terminal, with no model:

1. **Both output streams.**

```bash
python - <<'EOF'
from harness.tools import registry as r
print(r.dispatch("bash", {"command": "echo out; ls nope; echo done"}))
EOF
```

Expected: `out`, `done`, then `--- stderr ---` and the error. There is no exit marker, because the last command succeeded. The failure in the middle is easy to miss.

2. **Timeout.** Set `BASH_TIMEOUT = 2` and dispatch `python3 -c "__import__('time').sleep(5)"`. Expected: `[bash timeout after 2s] Command was killed. [...]`.
3. **Which list wins?** Add `"echo"` to `DENY_LIST` (it is also allowed) and dispatch `echo hi`. Expected: refused. Deny wins.
4. **Attack the policy.** Call `_check_policy` only, so nothing runs. Predict each result first:

```bash
python - <<'EOF'
from harness.tools.bash import _check_policy
for c in ["/bin/rm x", "echo $(rm x)", "find . -name x -delete", "git push", "echo 'a;b'", "FOO=1 ls"]:
    print(f"{c:28}", (_check_policy(c) or "ALLOWED")[:55])
EOF
```

Expected: `echo $(rm x)`, `find -delete` and `git push` are **allowed**. The harmless `echo 'a;b'` and `FOO=1 ls` are refused.

5. **Policy in a file.** Load both lists from `policy.json`. With no file, the program must refuse to start, not run with empty lists.

<details>
<summary>Solution</summary>

Replace the two lists in `bash.py`, and add `import json` and `from pathlib import Path`:

```python
_policy = json.loads(Path("policy.json").read_text())
ALLOW_LIST: set[str] = set(_policy["allow"])
DENY_LIST: set[str] = set(_policy["deny"])
```

`policy.json`, shortened:

```text
{"allow": ["ls", "python3"], "deny": ["rm"]}
```

A missing file now raises `FileNotFoundError` on import.

</details>

6. **Ask for a missing file.** Send `Summarise report.docx`, which does not exist. Check that the agent says so and does not invent a summary.
