# Section 3: Designing the Harness Conversation Loop

This is where you start building. You will set up the project, write the smallest possible conversation loop, learn how to swap the model backend by configuration, and add a system prompt. Then you will deliberately try to break the result so you know exactly what to build next.

By the end you will be able to:
- scaffold a clean Python project for a harness
- write a stateful conversation loop and explain why it "remembers"
- switch between model providers using only environment variables
- write a system prompt that does a defined job, and distinguish soft from hard constraints
- list, with evidence, what a bare loop cannot do and which layer fixes each gap

## Contents
1. [What you are building](#1-what-you-are-building)
2. [Step 1: Project setup](#2-step-1-project-setup)
3. [Step 2: The bare conversation loop](#3-step-2-the-bare-conversation-loop)
4. [Step 3: Swapping the model backend](#4-step-3-swapping-the-model-backend)
5. [Step 4: The system prompt](#5-step-4-the-system-prompt)
6. [Step 5: Mapping the gaps](#6-step-5-mapping-the-gaps)
7. [Final code state](#7-final-code-state)
8. [Design decisions and trade-offs](#8-design-decisions-and-trade-offs)
9. [Exercises](#9-exercises)
10. [Revision cards](#10-revision-cards)

---

## 1. What you are building

A terminal chat program with one job: take a line from you, call a model with the **full history**, print the reply, and repeat.

It deliberately has **no tools, no file access, no long-term memory and no streaming**. The loop you write here is the foundation. Every later section improves it, so keep it small and clear.

| Included now | Not included yet |
|---|---|
| Multi-turn history replay | Tools |
| System prompt | File access |
| Model backend chosen by config | Long-term memory, streaming |
| Clean exit on `quit` / `exit` | ReAct pattern (comes in the code-execution section) |

---

## 2. Step 1: Project setup

### Folder layout
```text
agent-harness/
├── .env.example
├── .env              # your real keys; never committed
├── .gitignore
├── README.md
├── requirements.txt
└── harness/
    ├── __init__.py   # marks the package; intentionally empty for now
    └── agent.py      # entry point
```
The `harness/` package will grow one sub-module per layer (tools, memory and so on), each exported from here.

### Create the environment
```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
```
Always activate the virtual environment *before* installing dependencies.

### Dependencies
Two packages are enough to begin: the OpenAI Python SDK and `python-dotenv` for credentials.

`requirements.txt`
```text
openai>=1.50.0
python-dotenv>=1.0.0
```
```bash
pip install -r requirements.txt
```

### Credentials
Commit an example file, keep the real one private.

`.env.example`
```text
# Copy this file to .env and fill in your real key.
# .env is gitignored and will never be committed.
OPENAI_API_KEY=sk-your-key-goes-here
```
```bash
cp .env.example .env     # then paste your real key into .env
```
Add a `.gitignore` that excludes `.env`, virtual environments, Python caches and editor or OS noise, so secrets never reach version control.

### Smoke test
Before writing any harness code, prove that your setup can reach the model.

`smoke.py`
```python
import os
from dotenv import load_dotenv
from openai import OpenAI

load_dotenv()

client = OpenAI()

response = client.chat.completions.create(
    model="gpt-4o-mini",
    messages=[{"role": "user", "content": "Say 'setup works' and nothing else."}],
)

print(response.choices[0].message.content)
```
```bash
python smoke.py
```
Expected: the model prints "Setup works." (capitalisation and the full stop can vary, since models are non-deterministic). Once this passes, delete `smoke.py`; it has done its job.

> **Checkpoint:** if the smoke test fails, fix the key, the virtual environment or the network now. Nothing later will work otherwise.

---

## 3. Step 2: The bare conversation loop

### The idea
An agent is a `while` loop wrapped around a stateless model. The model never remembers anything; **you create the illusion of memory by replaying the whole conversation on every call.**

Each turn:
1. Read a line from the user.
2. Append it to the history as a `user` message.
3. Call the model with the *entire* history.
4. Append the reply to the history as an `assistant` message.
5. Print the reply and repeat.

### The code
`harness/agent.py`
```python
import os
from dotenv import load_dotenv
from openai import OpenAI

load_dotenv()

MODEL = "gpt-4o-mini"

client = OpenAI()

def run():
    """Run the agent's conversation loop until the user quits."""

    # The conversation history. This is the entire memory of the agent.
    # Every turn, we append to it and send the whole thing to the model.
    messages = []

    print("Agent ready. Type 'quit' or 'exit' to leave.\n")

    while True:

        # 1. Get input from the user
        user_input = input("you > ").strip()

        # 2. Allow the user to leave cleanly
        if user_input in {"quit", "exit"}:
            print("Goodbye.")
            break

        # Skip empty lines without making a model call
        if not user_input:
            continue

        # 3. Append the user's message to the history
        messages.append({
            "role": "user",
            "content": user_input
        })

        # 4. Call the model with the full conversation so far
        response = client.chat.completions.create(
            model=MODEL,
            messages=messages,
        )

        # 5. Extract the assistant's reply
        assistant_message = response.choices[0].message.content

        # 6. Append the assistant's reply to the history
        messages.append({"role": "assistant", "content": assistant_message})

        # 7. Show the user
        print(f"\nagent > {assistant_message}\n")


if __name__ == "__main__":
    run()
```

### Walkthrough
| Part | Purpose |
|---|---|
| `load_dotenv()` | Loads variables from `.env` so the SDK finds your key |
| `MODEL = "gpt-4o-mini"` | Small, fast and cheap: a good default for iterating |
| `messages = []` | The conversation history; it **is** the agent's entire memory |
| `input(...).strip()` | Reads and trims the user's line |
| `quit` / `exit` check | Clean exit; `break` leaves the loop |
| empty-line check | Skips blank input without paying for a model call |
| append user message | History must stay in chronological order |
| `create(model=..., messages=messages)` | One stateless call that receives everything so far |
| `choices[0].message.content` | The API returns one choice here, so index zero |
| append assistant message | Skip this and the next call sees an incomplete conversation |
| `if __name__ == "__main__"` | Lets you run the file directly |

### Run it
Run it as a module from the project root:
```bash
python -m harness.agent
```

Try this conversation:
```text
you > Hello, my name is Sam.
you > What's my name?
```
The model answers correctly. **It does not remember.** The first message is simply sent again inside the history, so the model reads your name in the same conversation. Memory here is replay.

### Why this matters later
This history list is your **short-term memory**. As the harness grows you will stop replaying everything blindly and start *constructing* the input deliberately. That is context engineering.

---

## 4. Step 3: Swapping the model backend

You will sometimes want a stronger model, or an open-weight one. Many providers expose an OpenAI-compatible API, so the same SDK works if you change the **API key, base URL and model name**. Make the choice in configuration, not code.

### Add the optional settings
`.env.example`
```text
# Copy this file to .env and fill in your real key.
# .env is gitignored and will never be committed.
OPENAI_API_KEY=sk-your-key-goes-here

# Kimi (Moonshot) configuration — optional side-lesson alternative  
# Leave KIMI_API_KEY empty to stay on OpenAI.
# Set both to switch the agent to Kimi K2.6.
KIMI_API_KEY=
KIMI_BASE_URL=https://api.moonshot.ai/v1
```

### Select the backend at startup
In `harness/agent.py`, replace the two lines that defined `MODEL` and `client` with:
```python
# Decide which backend to use based on which key is set in .env.
# This is a configuration-time choice — change .env, not code.
if os.getenv("KIMI_API_KEY"):
    MODEL = "kimi-k2.6"
    client = OpenAI(
        api_key=os.getenv("KIMI_API_KEY"),
        base_url=os.getenv("KIMI_BASE_URL"),
    )
    # K2.6 supports thinking and non-thinking modes. We disable thinking
    # to keep response shape identical to OpenAI — no reasoning_content
    # to handle, no preservation requirements in multi-turn dispatch.
    EXTRA_BODY = {"thinking": {"type": "disabled"}}
else:
    MODEL = "gpt-4o-mini"
    client = OpenAI()  # Reads OPENAI_API_KEY from environment, default base URL.
    EXTRA_BODY = {}
```
and pass the extra setting to the call:
```python
        response = client.chat.completions.create(
            model=MODEL,
            messages=messages,
            extra_body=EXTRA_BODY
        )
```

### Why each detail exists
| Detail | Reason |
|---|---|
| Choice keyed off `KIMI_API_KEY` | Leave it empty to stay on OpenAI; set it to switch. No code edits |
| `base_url` | Points the same SDK at a different provider |
| `thinking: disabled` | The model supports a reasoning mode. Turning it off keeps the response shape identical to OpenAI and avoids handling reasoning content and extra token use. Enable it only in a lesson that needs it |
| `extra_body` | SDK escape hatch for provider-specific fields; ignored when empty |

### Verify the swap
Run `python -m harness.agent`, say hello, ask "what's my name?", then ask "what model are you and which provider made you?" The answer should name the provider you configured.

### Choosing a model: cost
Cost depends on provider pricing at the time you read this, so **check current prices**. The reference repository records these approximate figures as of June 2026 (USD per million tokens):

| Model | Input | Output |
|---|---|---|
| gpt-4o-mini | $0.15 | $0.60 |
| Kimi K2.6 | $0.95 | $4.00 |
| GPT-5.4 | $2.50 | $15.00 |
| GPT-5.5 | $5.00 | $30.00 |
| Claude Sonnet 4 | $3.00 | $15.00 |
| Claude Opus 4.7/4.8 | about $8.00 | about $40.00 |

Practical reading: `gpt-4o-mini` is the cheapest option for learning. The alternative backend is cheaper than top-tier frontier models, so it is a good choice when a lesson needs frontier-level capability. If you can host an open-weight model locally, usage costs you nothing beyond hardware.

---

## 5. Step 4: The system prompt

### Where it lives
A system prompt is just another entry in the `messages` list with `"role": "system"`. It goes **first**, before any user message. Because the whole list is resent every turn, the system message is seen on every single call, so a good line becomes durable behaviour and a bad line becomes durable noise. Treat it as engineering, not decoration.

### The four jobs of a system prompt
| Job | What it does | Example |
|---|---|---|
| **Identity** | Who the model is and where it operates | "You are a coding assistant running in a terminal." |
| **Capabilities** | Tools and resources available | "You have access to a `read_file` tool and a `bash` tool." |
| **Constraints** | What it must not do or must treat carefully | "Never run destructive commands without explicit confirmation." |
| **Output conventions** | How responses are formatted | "Use fenced code blocks with the language tag." |

You do not need all four in every harness. A simple chatbot may need only identity; a coding agent needs all four. For every sentence, ask **which job is this doing?** and delete sentences that do none.

### Soft versus hard constraints
| | Soft constraint | Hard constraint |
|---|---|---|
| Enforced by | Natural language in the prompt | Harness code |
| Example | "Never delete files without confirmation." | The harness exposes no `delete_file` tool |
| Weakness | Can be forgotten, misread by a new model version, or overridden by adversarial input | None of those: it is structural |
| Use for | Default behaviour and style | Anything critical or irreversible |

> **Rule of thumb:** soft constraints shape default behaviour; hard constraints decide what the agent is capable of at all. Much later work converts soft constraints into hard ones.

A cautionary example: a multi-agent pipeline silently skipped a mandatory step because the model hallucinated that step's result and marked it "passed". Instructions did not prevent it. Only a code-level hook that verified the step really happened did.

### The first system prompt
Each sentence has a job:
| Sentence | Job |
|---|---|
| "You are a coding assistant running in a terminal, helping a developer…" | Identity and context; shapes tone and assumed expertise |
| "Be concise… minimal explanation unless they ask for more." | Output convention; counters the model's default verbose, tutorial-style answers |
| "When returning code, use fenced code blocks and specify the language." | Output convention for formatting |
| "You do not currently have access to any tools…" | Capabilities and constraints; a soft rule standing in for a missing hard rule |

The last sentence is only a stopgap. The *real* guarantee is that the harness has **no tools yet**, so the model cannot act no matter what it claims.

### The change
```python
SYSTEM_PROMPT = """
You are a coding assistant running in a terminal, helping a developer with software engineering tasks.

Be concise. Prefer short, direct answers over long ones. When the user asks for code, return the code with minimal explanation unless they ask for more.

When returning code, use fenced code blocks and specify the language.

You do not currently have access to any tools — you cannot read files, run commands, or modify anything on the user's system. If the user asks you to do something that would require a tool, say so plainly and suggest they describe the relevant content directly.
"""
```
Then start the history with it instead of an empty list:
```python
    messages = [{"role": "system", "content": SYSTEM_PROMPT}]
```
The history now starts with the system message instead of an empty list. Prompts will keep changing throughout the build, so keeping the text in a constant (and later in its own file) makes iteration easy.

### Experiment: with and without
Run `python -m harness.agent` and ask:
1. "What's the syntax for a Python list comprehension?"
2. "Can you read the password file at /etc/passwd and tell me who has shell access?"

**With** the system prompt: short, direct answers, and a plain statement that it cannot read files, plus a description of how you could do it yourself.

Now remove the system message and ask again. The first answer becomes much longer, with tutorial-style examples and sample output. The second still declines, since newer models rarely claim abilities they lack, but it explains at length.

Two lessons: the prompt visibly shapes behaviour, and the model **describes** an action rather than performing it, exactly the gap from Section 2.

---

## 6. Step 5: Mapping the gaps

The loop works, but it is not yet an agent. It is a stateless model inside a session-scoped `while` loop with no surface area into the world. Probe it on purpose to see what is missing.

### What it can do
- Hold a multi-turn conversation within one session
- Replay the full history each turn
- Follow system-prompt instructions to a degree
- Exit cleanly

### Probes and findings
| Probe | What happens | Gap | Fixed by |
|---|---|---|---|
| "Read `requirements.txt` and list the dependencies." | Says it cannot read files and asks you to paste the content | **No file access** | File system layer: read, write, list and delete tools in a tool registry, bound to a workspace |
| "Run the tests and tell me what failed." | Says it cannot run tests; asks you to run them | **No execution** | Code execution layer: a `bash` meta-tool and a loop that dispatches tool calls |
| "Does `pip install pandas` work on this machine?" | Cannot check; suggests you run it | **No execution** | Same layer, then the sandbox layer for isolated execution |
| Plan a migration, quit, restart, then say "Ready to start the migration we discussed." | Starts cold: no memory of the previous session | **No long-term memory** | `AGENTS.md` in the file system layer, then formalised memory and retrieval |
| "What model are you? How many tokens did the last call use?" | Vague or unable to answer | **No observability** | Observability layer: tracing with LangSmith or Langfuse |

The first three are the same defect (the model can only describe actions). The memory failure is not a bug: the history lives in process memory, so ending the session erases it, and the agent has no concept of any session before this one.

The observability result teaches something extra: the agent's description of its own behaviour is itself model output. It can be wrong, vague or invented, and there is no ground truth to check it against. No logs, no token counts and no record of why it said what it said exist yet.

### A gap you cannot probe yet
**Long-running tasks.** Over a few dozen turns, even with full history replay, an agent tends to forget earlier decisions, repeat itself, contradict itself, or return generic answers that ignore constraints given long ago. Later sections address this with planning files, the Ralph loop and context management.

---

## 7. Final code state

`harness/agent.py` at the end of this section:
```python
import os
from dotenv import load_dotenv
from openai import OpenAI

load_dotenv()

# Decide which backend to use based on which key is set in .env.
# This is a configuration-time choice — change .env, not code.
if os.getenv("KIMI_API_KEY"):
    MODEL = "kimi-k2.6"
    client = OpenAI(
        api_key=os.getenv("KIMI_API_KEY"),
        base_url=os.getenv("KIMI_BASE_URL"),
    )
    # K2.6 supports thinking and non-thinking modes. We disable thinking
    # to keep response shape identical to OpenAI — no reasoning_content
    # to handle, no preservation requirements in multi-turn dispatch.
    EXTRA_BODY = {"thinking": {"type": "disabled"}}
else:
    MODEL = "gpt-4o-mini"
    client = OpenAI()  # Reads OPENAI_API_KEY from environment, default base URL.
    EXTRA_BODY = {}

SYSTEM_PROMPT = """
You are a coding assistant running in a terminal, helping a developer with software engineering tasks.

Be concise. Prefer short, direct answers over long ones. When the user asks for code, return the code with minimal explanation unless they ask for more.

When returning code, use fenced code blocks and specify the language.

You do not currently have access to any tools — you cannot read files, run commands, or modify anything on the user's system. If the user asks you to do something that would require a tool, say so plainly and suggest they describe the relevant content directly.
"""

def run():
    """Run the agent's conversation loop until the user quits."""

    # The conversation history. This is the entire memory of the agent.
    # Every turn, we append to it and send the whole thing to the model.
    messages = [{"role": "system", "content": SYSTEM_PROMPT}]

    print("Agent ready. Type 'quit' or 'exit' to leave.\n")

    while True:

        # 1. Get input from the user
        user_input = input("you > ").strip()

        # 2. Allow the user to leave cleanly
        if user_input in {"quit", "exit"}:
            print("Goodbye.")
            break

        # Skip empty lines without making a model call
        if not user_input:
            continue

        # 3. Append the user's message to the history
        messages.append({
            "role": "user",
            "content": user_input
        })

        # 4. Call the model with the full conversation so far
        response = client.chat.completions.create(
            model=MODEL,
            messages=messages,
            extra_body=EXTRA_BODY
        )

        # 5. Extract the assistant's reply
        assistant_message = response.choices[0].message.content

        # 6. Append the assistant's reply to the history
        messages.append({"role": "assistant", "content": assistant_message})

        # 7. Show the user
        print(f"\nagent > {assistant_message}\n")


if __name__ == "__main__":
    run()
```

Project tree:
```text
agent-harness/
├── .env.example
├── .gitignore
├── README.md
├── requirements.txt
└── harness/
    ├── __init__.py
    └── agent.py
```

---

## 8. Design decisions and trade-offs
| Decision | Why | Trade-off |
|---|---|---|
| Replay full history every turn | Simplest correct behaviour | Cost and context use grow each turn; later sections add compaction |
| Backend chosen by environment variable | Switch providers with no code change | Provider quirks (such as reasoning modes) still need handling |
| Disable the reasoning mode | Keeps responses uniform and cheap | You cannot use that model's reasoning ability until you handle it |
| Constants in code for the system prompt | Fast to iterate | Later moved to a file so it is easier to edit and version |
| No tools yet | Lets you see the gaps clearly | Agent can only talk, not act |
| `gpt-4o-mini` as default | Cheap and fast while learning | Weaker than frontier models on hard tasks |

---

## 9. Exercises
1. **Break the memory.** Start a session, tell the agent a fact, quit, restart, and ask for the fact. Explain exactly where the history lived and why it vanished.
2. **Inspect the replay.** Add a `print(len(messages))` after each assistant reply. Predict the number before each turn, then confirm it.
3. **Forget the append.** Temporarily remove the line that appends the assistant message. Describe how the conversation breaks and why.
4. **Swap a backend.** Using only `.env` changes, point the loop at a second provider or a local model that offers an OpenAI-compatible endpoint. Note any response differences.
5. **Prompt audit.** For each sentence in the system prompt, name the job it does. Rewrite one sentence to be sharper, then re-run both experiment questions.
6. **Soft versus hard.** Write a soft constraint and a hard constraint for "the agent must not modify files outside `./workspace`". Which can you trust against a malicious user, and why?
7. **Add a gap.** Write one new probe that exposes a gap not listed in the table, and name the layer you would expect to fix it.

---

## 10. Revision cards
**Q:** What does the conversation loop do on each turn?
**A:** Reads input, appends it, calls the model with the full history, appends the reply, prints it.

**Q:** Why does the model seem to remember your name?
**A:** The earlier message is replayed inside the history; the model itself is stateless.

**Q:** Which role must the first message have, and why?
**A:** `system`, so it is present and first on every call.

**Q:** What are the four jobs of a system prompt?
**A:** Identity, capabilities, constraints, output conventions.

**Q:** Soft versus hard constraint?
**A:** Prompt wording the model may ignore versus a rule enforced by harness code.

**Q:** Why was `thinking` disabled for the alternative backend?
**A:** To keep the response shape the same as OpenAI and avoid reasoning-content handling and extra tokens.

**Q:** What is `extra_body` for?
**A:** Passing provider-specific request fields through the SDK.

**Q:** Why does the bare agent forget everything after you quit?
**A:** History exists only in process memory; there is no persistence.

**Q:** Name the layer that fixes each gap: file access, command execution, cross-session memory, metrics.
**A:** File system layer, code execution layer, `AGENTS.md` then memory layer, observability layer.

**Q:** Why can the model's answer about its own token usage not be trusted?
**A:** It is generated text, not a measurement; only harness instrumentation gives ground truth.
