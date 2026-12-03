# Step 01: The Agent Loop by Hand

An agent, in code, is a loop around a model API. In this step you write that loop yourself, in TypeScript, on the Claude Messages API, with nothing hidden: the model only asks for a tool, and your code runs it, keeps the whole conversation, and decides when to stop. The worker's first job is small but real: read one company's open supplier invoices and say which ones match their purchase order.

> 🏬 **Stockroom's ask:** Before Stockroom sells a service built on an AI Worker, its founders want an engineer who knows exactly what the worker does on every turn. Build the loop by hand, so nothing about it is magic.

## Learn first

This bootcamp is the hands-on companion to [The AI Agent Factory](https://agentfactory.panaversity.org/). Study these lessons **before** you start:

- [21.1 What is an agent, in code?](https://agentfactory.panaversity.org/building-ai-workers/agent-loop-by-hand/what-an-agent-is-in-code/). Call, keep, check, run and return, and the three decisions that belong only to your code.
- [21.2 How do I describe a tool to the model?](https://agentfactory.panaversity.org/building-ai-workers/agent-loop-by-hand/a-tool-is-a-name-a-description-and-a-schema/). A tool's name, description and JSON Schema, and what strict tool use guarantees.
- [21.3 How does my code know why the model stopped?](https://agentfactory.panaversity.org/building-ai-workers/agent-loop-by-hand/one-turn-request-response-and-stop-reason/). The stop reason decides what your loop does next.
- [21.4 What do I send back after I run a tool?](https://agentfactory.panaversity.org/building-ai-workers/agent-loop-by-hand/running-the-tools-and-sending-back-the-results/). One result per call, matched by id, failures included.
- [21.5 Who remembers the conversation?](https://agentfactory.panaversity.org/building-ai-workers/agent-loop-by-hand/the-conversation-is-an-array-you-own/). A stateless API leaves the conversation in your program.
- [Lab 21](https://agentfactory.panaversity.org/building-ai-workers/agent-loop-by-hand/lab/). The book's own version of this build, for Brightline.

**Official docs:**

- [Messages API](https://platform.claude.com/docs/en/api/messages). The request and response you send and read every turn.
- [Define tools](https://platform.claude.com/docs/en/agents-and-tools/tool-use/define-tools) and [Handle tool calls](https://platform.claude.com/docs/en/agents-and-tools/tool-use/handle-tool-calls). The exact shapes of a tool definition, a `tool_use` block and a `tool_result`.
- [Handling stop reasons](https://platform.claude.com/docs/en/build-with-claude/handling-stop-reasons). Every stop reason and what to do with it.
- [TypeScript SDK](https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/typescript). The official client you call the API with.

## Why this step matters

Every later layer in this bootcamp, the SDK, the hosted runtime, the memory and the dream, is this loop with parts taken over by someone else. If you have written the loop once, you can read any of them and know what they took over and what they left to you. When a hosted run goes wrong in step 7, you'll find the bug faster because you once owned every line.

## Why this technology in an AI Worker: the Claude Messages API

- **What it is.** Anthropic's stateless HTTP API: you send the whole conversation and the tool definitions, and the model replies with text or a request to call a tool.
- **Why an AI Worker uses it.** It is the lowest layer every Claude worker runs on, including the Agent SDK and Managed Agents. Writing against it directly shows you what each higher layer does for you.
- **What it solves.** A program that can let a model decide which lookups to make, while your code keeps control of what runs, what is kept and when to stop.
- **Alternatives.** A tool runner in the SDK, the Claude Agent SDK (step 4), Claude Managed Agents (step 5), or another provider's API such as OpenAI's Responses API (an optional port below).

## What you will learn

- Write the five parts of an agent loop: call, keep, check, run and return
- Define tools with a name, a description and a strict JSON Schema
- Branch on the stop reason, and send back one `tool_result` per `tool_use`, matched by id
- Keep the conversation as an array your program owns, and return the model's content unchanged
- Pin the model and the SDK version
- Make your own design call (what counts as a match), defend it against Claude's challenge, and record who decided what

## What you will build

A Node.js command, `npm run triage -- --company karachi-foods`, in `step-01-agent-loop-by-hand/worker/`. It loads seed data from local JSON files (two companies, Karachi Foods and Lahore Traders, each with suppliers, purchase orders, goods receipts and supplier invoices), gives the model three read-only tools (`list_open_invoices`, `get_purchase_order`, `get_goods_receipt`), runs the loop until the model stops, and prints a short triage: each invoice marked **match**, **mismatch** (with the reason) or **needs a person**. The seed data has planted problems: a price that changed, a short shipment and an invoice sent twice.

## Key concepts

- **Agent loop**: Call the model, keep its reply, check the stop reason, run any tools it asked for, and return the results, until it stops.
- **Stop reason**: Why the model stopped (`end_turn`, `tool_use`, `max_tokens` and others), which decides your next move.
- **Tool definition**: A name, a description and a JSON Schema the model reads to choose and call a tool.
- **The conversation array**: The list of messages your code sends each turn, because the API keeps nothing between calls.
- **Three-way match**: An accounts payable check that an invoice agrees with its purchase order and with what was actually received.

## Outline

1. An agent is a loop
2. The seed data and the three-way match
3. Three tools, strictly defined
4. One turn: request, response, stop reason
5. Running tools and sending back results
6. The array you own
7. A first triage, read line by line

## Prerequisites

- [Step 0](../step-00-readiness-check/), passed
- The tools and accounts in the [main README](../README.md#prerequisites)

## Build it with Claude Code

> 🧭 **Work with the [Panaversity AI Method](../docs/panaversity-ai-method.md).** Read Stockroom's ask and the submission checklist first, paste the prompts below as your brief, then improve, check and commit with the [end-of-step prompt](../docs/panaversity-ai-method.md#a-prompt-for-the-end-of-each-step).

Work in a thread of your bootcamp's Claude project, on your local clone. Paste each prompt in order, read what Claude proposes before you approve it, and commit yourself in GitHub Desktop. Claude never commits or pushes.

**1. Start a new thread for this step, then set up the project.**

```text
Read AGENTS.md and this step's README. In step-01-agent-loop-by-hand/worker/, set up a strict TypeScript Node.js project with the official Anthropic TypeScript SDK, pinned versions, and scripts for triage, test and typecheck. Read ANTHROPIC_API_KEY from a git-ignored .env and commit only .env.example. Pin the model in one config file. Explain each file before you write it.
```

**2. Generate the seed data.**

```text
Create seed data in worker/data/ as JSON for two companies, Karachi Foods and Lahore Traders: suppliers, purchase orders with lines, goods receipts and about 15 supplier invoices each. Plant these problems and list them in data/README-seed.md (not in the step README): a unit price that changed, a short shipment, an invoice sent twice under a new number, and one supplier that writes credits on its own form. Keep it small enough to read.
```

**3. Your design call: what counts as a match.** The rails: the worker reads only one company's data, and it never guesses; when it isn't sure, it says so. Yours: the match rule. Is a price a few rupees off still a match? A delivery one carton short? When does the worker hand an invoice to a person instead of calling it a mismatch? Think it through yourself first: in the Decisions table of `NOTES.md`, write at least two ways to do it, the one you choose and why, and commit it in GitHub Desktop (`step-01: design call`) before you ask Claude, so your history shows you decided first ([how](../docs/design-calls.md)). Then let Claude challenge you.

```text
Read my design call on what counts as a match in NOTES.md. Don't give me your answer. Tell me which sound options I missed, what each option costs and how it could fail for Stockroom, then ask me what my rule does with an invoice priced 0.4% above its purchase order, and the one question most likely to change my mind. When I have decided, record my final choice in the Decisions table, marked "Me", and build that choice in the prompts that follow.
```

**4. Plan the loop.**

```text
Before writing the loop, explain in plain words the five parts of an agent loop from book lesson 21.1, the stop reasons I must handle from the stop-reasons docs, and how tool_use and tool_result blocks are matched by id. Then plan three read-only tools (list_open_invoices, get_purchase_order, get_goods_receipt) with tight, strict JSON Schemas and descriptions written for the model. Wait for my approval.
```

**5. Write the loop.**

```text
Write the loop in worker/src/loop.ts. Keep the conversation as an array this program owns, append the model's content unchanged, run every tool the model asked for, and send back exactly one tool_result per tool_use, with is_error set when a tool fails. Branch on every stop reason. Add the triage command that runs it for the company named on the command line, reading only that company's data, and prints match, mismatch with reason, or needs a person for each invoice, by the match rule from my design call.
```

**6. Test it.**

```text
Add tests with a fake model client (no API calls) that prove: a tool_result is sent for every tool_use, matched by id; a failing tool comes back as is_error, not as a crash; the loop stops on end_turn; and the triage for one company never reads the other company's files. Then run one real triage for Karachi Foods and save the output and the request ids in step-01-agent-loop-by-hand/run.md.
```

**7. Optional: port to OpenAI.** If you want the comparison from lesson 21.6, ask Claude to add a second loop on OpenAI's Responses API, kept stateless, and to write in NOTES.md the four differences in how a tool call travels.

## Testing targets

- The loop's unit tests, with a fake client
- One real run on the Claude Messages API

## Submission checklist

Submit through your **fork**, following [SUBMITTING.md](../SUBMITTING.md). ⛔ Do not open a pull request to the bootcamp repo.

- [ ] Your fork is synced with the bootcamp repo
- [ ] All code for this step is in `step-01-agent-loop-by-hand/` and pushed to your fork
- [ ] No secrets are committed (`.env.example` only)
- [ ] The tests pass, including one tool_result per tool_use and an error that comes back as `is_error`
- [ ] `run.md` records one real triage, with its request ids, and the triage finds at least two of the planted problems
- [ ] `trace.png` shows the run's printed turns (real traces start in step 2)
- [ ] NOTES.md says, in your own words, where your loop makes each of its three decisions: which tools run, what is kept, and when to stop
- [ ] **[Decisions](../docs/design-calls.md):** the Decisions table in `NOTES.md` has this step's design call, marked Me, with the options you weighed and why, committed before the code that builds it, and every other choice that matters, with who decided it
- [ ] **[Reflection](../docs/take-charge-of-your-own-learning.md#after-each-step-reflect):** `NOTES.md` ends with three lines in your own words: what you learned, what was hard and how you got past it, and what you will learn next on your own
- [ ] Tagged `step-01-done` and pushed

## References

- [Chapter 21. The Agent Loop by Hand](https://agentfactory.panaversity.org/building-ai-workers/agent-loop-by-hand/)
- [Messages API](https://platform.claude.com/docs/en/api/messages)

---

← [Step 00: Are You Ready? Readiness Check](../step-00-readiness-check/) · [Roadmap](../README.md#roadmap) · [Step 02: Stops, Failures and Traces](../step-02-stops-failures-and-traces/) →
