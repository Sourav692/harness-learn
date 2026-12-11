# Section 1: Welcome and Roadmap

Most people building AI agents are overwhelmed. New acronyms (MCP, A2A, context engineering) and new frameworks (LangChain, CrewAI, LangGraph, Mastra) appear every few days, and it is hard to tell how the pieces relate. This series removes the guesswork. You will build one complete **agent harness** from scratch, layer by layer, and watch an ordinary model grow into something that behaves like Claude Code.

You learn by *systems thinking*: understand the parts, understand the connections, then apply proven patterns.

## What you will build
Starting from a bare chat loop, you will add, one layer at a time:

| Layer | What it adds |
|---|---|
| Conversation loop | Stateful multi-turn chat and a system prompt |
| File system | Read, write, list and delete tools, git versioning, `AGENTS.md` memory |
| Code execution | A `bash` meta-tool, a ReAct loop, allow and deny lists |
| Sandbox | Docker-isolated execution with configurable runtimes |
| Memory and search | Formal long-term memory, web search, vector-indexed recall |
| Context management | Compaction and tool-call offloading to defeat context rot |
| Long-horizon execution | Planning, the Ralph loop, parallel subagents |
| Observability | LangSmith tracing, failure analysis, an optimization loop |

## The ten sections at a glance
| # | Section | Focus |
|---|---|---|
| 1 | Welcome and Roadmap | Orientation (this page) |
| 2 | The Agent Harness, All the Parts | The six components and why they exist |
| 3 | Designing the Harness Conversation Loop | Project setup, bare loop, system prompt |
| 4 | The File System Layer | File tools, git, `AGENTS.md` |
| 5 | The Code Execution Layer | Bash tool, ReAct, code safety |
| 6 | The Sandbox Layer | Docker execution |
| 7 | The Memory and Search Layer | Long-term memory, web search, RAG |
| 8 | The Context Management Layer | Context rot, compaction, offloading |
| 9 | The Long-Horizon Execution Layer | Planning, Ralph loop, subagents |
| 10 | Observability, Evaluation and Optimization | Tracing, traces, optimization |

## Prerequisites
- **Python:** comfortable with functions, file handling and modules
- **LLM basics:** you have called a chat API and know what a prompt is
- **Command line:** comfortable with a shell; **Docker** installed from Section 6 onward
- An API key for a chat model provider (OpenAI by default; Section 3 shows a drop-in alternative)

## The reference repository
A public reference implementation accompanies the series: `https://github.com/coderonfleek/harness-course-build`

- Every lesson that changes code has its **own branch**, a snapshot of the project at that point. You can jump to any step, copy a file, or compare two branches.
- Branch names start with a two-digit **chapter index that is one lower than the section number**. For example `02-02-conversation-loop` belongs to Section 3 (the "02" chapter), and `03-02-filesystem-abstraction` belongs to Section 4.
- The code is deliberately comment-heavy so it reads like a worked example. You may strip comments in your own project.

### How this tutorial treats code
- Where a section shows code that exists in the reference repository, it is reproduced from the matching branch.
- Where a section shows code written to explain an idea (for example a variation or an experiment), it is labelled **teaching example**.

## How to study each section
1. Read the explanation and the design reasoning first.
2. Type or copy the code, then run it and compare your output.
3. Do the exercises before you open the next section.
4. Use the revision cards for spaced review.

## Exercises
1. Without looking ahead, list the layers you think an agent needs before it can fix a bug in a repository. Compare your list with the table above after Section 2.
2. Clone the reference repository, list its branches, and map three branch names to the layers in the table.
3. Decide which model provider you will use and confirm you can make one successful API call.

## Revision cards
**Q:** What is the central idea of the series?
**A:** An agent is a stateless model plus a harness; you build the harness layer by layer.

**Q:** How do reference-repo branch numbers map to section numbers?
**A:** The two-digit prefix is the section number minus one.

**Q:** Why build from scratch instead of using a framework first?
**A:** To understand how the parts connect, so you can judge any framework.
