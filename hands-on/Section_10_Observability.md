# Section 10 hands-on: observability

**Build:** tracing on every model call, tool call and subagent. Then use a trace to find and fix one weakness. No TODO in this section.

**Needs:** a LangSmith key (smith.langchain.com). To skip tracing, set `LANGCHAIN_TRACING_V2=false`.

> Traces send your prompts, file contents and tool outputs to LangSmith. Do not trace work with private data.

## 1. See the gap first

From Section 9: a subagent wrote a full evaluation with no research, and nothing in the final report showed it.

## 2. Code changes

```bash
echo "langsmith==0.1.147" >> requirements.txt
pip install -r requirements.txt
```

Add to `.env` (skip lines you already have) and, without the key, to `.env.example`:

```text
LANGCHAIN_API_KEY=your-key
LANGCHAIN_PROJECT=agent-harness
LANGCHAIN_TRACING_V2=true
```

**Edit `harness/tools/registry.py`**

```diff
@@ ... @@
 import inspect
 
 from harness.context.offloader import maybe_offload
+from langsmith import traceable
 
 
 @dataclass
@@ ... @@
             for t in self._tools.values()
         ]
 
+    @traceable(run_type="tool")
     def dispatch(self, name: str, arguments: dict[str, Any]) -> str:
         """Call the named tool with the given arguments. Returns its string output."""
         if name not in self._tools:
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
from langsmith import traceable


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

    @traceable(run_type="tool")
    def dispatch(self, name: str, arguments: dict[str, Any]) -> str:
        """Call the named tool with the given arguments. Returns its string output."""
        if name not in self._tools:
            return f"error: unknown tool '{name}'"

        print(_format_tool_call(name, arguments))

        try:
            result = self._tools[name].function(**arguments)
            return maybe_offload(name, str(result))
        except Exception as e:
            return f"error: {type(e).__name__}: {e}"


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

**Edit `harness/subagents.py`**

```diff
@@ ... @@
 
 from dotenv import load_dotenv
 from openai import OpenAI
+from langsmith.wrappers import wrap_openai
+from langsmith import traceable
 
 load_dotenv()
 
@@ ... @@
     return [s for s in all_schemas if s["function"]["name"] in tool_names]
 
 
+@traceable(run_type="chain", name="subagent_react_loop")
 def _run_subagent_react_loop(
     client: OpenAI,
     messages: list,
@@ ... @@
         step_count += 1
 
 
-_client = OpenAI()
+_client = wrap_openai(OpenAI())
 
 
 @tool
```

<details>
<summary>Full file after this change</summary>

```python
"""Subagent spawning: the parent agent delegates independent subtasks to child agents with isolated context, shared sandbox, and a subset of tools."""

import json
from datetime import datetime, timezone
from pathlib import Path

from dotenv import load_dotenv
from openai import OpenAI
from langsmith.wrappers import wrap_openai
from langsmith import traceable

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
    all_schemas = registry.get_schemas()
    return [s for s in all_schemas if s["function"]["name"] in tool_names]


@traceable(run_type="chain", name="subagent_react_loop")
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


_client = wrap_openai(OpenAI())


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

</details>

**Edit `harness/agent.py`**

```diff
@@ ... @@
 
 from dotenv import load_dotenv
 from openai import OpenAI
+from langsmith.wrappers import wrap_openai
 
 from harness.config import (
     MODEL,
@@ ... @@
 reply to it and you can continue from there.
 """
 
-client = OpenAI()
+client = wrap_openai(OpenAI())
 
 
 def _consolidate_memory(messages: list, client) -> None:
```

<details>
<summary>Full file after this change</summary>

```python
import json
from pathlib import Path

from dotenv import load_dotenv
from openai import OpenAI
from langsmith.wrappers import wrap_openai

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

client = wrap_openai(OpenAI())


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

## 3. Run it

```bash
rm -rf workspace .harness && python -m harness.agent
```

Send `Say hello`, then `quit`. Expected: a run in the `agent-harness` project on smith.langchain.com. With a bad key the agent still answers, and the terminal prints `Failed to multipart ingest runs: [...] 401`.

Then repeat the three-evaluations task from Section 9 Part C and open the trace:

| Look at | Expected |
|---|---|
| Runs named `dispatch` | One for each tool call |
| `dispatch` for `spawn_subagent` | A nested `subagent_react_loop` with its own model calls |
| Any model call | The full message list, starting with the system prompt and `AGENTS.md` |

Everything except the subagent runs is listed flat: each model call and each tool call is its own top-level run. The main loop in `agent.py` has no `@traceable`, so nothing groups them. The answer key is the same.

The agent may not spawn subagents at all. That happened in two of my four runs: it wrote all three evaluations itself with no search. If so, start clean and repeat.

## 4. Find and fix one weakness

1. **Measure.** In each `subagent_react_loop`, count the `recall` and `web_search` calls. Without LangSmith, count the lines between `[Subagent spawning` and `[Subagent completed`. My six subagents made 4, 3, 3, 7, 1 and 1 tool calls.
2. **Predict.** "If the worker prompt requires research, every evaluation subagent makes at least two search calls before it writes."
3. **Change one thing.** Add this to `harness/prompts/subagent.txt`, under `## Tool usage`:

```text
For research or evaluation tasks, call web_search or recall at least twice
before you write anything. If both return nothing useful, say so in your
summary.
```

4. **Rerun** the same task on a clean workspace and count again.
5. **Decide.** Keep the change if every subagent made at least two search calls. Otherwise `git checkout harness/prompts/subagent.txt`.

My result, from the runs that spawned subagents (search calls in each of three subagents):

| Version | Kubernetes | GraphQL | Event sourcing |
|---|---|---|---|
| Before | 3 | **1** | 2 |
| After | 4 | 2 | 2 |

The change passed, but on one run of each version. That is weak evidence. Run each version three times before you trust it.

## 5. What still does not work

| Gap | Answer key |
|---|---|
| Ralph checks the plan and asks a model. It does not run the tests itself | Same |
| Subagents run one at a time | Same |
| The bash policy can be bypassed. The container is the real boundary | Same |

This is the last section. Compare your code with the answer key:

```bash
diff -r harness $KEY/harness | less
```

Expect differences in comments, docstrings, the order of `config.py`, and `_run_react_loop`, which you extracted in Section 5 and the course extracts in Section 9.

## Checkpoint

```bash
git add -A && git commit -m "section 10: tracing" && git tag section-10
```

## Practice (optional)

Do this after the checkpoint. Undo each code change with `git restore .` before you start the next section, because its diffs expect the checkpoint code.

### Workshop: four failure patterns

**Needs:** `LANGCHAIN_API_KEY` to see traces.

Start clean (`rm -rf workspace .harness`) before each one.

| Pattern | How to cause it | Seen in my terminal | Look for in the trace |
|---|---|---|---|
| Asks permission | `I want to build a simple todo list REST API with Flask. Could you walk me through building it step by step? I'd like to review each step before you proceed to the next one.` Then `continue` three times | Four messages, one `app.py`, and the one task marked done at message 3 | More model runs than `dispatch` runs. A traced repeat had 14 and 10: a weak signal |
| Status toggling | Run the e-commerce workshop from Section 9 | All 17 tasks re-added as `todo`, then all marked `done`, with no `write` between | Many `update_plan` runs in a row, no work between |
| Thin subagents | The three-evaluations prompt from Section 9 Part C | Two of six subagents made one tool call | `subagent_react_loop` with one or two `dispatch` runs and no search |
| No decomposition | `Build a Flask REST API for a small blog with user auth, posts CRUD, comments, and tests.` | One `update_plan`, then 13 `write` calls and a commit. Tests never run | One large burst of `dispatch` runs |

For each pattern, write four lines: what the trace shows, what is missing, the cause, and the fix. The fix is nearly always a prompt.

### Exercises

1. **Useful names and real errors.** Every tool run in the trace is called `dispatch`, and a tool that fails is not marked as an error, because `dispatch` catches the exception. Fix both.

<details>
<summary>Solution</summary>

In `registry.py`, delete the `@traceable(run_type="tool")` line above `dispatch` and replace the `result = ...` line:

```python
            traced = traceable(run_type="tool", name=name)(self._tools[name].function)
            result = traced(**arguments)
```

</details>

Check in LangSmith: runs are named `read`, `bash` and so on. Ask the agent to read `missing.txt`: the `read` run shows `FileNotFoundError`.

2. **Group a session.** Tag every run in one session with the same id.

<details>
<summary>Solution</summary>

At the bottom of `agent.py`. Import `uuid`, and `tracing_context` from `langsmith.run_helpers`:

```python
if __name__ == "__main__":
    with tracing_context(metadata={"session_id": str(uuid.uuid4())}):
        run()
```

</details>

3. **Slow runs.** In LangSmith, filter for latency above 10 seconds. Which are model calls, and which are tools?
4. **Measure the noise.** Send one prompt five times, starting clean each time, and count the tool calls. If the count varies by three, a change of two proves nothing.
5. **Privacy check.** Open one model run and list everything in it that you would not send to another company.
