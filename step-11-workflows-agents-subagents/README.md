# Step 11: Workflows, Agents and Subagents

Not every part of accounts payable needs an agent. Matching an invoice that agrees with its purchase order and receipt to the cent is a rule, and a rule is cheaper, faster and more predictable in code. In this step you split the job: a fixed Cloudflare Workflow runs the payment run's steps in order, settles what code can decide, and hands only the exceptions to the agent; the agent can hand a hard exception to a subagent with a narrow brief and its own context. This step ends the third milestone.

> 🏬 **Stockroom's ask:** Most invoices match. Stockroom doesn't want to pay a model to confirm what a rule can, or to explain why a simple match took a minute. Use the agent where judgement is needed, and nowhere else.

## Learn first

- [27.1 Workflow or agent](https://agentfactory.panaversity.org/building-ai-workers/agent-architecture/workflow-or-agent/). Who decides what happens next, your code or the model, for each step of the job.
- [27.2 Workflow patterns](https://agentfactory.panaversity.org/building-ai-workers/agent-architecture/workflow-patterns/). Chaining, routing, running side by side and a loop that checks its own work.
- [27.3 An orchestrator and its subagents](https://agentfactory.panaversity.org/building-ai-workers/agent-architecture/an-orchestrator-and-its-subagents/). What the orchestrator decides at run time, and the limits your code still sets.
- [27.4 What a subagent gets, and what it hands back](https://agentfactory.panaversity.org/building-ai-workers/agent-architecture/what-a-subagent-gets/). The narrow brief, tools and limits, and what is lost at each handoff.
- [27.5 Where it runs](https://agentfactory.panaversity.org/building-ai-workers/agent-architecture/where-it-runs/). Which decisions you can hold in your own code on each runtime.
- [27.6 Diagnosing a misbehaving agent](https://agentfactory.panaversity.org/building-ai-workers/agent-architecture/diagnosing-a-misbehaving-agent/). Reading a trace for the step nobody decided, and choosing the fix.
- [23.17 Which extras are worth their cost, and where should the worker run?](https://agentfactory.panaversity.org/building-ai-workers/hosted-agents/patterns-and-when-to-host-it-yourself/). Patterns inside a session, and what each costs.
- [23.18 What is still mine to design?](https://agentfactory.panaversity.org/building-ai-workers/hosted-agents/designing-a-hosted-worker/). Context, harness, graph and loop design.
- [31.10 Build it in order, and count the cost](https://agentfactory.panaversity.org/building-ai-workers/self-improving-ai-workers/build-it-in-order-and-count-the-cost/). Why one worker with two loops beats a fleet.
- [Chapter 31 reference: What does a complete stack look like?](https://agentfactory.panaversity.org/building-ai-workers/self-improving-ai-workers/reference/#what-does-a-complete-stack-look-like). Workflows only where a business process runs for days across many steps.

**Official docs:**

- [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents). Workflows versus agents, and the common patterns.
- [How we built our multi-agent research system](https://www.anthropic.com/engineering/multi-agent-research-system). When subagents help, and what they cost.
- [Multiagent orchestration](https://platform.claude.com/docs/en/managed-agents/multiagent-orchestration) in Managed Agents, and [Subagents](https://code.claude.com/docs/en/agent-sdk/subagents) in the Agent SDK.
- [Cloudflare Workflows](https://developers.cloudflare.com/workflows/). Durable, ordered steps, as in Part I step 13.

## Why this step matters

The most common architecture mistake is making everything an agent. The second is a fleet of agents where one would do. Each costs money, adds failure modes and makes a run harder to explain to a client. Choosing the simplest shape that works, and measuring it, is a skill CCDV-F tests and clients pay for.

## Why this technology in an AI Worker: a Workflow around the agent

- **What it is.** A Cloudflare Workflow: a job with ordered, retried, durable steps, which can wait and which reports its status.
- **Why an AI Worker uses it.** The steps around the judgement (gather, match by rule, hand off exceptions, collect answers, prepare the run) are fixed and must not be skipped or repeated.
- **What it solves.** Paying a model for rules, unpredictable ordering, and lost progress when a step fails.
- **Alternatives.** All-agent (simple to write, costly and less predictable), Managed Agents' own workflow runs, or a queue of independent jobs (Part I step 12) when the steps don't depend on each other.

## What you will learn

- Decide, part by part, whether the job needs a rule, a workflow step, an agent or a subagent
- Run the payment run as a Workflow that settles exact matches by code
- Hand only exceptions to the agent, with the tenant envelope
- Give the agent one subagent for hard exceptions, with a narrow brief and its own context
- Compare cost, time and accuracy of the old and new shapes on the golden set
- Make your own design call (the shape of the job), defend it against Claude's challenge, and record who decided what

## What you will build

A `PaymentRun` Workflow in the portal Worker: gather the company's open invoices, match exact three-way matches by code (recorded with the rule that matched), start one agent session for the exceptions, wait for its structured result, and prepare a payment-run proposal for the AP manager. The agent can call an `investigate_exception` subagent with only the invoice, its purchase order, receipts and supplier history, which returns a structured finding. The golden set now runs through the Workflow, and `eval-report.md` compares step 10's all-agent shape with this one.

## Key concepts

- **Workflow**: Fixed steps in a fixed order, written in code.
- **Agent**: A model choosing its own steps with tools, used where judgement is needed.
- **Subagent**: An agent the main agent calls with a narrow task and a fresh context, which returns only its result.
- **Exception**: An invoice a rule can't settle, which goes to the agent.
- **The simplest shape that works**: The design principle this step measures.

## Outline

1. Rule, workflow, agent or subagent?
2. The payment run as a Workflow
3. Exact matches by code
4. The exceptions to the agent
5. A subagent for the hard ones
6. Measuring the new shape
7. Explaining it to the client

## Prerequisites

- [Step 10](../step-10-context-engineering/)
- Part I step 13 (Cloudflare Workflows) is helpful

## Build it with Claude Code

> 🧭 **Work with the [Panaversity AI Method](../docs/panaversity-ai-method.md).** Read Stockroom's ask and the submission checklist first, paste the prompts below as your brief, then improve, check and commit with the [end-of-step prompt](../docs/panaversity-ai-method.md#a-prompt-for-the-end-of-each-step).

**1. Start a new thread for this step, then copy your step 10 code.**

```text
Copy my step-10 code into step-11-workflows-agents-subagents/, skipping README.md, NOTES.md, run.md, eval-report.md, the screenshots, node_modules/, .wrangler/, dist/, traces/, .env and .dev.vars. Rename the Workers and hosted resources to step 11, create a Neon branch step-11 from step-10, and point everything at it. Run all tests and the eval.
```

**2. Your design call: the shape of the job.** First, without Claude, write the table yourself in the Decisions table of `NOTES.md`: each part of the AP job as a rule, a Workflow step, the agent's judgement or a subagent's narrow task, with your reason, and commit it in GitHub Desktop (`step-11: design call`) before you ask Claude ([how](../docs/design-calls.md)). Then let Claude challenge it.

```text
Read Anthropic's "Building effective agents" and the Chapter 31 reference section on the complete stack. Then read my table in NOTES.md. Don't redo it. For each row, say whether you would put that part somewhere else and why, name any part I missed, and ask me about the row you disagree with most, one question at a time. I decide. Record my final table, marked "Me", and wait for my approval.
```

**3. The payment run.**

```text
Build a PaymentRun Cloudflare Workflow in the portal Worker, in the shape of my table (where my table differs from this prompt, my table wins, and you tell me what changes), started from the morning trigger and the portal: gather open invoices for one company, settle exact three-way matches by code and record the rule, start one agent session for the rest with the tenant envelope, wait for its TriageResult, and prepare a payment-run proposal for the AP manager. It never pays. Every step is idempotent and re-checks the person or service identity behind the run before it writes.
```

**4. A subagent for hard exceptions.**

```text
Give the agent one subagent, investigate_exception, with a narrow brief, only the read-only tools it needs, and its own context: it gets one invoice and returns a structured finding with evidence. Explain how its cost and trace show up in the parent session.
```

**5. Measure.**

```text
Run the golden set through the PaymentRun Workflow and compare it with step 10's all-agent shape: accuracy, cost per invoice, time per run, and how many invoices reached the agent. Write eval-report.md. If the subagent doesn't pay for itself, say so and remove it. Then write run.md for one payment run.
```

**6. Record your project defence** for milestone 3 ([SUBMITTING.md](../SUBMITTING.md#10-defend-your-project)).

## Testing targets

- The golden set, through the Workflow, compared with step 10
- A Workflow step that fails and retries without settling an invoice twice

## Submission checklist

Submit through your **fork**, following [SUBMITTING.md](../SUBMITTING.md). ⛔ Do not open a pull request to the bootcamp repo.

- [ ] Your fork is synced with the bootcamp repo
- [ ] All code for this step is in `step-11-workflows-agents-subagents/` and pushed to your fork
- [ ] No secrets are committed
- [ ] NOTES.md has your table of rule, Workflow, agent and subagent, with reasons
- [ ] Exact matches are settled by code, and only exceptions reach the agent
- [ ] `eval-report.md` compares the two shapes on accuracy, cost and time
- [ ] Tenant isolation: every Workflow run and subagent call carries the tenant envelope, and the cross-tenant suite passes
- [ ] `run.md` and `trace.png` show one payment run, with the Workflow's steps and the agent's session
- [ ] **Project defence** recorded and linked in NOTES.md (milestone 3)
- [ ] **[Decisions](../docs/design-calls.md):** the Decisions table in `NOTES.md` has this step's design call, marked Me, with the options you weighed and why, committed before the code that builds it, and every other choice that matters, with who decided it
- [ ] **[Reflection](../docs/take-charge-of-your-own-learning.md#after-each-step-reflect):** `NOTES.md` ends with three lines in your own words: what you learned, what was hard and how you got past it, and what you will learn next on your own
- [ ] Tagged `step-11-done` and pushed

## References

- [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents)
- [Chapter 27. Agent Architecture: Workflows, Agents and Subagents](https://agentfactory.panaversity.org/building-ai-workers/agent-architecture/)

---

← [Step 10: Context Engineering for Long Runs](../step-10-context-engineering/) · [Roadmap](../README.md#roadmap) · [Step 12: The Action Layer](../step-12-action-layer/) →
