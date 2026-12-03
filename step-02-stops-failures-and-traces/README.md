# Step 02: Stops, Failures and Traces

A loop that works on a good day is not yet a worker. In this step you add the stops a model never adds for you (a turn limit, a cost cap and a time limit, checked before every model call), sort every failure by whose fault it is, and give every run a trace: a span for each model call and each tool call, with its tokens, cost and request id. From now on, every run can be explained after the fact.

> 🏬 **Stockroom's ask:** Stockroom will run this worker for many customers, unattended. It needs every run to stop by itself within a budget, and to leave a record that shows exactly what happened and what it cost.

## Learn first

- [21.8 What stops a loop that never finishes?](https://agentfactory.panaversity.org/building-ai-workers/agent-loop-by-hand/the-stops-you-add-yourself/). A turn limit, a cost cap and a time limit, checked before every model call.
- [21.9 A call failed. Do I fix it, or try again?](https://agentfactory.panaversity.org/building-ai-workers/agent-loop-by-hand/when-the-loop-goes-wrong/). Fix your own errors, retry the service's with backoff, and record every request id.
- [21.10 How do I know which steps really ran?](https://agentfactory.panaversity.org/building-ai-workers/agent-loop-by-hand/reading-a-trace/). A span for every model call and tool call, and what a trace can and can't prove.
- [21.12 What does each call cost, and how do I pay less?](https://agentfactory.panaversity.org/building-ai-workers/agent-loop-by-hand/tokens-caching-and-what-a-call-costs/). Reading tokens, and prompt caching for the repeated start of every request.
- [21.13 How do I keep the loop working next month?](https://agentfactory.panaversity.org/building-ai-workers/agent-loop-by-hand/versions-models-and-keys/). Pinning the API version, the model, the prompt and the prices.

**Official docs:**

- [Errors](https://platform.claude.com/docs/en/api/errors) and [Rate limits](https://platform.claude.com/docs/en/api/rate-limits). Which errors to retry, and how.
- [Prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching). Making the fixed start of every request cheaper.
- [Pricing](https://platform.claude.com/docs/en/about-claude/pricing). The prices your cost cap is computed from.
- [OpenTelemetry for JavaScript](https://opentelemetry.io/docs/languages/js/) and its [generative AI conventions](https://opentelemetry.io/docs/specs/semconv/gen-ai/). Standard spans for model and tool calls.

## Why this step matters

A worker sold by the outcome must know what each outcome costs, and must never run away with a client's budget. And when a client asks "why did it hold this invoice?", the answer has to come from the trace, not from the worker's own story about what it did.

## Why this technology in an AI Worker: OpenTelemetry traces

- **What it is.** An open standard for recording each piece of work as a span, with a start, an end, attributes and a parent, collected into one trace per run.
- **Why an AI Worker uses it.** A run makes many model and tool calls. A trace shows which ran, in what order, how long each took and what each cost.
- **What it solves.** "It said it checked the receipt" versus proof that `get_goods_receipt` ran, with which input and which result.
- **Alternatives.** Plain structured logs, a vendor's tracing (the Agent SDK's in step 4 and the hosted session's events in step 5), or an LLM observability product. OpenTelemetry keeps your traces portable across all of them.

## What you will learn

- Add a turn limit, a dollar cap and a time limit, checked before every model call, and a deadline on every request
- Sort failures: fix your own, retry the service's with backoff, and show the answer when the model declines
- Record a span for every model call and tool call, with tokens, cost and request id
- Compute what a run cost from its usage, and cut it with prompt caching
- Write a run record a person can read
- Make your own design call (the run's limits and retries), defend it against Claude's challenge, and record who decided what

## What you will build

The step 1 worker, now with a `RunBudget` (turns, dollars, seconds) checked before every call, retries with backoff for the errors that deserve them, and an OpenTelemetry trace for every run, exported locally to a JSON file and viewable in a local trace viewer. Every run ends with a stop reason of your own (`finished`, `turn_limit`, `cost_cap`, `time_limit`, `model_declined` or `failed`) and a one-page run record: trigger, company, tools called, stop reason, cost and request ids.

## Key concepts

- **Run budget**: The limits your code checks before every model call, because the model never stops for cost.
- **Retryable error**: A failure on the service's side (overloaded, rate limited) that may succeed later, unlike a bad request, which must be fixed.
- **Span and trace**: One timed piece of work, and the tree of spans for one run.
- **Prompt caching**: Marking the fixed start of a request so later calls read it from cache at a lower price.
- **Run record**: The short, human-readable summary of one run that you commit as `run.md`.

## Outline

1. The stops a model never adds
2. Whose fault is this failure?
3. Retries with backoff, and request ids
4. A span for every call
5. What a run costs
6. Caching the fixed start
7. The run record

## Prerequisites

- [Step 1](../step-01-agent-loop-by-hand/)

## Build it with Claude Code

> 🧭 **Work with the [Panaversity AI Method](../docs/panaversity-ai-method.md).** Read Stockroom's ask and the submission checklist first, paste the prompts below as your brief, then improve, check and commit with the [end-of-step prompt](../docs/panaversity-ai-method.md#a-prompt-for-the-end-of-each-step).

**1. Start a new thread for this step, then copy your step 1 code.**

```text
Copy my step-01 code into step-02-stops-failures-and-traces/ so I can build on it. Copy only source, config and seed data: skip README.md (this folder already has the bootcamp's README, which must not change), NOTES.md, run.md, node_modules/, dist/ and .env. Run npm install and the tests, and confirm they pass.
```

**2. Plan the stops and the failures.**

```text
From book lessons 21.8 and 21.9 and the Anthropic errors and rate-limits docs, list every way my loop can fail or run forever, and sort each into: my bug (fix it), the service's problem (retry with backoff), or the model declining (show its answer). Then plan a RunBudget with a turn limit, a dollar cap computed from the pricing page and the response's usage, and a time limit, all checked before every model call, plus a per-request deadline. Wait for my approval.
```

**3. Your design call: the run's limits and retries.** The rail: every run has a turn limit, a dollar cap and a time limit, checked before every model call. Yours: the numbers and the retry policy: which errors you retry, how many times, how long you wait, and what a run that hits a limit hands back. Base the numbers on your own step 1 runs, not a guess. Think it through yourself first: in the Decisions table of `NOTES.md`, write at least two ways to do it, the one you choose and why, and commit it in GitHub Desktop (`step-02: design call`) before you ask Claude, so your history shows you decided first ([how](../docs/design-calls.md)). Then let Claude challenge you.

```text
Read my design call on the run's limits and retries in NOTES.md. Don't give me your answer. Tell me which sound options I missed, what each option costs and how it could fail for Stockroom, then ask me what a run that hits my dollar cap halfway through a 600-invoice month-end hands back, and the one question most likely to change my mind. When I have decided, record my final choice in the Decisions table, marked "Me", and build that choice in the prompts that follow.
```

**4. Build them.**

```text
Implement the plan, with the limits and retry policy from my design call. Each run must end with one of these stop reasons of my own: finished, turn_limit, cost_cap, time_limit, model_declined or failed, and must record every request id. Keep prices in one versioned config file with the date I checked them. Add tests with the fake client for each stop reason and for a retry that succeeds on the third attempt.
```

**5. Trace every run.**

```text
Add OpenTelemetry tracing: one trace per run, a span for each model call (model, input and output tokens, cache reads, cost, request id, stop reason) and each tool call (tool name, a short summary of its input, success or error), following the OpenTelemetry generative AI conventions where they fit. Export to a JSON file per run in traces/ (git-ignored) and show me how to open it in a local trace viewer. Never put a key or a whole invoice in a span.
```

**6. Cache and measure.**

```text
Mark the system prompt and tool definitions for prompt caching, run the triage twice for Karachi Foods, and compare the two runs' cost and cache reads. Then write step-02-stops-failures-and-traces/run.md for the second run: trigger, company, tools called, stop reason, cost and request ids. Tell me which numbers you couldn't verify.
```

## Testing targets

- Unit tests for every stop reason and for retries
- Two real runs, compared for cost

## Submission checklist

Submit through your **fork**, following [SUBMITTING.md](../SUBMITTING.md). ⛔ Do not open a pull request to the bootcamp repo.

- [ ] Your fork is synced with the bootcamp repo
- [ ] All code for this step is in `step-02-stops-failures-and-traces/` and pushed to your fork
- [ ] No secrets are committed, and no trace file holds a key
- [ ] Tests cover all six stop reasons and a retry with backoff
- [ ] Every run has a dollar cap checked before every model call
- [ ] `run.md` and `trace.png` show one real run, its cost and its request ids, and NOTES.md compares the cost with and without caching
- [ ] **[Decisions](../docs/design-calls.md):** the Decisions table in `NOTES.md` has this step's design call, marked Me, with the options you weighed and why, committed before the code that builds it, and every other choice that matters, with who decided it
- [ ] **[Reflection](../docs/take-charge-of-your-own-learning.md#after-each-step-reflect):** `NOTES.md` ends with three lines in your own words: what you learned, what was hard and how you got past it, and what you will learn next on your own
- [ ] Tagged `step-02-done` and pushed

## References

- [Chapter 21. The Agent Loop by Hand](https://agentfactory.panaversity.org/building-ai-workers/agent-loop-by-hand/)
- [OpenTelemetry generative AI conventions](https://opentelemetry.io/docs/specs/semconv/gen-ai/)

---

← [Step 01: The Agent Loop by Hand](../step-01-agent-loop-by-hand/) · [Roadmap](../README.md#roadmap) · [Step 03: The Connector as the Worker's Hands](../step-03-connector-as-hands/) →
