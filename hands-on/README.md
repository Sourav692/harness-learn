# Hands-on: build the harness section by section

Code only. For theory, read the matching file in [`tutorials/`](../tutorials/).

| Section | You build | Gap it leaves | Closed in |
|---|---|---|---|
| [1](Section_01_Setup.md) | Lab folder and API key | No program | 2 |
| [2](Section_02_Raw_Model_Call.md) | Two raw model calls | No history, no tools | 3, 4 |
| [3](Section_03_Conversation_Loop.md) | Chat loop | No files, forgets on restart | 4 |
| [4](Section_04_File_System.md) | File tools, git, `AGENTS.md` | One tool round, no shell | 5 |
| [5](Section_05_Code_Execution.md) | Bash and the tool loop | Bash can read your whole Mac | 6 |
| [6](Section_06_Sandbox.md) | Docker sandbox | No private or current knowledge | 7 |
| [7](Section_07_Knowledge.md) | Memory, web search, recall | Large outputs flood the context | 8 |
| [8](Section_08_Context_Management.md) | Compaction, offloading | No plan, stops early | 9 |
| [9](Section_09_Long_Horizon.md) | Plan, Ralph, subagents | Cannot see what it did | 10 |
| [10](Section_10_Observability.md) | Tracing | | |

## How to use a document

1. Do the steps in order. Each builds on the previous section's code.
2. Code blocks marked `TODO` are yours to write. Try first, then open **Solution**.
3. In `diff` blocks, add lines that start with `+` and delete lines that start with `-`. The full file is in the collapsed block below.
4. Run the checks. Model wording varies; files, counts and error strings should not.
5. After the checkpoint, try **Practice (optional)**: the tutorial's demos, workshops and coding exercises. Pen-and-paper exercises are left out.

If you get stuck, compare with the commit you tagged at the end of the previous section: `git diff section-04`.

## Keys

| Key in `.env` | Used in | Without it |
|---|---|---|
| `OPENAI_API_KEY` | Everything | Nothing works |
| `TAVILY_API_KEY` | Section 7 capstone, Section 8 workshop | `web_search` returns an error |
| `LANGCHAIN_API_KEY` | Section 10 | Set `LANGCHAIN_TRACING_V2=false` |
| `KIMI_API_KEY` | Section 3 demo | The agent stays on OpenAI |

## How this was tested

All required steps were run on 2026-12-10 with `gpt-4o-mini`. "My run" means that day's run. **Not tested yet**, because the key was missing: Kimi. Open-ended practice prompts without a stated result were not run.
