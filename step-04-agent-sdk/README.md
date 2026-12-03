# Step 04: The Same Worker on the Claude Agent SDK

Now you hand the loop to a library. In this step you run the same AP worker on the Claude Agent SDK and map every line of your step 3 loop to where the SDK does it, does it differently or leaves it to you. You give the worker its first action that needs a person, proposing that an invoice is ready to pay, and gate it two ways: a permission callback that answers at once, and an approval that pauses the run and resumes it when the person answers. This step ends the first milestone.

> 🏬 **Stockroom's ask:** Stockroom doesn't want to maintain its own agent runtime forever. Show what an SDK takes over, what it decides for us by default, and that nothing reaches "ready to pay" without a person.

## Learn first

- [22.1 What does a library take over from my loop?](https://agentfactory.panaversity.org/building-ai-workers/agent-sdks/from-your-loop-to-a-library/). The ladder from your own loop to an SDK and a hosted runtime.
- [22.2 Where did each line of my loop go?](https://agentfactory.panaversity.org/building-ai-workers/agent-sdks/the-map/). The mapping table you fill in for your own code.
- [22.3 What does an SDK tell me about a run?](https://agentfactory.panaversity.org/building-ai-workers/agent-sdks/one-run-start-to-finish/). The four things to collect about every run.
- [22.5 Who decides whether a tool may run?](https://agentfactory.panaversity.org/building-ai-workers/agent-sdks/who-may-run-a-tool/). A permission callback, and an approval that hands the call back to resume later.
- [22.6 What ends a run, and is its answer good enough?](https://agentfactory.panaversity.org/building-ai-workers/agent-sdks/what-counts-as-done/). A limit only stops a run; an acceptance check says its answer may be handed over.
- [22.9 What does an SDK still leave to me?](https://agentfactory.panaversity.org/building-ai-workers/agent-sdks/what-an-sdk-still-leaves-to-you/). The runtime it leaves you.

**Official docs:**

- [Agent SDK overview](https://code.claude.com/docs/en/agent-sdk/overview) and [TypeScript reference](https://code.claude.com/docs/en/agent-sdk/typescript).
- [Permissions](https://code.claude.com/docs/en/agent-sdk/permissions) and [User input and approvals](https://code.claude.com/docs/en/agent-sdk/user-input).
- [MCP in the SDK](https://code.claude.com/docs/en/agent-sdk/mcp) and [Sessions](https://code.claude.com/docs/en/agent-sdk/sessions).
- [Hooks](https://code.claude.com/docs/en/agent-sdk/hooks) and [Observability](https://code.claude.com/docs/en/agent-sdk/observability).

## Why this step matters

Every SDK chooses defaults for you: which built-in tools are on, where sessions are saved, where traces go, what it may spend. A worker for a paying client can't run on defaults you haven't read. Mapping your own loop to the SDK is how you find them.

## Why this technology in an AI Worker: the Claude Agent SDK

- **What it is.** Anthropic's library that runs the agent loop for you, with the same harness as Claude Code: tools, permissions, hooks, sessions and subagents.
- **Why an AI Worker uses it.** It removes the loop code you would otherwise maintain, and adds tested permission, approval and session handling.
- **What it solves.** Less code to own, and a standard place for the rules about who may run which tool.
- **Alternatives.** Your own loop (steps 1 to 3), Claude Managed Agents (step 5), or OpenAI's Agents SDK (an optional port below).

## What you will learn

- Run the worker on the Agent SDK, with your MCP connector and only the tools it needs
- Turn off every built-in tool the job doesn't need
- Map each line of your loop to the SDK in a table
- Gate a tool with a permission callback, and with an approval that pauses and resumes a run
- Add an acceptance check that decides whether a run's answer may be handed over
- Make your own design call (what counts as done), defend it against Claude's challenge, and record who decided what

## What you will build

`step-04-agent-sdk/worker/` runs the triage on the Claude Agent SDK, against the step 3 connector (copied and renamed `lsiw-step-04-connector`). A new tool, `propose_ready_to_pay`, records a proposal that an invoice can be paid. It never pays: in this step a proposal is a row in a local `approvals.csv`. A permission callback refuses it for any invoice that isn't a full match. For the rest, the run pauses, prints the proposal, and resumes when you approve or reject it on the command line. An acceptance check refuses to hand over a triage that lists an invoice twice or skips one.

## Key concepts

- **Harness**: The code around the model that runs tools, enforces permissions and keeps the session.
- **Permission callback**: A function the SDK asks before each tool call, which answers allow or deny at once.
- **Approval that resumes**: A tool call handed back to a person, with the run paused until their answer arrives.
- **Acceptance check**: A check on the final answer, separate from the limits that only stop a run.
- **The map**: Your table of where each line of your own loop went.

## Outline

1. From your loop to a library
2. The SDK's defaults, read and changed
3. Your connector in the SDK
4. The map
5. A permission callback
6. An approval that pauses and resumes
7. What counts as done

## Prerequisites

- [Step 3](../step-03-connector-as-hands/)

## Build it with Claude Code

> 🧭 **Work with the [Panaversity AI Method](../docs/panaversity-ai-method.md).** Read Stockroom's ask and the submission checklist first, paste the prompts below as your brief, then improve, check and commit with the [end-of-step prompt](../docs/panaversity-ai-method.md#a-prompt-for-the-end-of-each-step).

**1. Start a new thread for this step, then copy your step 3 code.**

```text
Copy my step-03 code into step-04-agent-sdk/, skipping README.md, NOTES.md, run.md, node_modules/, .wrangler/, dist/, traces/, .env and .dev.vars. Rename the connector Worker to lsiw-step-04-connector, create a Neon branch step-04 from step-03 and point the connector at it. Run npm install and all tests.
```

**2. Read the defaults and fill in the map.**

```text
Read the Agent SDK overview, TypeScript reference and permissions docs. List every default that matters for an unattended worker: built-in tools, permission mode, where sessions and traces are saved, and any spending or turn limits. Then make a table in NOTES.md with one row per part of my step 3 loop and where the SDK does it, does it differently, or leaves it to me, as in book lesson 22.2. Wait for my approval before changing code.
```

**3. Run the worker on the SDK.**

```text
Rewrite the worker on the Claude Agent SDK. Turn off every built-in tool, allow only my connector's four read-only tools, keep a turn limit and my dollar cap, and keep the OpenTelemetry trace with the run's session id and request ids. Run the triage for Karachi Foods and compare its result, cost and trace with step 3's.
```

**4. Add a gated action.**

```text
Add a local tool, propose_ready_to_pay, that appends a proposal row (invoice, company, reason, run id, time) to approvals.csv and never pays anything. Gate it two ways: a permission callback that denies it unless the invoice is a full three-way match, and, for allowed calls, an approval that pauses the run, shows me the proposal on the command line, and resumes with my answer. Add tests for allow, deny, approve and reject.
```

**5. Your design call: what counts as done.** The rail: no triage reaches a person until your own code has checked it. Yours: what the check demands. Nothing skipped and nothing listed twice is the minimum. Decide what else (a reason on every mismatch? amounts that add up? a cost ceiling?) and what happens to a triage that fails. Think it through yourself first: in the Decisions table of `NOTES.md`, write at least two ways to do it, the one you choose and why, and commit it in GitHub Desktop (`step-04: design call`) before you ask Claude, so your history shows you decided first ([how](../docs/design-calls.md)). Then let Claude challenge you.

```text
Read my design call on what counts as done in NOTES.md. Don't give me your answer. Tell me which sound options I missed, what each option costs and how it could fail for Stockroom, then ask me what happens to a triage my check rejects at 2 a.m., when nobody is watching, and the one question most likely to change my mind. When I have decided, record my final choice in the Decisions table, marked "Me", update ARCHITECTURE.md if it changes the shape I drew, and build that choice in the prompts that follow.
```

**6. Build the acceptance check.**

```text
Add the acceptance check from my design call. At least, it refuses to hand over a triage that skips an open invoice or lists one twice, and records why. Then run the whole flow once for each company, approve one proposal and reject one, and write run.md for the Karachi Foods run.
```

**7. Optional: port to OpenAI.** Ask Claude to run the same worker on the OpenAI Agents SDK, with the same tools and the same approval, and to add a column for it to your map.

**8. Record your project defence** for milestone 1 ([SUBMITTING.md](../SUBMITTING.md#10-defend-your-project)).

## Testing targets

- Tests for the permission callback, the approval and the acceptance check
- One real run per company on the Agent SDK

## Submission checklist

Submit through your **fork**, following [SUBMITTING.md](../SUBMITTING.md). ⛔ Do not open a pull request to the bootcamp repo.

- [ ] Your fork is synced with the bootcamp repo
- [ ] All code for this step is in `step-04-agent-sdk/` and pushed to your fork
- [ ] No secrets are committed
- [ ] Every built-in tool the job doesn't need is off, and NOTES.md lists each default you changed
- [ ] NOTES.md has your map: every part of your loop and where the SDK put it
- [ ] `propose_ready_to_pay` is denied for any invoice that isn't a full match, and allowed calls wait for your approval
- [ ] `run.md` and `trace.png` show one run with one approval and one rejection
- [ ] **Project defence** recorded and linked in NOTES.md (milestone 1)
- [ ] **[Decisions](../docs/design-calls.md):** the Decisions table in `NOTES.md` has this step's design call, marked Me, with the options you weighed and why, committed before the code that builds it, and every other choice that matters, with who decided it
- [ ] **[Reflection](../docs/take-charge-of-your-own-learning.md#after-each-step-reflect):** `NOTES.md` ends with three lines in your own words: what you learned, what was hard and how you got past it, and what you will learn next on your own
- [ ] Tagged `step-04-done` and pushed

## References

- [Chapter 22. Agent SDKs](https://agentfactory.panaversity.org/building-ai-workers/agent-sdks/)
- [Claude Agent SDK](https://code.claude.com/docs/en/agent-sdk/overview)

---

← [Step 03: The Connector as the Worker's Hands](../step-03-connector-as-hands/) · [Roadmap](../README.md#roadmap) · [Step 05: A Hosted Worker on Claude Managed Agents](../step-05-hosted-worker/) →
