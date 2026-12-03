# Step 20: The Always-On Worker

The worker now learns, but it still mostly wakes at 7 a.m. A worker that holds a job wakes for every event that matters: a supplier's invoice at noon, the clerk's answer at four, a follow-up it set for itself on Thursday. In this step you put the whole worker together around a written job definition: an event inbox per company, timers that put follow-ups into the inbox, one writer per case so no two runs work on the same invoice, rules so no action happens twice, and an honest count of what the worker, including its dreams, costs. This step ends the fifth milestone.

> 🏬 **Stockroom's ask:** Customers want their AP desk to feel staffed: answers acted on within minutes, follow-ups that happen when promised, and never the same invoice handled twice. Stockroom also wants to know whether learning pays for itself.

## Learn first

- [31.9 The always-on worker](https://agentfactory.panaversity.org/building-ai-workers/self-improving-ai-workers/the-always-on-worker/). The seven parts around the loop, and three rules for actions that must not happen twice.
- [31.10 Build it in order, and count the cost](https://agentfactory.panaversity.org/building-ai-workers/self-improving-ai-workers/build-it-in-order-and-count-the-cost/). The six steps in order, and what dreaming costs.
- [31.11 From agent to AI worker](https://agentfactory.panaversity.org/building-ai-workers/self-improving-ai-workers/from-agent-to-ai-worker/). A role above, three governed records beneath.
- [31.13 How today's tools realize it](https://agentfactory.panaversity.org/building-ai-workers/self-improving-ai-workers/how-todays-tools-realize-it/). Which product fits which part, and what stays yours.
- [Lab 31, Sitting 3](https://agentfactory.panaversity.org/building-ai-workers/self-improving-ai-workers/lab/#sitting-3-the-worker-on-the-job). The job definition, an event inbox and the cost.

**Official docs:**

- [Building always-on agents](https://claude.com/resources/articles/building-always-on-agents). Anthropic's article behind lesson 31.9.
- [Durable Objects](https://developers.cloudflare.com/durable-objects/) and [Alarms](https://developers.cloudflare.com/durable-objects/api/alarms/). One writer per case, and timers.
- [Queues](https://developers.cloudflare.com/queues/). The inbox from step 7.

## Why this step matters

Everything since step 1 has been a part. This step is the whole that a client buys: a worker with a job, that is reachable all day, remembers, improves under a gate, and never acts twice. It is also where you find out whether the parts fit, because events arrive out of order, answers come while a run is still working, and two runs want the same invoice.

## Why this technology in an AI Worker: a Durable Object per case

- **What it is.** A Cloudflare Durable Object named from the company and the case (`org:<orgId>:case:<invoiceId>`), which holds a lease so only one run works on that case at a time, and an alarm for its next follow-up.
- **Why an AI Worker uses it.** Events for the same invoice can arrive together, and two runs acting on one invoice can double an action or contradict each other.
- **What it solves.** Races between runs, lost follow-ups, and timers that start runs directly.
- **Alternatives.** Row locks in Neon (fine for short work, awkward across a session), or the hosted platform's own scheduling for timers.

## What you will learn

- Write the worker's job definition: what it owns, what it may never do, when it escalates, who it reports to, its goals and its budget
- Keep one inbox per company, and drop duplicate events by source id
- Hold a lease per case, so one run works on a case at a time
- Keep timers in their own store and put due timers in the inbox, never start a run from a timer
- Turn a person's answer into a new inbox event that wakes the worker
- Count the cost per invoice closed, including dreams, and compare it with weeks before learning
- Make your own design call (the job definition), defend it against Claude's challenge, and record who decided what

## What you will build

`JOB.md`, the AP worker's job definition, and code that enforces each line of it. A `CaseLease` Durable Object per case with a lease and an alarm; the step 7 inbox, now one per company, fed by webhooks, due timers and people's answers from the portal; a `set_follow_up` custom tool that writes a timer; and a dispatcher that ends every run in one of three ways (sends a message, decides nothing needs sending, or asks a person) with one report per company per morning. A `cost` report for four simulated weeks (two before learning, two after) shows the cost per invoice closed, minutes of clerk correction per week, and first-time-right rate.

## Key concepts

- **Job definition**: The written role the worker holds, enforced by code and policy, not by the prompt.
- **Event inbox**: The true list of what is waiting for the worker.
- **Lease**: A claim on one case, so only one run works on it.
- **Timer**: A follow-up the worker set for itself, put in the inbox when due.
- **Governed records**: The action layer (DSoR), the case record (SSoR) and the knowledge record (KSoR), each the authority for its own kind of fact.
- **First time right**: The share of invoices closed without a person's correction.

## Outline

1. Always reachable, not always awake
2. The job definition
3. An inbox per company
4. One writer per case
5. Timers and follow-ups
6. Answers that wake the worker
7. Does learning pay for itself?

## Prerequisites

- [Step 19](../step-19-promotion-protocol/)

## Build it with Claude Code

> 🧭 **Work with the [Panaversity AI Method](../docs/panaversity-ai-method.md).** Read Stockroom's ask and the submission checklist first, paste the prompts below as your brief, then improve, check and commit with the [end-of-step prompt](../docs/panaversity-ai-method.md#a-prompt-for-the-end-of-each-step).

**1. Start a new thread for this step, then copy your step 19 code.**

```text
Copy my step-19 code into step-20-always-on-worker/, skipping README.md, NOTES.md, run.md, eval-report.md, the screenshots, node_modules/, .wrangler/, dist/, traces/, .env and .dev.vars. Rename the Workers, the R2 bucket and the hosted resources to step 20, create a Neon branch step-20 from step-19, and point everything at it. Run all tests and the eval.
```

**2. Your design call: the job definition.** Write `JOB.md` yourself first: what the worker owns, what it may never do, when it escalates, who it reports to at each company, its goals measured over weeks, and its budgets per run, per company per month and for dreams, and commit it in GitHub Desktop (`step-20: design call`) before you ask Claude ([how](../docs/design-calls.md)). Then let Claude check it.

```text
From book lesson 31.11, read my JOB.md. Don't rewrite it. Challenge any line that is vague, can't be measured or contradicts a rail in AGENTS.md, one question at a time; I decide every change, and you record the main ones in the Decisions table in NOTES.md. Then, for each line, name the code, policy or table that enforces it, and list any line nothing enforces yet. Wait for my approval.
```

**3. One writer per case.**

```text
Add a CaseLease Durable Object named with the tenant helper as org:<orgId>:case:<invoiceId>. A run must take the case's lease before it acts on an invoice and release it when done, with an expiry if the run dies. Add tests: two events for the same invoice at once lead to one run acting, and a run that dies mid-case lets the next run take over without repeating an action.
```

**4. Timers and answers as events.**

```text
Add a set_follow_up custom tool that stores a timer on the case's Durable Object, and an alarm that puts the follow-up into the company's inbox when due, never starting a run directly. When a clerk answers a question in the portal, put the answer into the inbox as a new event, so the worker wakes and acts within minutes. Add the dispatcher: every run ends by sending one message, deciding nothing needs sending, or asking a person, with one report per company per morning.
```

**5. Does learning pay?**

```text
Simulate four weeks for both companies on the step-20 branch, two with memory frozen at v1 and two with dreams and promotion on. Write a cost report: cost per invoice closed (including dreams and regression runs), first-time-right rate, and minutes of clerk correction per week, for each period. Say plainly whether learning paid for itself here, and why. Then write eval-report.md and run.md for a run woken by a clerk's answer.
```

**6. Record your project defence** for milestone 5 ([SUBMITTING.md](../SUBMITTING.md#10-defend-your-project)).

## Testing targets

- Lease, timer and answer-event tests
- Four simulated weeks, with the cost report

## Submission checklist

Submit through your **fork**, following [SUBMITTING.md](../SUBMITTING.md). ⛔ Do not open a pull request to the bootcamp repo.

- [ ] Your fork is synced with the bootcamp repo
- [ ] All code for this step is in `step-20-always-on-worker/` and pushed to your fork
- [ ] No secrets are committed
- [ ] `JOB.md` names what enforces each line of the job definition
- [ ] Two events for one invoice never lead to two runs acting on it, and a timer never starts a run directly
- [ ] A clerk's answer wakes the worker as a new event
- [ ] The cost report compares weeks before and after learning, with cost per invoice closed and first-time-right rate
- [ ] Tenant isolation: inboxes, leases and timers are per company and named with the tenant helper, and the cross-tenant suite passes
- [ ] Authority at run time: a follow-up for a clerk who has left stops before acting
- [ ] `eval-report.md`, `run.md`, `trace.png` and `portal.png` are committed
- [ ] **Project defence** recorded and linked in NOTES.md (milestone 5)
- [ ] **[Decisions](../docs/design-calls.md):** the Decisions table in `NOTES.md` has this step's design call, marked Me, with the options you weighed and why, committed before the code that builds it, and every other choice that matters, with who decided it
- [ ] **[Reflection](../docs/take-charge-of-your-own-learning.md#after-each-step-reflect):** `NOTES.md` ends with three lines in your own words: what you learned, what was hard and how you got past it, and what you will learn next on your own
- [ ] Tagged `step-20-done` and pushed

## References

- [Chapter 31. Self-Improving AI Workers](https://agentfactory.panaversity.org/building-ai-workers/self-improving-ai-workers/)
- [Building always-on agents](https://claude.com/resources/articles/building-always-on-agents)

---

← [Step 19: The Promotion Protocol](../step-19-promotion-protocol/) · [Roadmap](../README.md#roadmap) · [Step 21: The Review Desk](../step-21-the-review-desk/) →
