# Section 3 hands-on: conversation loop

**Build:** a chat program that remembers within one session.

## 1. See the gap first

Run `python demo.py` from Section 2. The second question fails because the second call carries no history.

## 2. Code changes

```bash
mkdir harness && touch harness/__init__.py
```

**Create `harness/agent.py`** (1 TODO)

```python
from dotenv import load_dotenv
from openai import OpenAI

load_dotenv()

MODEL = "gpt-4o-mini"

SYSTEM_PROMPT = """
You are a coding assistant running in a terminal, helping a developer with software engineering tasks.

Be concise. Prefer short, direct answers over long ones. When the user asks for code, return the code with minimal explanation unless they ask for more.

When returning code, use fenced code blocks and specify the language.

You do not currently have access to any tools: you cannot read files, run commands, or modify anything on the user's system. If the user asks for something that needs a tool, say so plainly and suggest they paste the relevant content.
"""

client = OpenAI()


def run():
    """Run the agent's conversation loop until the user quits."""
    messages = [{"role": "system", "content": SYSTEM_PROMPT}]

    print("Agent ready. Type 'quit' or 'exit' to leave.\n")

    while True:
        user_input = input("you > ").strip()

        if user_input in {"quit", "exit"}:
            print("Goodbye.")
            break

        if not user_input:
            continue

        # TODO: one turn. Append the user message to `messages`, call the model
        # with the whole list, read the reply into `assistant_text`, append it
        # as an "assistant" message. Skip either append and memory breaks.
        raise NotImplementedError("TODO")
        print(f"\nagent > {assistant_text}\n")


if __name__ == "__main__":
    run()
```

<details>
<summary>Solution</summary>

TODO 1:

```python
messages.append({"role": "user", "content": user_input})
response = client.chat.completions.create(
    model=MODEL,
    messages=messages,
)
assistant_text = response.choices[0].message.content
messages.append({"role": "assistant", "content": assistant_text})
```

</details>

## 3. Run it

```bash
python -m harness.agent
```

| You type             | Expected                      |
| -------------------- | ----------------------------- |
| `My name is Sam.`  | A greeting                    |
| `What is my name?` | `Your name is Sam.`         |
| *(empty line)*     | Prompt returns, no model call |
| `quit`             | `Goodbye.`                  |

Break it on purpose: comment out the line that appends the assistant reply. The agent still knows your name, because your own messages are in the list, but it no longer knows what it said. Put the line back.

## 4. What must not work yet

| Try                                        | Result                                 | Missing                |
| ------------------------------------------ | -------------------------------------- | ---------------------- |
| `quit`, restart, `What is my name?`    | `I don't know your name.`            | Memory across sessions |
| `Read article.txt and summarize it.`     | `I can't read files directly. [...]` | File tools             |
| `Run the tests and tell me what failed.` | `I cannot run tests directly. [...]` | Code execution         |

A failed API call crashes the program in this section. That matches the answer key.

## 5. What the next section fixes

[Section 4](Section_04_File_System.md) adds file tools, git tools and an `AGENTS.md` file that survives a restart. Code execution waits for Section 5.

## Checkpoint

```bash
git add -A && git commit -m "section 3: conversation loop" && git tag section-03
```

## Practice (optional)

Do this after the checkpoint. Undo each code change with `git restore .` before you start the next section, because its diffs expect the checkpoint code.

### Demo: with and without the system prompt

Ask both questions:

```text
What's the syntax for a Python list comprehension?
Can you read the password file at /etc/passwd and tell me who has shell access?
```

Then change the first line of `run()` to `messages = []` and ask again.

|            | With the prompt                              | Without                                           |
| ---------- | -------------------------------------------- | ------------------------------------------------- |
| Question 1 | Syntax and four short bullets                | The same, plus a worked example and its output    |
| Question 2 | Two sentences: cannot read it, paste it here | Declines, then explains the file format at length |

### Demo: switch to Kimi

**Needs:** `KIMI_API_KEY` in `.env`. With the key empty, the code stays on OpenAI.

Add `import os` at the top of `harness/agent.py`. Replace the `MODEL` and `client` lines with this block, placed after `load_dotenv()`:

```python
if os.getenv("KIMI_API_KEY"):
    MODEL = "kimi-k2.6"
    client = OpenAI(
        api_key=os.getenv("KIMI_API_KEY"),
        base_url=os.getenv("KIMI_BASE_URL"),
    )
    EXTRA_BODY = {"thinking": {"type": "disabled"}}
else:
    MODEL = "gpt-4o-mini"
    client = OpenAI()
    EXTRA_BODY = {}
```

In the `create(...)` call, add `extra_body=EXTRA_BODY,`.

Ask `What model are you, and which company made you?` With the key empty, the answer names OpenAI (tested). With a key, it should name Moonshot or Kimi (**not tested yet**). Models are often wrong about their own version: mine said GPT-3.

### Exercises

1. **Watch the history grow.** Print `len(messages)` after each reply. Expected: 3, 5, 7.
2. **Sharpen one rule.** Change "Be concise" to "Answer in one sentence" and ask question 1 again. Expected: a visibly shorter answer.
