# Section 2 hands-on: raw model call

**Build:** one script that calls the model twice. No TODO in this section.

## 1. Code changes

**Create `article.txt`**

```text
Johannes Gutenberg brought movable-type printing to Europe around 1440.
It cut the cost of a book and let the same text reach many cities at once.
Within fifty years, presses ran in more than two hundred towns.
```

**Create `demo.py`**

```python
from dotenv import load_dotenv
from openai import OpenAI

load_dotenv()
client = OpenAI()


def ask(prompt: str) -> None:
    response = client.chat.completions.create(
        model="gpt-4o-mini",
        messages=[{"role": "user", "content": prompt}],
    )
    print(f"\n> {prompt}\n{response.choices[0].message.content}")


ask("Read the file article.txt in this directory, summarize it in 3 bullets, "
    "and save the summary to summary.md.")
ask("But can you at least tell me the name of the file I asked you to summarize?")
```

## 2. Run it

```bash
python demo.py
ls summary.md
```

Expected (the wording varies):

```text
> Read the file article.txt in this directory, summarize it in 3 bullets, and save the summary to summary.md.
I'm unable to read files directly or access your directories. [...]

> But can you at least tell me the name of the file I asked you to summarize?
I'm sorry, but I can't access files or their names. [...]

ls: summary.md: No such file or directory
```

## 3. What must not work yet

| Try                       | Result                        | Missing |
| ------------------------- | ----------------------------- | ------- |
| Read `article.txt`      | Refuses, or invents a summary | Tools   |
| Write `summary.md`      | No file on disk               | Tools   |
| Recall the first question | Does not know the filename    | History |

If a reply claims it saved the file, trust `ls` over the reply.

## 4. What the next section fixes

[Section 3](Section_03_Conversation_Loop.md) fixes the third row: it resends the history on every call. Section 4 fixes the first two.

## Checkpoint

```bash
git add -A && git commit -m "section 2: raw model call" && git tag section-02
```
