# Section 2: The Agent Harness, All the Parts

A language model is not an agent. An agent is a model plus a surrounding system that lets it act, remember, stay safe and be measured. That surrounding system is the **harness**. This section gives you a complete mental model of it: why it must exist, what its six parts are, and how they fit together.

By the end you will be able to:
- explain why a raw model cannot act, remember or verify anything on its own
- name the five gaps a harness exists to close
- describe each of the six components and what "good design" means for each
- trace one full turn of an agent through all six components
- read any real agent product (Claude Code, Cursor, Codex) as a set of these components

## Contents
1. [The raw model problem](#1-the-raw-model-problem)
2. [Coding walkthrough: watching the gaps appear](#2-coding-walkthrough-watching-the-gaps-appear)
3. [What a harness is](#3-what-a-harness-is)
4. [The six components](#4-the-six-components)
5. [How the parts connect](#5-how-the-parts-connect)
6. [Real harnesses, decomposed](#6-real-harnesses-decomposed)
7. [Design checklist](#7-design-checklist)
8. [Exercises](#8-exercises)
9. [Revision cards](#9-revision-cards)

---

## 1. The raw model problem

### What a model really does
- A large language model is a **text transformer**. It receives a sequence of tokens and produces a probability distribution over the next token, repeating until a full response exists.
- It creates no side effects, keeps no memory between calls, and sees nothing outside the prompt.
- Its intelligence is real, but its surface area is exactly **tokens in, tokens out**.

### The mental model to unlearn
Many developers treat an LLM like a library function: call it, and it *does* something. It does not. A model only **describes** doing things.

Tool calling makes this concrete. When a model "calls a function", it returns a structured description: which function, with which arguments. Your code runs it. The model never touches the function.

### The five gaps
An agent must act in the real world. The distance between "describes" and "does" shows up as five gaps:

| # | Gap | What goes wrong | What closes it |
|---|---|---|---|
| 1 | **No execution** | Cannot read a file, run a script, query a database or make an HTTP request | Tools |
| 2 | **No durable state** | Every API call is stateless; "conversation memory" is just earlier messages replayed, and it vanishes when the context fills or the session ends | Memory |
| 3 | **No fresh knowledge** | Frozen at the training cutoff; anything newer must be placed in the prompt (in-context learning) | Context and retrieval |
| 4 | **No verification** | Can claim code works but cannot run it; having another model grade it stacks one unreliable layer on another | Execution plus checks |
| 5 | **No environment** | No OS, no packages, no browser; it is a function evaluated on a GPU | Environment |

> **Remember:** execution, state, fresh knowledge, verification and environment are all *harness* responsibilities, never model responsibilities.

---

## 2. Coding walkthrough: watching the gaps appear

You can see the gaps yourself with fewer than twenty lines of Python.

### Setup
```bash
python -m venv .venv && source .venv/bin/activate
pip install openai
export OPENAI_API_KEY="your-key-here"
```
Create a folder with an `article.txt` (any text works; a short article about the printing press is a fine example) and a `demo.py`.

### The script
```python
from openai import OpenAI

client = OpenAI()

response = client.chat.completions.create(
    model="gpt-4o-mini",
    messages=[
        {
            "role": "user",
            "content": (
                "Read the file article.txt in this directory, "
                "summarize it in 3 bullets, and save the summary "
                "to summary.md."
            ),
        }
    ],
)

print(response.choices[0].message.content)
```

### Line by line
| Lines | What happens |
|---|---|
| `client = OpenAI()` | Creates an API client; it reads `OPENAI_API_KEY` from the environment |
| `client.chat.completions.create(...)` | One stateless call to the model |
| `messages=[{"role": "user", ...}]` | The *entire* input. There is no history, because there is no loop yet |
| prompt text | Asks for three actions: **read** a file, **summarize** it, **write** a file |
| `print(response.choices[0].message.content)` | Prints the model's text, the only output channel it has |

### Run it
```bash
python demo.py
```

### What you will see
The model replies that it cannot read files or touch your file system, and asks you to paste the article text. Then check the folder: **no `summary.md` exists.** Nothing happened in the real world.

Of the three requested actions, only one is something a text transformer can do:

| Action | Can the model do it? |
|---|---|
| Read `article.txt` | No (execution + environment gap) |
| Summarize text | Yes |
| Write `summary.md` | No (execution + environment gap) |

### Experiment 2: statelessness
Replace the prompt with a follow-up question and run the script again:

```python
"content": (
    "But can you at least tell me the name of the file "
    "I asked you to summarize?"
),
```
The model answers that it cannot remember previous interactions. Each call began from nothing, which is the **no durable state** gap, observed directly.

### Lessons from the demo
- The model was honest here, but models can also *claim* they performed an action they never took. Always verify side effects in the environment, not in the model's words.
- Every fix in the rest of this series is a piece of code wrapped around this one API call.

---

## 3. What a harness is

A **harness** is everything wrapped around a model that lets it act, remember, learn, verify its output and persist state. In one sentence: *the engineered system around a language model that turns its single text output channel into action, persistence and measurable behavior.*

The word comes from the safety harness a climber wears: a support system that lets someone do a risky job safely.

The definition has three verbs:

| Verb | Provided by |
|---|---|
| **Action** | An environment to act in (files, shell, sandbox, web, databases) plus tools that execute inside it |
| **Persistence** | Short-term memory (within a session) and long-term memory (across sessions) |
| **Measurable behavior** | Logs, traces and evaluations so engineers can debug and improve the system |

---

## 4. The six components

Every serious agent product has all six. If an agent misbehaves in production, one of these designs is usually the cause.

### 4.1 The loop: the orchestrator
A single model call cannot do multi-step work, so you wrap a **loop** around it.

**Basic cycle**
1. Send the prompt plus conversation history to the model.
2. Append the response to the history.
3. If the response contains a tool call, execute the tool and append its result.
4. Check the termination condition. If not met, go again.

**Good design**
- **Termination conditions.** Use one or more of: a "done" marker the model emits, a stop sequence or `finish_reason`, a **step budget** (maximum iterations), and an **error threshold**.
- **Sensible error handling.** A failing tool must not crash the loop. Catch the error and return it to the model as an observation so the model can react.
- **A shape.** The loop's architecture sets what the agent can do: ReAct (reason, act, observe), plan-and-act, multi-agent orchestrator-worker, or deep recursion such as the Ralph loop.

### 4.2 Tools: the action takers
Tools are functions the harness exposes. The model emits a structured call (name plus arguments), the harness executes it, and the loop returns the result.

**Good design**
- **Small, well-named, composable.** A `bash` tool plus `read_file` and `write_file` can do more than fifteen specialised tools.
- **Clear, structured output**, including errors, so the model can tell success from failure.
- **Right-sized.**
  - *Too granular:* `get_name`, `get_extension`, `join_name`, `read_content` just to read one file.
  - *Too monolithic:* an `analyze_web_page` tool that fetches, parses, fills forms and queries a database. When it fails, you cannot tell which step broke.

> **Principle:** composability over monoliths.

### 4.3 Context: what the model sees on every call
Because each call is stateless, everything the model needs must be packed into the prompt every time:

- system prompt
- conversation history
- retrieved documents (RAG)
- tool results
- attached files
- user-authored rules such as `AGENTS.md`, and skills

Each turn you answer one question: **"What should the model know right now?"** Answering it well is **context engineering**. It differs from prompt engineering because a prompt is written once, while context is a moving target rebuilt every turn.

**Good design**
- **Always have a system prompt.** It is the builder's control plane: who the agent is, what tools it has, what good behavior looks like in its role. A coding agent and a travel agent need different definitions of "good".
- **Keep builder and user instructions separate.** The builder writes the system prompt. The user writes files like `AGENTS.md`. Both enter the context.
- **Choose a history strategy.** *Full replay* (send everything), *compaction* (summarise older turns, optionally keeping a pointer to a file holding the full log), or *truncation*.
- **Retrieve only what this step needs.** Do not paste a whole language manual to write one pattern.

### 4.4 Environment: where tools run
Every tool with side effects needs a target: a file system for `read_file`, a shell for `bash`, a network for `fetch`, a database for `query_db`.

**Good design**
- **Bounded.** Restrict file access to a workspace (not the whole machine), restrict network access with allow or deny lists, and limit database operations (for example, no deletes). Bounding limits the blast radius of mistakes and attacks.
- **Reproducible.** Give each task a clean environment, so a failure points at the agent and not at leftover files or processes.
- **Inspectable.** You must be able to see the files created, commands run and processes spawned.

**Soft versus hard constraints**
- A **soft constraint** is an instruction in the prompt ("never delete the passwords file"). The model may ignore it.
- A **hard constraint** is enforced by the harness (the tool simply cannot delete outside the workspace). Safety belongs in hard constraints.

### 4.5 Memory: persistence
Models have no built-in memory. Anything that "remembers" does so because a harness stores and re-injects information.

| | Short-term | Long-term |
|---|---|---|
| Scope | Within one session or task | Across sessions |
| Holds | History, scratchpad notes, tool results, referenced files | User profile, preferences, project facts, pointers into a codebase |
| Fidelity | Full | Compressed (facts, embeddings) |
| Budget | Large | Small: the context window is mostly spoken for |

**Good design**
- Design the two kinds differently.
- Store durable, high-value facts. Do **not** store raw tool output or documents you can retrieve again.
- **Write triggers belong to the harness.** Decide explicitly when memory is written (end of session, after a particular tool call, on an event). Letting the model decide produces noisy memory that is impossible to debug. The model supplies *content*; the harness controls *operations*.
- **Bound retrieval.** Pull only what is relevant to the current request, never the whole store.

### 4.6 Observability: seeing what happened
Agents are non-deterministic and can run for minutes or hours. When something goes wrong you must be able to answer: *what did it do, in what order, with what inputs, and why?* The model cannot reliably report its own latency or token use, so you instrument the harness.

**Good design**
- **Log every model call:** full context, response, latency, input and output tokens. This is your ground truth.
- **Log every tool call:** arguments, result, start and end time.
- **Use traces.** One model call is a **span**. A whole session is a **trace**, tied together by a trace ID so you can replay it end to end.
- **Build evals.** A fixed set of tasks with expected outputs gives you a score. If a score drops after a change (say 0.80 to 0.65), you have a regression.
- Collect enough to pinpoint problems, but not so much that noise hides them.

---

## 5. How the parts connect

```mermaid
flowchart LR
    U[User prompt] --> L{{Loop}}
    L --> C[Context assembly]
    C --> M[Model]
    M -->|tool call| L
    L -->|dispatch| T[Tool]
    T --> E[(Environment)]
    E -->|result| L
    L --> ST[Short-term memory]
    L -.trigger.-> LT[Long-term memory]
    LT -.retrieve.-> C
    L --> O[Observability]
    M --> O
    T --> O
    L -->|done| R[Final answer]
```

One full turn:
1. The **loop** receives the prompt and asks **context engineering** to assemble the call.
2. The **model** answers. If it asks for a tool, the loop dispatches it.
3. The **tool** executes in the **environment** and produces a result.
4. The loop observes the result. It updates **short-term memory** every turn, and **long-term memory** only when a trigger fires.
5. Context is assembled again with history, relevant tool results, retrieved documents and rules, and the next call goes out.
6. This repeats until an exit condition is met.
7. **Observability** instruments the whole path and feeds dashboards such as LangSmith or Langfuse.

The loop is the coordinator: whether the agent is single or multi-agent, gathers the right context, or saves the right memories all depends on the decisions the loop makes.

---

## 6. Real harnesses, decomposed

| Component | Claude Code | Cursor | Codex |
|---|---|---|---|
| Loop | ReAct loop with completion criteria and a step budget | Chat and completion loops | Task loop inside a sandbox |
| Tools | Small set: Read, Edit, Bash, Glob, Grep, a task tool, MCP connector | File and edit actions | Read, edit, run tests, execute code |
| Context | System prompt, history, tool results, `CLAUDE.md`, file references | Rules, codebase index, open file, @-mentioned files, recent edits | Cloned repo in the sandbox |
| Environment | Your machine, with destructive operations guarded | Your IDE workspace | **Disposable sandbox container** |
| Memory | `CLAUDE.md` (can point to the `AGENTS.md` standard), layered at repo, user and system level | Rules persist across sessions; chat history is short-term | Changes returned as a pull request |
| Observability | Every tool call shown live | Visible edits | Sandbox results reviewed before accepting |

Three design bets worth noticing:
- **Claude Code** bets on a few sharp, general tools that the model composes, rather than many bespoke ones.
- **Cursor's** edge is context: rules act as the system layer, the index as retrieval, the open file as the focus, @-mentions as attachments and recent edits as history. The model is the same one everyone uses; the assembled context is what differs.
- **Codex** puts every task in a throwaway container, so running untrusted code is routine. Only the successful changes come back, as a pull request.

---

## 7. Design checklist

- [ ] Loop has a termination condition, a step budget and error-as-observation handling
- [ ] Tools are small, named clearly, composable and return structured results
- [ ] A system prompt exists and is kept separate from user-authored rules
- [ ] History strategy chosen (replay, compaction or truncation) and retrieval kept narrow
- [ ] Environment is bounded, reproducible per task and inspectable
- [ ] Safety rules are hard constraints enforced by the harness
- [ ] Short-term and long-term memory designed separately; write triggers live in the harness
- [ ] Every model call and tool call is logged, grouped into traces, with evals for key tasks

---

## 8. Exercises

1. **Gap hunt.** Pick an AI chatbot you use. Write one concrete example of each of the five gaps, and name the component that would close it.
2. **Loop on paper.** Write pseudocode for a loop with a step budget of 5, error-as-observation handling and a `DONE` stop marker.
3. **Extend the demo.** Run `demo.py` from section 2. Then make the model *lie*: ask it to "confirm you saved the file" and check the folder. Write down what you learned about trusting model claims.
4. **Right-size it.** You have `get_name`, `get_ext`, `join_name`, `read_content` and `analyze_site` (fetch, parse, fill forms, query a database). Redesign them into a composable set and justify each change.
5. **Soft versus hard.** Your agent must never delete files outside `./workspace`. Write one soft constraint and one hard constraint. Which can you trust, and why?
6. **Write triggers.** For a customer-support agent, define three long-term-memory write triggers and what each stores.
7. **Trace design.** List the fields you would log for a model-call span and for a tool-call span.
8. **Decompose a product.** Choose any agent product you know and fill in a six-row table (loop, tools, context, environment, memory, observability).

---

## 9. Revision cards

**Q:** What does a raw LLM actually produce?
**A:** A probability distribution over next tokens, which becomes text that *describes* actions.

**Q:** Name the five gaps.
**A:** No execution, no durable state, no fresh knowledge, no verification, no environment.

**Q:** Define the harness in one line.
**A:** The engineered system around a model that turns text output into action, persistence and measurable behavior.

**Q:** List the six components.
**A:** Loop, tools, context, environment, memory, observability.

**Q:** Give four ways a loop can stop.
**A:** A done marker, a stop sequence or finish reason, a step budget, an error threshold.

**Q:** What should a loop do when a tool fails?
**A:** Return the error to the model as an observation instead of crashing.

**Q:** Why prefer small composable tools?
**A:** The model can combine them for unplanned tasks, and failures are easy to localise.

**Q:** What question drives context engineering?
**A:** "What should the model know right now?"

**Q:** Soft versus hard constraint?
**A:** A prompt instruction the model can ignore versus a rule enforced by the harness.

**Q:** Who writes the system prompt, and who writes `AGENTS.md`?
**A:** The builder writes the system prompt; the user writes `AGENTS.md`.

**Q:** Why should the harness own long-term memory write triggers?
**A:** Model-chosen writes are noisy and impossible to debug.

**Q:** Span versus trace?
**A:** A span is one call; a trace groups a whole session under one trace ID.

**Q:** Why log every model call?
**A:** It is the ground truth for debugging, cost and evaluation.

**Q:** In the demo, which of read, summarize and write could the model perform?
**A:** Only summarize.
