# Building a Pi- or Claude Code-style coding agent: study guide

One plan that combines five harness engineering courses, Pi's source, and four build-along resources. Written December 8, 2026. Details come from public course pages and search snippets, not from taking the courses.

## 1. How to use this guide

- Build your own agent in Python while you study. Every phase ends with something that runs.
- The Udemy course is the spine. Pi's source is the reference design. Walking Labs is the acceptance checklist.
- Vizuara, Master.dev and Educative are used selectively, for patterns and checklists.
- Section 3 maps each architecture layer to where each resource teaches it.

## 2. Resources at a glance

| Resource                                                                                                                          | Cost                                                                                            | Size                                                                                                         | Language and stack                                     | Best use                                                                                                                                                    |
| --------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [Udemy: Agentic Harness Engineering (Fikayo Adepoju)](https://www.udemy.com/course/agentic-harness-engineering/)                   | Price not seen. Page showed 'You purchased this course' on your account; confirm.               | 53 lectures, 12h 49m, 10 sections. 4.8 stars (117 ratings), 1,204 students.                                  | Python (raw loops), Docker, git, LangSmith             | Main spine. Builds a multi-layer harness in Python, layer by layer.                                                                                         |
| [Pi source (badlogic/pi-mono, also under earendil-works)](https://github.com/badlogic/pi-mono)                                     | Free, MIT license                                                                               | Six packages: pi-ai, pi-agent-core, pi-coding-agent, pi-tui, pi-web-ui, pi-pods                              | TypeScript, Node.js 22.19+                             | The reference design. Four tools (read, write, edit, bash) and a system prompt under 1,000 tokens. Everything else is opt-in through TypeScript extensions. |
| [Walking Labs: Learn Harness Engineering](https://walkinglabs.github.io/learn-harness-engineering/en/)                             | Free, open source                                                                               | 14 lectures, projects (Project 01: Baseline vs Minimal Harness), resource library, harness design breakdowns | Language-neutral (templates and concepts)              | The discipline checklist: how to make a coding agent reliable. Treat it as acceptance criteria for your agent.                                              |
| [Vizuara: Harness Engineering Workshop (Dr. Raj Dandekar)](https://harnessengineering.vizuara.ai/)                                 | Rs 60,000 early-bird (ended July 15, 2026); Rs 85,000 with the Claude Certified Architect track | 5 live days, Aug 3-7, 2026, with recordings and code checkpoints per module                                  | TypeScript/Node, Python can follow one-to-one          | The most explicit build of a Pi-style terminal coding agent. Use its syllabus as a blueprint even if you do not enrol.                                      |
| [Master.dev: Harness Engineering &amp; Agent Orchestration (Scott Moss)](https://master.dev/courses/agent-harness/)                | Master.dev subscription from $39/month; free previews                                           | 5h 05m video, 6 sections, intermediate                                                                       | TypeScript/Node, Vercel AI SDK, DBOS, Postgres on Neon | Durable execution, memory compaction, handoffs, supervisor agents and human approval. Take only the sections you need.                                      |
| [Educative: Harness Engineering for Reliable Coding Agents (Khayyam Hashmi)](https://www.educative.io/courses/harness-engineering) | Educative subscription; price not listed                                                        | 29 lessons, 4 modules (page text also says 22)                                                               | Not stated                                             | Reliability contracts within and across sessions, then a small runnable harness ('Wren'). Optional supplement.                                              |

### Known gaps

- **Udemy: Agentic Harness Engineering (Fikayo Adepoju):** No edit-tool or diff lecture and no terminal UI seen. Two 'Hands-On Workshop' items show 0:01 (likely not video). Earlier listing said drip schedule; confirm all lectures are live.
- **Pi source (badlogic/pi-mono, also under earendil-works):** By design it has no built-in MCP, sub-agents, permission popups, plan mode, to-do tracking or background bash; extensions supply them. Read it as a design to compare against, not a checklist. Repo name differs by source (badlogic/pi-mono vs earendil-works/pi).
- **Walking Labs: Learn Harness Engineering:** About using Codex or Claude Code, not building an agent. Lecture 13 is conceptual with no loop runtime code. Breakdowns of Pi, Claude Code, Codex and DeepSeek not read.
- **Vizuara: Harness Engineering Workshop (Dr. Raj Dandekar):** Live cohort has ended. Whether recordings or a new cohort can be bought is unconfirmed (email team@vizuara.com).
- **Master.dev: Harness Engineering & Agent Orchestration (Scott Moss):** Builds a customer-support agent, not a coding agent. Needs OpenAI API and Postgres.
- **Educative: Harness Engineering for Reliable Coding Agents (Khayyam Hashmi):** Titles for Module 3 (8 lessons) and Module 4 (11 lessons) are not public on the landing page. Overlaps heavily with Walking Labs. Unclear whether Wren is a coding agent.

### Build-along tutorials and book

- [O&#39;Reilly: general-purpose agent in 131 lines of Python](https://www.oreilly.com/radar/how-to-build-a-general-purpose-ai-agent-in-131-lines-of-python/): Coding agent with four tools: read, write, edit, bash. Fastest way to see the core loop.
- [Real Python: build an AI agent from scratch, the agentic loop](https://realpython.com/agentic-loop/): Harness in about ninety lines, no frameworks. A language model wrapped in a loop passing information between you, the model and tools.
- [osama96gh/coding-agent-from-scratch](https://github.com/osama96gh/coding-agent-from-scratch): Educational Python terminal agent. Outline includes system prompt and UX polish, safety and permissions, and context management for long sessions.
- [ivanleomk/building-an-agent (Ivan Leo)](https://github.com/ivanleomk/building-an-agent): TypeScript coding agent built over four articles, after Thorsten Ball's Go version: a loop of about 200 lines with read, create, edit and list tools; a React Ink terminal UI with streaming; a provider-agnostic SDK layer; then grep, glob, web search and bash. Each article has its own commit to check out. The README also promises sub-agents, to-dos and memory, but only four articles are listed.
- [Build Your Own Coding Agent (Leanpub, Owen Ou)](https://leanpub.com/build-your-own-coding-agent): Pure Python using requests, subprocess and pytest. Paid book; I only saw the sample (chapter 5 covers the tool protocol).

## 3. Architecture layers and where to learn each

### 1. Agent loop

- **What:** Call the model, run the tools it asks for, feed results back, repeat until done.
- **Build:** A loop of about 100 lines with message history and a stop condition.
- **Learn it from:**
  - O'Reilly 131-line agent: Read and run the whole thing first.
  - Real Python agentic loop: Second angle on the same loop.
  - Udemy sections 1-2: Six harness components, then project setup, bare loop and system prompt (3h 8m total).
  - Vizuara day 1: Model client, message array, loop. Use as a checklist.
  - Pi: pi-agent-core: Agent runtime with tool calling and state management.
  - Zechner's post, pi-ai and pi-agent-core sections: Why a unified LLM API leaks abstractions, context handoff across providers, and the minimal agent scaffold.
  - Master.dev section 2: Harness runtime and streaming messages to a UI (TypeScript).

### 2. Tools and the file system

- **What:** Small structured tools: read, write, edit, bash. Scoped to a workspace.
- **Build:** Workspace-scoped read, write, edit and bash tools with a tool registry and git commits for recovery.
- **Learn it from:**
  - Pi: Exactly four tools. Compare your edit tool against Pi's.
  - Udemy sections 3-4: File system abstraction, git versioning, bash tool, ReAct loop (2h 50m).
  - Vizuara day 2: Tool schemas and real file and shell tools.
  - osama96gh repo: Code editing and bash execution in Python.
  - Leanpub chapter 5: Tool protocol, if you buy the book.

### 3. Environment, sandbox and permissions

- **What:** Confine what the agent can touch; ask before dangerous actions.
- **Build:** Docker sandbox with timeouts, allow/deny lists for commands, and an approval prompt for risky actions.
- **Learn it from:**
  - Udemy sections 4-5: Allow/deny lists, then Dockerised execution and environment config (1h 19m for the sandbox section).
  - Vizuara day 2: Permission gates and sandboxing as a design checklist.
  - Master.dev section 4: Code mode, security, sandbox boundary, runCode tool.
  - osama96gh repo: Safety and permissions chapter.
  - Zechner's post, YOLO by default: The author's argument against sandboxing and permission prompts. Read it as the counter-position to this layer.
  - Pi containerization docs: Pi has no permission popups by design; docs describe Gondolin micro-VM, plain Docker and OpenShell patterns. Extensions can add permission gates.

### 4. Context management

- **What:** Keep the window useful: system prompt, budgets, compaction, offloading big outputs.
- **Build:** Token threshold detection, summarising compaction, and tool-output offloading to files.
- **Learn it from:**
  - Udemy section 7: Context rot, compaction, tool call offloading, managed vs full context (1h 31m).
  - Vizuara day 3: Budgets, compaction, memory files.
  - Master.dev section 4: Memory and context hydration, summarization and compaction.
  - Walking Labs lecture 4: Why one giant instruction file fails.
  - Pi: System prompt under 1,000 tokens as a design constraint; compaction near limits and AGENTS.md or CLAUDE.md from global and project directories.

### 5. Memory and repository state

- **What:** Memory that survives sessions: AGENTS.md, progress files, search and retrieval.
- **Build:** AGENTS.md loaded at session start and updated at the end, plus a progress file and optional vector memory.
- **Learn it from:**
  - Udemy sections 3 and 6: AGENTS.md injection, categories and write triggers, web search, RAG memory (1h 45m for section 6).
  - Walking Labs lectures 3, 5, 12: Repo as system of record, long-running continuity, clean state per session.
  - Vizuara day 3: Persistent memory files.
  - Walking Labs resource library: Templates: AGENTS.md, feature_list.json, claude-progress.md.

### 6. Durability and recovery

- **What:** Checkpoint steps, retry, resume after a crash.
- **Build:** Append-only event log, checkpointed steps and a resume command.
- **Learn it from:**
  - Vizuara day 4: Checkpointing, retries, resumable sessions.
  - Master.dev section 3: DBOS durable execution on Postgres, durable tools and loop (1h 19m, TypeScript). Take for the pattern.
  - Educative module 3: Contracts across sessions (titles not public).
  - Walking Labs lectures 5-6, 12: Continuity, initialization phase, clean state.
  - Pi sessions: JSONL session trees with branch, fork and clone. Compare with your checkpoint format.

### 7. Long-horizon work and sub-agents

- **What:** Plans, stop interception, delegating to isolated sub-agents.
- **Build:** plan.md pattern, a stop interceptor that forces continuation until checks pass, and a sub-agent spawner with isolated context.
- **Learn it from:**
  - Udemy section 8: plan.md, Ralph loop, sub-agent spawning (1h 23m).
  - Vizuara day 4: Sub-agent dispatcher with an approval gate.
  - Master.dev section 5: Handoffs, supervisor workflow, human in the loop (1h 9m).
  - Walking Labs lectures 7, 13, 14: Overreach and under-finish, loop engineering, graph engineering.
  - Pi extensions and skills: Pi omits sub-agents, plan mode and to-do tracking on purpose and lets extensions add them. A good design question: core feature or extension?

### 8. Verification, observability and evaluation

- **What:** Prove work is done; see what the agent did; measure improvements.
- **Build:** Feature-list gate, end-to-end check before 'done', traces, and a small benchmark of tasks with pass rates.
- **Learn it from:**
  - Udemy section 9: Observability, LangSmith tracing, evaluation harness (53 min).
  - Walking Labs lectures 8-11: Feature lists, premature victory, end-to-end testing, observability.
  - Educative module 2: Feature lists as a gate, what the agent must never do, why it says done when it is not.
  - Vizuara day 5: Evaluation of a production harness.

### 9. Production internals and terminal UX

- **What:** How real harnesses assemble the pieces, plus the terminal interface.
- **Build:** A terminal front end (or print mode) and a short write-up comparing your design to Pi's.
- **Learn it from:**
  - Pi: pi-coding-agent and pi-tui: CLI and terminal UI with differential rendering.
  - Zechner's post, pi-tui section: Two kinds of TUIs, retained-mode components, differential rendering, synchronized output to reduce flicker.
  - Udemy section 1, last lecture: Decomposing Claude Code into loop, tools, context, environment, memory.
  - Vizuara day 5: Internals of pi, Hermes and Claude Code.
  - Walking Labs design breakdowns: Pi, Claude Code, Codex, DeepSeek; depth unverified.
  - osama96gh repo: System prompt and UX polish.

## 4. Study plan

Phases are not fixed in length. Hours are rough estimates including building time.

### Phase 0: Orientation (about 3 h)

**Do:**

- [ ] Read Walking Labs lectures 1-2 (why agents fail, what a harness is).
- [ ] Watch Udemy sections 0-1 (about 2 h): six components and the Claude Code decomposition.
- [ ] Read Mario Zechner's post on building pi (the primary source), then skim the Pi overview page and the Pi README.

**Deliverable:** One page in your own words: the six harness components and what Pi leaves out.

**Self-check:**

- Why does a better model not fix an unreliable agent?
- Name the six components and one failure when each is missing.
- Why does Pi stop at four tools, and what does its author do instead of to-dos, plan mode, MCP and sub-agents?

### Phase 1: Minimal loop (about 5 h)

**Do:**

- [ ] Run the O'Reilly 131-line agent and the Real Python loop. Type them, do not paste.
- [ ] Watch Udemy section 2 (1h 13m) and build your own project skeleton.
- [ ] Use a cheap model while developing (the Udemy course uses Kimi models).

**Deliverable:** Your own loop with message history and a stop condition, under about 150 lines.

**Self-check:**

- What is stateless about the model, and what makes the loop stateful?
- What ends the loop, and what should end it in a real agent?
- Where does the system prompt go and why?

### Phase 2: Tools and file system (about 6 h)

**Do:**

- [ ] Watch Udemy sections 3-4 (about 2h 50m) while building.
- [ ] Implement read, write, edit and bash behind a tool registry, scoped to a workspace directory.
- [ ] Add git commits so every change is recoverable.
- [ ] Read Pi's tool definitions, then compare your edit tool: exact-match replace vs line ranges vs diffs.

**Deliverable:** Four working tools and a hands-on task (for example: fix a failing test in a toy repo).

**Self-check:**

- How do you stop a path escaping the workspace?
- How does your edit tool fail safely when the target text is not found or is ambiguous?
- What does git give you that a backup copy does not?

### Phase 3: Sandbox and permissions (about 5 h)

**Do:**

- [ ] Watch Udemy section 5 (1h 19m) and Dockerise the bash tool.
- [ ] Add timeouts, allow/deny lists and an approval prompt for destructive commands.
- [ ] Read Pi's containerization docs and compare: Pi ships no permission popups and leaves gates to extensions; your agent has one built in. Decide which you prefer and write why.
- [ ] Use Vizuara day 2 and the osama96gh safety chapter as checklists.

**Deliverable:** Sandboxed execution plus approval gate. Test it with a command that should be blocked.

**Self-check:**

- What does a deny list miss that a sandbox covers?
- What is the blast radius if the model is prompt-injected by a file it reads?
- Which actions always need a human?

### Phase 4: Context and memory (about 7 h)

**Do:**

- [ ] Watch Udemy sections 6-7 (about 3h 16m).
- [ ] Load and update AGENTS.md; add a progress file; optionally add vector memory.
- [ ] Implement compaction at a token threshold and offload large tool outputs to files.
- [ ] Read Walking Labs lectures 3-5 and 12 for repo-as-record and clean-state rules.
- [ ] Run the same long task with and without compaction and compare.

**Deliverable:** Compaction plus offloading, with a before/after comparison on one long task.

**Self-check:**

- What do you lose when you summarise, and how do you reduce that?
- When is a tool result better kept as a file reference?
- What belongs in AGENTS.md and what does not?

### Phase 5: Long-horizon work and recovery (about 7 h)

**Do:**

- [ ] Watch Udemy section 8 (1h 23m): plan.md, Ralph loop, sub-agents.
- [ ] Add checkpointing and a resume command. Use Vizuara day 4 as the checklist.
- [ ] Optional: watch Master.dev sections 3 and 5 (about 2h 28m) for durable execution and supervisor patterns; translate from TypeScript.
- [ ] Read Walking Labs lectures 6-8 and 13-14.

**Deliverable:** Agent that survives a killed process and continues, with one sub-agent delegating an isolated task.

**Self-check:**

- What state must be saved for a safe resume?
- How does the stop interceptor avoid looping forever?
- What context does a sub-agent get, and what comes back?

### Phase 6: Verification and evaluation (about 5 h)

**Do:**

- [ ] Watch Udemy section 9 (53 min) and add tracing.
- [ ] Add a feature-list gate: the agent cannot say done until checks pass (Walking Labs lectures 8-10, Educative module 2).
- [ ] Write 10 to 20 small tasks with pass/fail checks and measure pass rate.
- [ ] Connect to your agent evaluation course material: same traces, same judges.

**Deliverable:** A benchmark script and a table of pass rates before and after each harness change.

**Self-check:**

- What can a passing run still not prove?
- How do you tell a harness failure from a model failure in a trace?
- Which change improved the pass rate and by how much?

### Phase 7: Read Pi, then capstone (about 8 h)

**Do:**

- [ ] Re-read Zechner's post with your own agent next to it, then clone pi-mono and read pi-agent-core, pi-coding-agent and pi-tui in that order.
- [ ] Write a comparison: where your design differs and why.
- [ ] Add one extension point (skills or custom tools).
- [ ] Optional: write one small Pi extension in TypeScript (for example a permission gate) to see its extension API from the user side.
- [ ] Add a terminal front end or a print mode.
- [ ] Optional: Leanpub book, Educative modules 3-4, Vizuara recordings if available.

**Deliverable:** Your own Pi-style agent with a README, benchmark results and a design comparison to Pi.

**Self-check:**

- Which Pi decisions would you copy and which would you change?
- What would you remove from your agent without losing capability?
- What breaks first on a task twice as long?

## 5. What to take and skip from each

- **Udemy (Fikayo Adepoju):** Take almost all of it, in order. Skim sections that repeat what you already built. Use free previews to judge teaching style first.
- **Pi source:** Read after you have built your own version, so you can compare. Start with pi-agent-core, then the CLI package, then the TUI.
- **Walking Labs:** Read lectures as acceptance criteria. Use the templates (AGENTS.md, feature_list.json, claude-progress.md). Check the projects page and the code directory on GitHub for anything runnable.
- **Vizuara:** Use the public syllabus as a blueprint. Buy only if recordings are on sale at a price you accept, or if you want live feedback.
- **Master.dev:** Take section 3 (durable execution) and section 5 (orchestration) for patterns. Skip the rest if you already built the loop. One month of subscription covers it.
- **Educative:** Lowest priority. Read module 2 titles for acceptance criteria. Check module 4 contents before paying.
- **Tutorials:** O'Reilly and Real Python in phase 1. osama96gh repo as reference code in phases 2-4. Leanpub only if you want a written walkthrough.

## 6. Reading Pi's source

- **Repository:** named `earendil-works/pi` by the overview page and `badlogic/pi-mono` in other results. MIT license. Created by Mario Zechner. Needs Node.js 22.19 or newer. Confirm the current name.
- **`pi-ai`:** unified multi-provider LLM API.
- **`pi-agent-core`:** agent runtime with tool calling and state management. Read first.
- **`pi-coding-agent`:** the interactive CLI. Docs cover extensions, skills, prompt templates, themes, usage, CLI, RPC, SDK and containerization.
- **`pi-tui`:** terminal UI library with differential rendering.
- **`pi-web-ui` and `pi-pods`:** web chat components and a vLLM deployment CLI. A Slack integration, `pi-mom`, is also mentioned. Not needed for this plan.
- **Design stance:** four tools (`read`, `write`, `edit`, `bash`) and a system prompt under 1,000 tokens, on the thesis that frontier models already understand the coding task.
- **Deliberate omissions:** no built-in MCP, sub-agents, permission popups, plan mode, to-do tracking or background bash. Each is intentional and extensions can add them.
- **Extensions:** TypeScript modules that can add tools, commands and shortcuts, handle events, inject messages before each turn, filter history, add RAG or long-term memory, sub-agents, permission gates, SSH or MCP.
- **Skills:** follow the Agent Skills standard, invoked as `/skill:name` or automatically, loaded on demand (progressive disclosure).
- **Context:** compaction summarises older messages near the limit, automatic or manual, customisable by extensions. `AGENTS.md` and `CLAUDE.md` load from global `~/.pi/` and project `.pi/` directories.
- **Sessions:** JSONL trees under `~/.pi/agent/sessions/` with branching (`/tree`), forking from a user message and cloning a branch. A model for your checkpoint and resume work.
- **Embedding:** the SDK exposes `createAgentSession` with a session manager, auth storage and model registry. Useful if you want to build on Pi instead of copying it.
- **Author's rationale (Zechner's post, Nov 30, 2025):** he builds only what he needs and wants control over what enters the context, because other harnesses inject hidden content. Only the user's AGENTS.md files are appended to the prompt and tool definitions.
- **YOLO by default:** no permission prompts. He argues sandboxing an agent that can run code and reach the network is mostly ineffective, so he gives full access. Compare with your Phase 3 sandbox and approval gate and decide where you stand.
- **Workarounds for omissions:** `TODO.md` instead of built-in to-dos, `PLAN.md` instead of plan mode, CLI tools with READMEs instead of MCP, tmux instead of background bash, and pi spawning itself through bash instead of sub-agents (visible output, not a black box).
- **Other design points from the post:** sessions with continue, resume, branching, HTML export and headless JSON/RPC modes; gathering context in a separate session and saving it as an artifact; best-effort handoff of context between providers; a terminal UI that appends to native scrollback with retained-mode components and differential rendering.
- **Lessons he lists:** context engineering matters most, observability beats hidden sub-agents for trust, unified LLM APIs leak abstractions, support aborts and partial results throughout, and fork the project if it does not fit.
- **Questions to answer while reading:** How is state held between turns? How are tool errors returned to the model? How does the edit tool match text? How does compaction decide what to keep? What would you add as an extension?

### Pi compared with other harnesses

|               | Pi                 | Claude Code  | OpenCode     |
| ------------- | ------------------ | ------------ | ------------ |
| Core tools    | 4                  | 40+          | 6            |
| System prompt | under 1,000 tokens | about 55,000 | about 15,000 |
| MCP           | via extension      | native       | native       |
| Providers     | 15+                | Claude only  | 75+          |
| License       | MIT                | proprietary  | MIT          |

Figures come from the third-party overview page and are unchecked.

### Links

- [Mario Zechner: What I learned building a minimal coding agent (pi), Nov 30, 2025, primary source by Pi&#39;s author](https://mariozechner.at/posts/2025-11-30-pi-coding-agent/)
- [Pi overview (agentic-ai knowledge base, third-party explainer)](https://agentic-ai.readthedocs.io/en/latest/AgentHarness/pi-dev/)
- [Pi coding-agent README](https://unpkg.com/@earendil-works/pi-coding-agent/README.md)
- [pi-mono repository (older name)](https://github.com/badlogic/pi-mono)
- [earendil-works/pi repository (name used by the overview page)](https://github.com/earendil-works/pi)

## 7. Capstone: your own Pi-style agent

**Specification**

- Terminal agent in Python with read, write, edit and bash tools scoped to a workspace.
- System prompt under about 1,000 tokens, plus AGENTS.md loading.
- Docker sandbox, command allow/deny lists and approval prompts.
- Context compaction and tool-output offloading.
- Checkpoint and resume after a crash.
- plan.md support, a stop interceptor and one sub-agent type.
- Tracing and a benchmark of 10 to 20 tasks with pass rates.
- One extension point for custom tools or skills.

**Acceptance tests**

- [ ] Fixes a failing test in an unseen toy repo without leaving the workspace.
- [ ] Blocked command is refused and logged.
- [ ] A 50-step task completes after compaction without losing the goal.
- [ ] Killed mid-task, it resumes from the last checkpoint.
- [ ] It does not report done while the check suite fails.
- [ ] README explains three design differences from Pi.

## 8. Open items to verify

- Udemy: confirm current price, the 'You purchased this course' status on your account, and whether all lectures are released.
- Vizuara: confirm whether recordings or a new cohort are available and the current price (team@vizuara.com).
- Educative: Module 3 and 4 lesson titles, language, prerequisites and price are not public; 22 vs 29 lesson discrepancy on the page.
- Master.dev: current subscription price (page showed none; a review site says from $39/month).
- Walking Labs: the projects page (about 8 projects) and the code directory were not read; the Pi, Claude Code, Codex and DeepSeek breakdown articles were not opened.
- Zechner's post is dated Nov 30, 2025, so later Pi versions may differ. Its benchmark results (Terminal-Bench 2.0 with Claude Opus 4.5) are only in images and I could not read the figures.
- Pi: details come from the third-party overview page and the README. The overview's Supply Chain Security and Best Practices sections were not summarised. Confirm the current repo name (earendil-works/pi vs badlogic/pi-mono) and the comparison-table figures.
- osama96gh repo and the Leanpub book were not read by me beyond README and snippets. Inspect the code before relying on any claim here.
- Hours are estimates from listed video lengths plus building time. Adjust to your pace.

## 9. Sources

- [Mario Zechner: building pi (Nov 30, 2025)](https://mariozechner.at/posts/2025-11-30-pi-coding-agent/)
- [Udemy course](https://www.udemy.com/course/agentic-harness-engineering/)
- [Vizuara workshop](https://harnessengineering.vizuara.ai/)
- [Vizuara course listing](https://vizuara.ai/courses/)
- [Master.dev course](https://master.dev/courses/agent-harness/)
- [Master.dev review (beri.net)](https://www.beri.net/learning/master-dev-harness-engineering-agent-orchestration)
- [Educative course](https://www.educative.io/courses/harness-engineering)
- [Walking Labs course](https://walkinglabs.github.io/learn-harness-engineering/en/)
- [Walking Labs lecture 13](https://walkinglabs.github.io/learn-harness-engineering/en/lectures/lecture-13-loop-engineering/)
- [Pi overview](https://agentic-ai.readthedocs.io/en/latest/AgentHarness/pi-dev/)
- [Pi README](https://unpkg.com/@earendil-works/pi-coding-agent/README.md)
- [pi-mono](https://github.com/badlogic/pi-mono)
- [earendil-works/pi](https://github.com/earendil-works/pi)
- [O&#39;Reilly 131-line agent](https://www.oreilly.com/radar/how-to-build-a-general-purpose-ai-agent-in-131-lines-of-python/)
- [Real Python agentic loop](https://realpython.com/agentic-loop/)
- [osama96gh/coding-agent-from-scratch](https://github.com/osama96gh/coding-agent-from-scratch)
- [Build Your Own Coding Agent (Leanpub)](https://leanpub.com/build-your-own-coding-agent)
- [ivanleomk/building-an-agent](https://github.com/ivanleomk/building-an-agent)
