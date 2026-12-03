# Step 05: A Hosted Worker on Claude Managed Agents

The worker leaves your laptop. In this step you move the AP worker to Claude Managed Agents, where Anthropic runs the loop, the tools and a sandbox for each session, and you keep everything that is still yours: what the agent is, where its sandbox may reach, which tools run without asking, and how much a run may spend. You keep the agent and its environment as reviewed files, applied with a plan and a lock file, so no change reaches the worker without going through git.

> 🏬 **Stockroom's ask:** Stockroom can't run its customers' work on an engineer's laptop. Host the worker, cap every run at a few cents, and make every change to it something a reviewer can read in a pull request.

## Learn first

- [23.1 What moves when the worker leaves my laptop?](https://agentfactory.panaversity.org/building-ai-workers/hosted-agents/the-worker-leaves-the-laptop/). What moves, and what stays yours.
- [23.2 What is a hosted worker made of?](https://agentfactory.panaversity.org/building-ai-workers/hosted-agents/four-resources/). The agent, the environment, the session and its events.
- [23.3 Why did the session go quiet?](https://agentfactory.panaversity.org/building-ai-workers/hosted-agents/reading-a-session/). Reading a session's stop reasons from its events.
- [23.4 How do I change the worker so that every change is reviewed?](https://agentfactory.panaversity.org/building-ai-workers/hosted-agents/resources-as-code/). Resources as files, applied with a plan and a lock file.
- [23.5 What stops a run from spending too much?](https://agentfactory.panaversity.org/building-ai-workers/hosted-agents/a-budget-on-every-run/). A dollar cap on every session.
- [23.7 Where can the worker send data?](https://agentfactory.panaversity.org/building-ai-workers/hosted-agents/the-sandbox-and-its-network/). A sandbox with a network allow list, where every host is a whole open door.
- [23.8 Which tools may run without asking?](https://agentfactory.panaversity.org/building-ai-workers/hosted-agents/permission-policies/). Allow, ask and decide, per tool.

**Official docs:**

- [Managed Agents overview](https://platform.claude.com/docs/en/managed-agents/overview) and [quickstart](https://platform.claude.com/docs/en/managed-agents/quickstart).
- [Agent setup](https://platform.claude.com/docs/en/managed-agents/agent-setup), [Environments](https://platform.claude.com/docs/en/managed-agents/environments) and [Sessions](https://platform.claude.com/docs/en/managed-agents/sessions).
- [Budgets](https://platform.claude.com/docs/en/managed-agents/budgets) and [Permission policies](https://platform.claude.com/docs/en/managed-agents/permission-policies).
- [MCP connector in Managed Agents](https://platform.claude.com/docs/en/managed-agents/mcp-connector) and [Events and streaming](https://platform.claude.com/docs/en/managed-agents/events-and-streaming).

## Why this step matters

A hosted runtime takes the loop off your hands, but not the responsibility. Every host on the sandbox's allow list is a door data can leave by, every tool on "allow" runs with nobody watching, and every change made in a console instead of a reviewed file is a change nobody approved.

## Why this technology in an AI Worker: Claude Managed Agents

- **What it is.** Anthropic's hosted agent service: you define an agent and an environment, and start sessions, each with its own sandbox, while Anthropic runs the loop.
- **Why an AI Worker uses it.** A worker that serves many companies around the clock needs a runtime that scales, isolates each session and keeps an event log, without you running servers for the loop.
- **What it solves.** Hosting, isolation per session, budgets, permission policies and a readable record of every session.
- **Alternatives.** Self-hosting the Agent SDK (step 4) in your own runtime, OpenAI's Agents API, or an open-source runtime (book lesson 23.17 compares them).

## What you will learn

- Define the agent and its environment as files, and apply them with a plan and a lock file
- Give the hosted agent your connector, the skill it needs and nothing else
- Set a dollar budget on every session and a network allow list on the sandbox
- Set a permission policy for each tool
- Read a session's events and say why it stopped
- Make your own design call (what the hosted worker may do alone), defend it against Claude's challenge, and record who decided what

## What you will build

`step-05-hosted-worker/agent/` holds the AP worker as files: `agent.yaml` (model, instructions and tools), `environment.yaml` (the sandbox, with a network allow list of exactly one host, your connector), `policies.yaml` (allow, ask or deny for each tool, as you decide; at least, `propose_ready_to_pay` is never allowed without a person) and a lock file. A small `apply` script shows a plan and refuses to apply a change made outside the files. A `start-session` script starts a session for one company with a budget you set from your step 4 costs, streams its events, and writes the run record. The connector is copied and renamed `lsiw-step-05-connector`.

## Key concepts

- **Agent, environment, session, events**: The four resources of a hosted worker: made once and shared, or one per run.
- **Resources as code**: The agent and its environment kept as files, so every change is reviewed and applied the same way.
- **Session budget**: A dollar cap checked between model calls.
- **Network allow list**: The only hosts a session's sandbox may reach.
- **Permission policy**: Whether each tool is allowed, needs a person, or is decided by your code.

## Outline

1. What moves, and what stays yours
2. The four resources
3. The agent and its environment as files
4. Plan, apply and the lock file
5. One open door
6. A budget on every session
7. Reading a session

## Prerequisites

- [Step 4](../step-04-agent-sdk/)

## Build it with Claude Code

> 🧭 **Work with the [Panaversity AI Method](../docs/panaversity-ai-method.md).** Read Stockroom's ask and the submission checklist first, paste the prompts below as your brief, then improve, check and commit with the [end-of-step prompt](../docs/panaversity-ai-method.md#a-prompt-for-the-end-of-each-step).

**1. Start a new thread for this step, then copy your step 4 code.**

```text
Copy my step-04 code into step-05-hosted-worker/, skipping README.md, NOTES.md, run.md, node_modules/, .wrangler/, dist/, traces/, .env and .dev.vars. Rename the connector Worker to lsiw-step-05-connector, create a Neon branch step-05 from step-04 and point the connector at it. Keep the step 4 worker in worker/ for comparison, and create an empty agent/ folder.
```

**2. Your design call: what the hosted worker may do alone.** The rails: your connector is its only MCP server, its network allow list holds only your connector's host, every session has a budget, and propose_ready_to_pay never runs without a person. Yours: for each tool, allow, ask or deny, and the size of a session's budget, worked out from your step 4 costs. Think it through yourself first: in the Decisions table of `NOTES.md`, write at least two ways to do it, the one you choose and why, and commit it in GitHub Desktop (`step-05: design call`) before you ask Claude, so your history shows you decided first ([how](../docs/design-calls.md)). Then let Claude challenge you.

```text
Read my design call on what the hosted worker may do alone in NOTES.md. Don't give me your answer. Tell me which sound options I missed, what each option costs and how it could fail for Stockroom, then ask me why each tool I set to allow shouldn't be ask instead, and the one question most likely to change my mind. When I have decided, record my final choice in the Decisions table, marked "Me", update ARCHITECTURE.md if it changes the shape I drew, and build that choice in the prompts that follow.
```

**3. Plan the hosted worker.**

```text
Read the Managed Agents overview, agent setup, environments, sessions, budgets and permission policies docs, and book lessons 23.2 and 23.4. Explain the four resources and which are shared or per run. Then plan agent.yaml, environment.yaml and policies.yaml for my AP worker: my connector as its only MCP server, a network allow list of my connector's host only, the permission for each tool from my design call. Name every resource with the step number. Wait for my approval.
```

**4. Resources as code.**

```text
Write the files and an apply script that prints a plan of what would change, applies it only when I confirm, records the resource ids and versions in a lock file, and refuses if the live resources differ from the lock file (a change made outside the files). Show me the plan before you apply anything.
```

**5. A session with a budget.**

```text
Write start-session: it takes a company, gets the worker's service token for that company, starts a session with the budget from my design call, streams its events into my OpenTelemetry trace, and writes run.md from the events: trigger, company, tools called, the stop reason, cost and ids. Run it for Karachi Foods. Then run it once with a budget too small to finish, and explain from the events alone why the session stopped.
```

**6. Prove the open door.**

```text
Add a test session that asks the worker to fetch a page from a host not on the allow list, and show from the events that the sandbox refused it. Then explain in NOTES.md why every host I add to the allow list is a whole open door, using book lesson 23.7.
```

## Testing targets

- The apply script's plan and its refusal of out-of-band changes
- One finished session, one stopped by its budget, one refused by the allow list

## Submission checklist

Submit through your **fork**, following [SUBMITTING.md](../SUBMITTING.md). ⛔ Do not open a pull request to the bootcamp repo.

- [ ] Your fork is synced with the bootcamp repo
- [ ] All code for this step is in `step-05-hosted-worker/` and pushed to your fork
- [ ] No secrets are committed, and the lock file holds ids, not keys
- [ ] The agent, environment and policies are files, applied by your script, which refuses out-of-band changes
- [ ] Every session has a budget, and the sandbox allows exactly one host
- [ ] `run.md` and `trace.png` show a finished session, and NOTES.md explains a budget stop from its events
- [ ] NOTES.md lists the agent and environment ids for this step
- [ ] **[Decisions](../docs/design-calls.md):** the Decisions table in `NOTES.md` has this step's design call, marked Me, with the options you weighed and why, committed before the code that builds it, and every other choice that matters, with who decided it
- [ ] **[Reflection](../docs/take-charge-of-your-own-learning.md#after-each-step-reflect):** `NOTES.md` ends with three lines in your own words: what you learned, what was hard and how you got past it, and what you will learn next on your own
- [ ] Tagged `step-05-done` and pushed

## References

- [Chapter 23. Hosted Agents](https://agentfactory.panaversity.org/building-ai-workers/hosted-agents/)
- [Claude Managed Agents](https://platform.claude.com/docs/en/managed-agents/overview)

---

← [Step 04: The Same Worker on the Claude Agent SDK](../step-04-agent-sdk/) · [Roadmap](../README.md#roadmap) · [Step 06: Three Identities and a Vault per Person](../step-06-identities-and-vaults/) →
