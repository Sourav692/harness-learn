# Section 9: The Long-Horizon Execution Layer

Your harness can now keep a single session lean. That does not help when a task is too big for one pass: the agent stops at step four of seven, forgets a decision it made earlier, or the work spans several days. This section adds three mechanisms for that: a **plan file** the agent maintains, the **Ralph loop** that refuses early stops, and **subagents** that take independent work into their own context.

By the end you will be able to:
- tell the three long-horizon failure modes apart: decomposition, early stopping and incoherence
- build a plan file with a strict format, a dedicated update tool, session-start injection and periodic reminders
- build a two-stage completion check and a continuation loop that restarts from a fresh context
- build a subagent tool with its own prompt, a restricted tool set and execution logs
- explain what each mechanism costs, and where each one can fail
- run a full-stack workshop with an ablation

## Contents
1. [Long context versus long horizon](#1-long-context-versus-long-horizon)
2. [Three failure modes](#2-three-failure-modes)
3. [Planning support: design](#3-planning-support-design)
4. [Planning support: the code](#4-planning-support-the-code)
5. [Planning support: seeing it work](#5-planning-support-seeing-it-work)
6. [The Ralph loop: design](#6-the-ralph-loop-design)
7. [The Ralph loop: the code](#7-the-ralph-loop-the-code)
8. [The Ralph loop: seeing it work](#8-the-ralph-loop-seeing-it-work)
9. [Subagents: design](#9-subagents-design)
10. [Subagents: the code](#10-subagents-the-code)
11. [Subagents: seeing it work](#11-subagents-seeing-it-work)
12. [The workshop: an e-commerce API](#12-the-workshop-an-e-commerce-api)
13. [Final code state](#13-final-code-state)
14. [Design decisions and trade-offs](#14-design-decisions-and-trade-offs)
15. [Limits and hardening ideas (my analysis)](#15-limits-and-hardening-ideas-my-analysis)
16. [Exercises](#16-exercises)
17. [Revision cards](#17-revision-cards)

> **Code provenance.** Code blocks are copied verbatim from the reference repository's per-lesson branches. Explanations, tables and exercises are original. Items marked "my analysis" come from reading the code, not running it. The course's own repository calls this material "Chapter 8"; the course platform lists it as Section 9. I use the platform's numbering.

---

## 1. Long context versus long horizon

| | Long context | Long horizon |
|---|---|---|
| Question | How do I keep one session's window healthy? | How do I get a big task finished, even across sessions? |
| Symptom | Quality drops, cost rises | Agent stops early, wanders, contradicts itself |
| Tools you already have | Compaction, tool offloading | None yet |
| Tools this section adds | Subagents help here too | Plan file, Ralph loop, subagents |

Two examples of the horizon problem:
- **Across sessions.** You start work on Monday, close the terminal, and want to resume on Tuesday from where you stopped.
- **Inside one session.** The task is complex, and the agent says it is done after step five when three steps remain.

The two problems feed each other. A perfectly compacted 60,000-token session can still stop early. Fixing the horizon without managing context just fills the window with noise. You need both.

---

## 2. Three failure modes

### Decomposition failure (how the work is planned)
| Variant | What happens | Example: "REST API with auth, CRUD for posts, and tests" |
|---|---|---|
| Under-decomposition | The agent starts writing code with no plan, then restructures repeatedly | Opens `app.py` immediately, discovers auth halfway, rewrites |
| Over-decomposition | So many tiny steps that "done" loses meaning | A 47-step plan including "import Flask" |
| Wrong boundaries | Steps split by layer, forcing backtracking | "All routes", then "all auth", then "all tests" |

Better boundaries slice by resource: finish users completely, then posts, then comments.

### Early stopping (how the work is executed)
The agent declares completion mid-task. Typical forms:
- It implements authentication, tests it by hand, and says "let me know if you want more", but wrote no automated tests and left the README untouched.
- Asked to fix failing tests, it fixes one, confirms that one, and reports success.

Models tend to favour the shortest path to a plausible finish.

### Incoherence
Later actions contradict earlier ones. An error format decided at turn 3 is ignored at turn 15, leaving two formats in one codebase. A research report cites a source one way in turn 4 and the opposite in turn 20.

| Failure | Mechanism in this section |
|---|---|
| Decomposition | Plan file with a dedicated update tool |
| Early stopping | Ralph loop |
| Incoherence | Plan visible at all times, plus self-verification after major steps (the plan helps; no automatic verification is built here, see section 15) |

---

## 3. Planning support: design

| Decision | Choice | Why |
|---|---|---|
| Where the plan lives | `plan.md` in the workspace | Same idea as `AGENTS.md`: a file that survives the session |
| How it is changed | A dedicated `update_plan` tool | The generic write tool cannot edit one section of a file |
| Format | Strict markdown the harness renders itself | A guaranteed parseable format |
| Who owns what | Harness: format, injection, reminders. Model: when to plan and how to decompose | Bookkeeping is a task models skip |
| Reminders | Harness injects one every N user turns while open items exist | A hard constraint, because a prompt rule alone gets ignored |
| Session start | An existing plan is injected as a system message | The agent sees it without being told |
| Size cap | 5,000 characters injected | A good plan is a few hundred characters. A person can also paste in a huge file |
| Write guard | Writing `plan.md` with the normal write tool is refused | Forces use of `update_plan` |

The three statuses are `todo`, `done` and `blocked`.

### Configuration
```python
# -- Planning support -- 
# The name of the plan file inside the workspace. Kept as a constant
# (not user-configurable per session) so the model can be told about
# the exact filename in the system prompt.
PLAN_FILENAME: str = "plan.md"

# How often (in assistant turns) the harness injects a reminder to
# update the plan. Only fires when plan.md exists and has at least
# one open item. Same shape as compaction firing on a threshold —
# harness owns when, model owns what.
#
# Lower = more nagging but tighter plan freshness. Higher = quieter
# but more plan drift. 2 allows it to trigger constantly for updates: plans stay fresh within
# a small window of turns, without spamming every turn.
PLAN_REMINDER_INTERVAL: int = 2

# Maximum characters to inject from plan.md at session start. Plans
# rarely get near this — a normal plan is a few hundred chars. This
# just caps a pathological case (someone accidentally pipes a huge
# file into plan.md, session start would otherwise inject the whole
# thing). At 4 chars/token, ~5000 chars ≈ 1250 tokens.
PLAN_INJECTION_MAX_CHARS: int = 5000
```

The reminder interval of 2 is deliberately low so you can see it in a demo. Each reminder can cost model calls, so tune it for real work.

---

## 4. Planning support: the code

### The planning module
```python
"""Planning support: a persistent plan.md file that the agent maintains
via the dedicated update_plan tool.

The harness owns three things:
1. The plan.md format (strict markdown checkbox list)
2. The session-start injection (loads plan.md into context on turn 1)
3. Periodic update reminders (nudges the agent every N turns)

The model owns two things:
1. When to create the plan (decides a task warrants planning)
2. What tasks belong in the plan (decomposition is a model responsibility)

"""

from datetime import datetime, timezone
from pathlib import Path

from harness.config import (
    PLAN_FILENAME,
    PLAN_REMINDER_INTERVAL,
    PLAN_INJECTION_MAX_CHARS,
    WORKSPACE,
)
from harness.tools.registry import tool

# The three allowed status values. Kept as a set for O(1) validation
# and as a canonical source of truth for the status vocabulary.
VALID_STATUSES = {"todo", "done", "blocked"}

# Mapping from status to the checkbox representation. Only "done"
# gets the [x]; everything else is [ ] with the status noted inline.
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
    """Extract the task list from plan.md.

    Returns a list of {text, status, notes} dicts, one per task line.
    Handles the strict format the harness produces; malformed lines
    are skipped (defensive — if the file was manually edited into an
    invalid state, we don't crash).
    """
    tasks = []
    in_tasks_section = False

    for line in plan_text.splitlines():
        stripped = line.strip()

        # Section boundaries.
        if stripped.startswith("## Tasks"):
            in_tasks_section = True
            continue
        if stripped.startswith("## ") and in_tasks_section:
            in_tasks_section = False
            continue

        if not in_tasks_section:
            continue

        # Task line — either "- [x] text" (done) or "- [ ] text" (open).
        if stripped.startswith("- [x] "):
            tasks.append({"text": stripped[6:], "status": "done", "notes": None})
        elif stripped.startswith("- [ ] "):
            # Check for a "(blocked)" marker inline. Simple heuristic:
            # a bracketed status suffix marks non-done open items.
            text = stripped[6:]
            status = "blocked" if text.endswith(" (blocked)") else "todo"
            if status == "blocked":
                text = text[: -len(" (blocked)")]
            tasks.append({"text": text, "status": status, "notes": None})
        elif stripped.startswith("- Notes: ") and tasks:
            # Notes attach to the most recent task.
            tasks[-1]["notes"] = stripped[9:]

    return tasks


def _render_plan(goal: str, tasks: list[dict], log_entries: list[str]) -> str:
    """Render the plan.md file from its components.

    Produces the strict format the harness parses. Every write goes
    through here — the format is guaranteed correct because the harness
    controls the serialization.
    """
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
    """Return the plan.md content for session-start injection, or None if no plan.

    Caps at PLAN_INJECTION_MAX_CHARS with a truncation marker if the file is
    pathologically large. Real plans are small; this is a guard, not a common path.
    """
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
    # Step 1: validate the status. Return a clear error the model can recover from.
    if status not in VALID_STATUSES:
        return (
            f"error: invalid status {status!r}. "
            f"Valid statuses: {sorted(VALID_STATUSES)}"
        )

    path = _plan_path()

    # Step 2: load the existing plan or bootstrap a new one.
    if path.exists():
        existing_text = path.read_text()
        goal = _extract_goal(existing_text)
        tasks = _parse_tasks(existing_text)
        log_entries = _extract_log(existing_text)
    else:
        # First call — bootstrap the plan. The task text becomes the initial goal
        # if no better goal is available. This is a compromise: we don't force
        # the model to call a separate create_plan first, but we get a sensible
        # default when it doesn't.
        goal = task
        tasks = []
        log_entries = [f"{_now_iso()} — Plan created"]

    # Step 3: find or add the task. Case-sensitive exact match — same task
    # text with different capitalization is treated as different tasks
    # (avoids fuzzy-match surprise).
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

    # Step 4: render and write. The render is deterministic — every plan
    # written by update_plan is in the harness's canonical format.
    path.write_text(_render_plan(goal, tasks, log_entries))

    return f"[update_plan] {action}"
```

How it fits together:
- **Parsing is strict and forgiving.** `_parse_tasks` understands only the format the harness writes, and skips lines it cannot parse so a hand-edited file does not crash the session.
- **Rendering owns the format.** Every write goes through `_render_plan`, so the file is always in the canonical shape.
- **`update_plan` creates or updates.** If the file is missing it bootstraps one, using the first task text as the goal. If the task text matches an existing task exactly, the status changes. Otherwise a task is added.
- **A log accumulates.** Each change inserts a timestamped line at the top.
- **`has_open_items`** is the cheap question the rest of the section keeps asking.

### Refusing direct writes
```python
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
    # Step 1a: refuse AGENTS.md — memory writes must go through remember().
    if path == "AGENTS.md" or path.endswith("/AGENTS.md"):
        return (
            "[write] AGENTS.md is memory-managed. Use the `remember` tool "
            "with a category and entry instead of write()."
        )

    # Step 1b: refuse plan.md — plan writes must go through update_plan(). 
    if path == PLAN_FILENAME or path.endswith(f"/{PLAN_FILENAME}"):
        return (
            f"[write] {PLAN_FILENAME} is plan-managed. Use the `update_plan` "
            f"tool with task and status arguments instead of write()."
        )

    # Step 2: (existing logic unchanged)
    resolved = _resolve_path(path)
    resolved.parent.mkdir(parents=True, exist_ok=True)
    resolved.write_text(content)
    return f"wrote {path}"
```

### Registering the tool
```python
# Re-export the registry for convenient `from harness.tools import registry`.
from harness.tools.registry import registry

# Import each tool module for its side effects (the @tool decorators run on import).
# Add a new tool category? Add its import here.
from harness.tools import filesystem  # noqa: F401 — imported for side effects

from harness.tools import git  # noqa: F401

from harness.tools import bash # noqa: F401

from harness.tools import web_search    # noqa: F401 — imported for side effects

from harness.rag import recall    # noqa: F401 — imported for side effects

from harness.planning import update_plan
```

### Session-start injection and the reminder counter
```python
from harness.planning import (
    load_plan_for_injection,
    has_open_items,
    build_reminder_message,
)
```

```python
        # Session-start plan injection — same shape as AGENTS.md loading above.
        # If workspace/plan.md exists, inject its contents as a system message
        # so the agent sees the current plan on turn 1 without asking.
        plan_content = load_plan_for_injection()
        if plan_content is not None:
            messages.append({
                "role": "system",
                "content": f"## Current plan (from workspace/plan.md)\n\n{plan_content}",
            })

            print(f"[Loaded plan.md into context: {len(plan_content):,} chars]")

        # Track turns since the last planning reminder was fired. 
        # Per-session state — must persist across all turns of the outer loop,
        # not reset each iteration. Increments on each user turn; resets to 0
        # when a reminder fires.

        turns_since_reminder = 0
```

```python
            # Fire the planning reminder if the interval has elapsed AND
            # plan.md has open items. Prepended as a system message so it
            # arrives ahead of the ReAct loop's first model call this turn.
            turns_since_reminder += 1
            if turns_since_reminder >= PLAN_REMINDER_INTERVAL and has_open_items():
                messages.append({"role": "system", "content": build_reminder_message()})
                
                print(f"[Planning reminder injected — {turns_since_reminder} turns since last]")
                turns_since_reminder = 0
```

### The soft rules in the system prompt
```text
- ALWAYS call update_plan(task, status) when you complete a step or   
  subtask on a multi-step task. This is how the harness knows work has
  progressed. Skipping this call leaves the plan stale and misleading.
- NEVER use write() on plan.md directly. That call will be refused.
  Use update_plan(task, status[, notes]) for every plan state change.
- For any multi-step task, create the initial plan on your first turn
  of work by calling update_plan for each initial subtask (status="todo"
  by default). Don't wait to be prompted.
```

Notice the split: the prompt asks the model to maintain the plan (soft constraint), and the reminder plus the write guard back it up (hard constraints).

---

## 5. Planning support: seeing it work

The lecture's demo prompt asked for a small Flask API with project setup, a users endpoint with CRUD, token-based auth and pytest tests.

| Observation | What the instructor showed |
|---|---|
| Plan creation | The agent called `update_plan` several times to create `plan.md` before coding |
| Progress | He kept the file open beside the terminal and watched checkboxes flip as work completed |
| Result | A fully ticked plan and a working API with tests |

Note two honest points:
- The captions render the auth type as "judge-based", which is a transcription error for the token standard. I read it as JWT from context.
- He attributed the ticking to the reminders. See section 15 (item 1): reading the code suggests the reminder counter may not have reached its threshold in a single-prompt demo, so the system-prompt rules may have done the work. I did not run it.

---

## 6. The Ralph loop: design

The Ralph loop is a hook on the moment the agent says it is finished. The harness, not the agent, decides whether it really is.

| Decision | Choice | Reason |
|---|---|---|
| Who judges | The harness. The system prompt is not changed | The model is the thing being judged |
| Check 1 (cheap) | Does `plan.md` still have open items? | No model call needed |
| Check 2 (expensive) | A model call asks whether the goal is met | Catches "plan ticked but goal not met" |
| Order | Cheap first, semantic second | Save money |
| Trigger | **User-invoked** with `/ralph` | An automatic version caused regressions: ordinary chats triggered it, and it looped when the agent asked the user a question |
| On continuation | Clear the whole message list, rebuild the starting context (system prompt, `AGENTS.md`, plan), inject `continue` | Fresh attention, with persistent state kept in files |
| Cap | 10 continuations | Prevent runaway loops |
| Evaluator model | Configurable, same model by default | A cheaper model may do |
| Bad evaluator output | Treat as done | Never loop on a parse failure |
| Goal | The last non-command user input | Not every message is a goal |

> The lecture says the goal comes from the input that caused the plan to be created. The code instead uses the last substantive input. I follow the code.

### Configuration
```python
# -- Ralph loop --  
# Maximum number of times Ralph will force continuation within a single
# user turn. When hit, Ralph prints a warning and returns control to
# the user instead of forcing again.
#
# Same shape as STEP_BUDGET for the ReAct loop — a hard cap that
# prevents runaway loops when the agent genuinely can't complete
# some task. Tune down if forced continuations are wasting spend;
# tune up if you're doing genuinely long multi-step work and hitting
# the cap prematurely.
RALPH_MAX_CONTINUATIONS: int = 10

# The synthetic user message injected when Ralph forces continuation.
# Chosen to be minimal — the agent already sees the plan via
# session-start injection, so "continue" is enough to kick off the
# next ReAct loop iteration.
RALPH_CONTINUATION_PROMPT: str = "continue"

# Model used for Ralph's semantic evaluation. Same as MODEL by default;
# separated in case you want to use a cheaper/faster model for
# evaluation (the semantic check is a short, structured call — a
# smaller model often works fine here).
RALPH_EVAL_MODEL: str = MODEL

# Prompt for the semantic evaluator. Structured output (DONE / NOT_DONE
# prefix) makes Ralph's parsing trivial.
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

---

## 7. The Ralph loop: the code

### The module
```python
"""Ralph loop: detect polite agent stops mid-task, evaluate whether the
goal is met, force continuation in a fresh context if work remains.

Two-stage evaluation:
1. Cheap check — does plan.md have open items? If yes, work remains.
2. Expensive check — semantic evaluation via model call. Catches the
   "plan looks done but the goal isn't" case.

When Ralph decides to force continuation, it doesn't just inject a
message — it clears the context entirely, re-runs session-start
bootstrap (which loads plan.md and AGENTS.md), and injects a synthetic
'continue' user message. The persistent state survives; the polluted
context does not.
"""

from harness.config import (
    RALPH_MAX_CONTINUATIONS,
    RALPH_EVAL_MODEL,
    RALPH_EVAL_PROMPT,
)
from harness.planning import has_open_items, load_plan_for_injection


def _summarize_recent(messages: list, max_chars: int = 2000) -> str:
    """Produce a compact summary of the last few turns for Ralph's semantic check.

    Not a full compaction — just enough context for the evaluator to judge
    whether the goal was met. Takes the last N assistant messages and
    truncates.
    """
    # Grab the last few assistant messages — they contain the agent's
    # claimed work. Skip tool results (too verbose for this purpose).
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
    """Ask the model whether the goal has been met.

    Returns (is_done, reason). Reason is for logging/debugging.
    """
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

    # Unexpected format — treat as done to avoid looping on parse failures.
    # Log the anomaly so it can be diagnosed.
    print(f"[Ralph] Unexpected eval response format: {answer[:200]!r}. Treating as DONE.")
    return True, "eval response malformed"


def is_goal_met(client, goal: str, messages: list) -> tuple[bool, str]:
    """Two-stage evaluation: plan-check first, semantic check second.

    Returns (is_done, reason). Reason is for logging/debugging.
    """
    # Stage 1: cheap check. If plan.md has open items, we're definitely
    # not done — no need for the model call.
    if has_open_items():
        return False, "plan.md has open items"

    # Stage 2: expensive check. Plan claims completion; verify semantically.
    return _semantic_check(client, goal, messages)


def should_fire(goal: str | None) -> bool:
    """Ralph fires only when explicitly invoked via /ralph AND when a
    substantive user goal has been captured.

    In the user-invoked design, the gate isn't plan.md existence — it's
    whether Ralph was actually asked to run. This function is called
    from the /ralph command handler in agent.py to guard against the
    edge case where the user typed /ralph with no prior task.

    The plan.md existence check happens in the command handler (which
    refuses invocation entirely if no plan exists), not here.
    """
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

- **`_summarize_recent`** takes up to three recent assistant texts, skipping tool output, and cuts the result to 2,000 characters.
- **`_semantic_check`** makes one model call and reads a `DONE:` or `NOT_DONE:` prefix.
- **`is_goal_met`** runs the plan check, then the semantic check.
- **`should_fire`** is a leftover from a refactor and now only checks that a goal exists. The instructor says so himself.
- The remaining functions only build messages.

### Refactoring the agent file
To let Ralph rerun the loop, the instructor extracted two helpers from `run()`. The same helper now builds the starting messages for a new session and for a Ralph restart, so the two cannot drift apart.

```python
# <---- NEW HELPER
def _build_initial_messages() -> list[dict]:                              
    """Build the messages list for a fresh session.

    Contains: system prompt, AGENTS.md, and (if it exists) plan.md.
    Called once at session start by run(), and once per forced
    continuation by the /ralph command handler.

    Extracted so the two callers share exactly the same bootstrap —
    no drift between "start of session" and "Ralph reset."
    """
    agents_md = load_agents_md()

    messages = [
        {"role": "system", "content": SYSTEM_PROMPT},
        {"role": "system", "content": agents_md},
    ]

    # Session-start plan injection (from 8.2).
    plan_content = load_plan_for_injection()
    if plan_content is not None:
        messages.append({
            "role": "system",
            "content": f"## Current plan (from workspace/plan.md)\n\n{plan_content}",
        })
        print(f"[Loaded plan.md into context: {len(plan_content):,} chars]")

    return messages

# <---- NEW HELPER
def _run_react_loop(client, messages: list, compactor: Compactor):        
    """Run the ReAct loop until a polite stop or step budget hit.

    Returns the final assistant message. Does NOT print the message —
    the caller does that, so the caller controls when 'agent > ...'
    appears relative to Ralph decisions.

    Extracted from the inline loop that lived in run() so /ralph can
    invoke it repeatedly across forced continuations.

    Terminates when either:
      (a) the model emits a text response with no tool calls, or
      (b) STEP_BUDGET rounds pass and the harness forces a summary.
    """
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

        # Polite stop: no tool calls, model produced text.
        if not message.tool_calls:
            return message

        # Step budget hit: force a summary and return the summary message.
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

        # Continue: append the tool_calls message, dispatch each call, append results.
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

# <---- NEW HELPER
def _run_ralph(client, messages, compactor, goal, continuation_prompt):   
    """Run Ralph until the goal is met or the continuation cap is hit.

    Called by the /ralph command handler. Each iteration:
    1. Runs the ReAct loop
    2. Prints the assistant response
    3. Evaluates whether the goal is met (plan-check + semantic check)
    4. If not met, rebuilds context from scratch and injects the
       continuation prompt as a fresh user message

    Guarantees clean handoff back to the caller — the caller can
    resume the normal REPL loop without any leftover Ralph state.
    """
    continuation_count = 0
    while True:
        # Run one full ReAct loop cycle.
        message = _run_react_loop(client, messages, compactor)

        # Guard against empty content (from 3.3, unchanged discipline).
        if not message.content:
            raise RuntimeError(
                "Loop terminated but message.content is empty. "
                "This shouldn't happen — check the API response and the "
                "termination logic."
            )

        assistant_text = message.content
        messages.append({"role": "assistant", "content": assistant_text})
        print(f"\nagent > {assistant_text}\n")

        # Evaluate whether the goal is met.
        is_done, reason = is_goal_met(client, goal, messages)
        if is_done:
            print(f"[Ralph] Goal met: {reason}")
            return

        # Not done — force continuation, subject to the cap.
        continuation_count += 1
        if continuation_count > RALPH_MAX_CONTINUATIONS:
            print(build_cap_hit_notice(RALPH_MAX_CONTINUATIONS))
            return

        print(build_continuation_notice(continuation_count, reason))

        # Rebuild context from scratch — attention reset.
        # Persistent state (plan.md, AGENTS.md) survives via
        # _build_initial_messages. Inject the continuation prompt
        # (either the default or the user's override) as a user message.
        messages.clear()
        messages.extend(_build_initial_messages())
        messages.append({"role": "user", "content": continuation_prompt})

```

```python
    try:
        messages = _build_initial_messages()

        # Track turns since the last planning reminder was fired.
        # (from 8.2, unchanged)
        turns_since_reminder = 0
				
		# <---- NEW SESSION STATE
				
        # Track the most recent substantive user input.                   
        # Used as the goal when /ralph is invoked. Non-command user
        # messages update this; command messages (/ralph, /compact,
        # quit, exit) do not. Starts as None — /ralph is refused
        # until a real task has been sent.
        last_substantive_input: str | None = None

        print(
            "Agent ready. Type 'quit' or 'exit' to leave. "
            "Type /compact to force compaction. "
            "Type /ralph [instruction] to hand execution to the Ralph loop.\n"
        )
```

### The `/ralph` command
```python
			# <---- NEW BLOCK
						
            # /ralph command handling.                                    
            # Syntax:
            #   /ralph               -> use default continuation prompt
            #   /ralph <instruction> -> use <instruction> as continuation prompt
            #
            # Refuses in two cases:
            #   (a) no plan.md exists (need a plan for the fast-path check)
            #   (b) no substantive input has been sent (no goal to evaluate against)
            if user_input == "/ralph" or user_input.startswith("/ralph "):
                # Guard 1: refuse if no plan exists.
                if load_plan_for_injection() is None:
                    print(build_no_plan_refusal())
                    continue

                # Guard 2: refuse if no substantive input to serve as goal.
                if not ralph_should_fire(last_substantive_input):
                    print(build_no_goal_refusal())
                    continue

                # Parse optional per-invocation continuation prompt.
                if user_input == "/ralph":
                    continuation_prompt = RALPH_CONTINUATION_PROMPT
                else:
                    continuation_prompt = user_input[len("/ralph "):].strip()
                    if not continuation_prompt:
                        continuation_prompt = RALPH_CONTINUATION_PROMPT

                # Hand execution to Ralph. This runs the ReAct loop
                # repeatedly with forced continuations until the goal
                # is met or the cap is hit. Uses last_substantive_input
                # as the goal — the plan.md contents are read fresh
                # inside is_goal_met each iteration.
                _run_ralph(
                    client,
                    messages,
                    compactor,
                    goal=last_substantive_input,
                    continuation_prompt=continuation_prompt,
                )
                continue
						
			# <---- MODIFIED (added last_substantive_input tracking)
            # 3. Regular user input (not a command).                      
            # Update last_substantive_input so /ralph can use it as goal.
            last_substantive_input = user_input
            messages.append({"role": "user", "content": user_input})
```

```python
            # Fire the planning reminder if the interval has elapsed AND
            # plan.md has open items.
            # (from 8.2, unchanged)
            turns_since_reminder += 1
            if turns_since_reminder >= PLAN_REMINDER_INTERVAL and has_open_items():
                messages.append({"role": "system", "content": build_reminder_message()})
                print(f"[Planning reminder injected — {turns_since_reminder} turns since last]")
                turns_since_reminder = 0
						
			# <---- MODIFIED (was ~30 lines of inline ReAct code; now delegates to _run_react_loop)
            # Run one ReAct loop cycle for this turn.                     
            # Behavior is unchanged from 8.2 — same tool dispatch, same
            # step budget handling, same token accounting. The loop just
            # lives in a helper now so /ralph can invoke it repeatedly.
            message = _run_react_loop(client, messages, compactor)

            # Guard against empty content (from 3.3, unchanged discipline).
            if not message.content:
                raise RuntimeError(
                    "Loop terminated but message.content is empty. "
                    "This shouldn't happen — check the API response and the "
                    "termination logic."
                )

            assistant_text = message.content
            messages.append({"role": "assistant", "content": assistant_text})
            print(f"\nagent > {assistant_text}\n")

    finally:
        # Tear down the sandbox no matter how run() exits.
        # (from 5.x, unchanged)
        print("Stopping sandbox...")
        sandbox.stop()
        print("Sandbox stopped.")


if __name__ == "__main__":
```

Behaviours to notice:
- `/ralph` is refused if there is no plan or no earlier task.
- Text after `/ralph` becomes the continuation prompt, not the first message. See section 15 (item 1).
- Normal turns update `last_substantive_input`; commands do not.

---

## 8. The Ralph loop: seeing it work

| Step | Result |
|---|---|
| Prompt | A Flask blog API with user registration, token auth, posts, nested comments, validation, structured errors, a database, pinned requirements, pytest edge cases and a README, with "plan first, don't execute" |
| Plan | The agent produced a ten-task plan and stopped to ask for review |
| `/ralph now execute... don't ask for confirmation` | Ralph fired about six times (counted aloud by the instructor) |
| End | All tasks ticked, then a "goal met" message |
| Evidence | The instructor opened the generated models, routes, auth, tests and README |

The ten-task plan is the kind an agent can abandon at task four. Ralph kept it going to the end.

Remember what this does not show: nothing here proves the generated tests pass. See section 15.

---

## 9. Subagents: design

A subagent is a child of the main agent with its own context, its own system prompt and a limited tool set. It does one task and returns a summary.

| Decision | Choice | Reason |
|---|---|---|
| Role | Worker, not orchestrator | Keep it simple |
| Tools denied | `spawn_subagent`, `update_plan`, `remember` | No recursion, and the parent owns the plan and memory |
| Workspace | **Shared** with the parent | Simple. The instructor says Claude Code uses git worktrees when isolation is needed (his statement, not checked) |
| Execution | **Sequential** | Avoids concurrency work. Running in a thread pool is left to you |
| Prompt | A short, dedicated worker prompt | The parent prompt is large |
| Mechanism size | Thin: no compaction, no planning of its own | Syncing a full clone is hard |
| Budget | 15 tool rounds (the parent has 25) | A bigger task should have been split |
| Logs | One JSONL file per subagent | Inspect what happened after the fact |
| Parent guidance | One system-prompt rule: delegate independent tasks, do dependent ones yourself | Soft constraint |

### Configuration
```python
# -- Subagent spawning --    
# Step budget for subagents. Deliberately smaller than the parent's
# STEP_BUDGET (25) — subagents doing one focused task shouldn't need
# many rounds. If a subagent hits this cap, its task was likely too
# large and should have been broken into smaller subtasks by the
# parent's decomposition.
SUBAGENT_STEP_BUDGET: int = 15

# Default set of tool names exposed to subagents. Excludes:
#   - spawn_subagent (no recursive spawning)
#   - update_plan (parent owns the plan)
#   - remember (parent owns memory)
#
# Individual spawn_subagent() calls can override this via the `tools`
# parameter for tasks that need a narrower set.
SUBAGENT_DEFAULT_TOOLS: list[str] = [
    "read", "write", "list", "mkdir", "delete",
    "git_status", "git_diff", "git_add", "git_commit", "git_log", "git_checkout",
    "bash",
    "web_search",
    "recall",
]

# Directory where per-subagent execution logs are written. Each
# subagent gets its own JSONL file containing the full messages
# list — for post-hoc inspection when a subagent's summary needs
# to be debugged.
SUBAGENT_LOG_DIR: Path = Path(".harness/subagents").resolve()
```

### The worker prompt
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

---

## 10. Subagents: the code

```python
"""Subagent spawning: the parent agent delegates independent subtasks
to child agents with isolated context, shared sandbox, and a subset
of tools.

Each subagent runs its own ReAct loop against the shared workspace,
produces a summary string, and terminates. The parent gets the summary
as a tool result — never sees the subagent's tool calls or intermediate
reasoning.

Subagents deliberately lack: spawn_subagent (no recursion),
update_plan (parent owns the plan), remember (parent owns memory).
"""

import json
from datetime import datetime, timezone
from pathlib import Path

from dotenv import load_dotenv
from openai import OpenAI

# Load .env before any module-level OpenAI() instantiation. This module
# is imported by harness/tools/__init__.py before agent.py's own
# load_dotenv() runs — so we can't rely on the entrypoint having loaded
# env for us. Idempotent: safe to call even if agent.py already loaded it.
load_dotenv()

from harness.config import (
    MODEL,
    SUBAGENT_STEP_BUDGET,
    SUBAGENT_DEFAULT_TOOLS,
    SUBAGENT_LOG_DIR,
)
from harness.tools import registry
from harness.tools.registry import tool

# Loaded once at module import — same pattern as the parent's SYSTEM_PROMPT.
SUBAGENT_SYSTEM_PROMPT = (
    Path(__file__).parent / "prompts" / "subagent.txt"
).read_text()

# The synthetic system message injected when a subagent hits its step budget.
# Same shape as the parent's BUDGET_HIT_MESSAGE but scoped to worker context.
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
    # Keep only alphanumerics and spaces; collapse whitespace to hyphens.
    safe = "".join(c if c.isalnum() or c.isspace() else " " for c in text)
    safe = "-".join(safe.split())
    return safe[:max_len].lower() or "task"


def _write_execution_log(task: str, messages: list) -> Path:
    """Write the subagent's full messages list to .harness/subagents/{...}.jsonl.

    Returns the path for inclusion in the parent-visible summary — students
    can inspect the log to see exactly what the subagent did.
    """
    SUBAGENT_LOG_DIR.mkdir(parents=True, exist_ok=True)
    filename = f"{_now_iso()}_{_slugify(task)}.jsonl"
    path = SUBAGENT_LOG_DIR / filename

    with path.open("w") as f:
        for msg in messages:
            # Serialize each message. Handle both dict and pydantic-object
            # shapes (same defensive pattern as the Compactor from 7.2).
            if isinstance(msg, dict):
                f.write(json.dumps(msg) + "\n")
            else:
                # Pydantic model — use .model_dump() to get a plain dict.
                f.write(json.dumps(msg.model_dump()) + "\n")

    return path


def _get_subagent_tool_schemas(tool_names: list[str]) -> list[dict]:
    """Filter the full registry down to only the specified tool names.

    The registry has all tools registered; subagents get to see only
    the subset we expose. This is the mechanism that prevents subagents
    from calling spawn_subagent, update_plan, or remember — those tools
    exist but simply aren't in the subagent's schemas list.
    """
    all_schemas = registry.get_schemas()
    return [s for s in all_schemas if s["function"]["name"] in tool_names]


def _run_subagent_react_loop(
    client: OpenAI,
    messages: list,
    tool_schemas: list[dict],
    tool_names: set[str],
) -> str:
    """Run the ReAct loop for a subagent. Returns the final summary text.

    Similar to the parent's _run_react_loop from 8.3, but:
    - Uses SUBAGENT_STEP_BUDGET (smaller cap)
    - Only dispatches tools in tool_names (subagent's restricted set)
    - Returns the assistant's final text directly, not the message object
    """
    step_count = 0
    while True:
        response = client.chat.completions.create(
            model=MODEL,
            messages=messages,
            tools=tool_schemas,
        )
        message = response.choices[0].message

        # Polite stop — subagent has produced its summary.
        if not message.tool_calls:
            summary = message.content or ""
            # Append the summary to messages so the execution log
            # contains the complete trajectory (including the final
            # response the parent will see).
            messages.append({"role": "assistant", "content": summary})
            return summary

        # Step budget hit — force a summary and return it.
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
            # Append the summary so the log contains the complete trajectory.
            messages.append({"role": "assistant", "content": summary})
            return summary

        # Continue: append the message, dispatch each tool call, append results.
        messages.append(message)
        for call in message.tool_calls:
            # Extra guard: even though tool_schemas is filtered, defense in
            # depth — if the model somehow calls a tool not in tool_names,
            # return an error rather than dispatching it. This prevents any
            # bug in the schema filter from allowing recursion.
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


# Client is instantiated fresh per spawn_subagent call. Sharing the
# parent's client would work too, but instantiation is cheap and this
# keeps the subagent's execution self-contained.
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
    # Resolve the tool list — either the caller's override or the default.
    tool_names = tools if tools is not None else SUBAGENT_DEFAULT_TOOLS
    tool_schemas = _get_subagent_tool_schemas(tool_names)

    # Bootstrap the subagent's messages: subagent-specific system prompt +
    # the task as the initial user message. No AGENTS.md, no plan.md —
    # the subagent is scoped to its one task.
    messages = [
        {"role": "system", "content": SUBAGENT_SYSTEM_PROMPT},
        {"role": "user", "content": task},
    ]

    print(f"[Subagent spawning: {_slugify(task, max_len=60)}]")

    try:
        # Run the subagent's ReAct loop to completion.
        summary = _run_subagent_react_loop(
            _client, messages, tool_schemas, set(tool_names)
        )

        # Persist the execution log for post-hoc inspection.
        log_path = _write_execution_log(task, messages)

        step_count = sum(
            1 for m in messages
            if (isinstance(m, dict) and m.get("role") == "tool")
               or (not isinstance(m, dict) and getattr(m, "role", None) == "tool")
        )
        print(f"[Subagent completed: {step_count} tool calls, log at {log_path}]")

        return summary

    except Exception as e:
        # Any exception during subagent execution — API error, tool
        # dispatch failure, etc. — surfaces to the parent as an error
        # string rather than crashing the parent's session.
        print(f"[Subagent failed: {e}]")
        return f"[error] Subagent failed with exception: {e}"
```

Walkthrough:
- **`_get_subagent_tool_schemas`** filters the registry, so the model only sees allowed tools. A second guard in the loop refuses a call to any tool outside the allowed set.
- **The loop mirrors the parent's loop** but returns text, uses the smaller budget and appends its final answer so the log is complete.
- **`spawn_subagent`** builds a two-message start (worker prompt and the task), runs the loop, writes the log and returns the summary as the tool result.
- **Failures become strings.** Any exception returns an error message instead of crashing the parent.

### Wiring it in
```python
# Re-export the registry for convenient `from harness.tools import registry`.
from harness.tools.registry import registry

# Import each tool module for its side effects (the @tool decorators run on import).
# Add a new tool category? Add its import here.
from harness.tools import filesystem  # noqa: F401 — imported for side effects

from harness.tools import git  # noqa: F401

from harness.tools import bash # noqa: F401

from harness.tools import web_search    # noqa: F401 — imported for side effects

from harness.rag import recall    # noqa: F401 — imported for side effects

from harness.planning import update_plan

from harness.subagents import spawn_subagent
```

```text
- For plan tasks that are genuinely independent (no shared state with   
  other subtasks, no ordering constraints, no cross-task dependencies),
  spawn a subagent to handle each rather than doing them sequentially
  in your own context. This keeps your context lean and lets each task
  run with fresh attention. For tasks that DO have dependencies (e.g.,
  "given what you learned from the previous task..."), execute them
  yourself in-context.
```

---

## 11. Subagents: seeing it work

| Step | Result |
|---|---|
| Prompt | Three independent technical evaluations (Kubernetes, GraphQL, event sourcing), plan first, don't execute yet |
| Plan | Three tasks |
| `/ralph now execute... each evaluation is independent` | The agent spawned three subagents one after another and ticked the plan, adding short notes |
| Logs | The instructor opened the three JSONL logs under `.harness/subagents` |

The parent never saw the research steps, only three summaries. The instructor was briefly unsure the agent would delegate, because it updated the plan first. It did delegate.

---

## 12. The workshop: an e-commerce API

Lecture 48 is a text page linking to a workshop file in the repository. I read the file; I did not run it.

**The task.** Build an e-commerce API: users with token auth, admin-only product management, orders that check and deduct stock, no payments, tests with at least four edge cases, pinned requirements and a README.

**Main run**
1. Ask for a plan only, and review it. Expect eight to twelve tasks. Push back if tasks are too coarse or too tiny.
2. Run `/ralph now execute, several tasks are independent`.
3. Expect 5 to 15 minutes and roughly 3 to 10 continuations.

**Inspect five artifacts:** the final `plan.md` (the log and notes), the subagent logs, the offloaded outputs folder, the compaction log, and the built project (run its tests).

**Ablations**
- Same task, but tell the agent not to spawn subagents. Compare the parent's context size, compaction events, time and result quality.
- Same task without `/ralph`, continuing by hand. Count your own turns.

**Reflection questions:** which mechanism did the most work; where did the model surprise you; when would you disable each; what if a subagent summary is wrong; what if the plan itself is wrong; which mechanism would you cut.

**Takeaways from the workshop**
- The layers compose, with the earlier context mechanisms acting as safety nets.
- Every mechanism has a cost, so the opt-in `/ralph` design matters.
- Files on disk are the durable record, and debugging means reading them.
- **Ralph checks structure, not substance.** It does not confirm that tests pass.
- Behaviour varies between runs; the mechanisms rely on structural signals rather than exact model output.

---

## 13. Final code state

```text
agent-harness/
└── harness/
    ├── config.py              # + PLAN_*, RALPH_*, SUBAGENT_*
    ├── agent.py               # helpers, /ralph, reminder counter, plan injection
    ├── planning.py            # plan file, update_plan, reminders
    ├── ralph.py               # two-stage completion check
    ├── subagents.py           # spawn_subagent
    ├── prompts/
    │   ├── system.txt         # + planning and delegation rules
    │   └── subagent.txt       # worker prompt
    └── tools/
        ├── __init__.py        # + update_plan, spawn_subagent
        └── filesystem.py      # write refuses plan.md
```

Runtime files: `workspace/plan.md` and `.harness/subagents/*.jsonl`.

---

## 14. Design decisions and trade-offs

| Decision | Why | Trade-off |
|---|---|---|
| Plan in a file | Survives sessions and context resets | Lives in the shared workspace |
| Strict format | Reliable parsing | Rigid, exact-match task names |
| Harness reminders | The model forgets bookkeeping | Extra model turns, noise |
| User-invoked Ralph | Avoids regressions | You must remember to use it |
| Two-stage check | Save the model call when open items exist | Semantic step trusts the agent's own account |
| Fresh context per continuation | Resets attention | Details not in files are lost |
| Continuation cap | Stops runaway loops | May stop short of the goal |
| Shared workspace for subagents | Simple | Subagents can overwrite each other's files |
| Sequential subagents | No concurrency problems | No time saved |
| Short worker prompt | Focus | Less guidance for edge cases |
| Logs on success only | Simple | A crash loses the trajectory |

---

## 15. Limits and hardening ideas (my analysis)

> From reading the code. I did not run it, so treat these as hypotheses to test.

**Planning**
1. **The reminder may not fire in a one-prompt demo.** The counter increases once per user turn, not per model step, and the interval is 2. A single prompt gives a count of 1. The config comment says "assistant turns", which disagrees with the code.
2. **The status line never changes.** The renderer always writes "in progress", and nothing deletes the plan when every task is done, although the lecture describes both.
3. **Blocked tasks count as open**, so reminders (and Ralph) keep pushing on them.
4. **Exact-match names.** A reworded task becomes a second task.
5. **The goal is the first task's text.**
6. **An unused function.** The empty-plan helper is never called.
7. **The injected plan is a snapshot.** Later changes are visible only through tool results.

**Ralph**
1. **The typed instruction may not be sent first.** `/ralph <text>` stores the text as the continuation prompt. The first loop runs on the existing history, which ends with the agent's earlier message. The text is sent only after the first "not done" verdict. This matches the demo, where Ralph fired once at the very start.
2. **The goal text can be misleading.** After a plan-first request, the goal contains "don't start executing yet".
3. **Only the plan and files survive a restart.** After clearing, the model sees the plan and `continue`, nothing else.
4. **The summary keeps the wrong end.** It cuts the combined text from the end, so the newest of the three messages is the first to be lost.
5. **The evaluator call has no error handling.**
6. **A blocked task burns the whole cap.**
7. **A question to the user looks like unfinished work**, the problem the instructor hit with an automatic version.
8. **Ralph does not run tests.** It can accept a plausible claim.

**Subagents**
1. **The tool restriction can be bypassed.** A tool list supplied by the model replaces the default list. If it passes the denied names, they are allowed. Intersect it with the default list instead.
2. **Unknown names are silently ignored.** The subagent may end up with no tools.
3. **Shared files.** Write, delete and checkout are all allowed on the same workspace.
4. **Failure loses the log.** The log is written only after success. A malformed tool-argument string ends the subagent.
5. **No token accounting.** The parent's compactor does not see child usage.
6. **Only the model setting.** There is no separate subagent model, though the lecture suggests one.
7. **Summaries are unchecked.** The parent trusts them.
8. **A long summary may be offloaded** in the parent, because tool results go through the offloader.

---

## 16. Exercises
1. **Classify.** For five agent failures you have seen, name the mode: decomposition, early stopping or incoherence.
2. **Rewrite a bad plan.** Take a 40-step plan and a 3-step plan for the same task. Produce a 8-to-10 task plan sliced by resource.
3. **Read the format.** Write by hand a plan file that the parser accepts, then one that it half-skips.
4. **Test the reminder.** Add a print in the counter and run one prompt and then three prompts. When does the reminder fire?
5. **Fix item 2 above.** Make the status line follow the checkboxes, and delete or archive the plan when all tasks are done.
6. **Fuzzy matching.** Allow a near-duplicate task name to update the existing task. What new failures does that cause?
7. **Predict Ralph.** For a ten-task plan, an agent that does two tasks per run, and a cap of 10, how many continuations occur?
8. **Fix the first message.** Make `/ralph <text>` send the text as the first user message. Does it change the demo?
9. **Better goal.** Capture the goal as the input that first created the plan. Compare to the existing rule on three conversations.
10. **Evaluator test.** Give the evaluator a falsely finished project. Does it say NOT_DONE? Try with the evidence of a failing test run added.
11. **Add real verification.** Add a third stage that runs the test command and only declares done on success.
12. **Subagent bypass.** Call the spawn tool with a tool list that names `update_plan`. Confirm the bypass, then fix it.
13. **Collisions.** Make two sequential subagents edit the same file. What happens? Design a worktree-style fix.
14. **Parallel version.** Run subagents in a thread pool. List what must now be synchronised.
15. **Workshop ablations.** Do the two ablations and write the numbers in a table.
16. **Cut one.** Decide which mechanism you would remove, and defend it.

---

## 17. Revision cards
**Q:** How does long horizon differ from long context?
**A:** Long context is about one session's window. Long horizon is about finishing big tasks, possibly across sessions.

**Q:** Name the three horizon failure modes.
**A:** Decomposition failure, early stopping and incoherence.

**Q:** Give three kinds of decomposition failure.
**A:** Under-decomposition, over-decomposition and wrong boundaries.

**Q:** Why does the plan live in a file?
**A:** It survives session ends and context resets.

**Q:** Why a dedicated `update_plan` tool?
**A:** The generic write tool cannot edit one section; the dedicated tool keeps a strict format and bootstraps the file.

**Q:** Who owns what in planning?
**A:** The harness owns format, injection and reminders. The model owns when to plan and the decomposition.

**Q:** Why does the harness send plan reminders?
**A:** Models tend to skip bookkeeping when it is only a prompt rule.

**Q:** What are the three plan statuses?
**A:** `todo`, `done` and `blocked`.

**Q:** What does Ralph check first and why?
**A:** Whether the plan has open items, because it needs no model call.

**Q:** What does Ralph's second check do?
**A:** Asks a model whether the goal is truly met, answering `DONE` or `NOT_DONE`.

**Q:** Why is Ralph user-invoked?
**A:** Automatic firing disturbed normal conversations and could loop on questions to the user.

**Q:** What happens on a forced continuation?
**A:** The message list is cleared, rebuilt from the system prompt, `AGENTS.md` and the plan, and `continue` is injected.

**Q:** Why a continuation cap?
**A:** To stop runaway loops when the agent cannot finish.

**Q:** What does Ralph not check?
**A:** Whether the work actually works, such as tests passing.

**Q:** What is a subagent?
**A:** A child agent with its own context, prompt and limited tools that returns a summary.

**Q:** Which tools do subagents lack by default?
**A:** `spawn_subagent`, `update_plan` and `remember`.

**Q:** Why are subagents run one after another here?
**A:** To avoid concurrency management; parallel running is possible but harder.

**Q:** What does the parent see of a subagent's work?
**A:** Only the returned summary.

**Q:** Where can you inspect what a subagent did?
**A:** In its JSONL log under `.harness/subagents`.

**Q:** Which workshop lesson is the most important?
**A:** Ralph verifies structure, not substance, so real verification needs tests or an evaluation harness.
