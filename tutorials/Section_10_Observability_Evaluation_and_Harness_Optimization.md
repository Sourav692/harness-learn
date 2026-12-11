# Section 10: Observability, Evaluation and Harness Optimization

Everything so far was built for the agent. This section is built for you, the engineer who runs the harness. When an agent run goes wrong, you need to see what happened, recognise common failure shapes, and change the harness in a way you can judge fairly. You will add tracing with LangSmith, learn to read traces, and learn a five-step loop for improving the harness.

One expectation to set now. The course description and the first lecture of this section speak of building an evaluation harness and running optimisation against live benchmarks. The last lesson says plainly that **this course does not build an evaluation harness**, and I found no evaluation code in the repository. This tutorial teaches what the course actually contains: tracing, trace reading and an ad-hoc optimisation loop. Section 15 covers what a real evaluation harness would add.

By the end you will be able to:
- explain why observability belongs to the harness, not the model or the user
- name four observability failure modes and the remedy for each
- instrument model calls, tool calls and subagents with LangSmith
- read a trace: runs, nesting, inputs, outputs, latency, tokens and filters
- recognise four failure signatures in traces and trace each to its root cause
- run the observe, hypothesise, change, re-run, decide loop, and say when ad-hoc comparison is not enough

## Contents
1. [Why observability is the harness's job](#1-why-observability-is-the-harnesss-job)
2. [Four observability failure modes](#2-four-observability-failure-modes)
3. [Tracing with LangSmith: design](#3-tracing-with-langsmith-design)
4. [Tracing with LangSmith: the code](#4-tracing-with-langsmith-the-code)
5. [Reading traces](#5-reading-traces)
6. [Failure signatures](#6-failure-signatures)
7. [The optimisation loop](#7-the-optimisation-loop)
8. [Case study: how Ralph evolved](#8-case-study-how-ralph-evolved)
9. [What goes wrong at each step](#9-what-goes-wrong-at-each-step)
10. [When ad-hoc comparison is enough](#10-when-ad-hoc-comparison-is-enough)
11. [Interactive lab](#11-interactive-lab)
12. [Final code state](#12-final-code-state)
13. [Design decisions and trade-offs](#13-design-decisions-and-trade-offs)
14. [Coverage note: what the course does not build](#14-coverage-note-what-the-course-does-not-build)
15. [Limits and hardening ideas (my analysis)](#15-limits-and-hardening-ideas-my-analysis)
16. [Exercises](#16-exercises)
17. [Revision cards](#17-revision-cards)

> **Code provenance.** Code blocks are copied verbatim from the reference repository (branch `09-02-tracing-with-langsmith`). Lectures 52 and 53 are text pages linking to repository files, which I read directly; they have no video. Explanations, tables and exercises are original. Items marked "my analysis" come from reading the code, not running it. I did not open a LangSmith dashboard, so dashboard descriptions follow the instructor's walkthrough. The repository calls this material "Chapter 9"; the platform lists it as Section 10.

---

## 1. Why observability is the harness's job

Agents fail silently by default. A run ends, the output is wrong, and nothing tells you why. Without instrumentation you investigate by trial and error, asking questions like:

- Was the task ambiguous, or is the model too weak for it?
- Did a tool return data in an odd shape?
- Did the step budget run out mid-task?
- Did the Ralph cap stop the run too early?
- Did compaction drop a key detail?
- Did the agent need an offloaded file and never read it?
- Did a bash command fail without anyone noticing?
- Did a plan reminder pull the agent off course?

**Who is responsible for answering these?**

| Candidate | Why not |
|---|---|
| The model | It is a probabilistic engine. It cannot reliably explain its own mistakes. Asking "what did you do wrong?" produces a guess |
| The user | Users cannot read traces or follow tool dispatch. The harness exists to hide that complexity |
| **The harness** | It is the only component that sees model calls, tool dispatch, context state before and after each turn, timings, retrievals and failures |

The last point is the core argument: if the harness does not emit that information in a usable form, nobody else can.

---

## 2. Four observability failure modes

| # | Failure mode | What it looks like | Remedy |
|---|---|---|---|
| 1 | **Silent failure** | The final output is wrong after 20 turns (an invented file path, a missed subtask, a contradiction). Your only options are re-running and hoping, or staring at the raw message list | **Trace everything**: model calls, tool dispatch, context state, into a log you can query |
| 2 | **Hard to reproduce** | Monday works, Tuesday loops until the step budget, Wednesday gives a worse answer. Is it a bug, a model change or luck? | A lightweight **evaluation harness**: run the agent over a benchmark of prompts with expected answers and track the pass rate |
| 3 | **Regression blindness** | A tweak passes your two manual tests, then the agent becomes chatty and slow a week later. You made seven changes in that window | Run the **same benchmark after every harness change** |
| 4 | **Aggregate blindness** | Individual sessions look fine, but a whole task category is degrading | A **broad benchmark** with diagnostics that classify failures by type |

The instructor's examples of aggregate failures (search tasks failing about 35% of the time, coding tasks about 30%, recall tasks 90% on test data against about 40% on real data) are illustrative guesses he described as estimates. Treat them as shapes of problem, not measurements.

Remedies 2 to 4 all depend on an evaluation harness, which the course describes but does not build (section 14).

---

## 3. Tracing with LangSmith: design

| Decision | Choice | Why |
|---|---|---|
| Platform | **LangSmith** | The instructor's preference. Langfuse and OpenTelemetry-based tools are alternatives. The ideas transfer |
| Scope | **Model calls and tool calls**, plus subagents | The two places where almost everything happens |
| Model calls | Wrap the OpenAI client | Every call through that client is traced as an LLM run |
| Tool calls | Decorate `dispatch` | Every tool passes through it |
| Subagents | Wrap their client and decorate their loop | To see the nesting |
| Run types | LLM, tool, chain (also retriever, embedding, parser, prompt) | Lets the dashboard tell kinds of work apart |
| Key type | Personal access token | Not a service key, because this is not CI |
| Version | SDK pinned (`0.1.147`) | Same behaviour for everyone following along |

**Setup steps**
1. Create a free account on the LangSmith site.
2. In settings, create a personal access token (default expiry 90 days).
3. Keep the key secret. A leaked key can be used against your quota or account.
4. Add three variables to `.env`: the key, a project name, and the tracing switch. The key variable is named after LangChain even though it is a LangSmith key.
5. Install the pinned SDK in your virtual environment.

You can trace more (embeddings, retrieval, compaction, offloading), but tool calls already pass through `dispatch`, so they are covered.

---

## 4. Tracing with LangSmith: the code

### Dependencies and environment
```text
openai>=1.50.0
python-dotenv>=1.0.0
docker>=7.0
tavily-python>=0.5
chromadb>=0.5
langsmith==0.1.147
```

```text
LANGCHAIN_API_KEY=lsv2_pt_...your_key_here...
LANGCHAIN_PROJECT=agent-harness
LANGCHAIN_TRACING_V2=true
```

### Wrap the main client
```python
import os
import json
from dotenv import load_dotenv
from openai import OpenAI
from langsmith.wrappers import wrap_openai

```

```python

# One client, reused for every call
client = wrap_openai(OpenAI())
```

### Trace every tool call
```python
    @traceable(run_type="tool")
    def dispatch(self, name: str, arguments: dict[str, Any]) -> str:
        """Call the named tool with the given arguments. Returns its string output."""
        # Reject unknown tool names — return an error the model can read and recover from.
        if name not in self._tools:
            return f"error: unknown tool '{name}'"

        # Log the tool call before execution so you see the invocation even if 
        # the tool subsequently crashes or hangs.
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

### Trace subagents
```python

from dotenv import load_dotenv
from openai import OpenAI
from langsmith.wrappers import wrap_openai
from langsmith import traceable

```

```python
@traceable(run_type="chain", name="subagent_react_loop")
def _run_subagent_react_loop(
    client: OpenAI,
    messages: list,
    tool_schemas: list[dict],
    tool_names: set[str],
) -> str:
```

```python


# Client is instantiated fresh per spawn_subagent call. Sharing the
# parent's client would work too, but instantiation is cheap and this
# keeps the subagent's execution self-contained.
_client = wrap_openai(OpenAI())
```

That is the whole instrumentation: one import and wrap for each client, and one decorator each for dispatch and the subagent loop.

---

## 5. Reading traces

The lecture ran the Flask blog plan-first prompt, then `/ralph now execute... some tasks are independent`, and opened the dashboard.

### What the project overview showed (instructor's figures)
| Item | Value shown |
|---|---|
| Traces | about 130 |
| Error rate | 0 |
| Tokens | about 327,000 |
| Total cost | about four cents |
| Model | the small model used throughout |
| Instrumented kinds | tool dispatch and model calls only |

I did not reproduce these numbers. The instructor's spoken counts of model and dispatch calls were loose.

### The traces table
| Column | What it tells you |
|---|---|
| Name | Model runs appear under the model client's name. Tool runs appear as `dispatch` because the function name is used. Giving a run an explicit name makes tools easier to tell apart |
| Input / Output | What went into and came out of the call |
| Error | Whether the run raised |
| Start time, latency | When and how long. Slow runs are flagged |
| Tokens, cost | Spend per call (a tool call has none) |
| Dataset, annotation | For evaluation workflows you have not set up |
| Metadata, feedback | Extra fields |

Other tabs: **Runs** (every span) and **Threads** (groups traces into a session by an id you supply, which this harness does not do).

### Inside a run
| Open this | You see |
|---|---|
| The Ralph evaluator's model call | The evaluator prompt, the whole plan with its log, and the `DONE` answer |
| `dispatch: spawn_subagent` | A nested `subagent_react_loop` and its model calls, the task text and the output |
| A model call in the main loop | The system prompt, `AGENTS.md`, the plan, the tool schemas and the message list |
| `dispatch: update_plan` | Arguments and the confirmation string |
| Run attributes | Model name, provider, temperature, SDK and runtime details |

Hovering over a run shows start and end time, token split between input and output, and cache hit rate where applicable.

**A warning from the lecture:** a user message in a trace is often not something you typed. The Ralph loop and plan reminders inject synthetic ones.

### Filtering
- By run type (model, tool), and by status (success, error, interrupted, pending).
- By name (for example only `dispatch`).
- By text in the input.
- By latency, for example slower than 10 seconds.
- By cost or token thresholds. The instructor's cost filter did not behave as he expected, and he said he may have used it wrongly.
- Recent filters are saved as quick links, and you can choose which columns to show.

Questions this answers: what ran and in what order, which calls were slow, which were expensive, and what the model actually saw.

---

## 6. Failure signatures

The workshop (lecture 52) teaches **trace reading as a skill**: the real goal is to know what normal looks like so that abnormal stands out. A trace also tells you by what is missing, such as no plan updates, no writes, one huge model call, or flat nesting where you expected depth.

### Signature 1: ask-permission loops
| | |
|---|---|
| Symptom | The agent narrates and asks "shall I proceed?" instead of acting |
| Trace shape | Many model runs, few or no tool dispatches. Text-only outputs. Short latency (2 to 4 seconds). Zero `write`, `bash` or `update_plan` |
| Reproduce | Ask to be walked through a task step by step with review before each step |
| Root cause | Collaborative phrasing makes the model deferential |
| Fix | Plan first, then `/ralph` with a directive instruction. Use terse imperative tasks |

### Signature 2: status toggling
| | |
|---|---|
| Symptom | The same task is marked done, then todo, then done again |
| Trace shape | Several `update_plan` calls on one task in a row with no writes between them |
| Root cause | After a fresh-context reset the model is unsure of plan state, and the "always update the plan" rule makes it reach for the tool |
| Fix | Usually harmless to the final state. Directive continuation prompts help. Delegating work to subagents reduces it |

> My note: the workshop's example uses an `in_progress` status. In the repository the allowed statuses are `todo`, `done` and `blocked`, so such a call would return an error string, not change the plan.

### Signature 3: thin subagent summaries
| | |
|---|---|
| Symptom | A subagent returns a confident summary after almost no research |
| Trace shape | One or two dispatches, no `web_search`, `recall` returning "no relevant results", then fluent prose. Latency 4 to 8 seconds against 20 to 40 for a thorough run |
| Root cause | The worker prompt has no guidance on which retrieval tool to use, so it reaches for `recall` and then falls back on training knowledge |
| Fix | Make the delegated task text demand research with `web_search`. Better, add routing guidance to the worker prompt |

### Signature 4: under-decomposition
| | |
|---|---|
| Symptom | A one or two task plan for a large job |
| Trace shape | One very long model call (20 to 40 seconds or more) issuing many writes, then a single plan update marking everything done. High input tokens |
| Root cause | The soft rule "plan first" loses to the model's drive to do the task |
| Fix | Ask explicitly for a detailed plan, review it, then `/ralph`. The workshop calls this the biggest leverage point, because Ralph and subagents depend on a good plan |

### The meta-pattern
Each signature has the same four parts: **what the trace shows, what is missing, the root cause, the fix.** The failure is rarely in the mechanism. Planning writes the file, Ralph continues, subagents spawn. The failure is whether the model reaches for the right mechanism, which is mostly a prompt-level problem that traces reveal.

Four signatures are scaffolding, not a catalogue. The workshop names gaps: context pollution, over-decomposition, subagent contamination, Ralph cap hits and compaction-induced forgetting.

---

## 7. The optimisation loop

Lecture 53 gives a five-step method for improving the harness over time.

| Step | What you do |
|---|---|
| 1. Observe | Notice something specific: a failed run, a pattern across runs, a complaint or a hunch |
| 2. Hypothesise | State what is wrong, why, and what change would fix it, in testable form: "if I change X, I expect to see Y" |
| 3. Change | One variable at a time. Coupled changes needed together count as one logical change |
| 4. Re-run and compare | Same task, compare with the baseline: did the signature go, did new ones appear, did quality, latency or cost change |
| 5. Decide | Keep, roll back or iterate. Roll back more often than feels natural |

Comparison is the hard step because non-determinism means two untouched runs differ. Small changes need several runs of each version. Large qualitative changes can be judged from one.

---

## 8. Case study: how Ralph evolved

The lesson walks through three iterations from the course's own development.

| Iteration | Observe | Hypothesise | Change | Result and decision |
|---|---|---|---|---|
| 1 | Ralph, set to fire when a plan existed, never fired. The agent did one search and wrote everything in one answer, so no plan was created | Planning needs an explicit trigger | Two-turn pattern: ask for a plan, then say go ahead | Ten continuations with no code written. The generic `continue` prompt read as "check in, don't act". **Iterate** |
| 2 | Ten Ralph continuations, no tool dispatches | The plan-first phrasing plus `continue` creates a deferential mode | Use a more directive continuation prompt | The loop eased, but automatic firing also disturbed ordinary conversations when an old plan lingered. **Roll back** auto-fire |
| 3 | Auto-fire misfires because its trigger is only a proxy for user intent | Make it opt-in | Add `/ralph [instruction]`, remove auto-fire, track the last substantive input | Clean run with six continuations. **Keep** |

Lessons the author draws:
- Rolling back in iteration 2 was right, because the fix was at the wrong level.
- Each iteration taught something the previous one could not.
- Observations got sharper: "the task did not complete", then "ten fires with no tool dispatches", then "auto-fire regresses chat".
- None of this used an evaluation harness. The comparisons were ad hoc.

---

## 9. What goes wrong at each step

| Step | Typical failure | Counter |
|---|---|---|
| Observe | Treating one bad run as a pattern | Re-run a few times |
| | Believing terminal output over the trace, or the trace over files on disk | Check all three; files on disk are the most authoritative |
| | Fixing the symptom, not the root cause | Ask "why" until you reach a prompt or mechanism |
| Hypothesise | "The agent should be more careful" | Make it falsifiable |
| | Confusing correlation and cause | Test by removing the suspected cause |
| | Overly broad ("the design is wrong") | One specific change |
| Change | Several changes at once | Scope tightly |
| | Incomplete rollback | Revert everything |
| | Side effects of the edit | Review the whole diff |
| Compare | Judging small changes from one run | Measure the noise floor first |
| | Using the wrong metric | Measure what the hypothesis predicted |
| | Confirmation bias | Write the criteria before re-running |
| Decide | Keeping changes that did not clearly help | Make a change pay for itself |
| | Rolling back too early | Give a sound idea a couple of fair tries |
| | Not recording what you learned | Keep a notes file and good commit messages |

---

## 10. When ad-hoc comparison is enough

Ad-hoc (one run before, one after, judged by eye) worked in the course because:
- the changes were large and qualitative;
- the signatures were binary: a plan existed or not, writes happened or not, the cap was hit or not;
- the baseline was known and reproducible enough.

It stops working when:
- changes are small and quantitative ("latency improved?");
- the signal is gradual ("summaries seem a bit better");
- the baseline itself is unstable.

Then you need evaluation infrastructure: a benchmark, a scoring method, and aggregate results over many runs. The lesson calls that a different investment and arguably a different course.

---

## 11. Interactive lab

Section A shows trace shapes for the four signatures, healthy and unhealthy. Section B shows how a small number of runs can hide a real change.

---

## 12. Final code state

```text
agent-harness/
├── requirements.txt           # + langsmith==0.1.147
├── .env.example               # + LANGCHAIN_API_KEY, LANGCHAIN_PROJECT, LANGCHAIN_TRACING_V2
└── harness/
    ├── agent.py               # client = wrap_openai(OpenAI())
    ├── subagents.py           # wrapped client, @traceable subagent loop
    └── tools/
        └── registry.py        # @traceable(run_type="tool") on dispatch
```

This is the last build step in the course. Other files added to the repository's final branch are lesson notes and workshops, not harness code.

---

## 13. Design decisions and trade-offs

| Decision | Why | Trade-off |
|---|---|---|
| Hosted tracing service | Quick setup, good UI | Sends your data to a third party |
| Wrapper plus decorators | Tiny code change | Only traces what you wrap |
| Trace models and tools only | Covers most behaviour | Compaction, offloading and Ralph decisions appear only indirectly |
| Pinned SDK | Reproducible lesson | Ages |
| Run-type tags | Filter by kind | Names default to the function name |
| Ad-hoc optimisation | No new infrastructure | Cannot detect small changes |
| Fixes at the prompt level | Cheap and quick | Soft and model-dependent |

---

## 14. Coverage note: what the course does not build

| Promised in | Promise | What the course actually contains |
|---|---|---|
| Course description | Build an evaluation harness, run optimisation against live benchmarks, measure pass rates | Not built. The final lesson says so |
| Lecture 49 | Remedies 2 to 4 rely on a benchmark runner | Described only |
| Lecture 51 and 52 | Tracing and trace reading | Covered, with demo and workshop |
| Lecture 53 | Optimisation loop | Covered as a method, ad hoc |

The course description also mentions "progressive tool disclosure". The workshop in Section 8 says it was not built. If either is important to you, treat it as a gap to fill yourself.

---

## 15. Limits and hardening ideas (my analysis)

> From reading the code and notes. I did not run tracing.

1. **Tool failures can look like successes.** `dispatch` catches exceptions and returns an `error:` string. The traced function therefore returns normally, so the span is marked a success. A zero error rate on the dashboard does not mean tools never failed. Filter on output text starting with `error`, or record failures explicitly.
2. **Privacy.** Traces carry prompts, file contents, search results and tool output to an external service. Review what may leave your machine, redact secrets, and know how to switch tracing off by removing the environment settings.
3. **Names.** Every tool run is called `dispatch`, so the tool name is visible only inside the input. A per-call run name would make filtering easier.
4. **Large inputs.** The subagent loop is traced with its whole message list as input, which makes big traces.
5. **No session grouping.** Without a thread or session id, traces of one session are not tied together.
6. **Coverage gaps.** Compaction, offloading, Ralph's decisions and plan reminders have no spans of their own. You can see their effects in model inputs, not their decisions.
7. **Variable names.** The course uses `LANGCHAIN_*` names. I did not check current LangSmith documentation, which may prefer different names or newer SDK versions.
8. **Cost.** Tracing adds network calls and a pinned old SDK may drift from the service.
9. **Trace-reading is manual.** The four signatures could be turned into automatic checks, for example "model runs with no tool dispatch in a row" or "plan task changed status more than twice".
10. **What a real evaluation harness adds:** a fixed task set with expected results, a scorer, repeated runs for a noise estimate, per-category pass rates, and a run after every change. That is what would make remedies 2 to 4 in section 2 work.
11. **Instructor opinions** about particular companies, products and model releases appear in the lectures. I left them out.

---

## 16. Exercises
1. **Explain the argument.** In three sentences, say why neither the model nor the user can be responsible for observability.
2. **Pick the remedy.** For each of the four failure modes, say which remedy applies and what it requires.
3. **Instrument.** Add the two wrappers and two decorators, run one prompt, and find your traces.
4. **Name your runs.** Change the decorator so the tool name appears in the run name. How does filtering improve?
5. **Find the invisible failure.** Make a tool fail on purpose. Is the span marked as an error? Fix it.
6. **Thread your sessions.** Add a session id so traces group together.
7. **Latency filter.** Find all runs slower than ten seconds. What are they?
8. **Read a healthy trace.** Describe in words what a healthy trace of the Flask blog build looks like: depth, counts, latency balance.
9. **Reproduce signature 1.** Use the step-by-step phrasing. Count model runs with no dispatches.
10. **Reproduce signature 4.** Send the terse task with no plan-first instruction. How many plan tasks appear?
11. **Fix signature 3.** Add retrieval-routing guidance to the worker prompt. Re-run the three evaluations and compare dispatch counts.
12. **Write your own signature.** Document one new failure in the four-part form (shows, missing, root cause, fix).
13. **Run the loop.** Pick a small annoyance, write a falsifiable hypothesis and the criteria before re-running, change one thing, and decide. Record the result.
14. **Measure noise.** Run the same task five times unchanged. How much do the traces differ? What does that say about your last tweak?
15. **Design an evaluation harness.** Sketch the files, the scoring and what it would run after every change.
16. **Privacy review.** List what your traces contain. What would you redact before using this at work?

---

## 17. Revision cards
**Q:** Why do agents fail silently?
**A:** Nothing in a bare harness records why a run went wrong, so you are left to guess.

**Q:** Why is observability the harness's responsibility?
**A:** Only the harness sees model calls, tool dispatch, context state, timing and failures. The model cannot reliably explain itself and users cannot read traces.

**Q:** Name the four observability failure modes.
**A:** Silent failure, hard-to-reproduce errors, regression blindness and aggregate blindness.

**Q:** What remedy addresses silent failure?
**A:** Tracing: record model calls, tool dispatch and context state in a queryable log.

**Q:** What do remedies for reproducibility, regressions and aggregate failures have in common?
**A:** An evaluation harness: a benchmark run after every change, scored and tracked.

**Q:** Does this course build an evaluation harness?
**A:** No. The final lesson says so, despite the course description.

**Q:** How do you trace model calls?
**A:** Wrap the client with the LangSmith OpenAI wrapper.

**Q:** How do you trace tool calls?
**A:** Decorate `dispatch` with `traceable(run_type="tool")`.

**Q:** How do you see subagent nesting?
**A:** Decorate the subagent loop as a chain with a name, and wrap the subagent's client.

**Q:** Which environment variables are set?
**A:** The API key, the project name and the tracing switch (all named after LangChain).

**Q:** Why can a trace show zero errors while tools failed?
**A:** `dispatch` catches exceptions and returns an error string, so the span succeeds (my analysis).

**Q:** What does a trace tell you by what is missing?
**A:** For example no plan updates, no writes, one huge model call or flat nesting.

**Q:** Describe an ask-permission loop in a trace.
**A:** Many text-only model runs, few or no dispatches, short latency, nothing written.

**Q:** Describe under-decomposition in a trace.
**A:** A one or two task plan and one long model call issuing many writes, then a single plan update.

**Q:** Where are most failure fixes found?
**A:** Upstream of the mechanism, in prompts, guidelines, continuation phrasing and task descriptions.

**Q:** List the five steps of the optimisation loop.
**A:** Observe, hypothesise, change, re-run and compare, decide.

**Q:** What makes a hypothesis good?
**A:** It is falsifiable: if I change X, I expect to see Y.

**Q:** Why change one thing at a time?
**A:** Otherwise you cannot attribute the difference.

**Q:** What is a noise floor?
**A:** The natural variation between runs with no change; differences smaller than it prove nothing.

**Q:** When is ad-hoc comparison enough?
**A:** For large qualitative changes with binary signatures and a reproducible baseline.

**Q:** Why was Ralph made user-invoked?
**A:** Automatic firing based on a plan file's existence misfired in ordinary conversations.
