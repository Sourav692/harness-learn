# Section 8: The Context Management Layer

Your harness now has memory, web search and retrieval. All of that feeds one resource: the model's context window. Left alone, the window fills with stale search results, old tool output and repeated snippets, and the model's answers get worse and more expensive. In this section you learn why that happens and build two standard defences: **compaction** (summarise old history) and **tool-call offloading** (keep only the head and tail of big outputs).

By the end you will be able to:
- name a context engineer's three responsibilities and the five failure modes grouped under "context rot"
- explain why a larger context window does not remove the problem
- build a compactor that detects a token threshold, summarises older turns, saves the full history to disk and rebuilds a lean context
- build an offloader that intercepts oversized tool results and leaves a marker the model can follow
- describe how the two mechanisms differ, interact and fail
- run a controlled comparison of a managed and an unmanaged session

## Contents
1. [What a context engineer does](#1-what-a-context-engineer-does)
2. [The five failure modes of context rot](#2-the-five-failure-modes-of-context-rot)
3. [Compaction: the idea](#3-compaction-the-idea)
4. [Compaction: design decisions](#4-compaction-design-decisions)
5. [Compaction: the code](#5-compaction-the-code)
6. [Compaction: wiring it into the loop](#6-compaction-wiring-it-into-the-loop)
7. [Compaction: seeing it work](#7-compaction-seeing-it-work)
8. [Tool-call offloading: the idea and decisions](#8-tool-call-offloading-the-idea-and-decisions)
9. [Tool-call offloading: the code](#9-tool-call-offloading-the-code)
10. [Teaching the model about markers](#10-teaching-the-model-about-markers)
11. [Offloading: seeing it work](#11-offloading-seeing-it-work)
12. [The workshop: full context versus managed context](#12-the-workshop-full-context-versus-managed-context)
13. [Final code state](#13-final-code-state)
14. [Design decisions and trade-offs](#14-design-decisions-and-trade-offs)
15. [Limits and hardening ideas (my analysis)](#15-limits-and-hardening-ideas-my-analysis)
16. [Exercises](#16-exercises)
17. [Revision cards](#17-revision-cards)

> **Code provenance.** Code blocks are copied verbatim from the reference repository's per-lesson branches. Explanations, tables and exercises are original. Items marked "my analysis" come from reading the code, not running it. Claims the instructor made about companies or model rankings are opinions and I have left them out.

---

## 1. What a context engineer does

Everything the model sees on a given request is the **context**. Managing it is a job in its own right, with three responsibilities:

| Responsibility | Meaning | Where you are in the course |
|---|---|---|
| **Assemble** | Decide what goes into each request: system prompt, `AGENTS.md`, tool definitions, conversation history, retrieved documents, search results | Done so far, with no monitoring |
| **Manage the window** | Keep everything inside the model's fixed limit | This section |
| **Deal with context rot** | Stop the window filling with stale, noisy or repeated content that degrades answers | This section |

So far tasks were short enough that nothing needed managing. A long production session is different. You may have seen Claude's own apps show a "compacting" notice, and Claude Code has a `/compact` command. You build your own version here.

---

## 2. The five failure modes of context rot

"Context rot" is the umbrella term for five separate ways a growing context hurts the model.

| # | Failure mode | What happens | Example in your harness |
|---|---|---|---|
| 1 | **Lost in the middle** | Models attend most to the start and end of the context and least to the middle | Twenty documents injected, the relevant one is number 10 and gets missed |
| 2 | **Attention dilution** | Attention is a limited budget spread across all tokens. More tokens means less attention each | After 15 to 20 turns your system prompt is one voice among many |
| 3 | **Distractor amplification** | Irrelevant material keeps influencing the answer | Web-search noise and old bash output from many turns ago |
| 4 | **Repetition bias** | Content that appears many times is treated as important | Overlapping chunks, or one decision record recalled again and again |
| 5 | **Cost and latency** | More tokens means more money and time on every call | Real dollars per call; not rot, just arithmetic |

Notes:
- **Your layout already helps with the first.** The system prompt sits at the top and the latest user message at the bottom. Anything that grows in the middle gets the least attention.
- **A bigger window is not a cure.** The instructor's picture: enlarging a restaurant without adding waiters does not serve customers faster. More room means more tokens can be packed in, while the attention each gets stays limited.
- **Treat research findings as risks to test, not constants.** The "lost in the middle" effect has been documented in published research, but its size varies by model, and newer models may behave differently. Measure on your own model.

> The instructor also offered opinions on specific companies and model rankings. Those are dated and unverifiable, so this tutorial does not rely on them.

---

## 3. Compaction: the idea

**Compaction** shrinks a long conversation by summarising its older part and continuing with the summary. There are four steps.

1. **Detect.** Keep checking how close the context is to a limit you choose.
2. **Summarise.** Keep the system prompts and `AGENTS.md` untouched and keep the last few turns verbatim. Send the middle to a model and ask for a short summary.
3. **Offload.** Write the full original history to disk, for debugging, observability and optional later lookup.
4. **Refresh.** Continue with: system messages, then the summary, then the recent turns.

In the instructor's example a 500-unit middle section becomes about 200, so the new context is roughly two fifths of the old one. The real size of the saving depends on the session.

---

## 4. Compaction: design decisions

| Decision | Choice | Alternative |
|---|---|---|
| How to detect | **Token count**, read from the API's reported prompt tokens | Count turns (compact every N turns) |
| Threshold | **Fixed number**: 60,000 tokens (about half of a 128K window) | A percentage of the model's window, common in production |
| What to keep verbatim | **The last 3 user turns** with their tool results | More or fewer |
| Summariser | A dedicated prompt, same model | A cheaper or different model |
| Where full history goes | **`.harness/context_log.jsonl`** at the project root, gitignored | A database or per-session files |
| When it runs | **Between user turns only** | Inside the ReAct loop, which the instructor says gets confusing |
| Manual trigger | **`/compact`** command, like Claude Code | None |
| Visibility | A `[Context: X / 60,000 tokens]` line before every prompt | Silent |

If you use a model with a much larger window, raise the threshold, because you would otherwise compact far too early.

---

## 5. Compaction: the code

### Configuration

```python
# large enough that in-flight work isn't lost.
COMPACTION_KEEP_RECENT: int = 3
```

### The summarisation prompt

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

The include list suits a coding agent. For a different kind of agent, change it. The instruction to write "notes to self" and to output only the summary matters, because the text is injected as a system message.

### Message helpers
The message list is a **mixed bag**: user, system and tool entries are plain dictionaries, but assistant entries returned by the SDK are objects. Small accessors hide the difference so the rest of the code treats both alike.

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


# Path to the on-disk offload — appended to on every compaction event.
def _log_path() -> Path:
    """Absolute path to the context log; at project root under .harness/."""
    return Path(__file__).parent.parent.parent / ".harness" / "context_log.jsonl"


# Load the summarization prompt from the prompts folder once at import.
SUMMARIZATION_PROMPT = (
    Path(__file__).parent.parent / "prompts" / "compaction.txt"
).read_text()


# --- Private helpers used by Compactor.compact() below ---
#
# Defined at module scope (not as methods) because they're pure functions
# on the messages list — no state, easy to reason about in isolation.
# Placed here, above the class, so reading order matches call order:
# each helper is defined before the code that calls it.
#
# NOTE on message shapes: the messages list in agent.py is a MIXED
# sequence. User/system/tool entries are plain dicts, but assistant
# entries appended after a completion are pydantic ChatCompletionMessage
# objects (that's how the OpenAI SDK's tool_call structures survive
# round-tripping). The little accessors below hide that difference so
# the rest of the compactor can treat both uniformly.


def _msg_get(msg, field: str, default=None):
    """Read a field from a message, whether it's a dict or a pydantic object.

    Mirrors dict.get() semantics — returns the field's value if present,
    otherwise the supplied default. This is the primitive that handles the
    mixed-shape reality of the messages list (dicts for user/system/tool
    entries, pydantic ChatCompletionMessage objects for assistant entries
    that came back from the OpenAI SDK).
    """
    if isinstance(msg, dict):
        return msg.get(field, default)
    return getattr(msg, field, default)


# The three semantic accessors below are thin one-liners over _msg_get.
# We keep them because they enforce the "role and content are strings,
# never None" invariant that most call sites expect — otherwise every
# `_msg_role(msg) == "user"` comparison would have to defend against None.


def _msg_role(msg) -> str:
    """Return the role of a message ('' if missing)."""
    return _msg_get(msg, "role", "") or ""


def _msg_content(msg) -> str:
    """Return the content of a message ('' if missing or None)."""
    return _msg_get(msg, "content", "") or ""


def _msg_tool_calls(msg):
    """Return the tool_calls list of a message, or None if absent."""
    return _msg_get(msg, "tool_calls", None)

```

### Splitting the history

```python
def _split_system_head(messages: list) -> tuple[list, list]:
    """Split the leading run of system messages from the rest."""
    # The initial system messages (base prompt, AGENTS.md, etc.) are
    # loaded at session start and always come first. Find where the
    # first non-system message is; everything before is the head.
    for i, msg in enumerate(messages):
        if _msg_role(msg) != "system":
            return messages[:i], messages[i:]
    # All messages are system messages (unusual — happens if compaction
    # is called before any user turn). Return everything as head.
    return messages, []


def _split_recent(
    conversation: list, keep_recent_exchanges: int
) -> tuple[list, list]:
    """Split conversation into (recent, older) preserving message groupings.

    We count *user turns* backward from the end. Everything from the
    Nth-most-recent user turn onward is "recent"; earlier messages are
    "older". This keeps assistant responses and tool results attached
    to the user turns they belong to.
    """
    # Step 1: find the indices of user messages, walking backward.
    user_indices = [i for i, msg in enumerate(conversation) if _msg_role(msg) == "user"]

    if len(user_indices) <= keep_recent_exchanges:
        # Fewer user turns than we want to keep — nothing to compact.
        return conversation, []

    # Step 2: the split point is the index of the Nth-from-last user turn.
    split_index = user_indices[-keep_recent_exchanges]
    return conversation[split_index:], conversation[:split_index]


def _format_messages_for_summary(messages: list) -> str:
    """Render messages as text for the summarization prompt.

    Each message becomes "ROLE: content", with tool results labeled.
    Tool call blocks get flattened into a readable form. The output is
    what the summarization model sees as its input.
    """
    lines = []
    for msg in messages:
        role = _msg_role(msg).upper()
        content = _msg_content(msg)
        tool_calls = _msg_tool_calls(msg)

        # Assistant messages can include tool_calls in addition to content.
        if role == "ASSISTANT" and tool_calls:
            for tc in tool_calls:
                # A tool_call may itself be a dict or a pydantic object,
                # and its .function attribute may be either shape too.
                # _msg_get handles both at each layer.
                fn = _msg_get(tc, "function", {})
                fn_name = _msg_get(fn, "name", "")
                fn_args = _msg_get(fn, "arguments", "")
                lines.append(f"ASSISTANT (tool_call): {fn_name}({fn_args})")
            if content:
                lines.append(f"ASSISTANT: {content}")
        elif role == "TOOL":
            # Tool responses can be long; truncate for the summary input.
            display = content[:2000]
            if len(content) > 2000:
                display += "\n...[truncated]"
            lines.append(f"TOOL: {display}")
        else:
            lines.append(f"{role}: {content}")

    return "\n\n".join(lines)
```

How the split works:
- **The head** is the leading run of system messages. This is why the system prompt and `AGENTS.md` survive.
- **Recent versus older** is decided by counting **user turns** from the end. Everything from the Nth-latest user message onwards is kept. This keeps each assistant reply and its tool results attached to the user turn they belong to.
- **Tool output is cut** to 2,000 characters in the text sent to the summariser, to keep that call small.

### Saving the full history

```python
def _offload(messages: list, summary: str) -> None:
    """Append the pre-compaction messages + summary to the on-disk log."""
    log_path = _log_path()
    log_path.parent.mkdir(parents=True, exist_ok=True)

    # Convert pydantic message objects to dicts for JSON serialization.
    # Plain dicts pass through unchanged.
    def _to_dict(msg):
        if isinstance(msg, dict):
            return msg
        # Pydantic v2 objects — model_dump gives a clean dict.
        if hasattr(msg, "model_dump"):
            return msg.model_dump(exclude_none=True)
        # Fallback — string representation, last resort.
        return {"role": _msg_role(msg), "content": _msg_content(msg)}

    entry = {
        "timestamp": datetime.now(timezone.utc).isoformat(),
        "message_count": len(messages),
        "summary": summary,
        "messages": [_to_dict(m) for m in messages],
    }

    with log_path.open("a") as f:
        f.write(json.dumps(entry, default=str) + "\n")
```

One JSON object is appended per compaction event, with a timestamp, the message count, the summary and the messages themselves.

### The compactor class

```python
# --- The Compactor class ---


class Compactor:
    """Owns the compaction lifecycle: threshold check, summarize, offload, rebuild.

    A single Compactor instance lives for the whole agent session. It's
    invoked by agent.py between user turns.
    """

    def __init__(self, client: OpenAI):
        # The OpenAI client — reused for the summarization call.
        self._client = client
        # Most recent prompt_tokens seen from the model's usage field.
        # Set by agent.py after each completion call.
        self._last_token_count: int = 0

    def record_token_usage(self, prompt_tokens: int) -> None:
        """Called by agent.py after every model completion.

        Stores the count so should_compact() can check it later.
        """
        self._last_token_count = prompt_tokens

    def get_last_token_count(self) -> int:
        """Return the last-seen prompt_tokens count.

        Used by agent.py to display the current context size to the user
        before each prompt, and internally to build the before-count in
        the compaction notice.
        """
        return self._last_token_count

    def should_compact(self) -> bool:
        """True when the last-seen token count exceeded the threshold."""
        return self._last_token_count >= COMPACTION_THRESHOLD

    def approximate_char_count(self, messages: list) -> int:
        """Approximate token count of messages via character length / 4.

        Used for the display-only 'after' number in the compaction notice —
        we don't have a real usage count until the next model call runs.
        Delegates to _msg_content so the shape-awareness (dict vs pydantic
        assistant messages) stays confined to this module.
        """
        return sum(len(_msg_content(m)) for m in messages) // 4

    def compact(self, messages: list) -> list | None:
        """Run one compaction pass.

        Returns:
            The rebuilt messages list if compaction ran, or None if it
            was a no-op (nothing older to summarize, or the summarization
            model returned an empty result). Callers should treat None as
            "no work was done" — do not overwrite `messages` with it.

        Sequence:
        1. Split messages into (preserved system prompts, older, recent).
        2. Ask the model to summarize the older portion.
        3. Offload the full messages list to disk.
        4. Rebuild: system prompts + summary system message + recent.
        """
        # Step 1: partition the messages. System messages at the top of
        # the list stay verbatim (they are the base prompt, AGENTS.md,
        # MCP-usage notes, etc.). Everything else divides into "older"
        # and "recent" using KEEP_RECENT.
        system_head, conversation = _split_system_head(messages)
        recent, older = _split_recent(conversation, COMPACTION_KEEP_RECENT)

        # Step 2: if there's nothing older to summarize (session was
        # short — fewer than KEEP_RECENT user turns exist yet), signal
        # no-op to the caller. Returning the messages unchanged would
        # look like success to a caller that doesn't inspect closely.
        if not older:
            return None

        # Step 3: build the summarization payload. We send the older
        # messages as a formatted block within a single user message,
        # rather than as a real conversation, so the summarization call
        # is self-contained.
        older_as_text = _format_messages_for_summary(older)
        summarization_messages = [
            {"role": "system", "content": SUMMARIZATION_PROMPT},
            {"role": "user", "content": older_as_text},
        ]

        # Step 4: call the model for the summary. No tools passed — this
        # is a text-only call, same pattern as consolidation in 6.2.
        response = self._client.chat.completions.create(
            model=MODEL,
            messages=summarization_messages,
        )
        summary_text = (response.choices[0].message.content or "").strip()

        if not summary_text:
            # Summarization returned empty — same no-op signal, and
            # log the surprise since this shouldn't normally happen.
            print("[compactor] Summarization returned empty text. Skipping compaction.")
            return None

        # Step 5: offload the full pre-compaction messages to disk.
        # Wrapped in try/except — a disk-write failure shouldn't block
        # compaction; the summary still lets the session continue.
        try:
            _offload(messages, summary_text)
        except Exception as e:
            print(f"[compactor] Offload failed: {type(e).__name__}: {e}. Continuing anyway.")

        # Step 6: rebuild the messages. System head preserved, followed
        # by the summary as a new system message, followed by the recent
        # turns verbatim.
        summary_message = {
            "role": "system",
            "content": f"## Compacted Summary\n\n{summary_text}",
        }
        rebuilt = system_head + [summary_message] + recent

        # Step 7: reset the last-seen token count. We no longer have an
        # accurate reading — the messages list changed shape after the
        # last model call. Setting to 0 causes agent.py's pre-prompt
        # display to suppress until the next real completion updates it
        # with an accurate number. Better than showing a stale count
        # from before compaction, which confuses users into thinking
        # compaction didn't shrink anything.
        self._last_token_count = 0

        return rebuilt
```

Walkthrough:
- **`record_token_usage`** stores the latest prompt-token count reported by the API. **`should_compact`** compares it with the threshold.
- **`compact`** returns `None` when there is nothing to do (too few turns, or an empty summary). Callers must treat `None` as "no change" and not overwrite their list.
- **A failed save does not block compaction.** The summary alone is enough to continue.
- **The rebuilt list** is system head, then a system message headed "Compacted Summary", then the recent turns.
- **The stored token count resets to zero** so the display does not show a stale number from before compaction.
- **`approximate_char_count`** gives a rough "after" figure (characters divided by four). It is display only.

---

## 6. Compaction: wiring it into the loop

Four changes to `agent.py`:

1. **Create one `Compactor` per session**, outside the loop, because it keeps the last token count.
2. **Record usage** after each model call (the main call and the step-budget wrap-up call).
3. **Check before reading input.** If the previous turn crossed the threshold, compact now so the next turn starts lean. Then print the context line.
4. **Add `/compact`** for manual runs, using the same code path.

```python
def _run_compaction(compactor: Compactor, messages: list[dict]) -> None:
       before = compactor.get_last_token_count()
       new_messages = compactor.compact(messages)

       if new_messages is None:
           # No-op: not enough conversation to compact.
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
```

```python

            # Compaction check runs BEFORE reading user input. If the
            # previous turn crossed the threshold, compact now so the
            # next turn starts against a lean context.
            if compactor.should_compact():
                _run_compaction(compactor, messages)

            # Display current context size before the prompt so students 
            # can see themselves approaching the compaction threshold.
            # Suppressed on the first turn (no model call has happened
            # yet, so the count is zero and meaningless).
            current_tokens = compactor.get_last_token_count()
            if current_tokens > 0:
                print(f"[Context: {current_tokens:,} / {COMPACTION_THRESHOLD:,} tokens]")

            # 1. Get input from the user
            user_input = input("you > ").strip()

            # 2. Allow the user to leave cleanly
            if user_input in {"quit", "exit"}:
                _consolidate_memory(messages, client)
                print("Goodbye.")
                break

            # Skip empty lines without making a model call
            if not user_input:
                continue

            if user_input == "/compact":                              
                # Manual compaction — same code path as automatic, but
                # doesn't wait for the threshold. Useful for demonstrations
                # and for the user to trigger cleanup when they know the
                # context is heavy.
                _run_compaction(compactor, messages)
                continue


```

```python
                    tools=registry.get_schemas(),
                )

                if response.usage:  
                    compactor.record_token_usage(response.usage.prompt_tokens)
                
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

                    if response.usage:
                        compactor.record_token_usage(response.usage.prompt_tokens)
                    
                    message = response.choices[0].message
                    break
```

Remember to ignore the new folder in git. The repository's `.gitignore` contains the `.harness/` line (the instructor mentions correcting a mistake he made in the previous lesson's version of this line).

---

## 7. Compaction: seeing it work

The lecture's demo, with the small model used throughout:

| Step | Result |
|---|---|
| Ten scripted questions (retrieval and web searches) | Context only grew to about 13,000 tokens. The small search results did not push it much. |
| Asked for a Hacker News scraper, then a small FastAPI server | About 15,000, then about 17,000 to 18,000 |
| Typed `/compact` | "17,979 → 5,713" tokens (the second number is an estimate) |
| Asked which Python projects were worked on in the workspace | Correct answer, drawn from the summary |
| Next prompt | Token count restarted from the lower baseline |

Two honest notes:
- **Only the manual command was shown.** The instructor did not reach the 60,000 automatic threshold in the lecture. The workshop is where you push further.
- **A vague question can mislead.** Asked "what projects did we work on" without saying "in the workspace", the model searched the knowledge base instead. That is the retrieval tool's strong pull, not a compaction failure.

---

## 8. Tool-call offloading: the idea and decisions

Compaction shrinks history, but tool outputs quickly erode the gain. One bash command can dump hundreds of lines; one web search can return thousands of tokens. Most of it matters for a single turn.

Like a stack trace, a tool output usually has its useful information at the **start and end**, with filler in the middle. **Offloading** keeps the head and the tail, writes the full output to a file, and replaces the middle with a marker that tells the model where the file is.

| Decision | Choice | Reason |
|---|---|---|
| Size measure | **Characters**, converted at 4 per token | Same rough approximation used for chunking and compaction |
| Truncation | **Head and tail** kept, middle offloaded | Value usually sits at the ends |
| Files | **One file per tool call**, named `<tool>_<timestamp>` | The model can judge age and relevance |
| Where it happens | In the registry's **dispatch** function | Every tool passes through it |
| Exempt tool | **`read`** | It is how the model fetches the full file. Offloading it would loop forever. |
| Prompt changes | **Required** | Unlike compaction, the model must be told what a marker means |

### Refactor first: move the workspace path into config
The offloader needs the workspace location. Importing it from the filesystem tool would create a circular import with the registry. So the path is defined in `config.py` and the filesystem tool imports it from there.

```python
from pathlib import Path

# -- Workspace --   
# The workspace directory. All filesystem tools operate inside this;
# the sandbox bind-mounts it; the offloader writes tool outputs into
# a subdirectory (.tool_outputs/) under it.
#
# Defined here (not in filesystem.py) so other modules can import it
# without pulling in the tool registry — avoids a circular import when
# harness/context/offloader.py needs the workspace path.
WORKSPACE: Path = Path("./workspace").resolve()
WORKSPACE.mkdir(exist_ok=True)


```

```python
# -- Tool call offloading -- 
# Threshold above which a tool output gets offloaded to disk instead of
# landing fully in context. Approximate — measured in characters at a
# rough 4-chars-per-token conversion. Below this size, tool outputs pass
# through unchanged; above it, only a head and tail remain in context
# and the full output lands in workspace/.tool_outputs/.
#
# Fixed value across all tools for teaching. Production systems usually
# tune per-tool: web_search returns are designed to be ~1-2k tokens
# and a low threshold offloads all of them; bash outputs are more
# variable and a lower threshold makes sense. Same code shape — just
# a lookup table instead of one constant.
OFFLOAD_THRESHOLD_TOKENS: int = 1_000

# When an output IS offloaded, keep this many tokens at the start and
# at the end. Head + tail captures the case where value lives at
# either end (setup lines vs. summary lines). The middle is where
# bulk log output usually sits — that's what we send to disk.
OFFLOAD_HEAD_TOKENS: int = 300
OFFLOAD_TAIL_TOKENS: int = 300
```

The threshold is 1,000 tokens and the head and tail are 300 tokens each. A threshold of a million effectively turns the feature off.

---

## 9. Tool-call offloading: the code

```python
"""Tool call offloading: intercept oversized tool outputs, keep only a
head/tail in context, write the full output to disk inside the workspace.

Called from ToolRegistry.dispatch() after each tool executes but before
its result is returned to the agent. Below-threshold results pass
through unchanged; above-threshold results get truncated with a marker
pointing at the on-disk copy.

Offload files live at workspace/.tool_outputs/. That means the agent's
existing read() and list() tools reach them naturally — no allow-list,
no special resolution logic. The marker path is workspace-relative, so
it looks like every other file path the agent already knows about.
"""

from datetime import datetime, timezone
from pathlib import Path

from harness.config import (
    OFFLOAD_THRESHOLD_TOKENS,
    OFFLOAD_HEAD_TOKENS,
    OFFLOAD_TAIL_TOKENS,
    WORKSPACE
)

# Same char-to-token approximation as the RAG chunker and the Compactor.
# Not exact, but consistent across the codebase.
CHARS_PER_TOKEN = 4

# The subdirectory under WORKSPACE where offloaded outputs land. Dot-prefixed
# so a default `ls` (or list()) doesn't clutter with harness bookkeeping;
# still reachable when the agent explicitly asks for it.
OFFLOAD_SUBDIR = ".tool_outputs"

# Tools whose output is NEVER offloaded, regardless of size. The `read`
# tool goes here because:
#   1. Agent calls read() to fetch specific content it wants. Offloading
#      its output would send that content right back to disk, then the
#      agent would have to retrieve again — infinite loop of offloads.
#   2. When the agent explicitly requests file content, respect the ask.
# Extensible: add other tools here that fetch-on-demand and shouldn't
# have their outputs re-offloaded.
NEVER_OFFLOAD_TOOLS = {"read"}


def _offload_dir() -> Path:
    """Absolute path to workspace/.tool_outputs/."""
    return WORKSPACE / OFFLOAD_SUBDIR


def _tokens_of(text: str) -> int:
    """Approximate token count via characters. Same conversion as elsewhere."""
    return len(text) // CHARS_PER_TOKEN


def _make_offload_path(tool_name: str) -> Path:
    """Build a unique path for one offload event.

    Format: workspace/.tool_outputs/<tool>_<UTC-timestamp>.txt. Timestamp
    prevents collision when the same tool offloads multiple times in one
    session; tool name in the filename makes it easy to see at a glance
    which tools produced the noise.
    """
    timestamp = datetime.now(timezone.utc).strftime("%Y%m%d_%H%M%S_%f")
    return _offload_dir() / f"{tool_name}_{timestamp}.txt"


def _workspace_relative(path: Path) -> str:
    """Convert an absolute offload path to a workspace-relative string.

    This is what appears in the truncation marker and what the agent
    passes to read(). Workspace-relative paths are the convention the
    agent already uses for every other file — offload paths look the
    same, so the agent doesn't need to reason about a separate path space.
    """
    return str(path.relative_to(WORKSPACE))


def maybe_offload(tool_name: str, result: str) -> str:
    """Apply the offload policy to one tool result.

    If the result is under the threshold, return it unchanged. Otherwise,
    write the full result to disk, print a user-visible notice, and
    return a truncated version with a marker pointing at the on-disk file.

    The returned string is what lands in the agent's context.

    Exception: tools in NEVER_OFFLOAD_TOOLS pass through unchanged,
    regardless of size.
    """
    # Step 1: never-offload set check. The agent asked for read()'s
    # content explicitly; offloading it would defeat the request and
    # risk an infinite loop.
    if tool_name in NEVER_OFFLOAD_TOOLS:
        return result

    # Step 2: cheap threshold check. Below threshold → nothing to do.
    total_tokens = _tokens_of(result)
    if total_tokens <= OFFLOAD_THRESHOLD_TOKENS:
        return result

    # Step 3: build the head and tail slices. Convert token budgets to
    # character counts for slicing. Head + tail is well under the
    # threshold, so the returned string won't itself be offload-eligible.
    head_chars = OFFLOAD_HEAD_TOKENS * CHARS_PER_TOKEN
    tail_chars = OFFLOAD_TAIL_TOKENS * CHARS_PER_TOKEN
    head = result[:head_chars]
    tail = result[-tail_chars:]

    # Step 4: write the full result to disk. Wrapped in try/except — a
    # write failure shouldn't crash the tool call. If we can't offload,
    # we return the original oversized result and let the model deal
    # with it (worse than offloading, better than crashing).
    try:
        offload_path = _make_offload_path(tool_name)
        offload_path.parent.mkdir(parents=True, exist_ok=True)
        offload_path.write_text(result)
    except Exception as e:
        print(f"[offloader] Write failed: {type(e).__name__}: {e}. Passing result through.")
        return result

    # Step 5: user-visible notice. Same pattern as compaction —
    # significant harness operations print to the terminal.
    relative_path = _workspace_relative(offload_path)
    offloaded_tokens = total_tokens - _tokens_of(head) - _tokens_of(tail)
    print(
        f"[Offloaded {offloaded_tokens:,} tokens from {tool_name} output "
        f"→ {relative_path}]"
    )

    # Step 6: build the truncated string the agent will see. Marker in
    # the middle names the workspace-relative path and the exact action
    # (call read() on this path).
    marker = (
        f"\n...[TRUNCATED: {offloaded_tokens:,} tokens of output offloaded. "
        f"Full output at {relative_path}. "
        f"Call read() on this path to fetch the missing content.]...\n"
    )
    return head + marker + tail
```

Walkthrough:
- **Exemption and size check come first.** Small outputs and `read` results pass through untouched.
- **Head and tail** are slices measured in characters (1,200 each at the defaults).
- **The write is wrapped in a try block.** If saving fails, the original oversized result is returned, which is worse than offloading but better than crashing.
- **The notice** is printed for the user in the terminal, with the number of tokens moved out.
- **The marker** states the size, the workspace-relative path and exactly what to do: call `read()` on that path.
- **The location** is `workspace/.tool_outputs/`, so the existing `read` and `list` tools reach it with no special path logic.

### Hooking it into dispatch

```python
        print(_format_tool_call(name, arguments))

        # Run the tool, catching any exception so a buggy call doesn't crash the loop.
        # The model sees the error string and decides what to do next.
        try:
            result = self._tools[name].function(**arguments)
            result_str = str(result)
            return maybe_offload(name, result_str) 
        except Exception as e:
            return f"error: {type(e).__name__}: {e}"


```

Only successful results go through `maybe_offload`. An exception message is returned as before.

---

## 10. Teaching the model about markers

The instructor found that without extra rules the model misbehaved in two ways. It used the retrieval tool to look for earlier tool results (which are not in the knowledge base), and it tried to write tool results to files outside the workspace, sometimes looping. The fixes are prompt text, in two places.

### The system prompt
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
```

```text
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

```

### The retrieval tool's docstring
A tool's docstring is prompt engineering for that tool. The "do not use" list gains an item about earlier tool outputs.

```python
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
```

> **Lesson.** These rules are soft constraints. The instructor's advice is to expect some flakiness, and when a behaviour is too unreliable, add a hard constraint in the harness itself.

---

## 11. Offloading: seeing it work

| Step | Result |
|---|---|
| Asked for detailed research on transformer attention, summarised in three sentences | A web search ran. The terminal printed an offload notice (about 1,195 tokens). The answer was still good, built from the head and tail. |
| Looked in the workspace | A tool-outputs folder held a timestamped web-search file with the full text |
| Asked to quote exact wording from sources 3, 4 and 5 | The agent called `read` on the offloaded file and quoted the sources |

The agent got what it needed on demand. To disable the feature while debugging odd behaviour, raise the threshold to something huge. If your workspace is a git repository, add the tool-outputs folder to its `.gitignore`.

---

## 12. The workshop: full context versus managed context

Lecture 43 is a text page that links to a workshop file in the repository. The workshop has you run one task twice.

**The task.** Write a technical evaluation of adopting Kubernetes for a small software company, covering team readiness, migration complexity, cost, operational overhead and alternatives, using six prompts in order (five research prompts, then a synthesis).

| | Run A: baseline | Run B: managed |
|---|---|---|
| Compaction threshold | 10,000,000 (never fires) | 60,000 |
| Offload threshold | 1,000,000 (never fires) | 1,000 |

Before each run, delete the offload folder and restart the agent so the config takes effect.

**Compare four things:** context growth per turn, whether the final document is as complete and specific, rough token cost, and failure modes. For failures, look for contradictions or thin later sections in Run A, and in Run B look for wrong tool choices or confident answers built only from head and tail snippets.

**The workshop's takeaways**
- Both mechanisms have real costs: compaction spends a model call, and offloading adds retrieval friction. Turning them on always is not the answer.
- They compose without overlapping: compaction shrinks history, offloading shrinks single outputs.
- Silent failures are worse than loud ones. Context bloat is visible; a plausible answer built on a truncated snippet is not.
- Thresholds are the main knob. Production often uses a percentage of the window and different thresholds per tool.
- **Not built:** the workshop says skills-style progressive disclosure of tools was not implemented in this harness, even though the course description mentions it.

---

## 13. Final code state

```text
agent-harness/
├── .gitignore                  # + .harness/
└── harness/
    ├── config.py               # + WORKSPACE, COMPACTION_*, OFFLOAD_*
    ├── agent.py                # Compactor, /compact, context line, usage recording
    ├── context/
    │   ├── __init__.py
    │   ├── compactor.py        # detect, summarise, save, rebuild
    │   └── offloader.py        # head/tail truncation with marker
    ├── prompts/
    │   ├── compaction.txt
    │   └── system.txt          # + guidelines and marker explanation
    ├── rag/recall.py           # docstring: not for earlier tool outputs
    └── tools/
        ├── filesystem.py       # imports WORKSPACE from config
        └── registry.py         # dispatch calls maybe_offload
```

Runtime files: `.harness/context_log.jsonl` (project root) and `workspace/.tool_outputs/` (inside the workspace).

---

## 14. Design decisions and trade-offs

| Decision | Why | Trade-off |
|---|---|---|
| Token-count detection | Easy: the API reports it | Only the last call's count; a huge result can overshoot before the next check |
| Fixed threshold | One number, easy to reason about | Does not adapt across models |
| Keep last 3 user turns verbatim | In-flight work is not lost | Fewer turns summarised; recent noise stays |
| Compact between turns only | Avoids confusing the ReAct loop | Cannot rescue a single very long turn |
| Same model summarises | Simplicity | A cheaper model could cost less |
| Full history on disk | Debugging and later lookup | Grows without limit; may hold sensitive output |
| Head and tail offloading | Cheap and often enough | Silent loss if the middle mattered |
| `read` exempt | Avoids loops | A large `read` can refill the window |
| Offload inside the workspace | Existing tools reach it | Files sit in a git-tracked, shared folder |
| Prompt rules for markers | Teaches the model the protocol | Soft constraint; model may ignore it |

---

## 15. Limits and hardening ideas (my analysis)

> My own review from reading the code. I did not run it.

1. **Summaries stack up.** The rebuilt list puts the summary directly after the other system messages. On the next compaction, the head function treats that summary as part of the leading system block and keeps it, then adds a new summary after it. Summaries therefore accumulate and are never merged or re-summarised.
2. **An API failure is not caught.** The summarisation call has no error handling. A network error would propagate out of the compaction step.
3. **Memory consolidation sees less.** At quit, the memory step reviews the message list. After compaction that list holds only the summary and recent turns, so durable facts that only appeared in older turns depend on the summary or on earlier `remember` calls.
4. **The log duplicates content.** The saved record includes the whole message list each time, not only the summarised part, so the file grows quickly and repeats system messages.
5. **Sensitive data on disk.** Both the history log and the offload files hold raw tool output. Treat them as sensitive and clean them up.
6. **Every large result is offloaded.** Web search results are designed to be short, but at a threshold of 1,000 tokens nearly every search is offloaded. A per-tool threshold is more sensible.
7. **Cuts can land mid-structure.** Slicing by characters can cut inside a word, a JSON object or a table.
8. **Offload files in the workspace.** A git commit might include them, and bash in the sandbox can change them.
9. **Reading the file refills the window.** `read` output is never offloaded.
10. **The "after" figure is rough.** It ignores tool-call arguments and tool definitions. The true size appears at the next call.
11. **No quality check on summaries.** Nothing verifies that the summary kept the important facts. Add a test: plant three facts early, compact, and ask for them.

---

## 16. Exercises
1. **Name the failure.** For each symptom pick the failure mode: ignored instruction at turn 20; same decision record dominating answers; a bill that doubles; a relevant document in position 10 being missed.
2. **Layout audit.** Print your message list at turn 12. Mark which parts sit in the top, middle and bottom. Where would a new retrieved document land?
3. **Predict the split.** Given a list of messages with five user turns and `COMPACTION_KEEP_RECENT = 2`, write down which messages are summarised and which kept.
4. **Run it.** Do the ten-question demo and use `/compact`. Record before and after counts, then ask a question that depends on the summary.
5. **Plant facts.** Early in a session, tell the agent three specific facts. Compact. Ask for them. Which survived? Improve the prompt until all do.
6. **Fix stacking.** Change the compactor so a second compaction merges the old summary into the new one instead of stacking.
7. **Catch the error.** Wrap the summarisation call so a failure prints a message and leaves the history unchanged.
8. **Per-tool thresholds.** Replace the single offload threshold with a table by tool name. Choose values for `web_search`, `bash`, `git_diff` and justify them.
9. **Marker experiment.** Remove the prompt paragraph about markers and re-run the transformer-attention demo. What does the model do with the marker?
10. **Break the exemption.** Remove `read` from the never-offload set and observe what happens when the agent reads a large offloaded file.
11. **Offloading loop.** Design a test that shows whether the model uses `recall` instead of `read` after your prompt changes. Run it five times.
12. **The workshop.** Complete both runs and fill in the comparison table. State which mechanism you would keep under a 30,000-token budget, and argue it.
13. **Dynamic thresholds.** Sketch a rule that lowers the compaction threshold when tool results are large. What data does it need?
14. **Tool schemas.** Estimate the token cost of your tool definitions. At what session length does it matter?

---

## 17. Revision cards
**Q:** What are the three responsibilities of a context engineer?
**A:** Assemble the context, manage the window, and deal with context rot.

**Q:** List the five failure modes of context rot.
**A:** Lost in the middle, attention dilution, distractor amplification, repetition bias, and cost and latency.

**Q:** Why doesn't a bigger window solve attention dilution?
**A:** It lets more tokens in, but attention is still a limited budget spread over them.

**Q:** Which parts of your layout resist the "lost in the middle" effect?
**A:** The system prompt at the top and the latest user message at the bottom.

**Q:** State the four steps of compaction.
**A:** Detect, summarise, offload, refresh.

**Q:** What survives compaction verbatim?
**A:** The leading system messages (including `AGENTS.md`) and the last few user turns.

**Q:** How does the harness decide it is time to compact?
**A:** The last prompt-token count reported by the API reaches the fixed threshold (60,000).

**Q:** Why run compaction only between user turns?
**A:** Running inside the ReAct loop would be messy and could confuse the process.

**Q:** What does `compact` return when there is nothing to do?
**A:** `None`, which callers must treat as "leave the messages alone".

**Q:** Why count user turns when choosing what to keep?
**A:** It keeps each assistant reply and its tool results attached to the user turn they belong to.

**Q:** Where does the full pre-compaction history go?
**A:** Appended as one JSON line to `.harness/context_log.jsonl`.

**Q:** What problem does offloading solve that compaction doesn't?
**A:** Single large tool outputs that quickly refill the context.

**Q:** Describe what offloading leaves in context.
**A:** The head, a marker naming the file and how to read it, and the tail.

**Q:** Why is the `read` tool exempt from offloading?
**A:** It is how the model fetches the full file, so offloading it would loop and defeat the request.

**Q:** Why was the workspace path moved into config?
**A:** To avoid a circular import between the offloader and the filesystem and registry modules.

**Q:** Why add prompt rules about `recall` and `write`?
**A:** The model tried to look up earlier tool output with `recall` and to write tool results to files, sometimes in loops.

**Q:** How can you switch offloading off?
**A:** Set the threshold so high that nothing reaches it.

**Q:** Which failure is more dangerous: context bloat or answers built on truncated snippets?
**A:** The snippet failure, because the output looks correct (a silent failure).

**Q:** What did the workshop say was not built?
**A:** Skills-style progressive disclosure of tools.
