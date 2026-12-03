# Step 16: Resilience and the Production Release

Production is where every retry, timeout and partial failure from the earlier steps happens at once, and usually at month-end. In this step you make the worker survive the faults production brings, an overloaded API, rate limits, a slow database, a connector that times out, a Workflow step that crashes, by causing each one on purpose and checking from the ledger that nothing was lost, doubled or done without its approval. Then you carry the whole worker to production with an eval gate, a canary company, a fault drill and a rollback ready. This step ends the fourth milestone.

> 🏬 **Stockroom's ask:** Stockroom's first paying customers go live this month. When something breaks, and something will, the worker must slow down or stop cleanly, never lose an invoice, never pay one twice, and pick up where it left off.

## Learn first

- [30.4 Errors by class: retry, fall back or fix](https://agentfactory.panaversity.org/building-ai-workers/shipping-claude-applications/errors-by-class/). What the SDK already retried, and the one move for each error class.
- [30.5 Configuration that travels](https://agentfactory.panaversity.org/building-ai-workers/shipping-claude-applications/configuration-that-travels/). Which settings a run reads in each environment, and which one wins.
- [30.6 One change, three environments](https://agentfactory.panaversity.org/building-ai-workers/shipping-claude-applications/one-change-three-environments/). One change carried from development through staging to production, and how to go back.
- [30.7 Claude in CI and the release pipeline](https://agentfactory.panaversity.org/building-ai-workers/shipping-claude-applications/claude-in-ci/). The checks that must pass before a change reaches staging.
- [21.9 A call failed. Do I fix it, or try again?](https://agentfactory.panaversity.org/building-ai-workers/agent-loop-by-hand/when-the-loop-goes-wrong/). Sorting failures, and retrying with backoff.
- [21.11 How do I read an answer that arrives in pieces?](https://agentfactory.panaversity.org/building-ai-workers/agent-loop-by-hand/streaming/). Streaming, and what to do when a stream breaks.
- [23.3 Why did the session go quiet?](https://agentfactory.panaversity.org/building-ai-workers/hosted-agents/reading-a-session/). Reading a session that stopped.
- [23.4 How do I change the worker so that every change is reviewed?](https://agentfactory.panaversity.org/building-ai-workers/hosted-agents/resources-as-code/). Carrying a change to production.
- [31.9 The always-on worker](https://agentfactory.panaversity.org/building-ai-workers/self-improving-ai-workers/the-always-on-worker/). Three rules for actions that must not happen twice, and recovery that checks the record first.

**Official docs:**

- [Errors](https://platform.claude.com/docs/en/api/errors) and [Rate limits](https://platform.claude.com/docs/en/api/rate-limits).
- [Cloudflare Workflows](https://developers.cloudflare.com/workflows/) and [Queues dead-letter queues](https://developers.cloudflare.com/queues/configuration/dead-letter-queues/).
- [Gradual deployments](https://developers.cloudflare.com/workers/configuration/versions-and-deployments/gradual-deployments/) on Cloudflare Workers.

## Why this step matters

Retries, idempotency keys and outboxes only prove themselves when something fails halfway. Most teams find out in production, on a customer's money. A fault drill finds out first, on test data, and turns "it should be fine" into evidence a client can read.

## Why this technology in an AI Worker: fault injection

- **What it is.** A setting that makes chosen dependencies fail on purpose (errors, slowness, timeouts, crashes) in local and test runs.
- **Why an AI Worker uses it.** A worker depends on a model API, a database, a connector, queues and Workflows, and each can fail at any step of a long job.
- **What it solves.** Retry logic nobody tested, recovery that repeats an action, and outages that turn into lost or doubled work.
- **Alternatives.** Waiting for real outages (costly), or chaos testing in production (only after the drill passes in test).

## What you will learn

- Cause each fault on purpose, and say what the worker should do for each
- Degrade gracefully: slow down, pause a company, or stop cleanly with a clear reason
- Recover by checking the case record and the ledger before acting again
- Run a fault drill and prove nothing was lost, doubled or done without approval
- Release to production with an eval gate, a canary, a drill and a rollback
- Make your own design call (what the worker does on each fault), defend it against Claude's challenge, and record who decided what

## What you will build

A `FAULTS` setting for local and test runs (`api_overload`, `rate_limited`, `db_slow`, `connector_timeout`, `step_crash`, `dispatcher_crash`) and a `fault-drill` script that runs a month-end payment run under each fault and checks, from the case record, the ledger and the outbox, that every invoice ended in exactly one known state, nothing was settled twice and nothing without its approval. A `RUNBOOK.md` that says what each fault looks like in the trace and what to do. A production release of the whole worker with the step 14 release script, extended with a drill on the canary before releasing to all.

## Key concepts

- **Fault injection**: Making failures happen on purpose, to prove the worker survives them.
- **Graceful degradation**: Doing less, clearly, when a dependency is down, rather than failing or guessing.
- **Recovery from the record**: Checking the case record and the ledger before acting again, never trusting the runtime's memory of where it was.
- **Exactly one known state**: The drill's test that every invoice ends settled, held, waiting or failed, once.
- **Runbook**: What a person on duty does when each fault happens.

## Outline

1. What breaks in production
2. Faults on purpose
3. Slow down, pause or stop
4. Recovery from the record
5. The fault drill
6. The runbook
7. The production release

## Prerequisites

- [Step 15](../step-15-files-in/)

## Build it with Claude Code

> 🧭 **Work with the [Panaversity AI Method](../docs/panaversity-ai-method.md).** Read Stockroom's ask and the submission checklist first, paste the prompts below as your brief, then improve, check and commit with the [end-of-step prompt](../docs/panaversity-ai-method.md#a-prompt-for-the-end-of-each-step).

**1. Start a new thread for this step, then copy your step 15 code.**

```text
Copy my step-15 code into step-16-resilience-and-production/, skipping README.md, NOTES.md, run.md, eval-report.md, the screenshots, node_modules/, .wrangler/, dist/, traces/, .env and .dev.vars. Rename the Workers, the R2 bucket and the hosted resources to step 16, create a Neon branch step-16 from step-15, and point everything at it. Run all tests and the eval.
```

**2. Plan for each fault.**

```text
List every dependency of a payment run (the model API, Managed Agents sessions, Neon through Hyperdrive, the connector, the queue, the Workflow, the action layer's dispatcher, R2) and, for each, the faults it can have. For each fault, say what it would look like in a trace and in the portal, but leave what the worker should do blank: that is my design call. Wait for my approval.
```

**3. Your design call: what the worker does on each fault.** The rails: every recovery reads the case record and the ledger before acting again, and nothing is settled twice or without its approval. Yours: for each fault in the plan, whether the worker retries with backoff, slows down, pauses that company or stops with a reason, and how long it tries before it gives up. Think it through yourself first: in the Decisions table of `NOTES.md`, write at least two ways to do it, the one you choose and why, and commit it in GitHub Desktop (`step-16: design call`) before you ask Claude, so your history shows you decided first ([how](../docs/design-calls.md)). Then let Claude challenge you.

```text
Read my design call on what the worker does on each fault in NOTES.md. Don't give me your answer. Tell me which sound options I missed, what each option costs and how it could fail for Stockroom, then ask me which fault my plan handles worst when two happen at once, and the one question most likely to change my mind. When I have decided, record my final choice in the Decisions table, marked "Me", update ARCHITECTURE.md if it changes the shape I drew, and build that choice in the prompts that follow.
```

**4. Faults on purpose.**

```text
Add a FAULTS setting for local and test runs that injects: api_overload, rate_limited, db_slow, connector_timeout, step_crash and dispatcher_crash. Make each part behave as we planned, and make every recovery read the case record and the ledger before acting again. It must be impossible to turn FAULTS on in production.
```

**5. The fault drill.**

```text
Write a fault-drill script that runs a month-end payment run for one company under each fault, then checks from the case record, the ledger and the outbox that every invoice ended in exactly one known state, nothing was settled twice, and nothing was settled without its approval. Fix whatever the drill finds, and write RUNBOOK.md: what each fault looks like in the trace and the portal, and what the person on duty does.
```

**6. Release to production.**

```text
Extend my step 14 release script with a fault drill on the canary company, then release this version: eval gate, canary, drill, a week's comparison, then all companies, with rollback ready. Write eval-report.md with the drill results and run.md for one run that recovered from a fault.
```

**7. Record your project defence** for milestone 4 ([SUBMITTING.md](../SUBMITTING.md#10-defend-your-project)).

## Testing targets

- The fault drill, under each fault
- A release with an eval gate, a canary and a drill

## Submission checklist

Submit through your **fork**, following [SUBMITTING.md](../SUBMITTING.md). ⛔ Do not open a pull request to the bootcamp repo.

- [ ] Your fork is synced with the bootcamp repo
- [ ] All code for this step is in `step-16-resilience-and-production/` and pushed to your fork
- [ ] No secrets are committed
- [ ] The fault drill passes under every fault: every invoice in exactly one known state, nothing settled twice or without approval
- [ ] `FAULTS` can't be turned on in production
- [ ] `RUNBOOK.md` covers every fault
- [ ] Tenant isolation: a fault at one company pauses only that company, and the cross-tenant suite passes
- [ ] `eval-report.md`, `run.md` and `trace.png` show a run that recovered from a fault
- [ ] **Project defence** recorded and linked in NOTES.md (milestone 4)
- [ ] **[Decisions](../docs/design-calls.md):** the Decisions table in `NOTES.md` has this step's design call, marked Me, with the options you weighed and why, committed before the code that builds it, and every other choice that matters, with who decided it
- [ ] **[Reflection](../docs/take-charge-of-your-own-learning.md#after-each-step-reflect):** `NOTES.md` ends with three lines in your own words: what you learned, what was hard and how you got past it, and what you will learn next on your own
- [ ] Tagged `step-16-done` and pushed

## References

- [Errors](https://platform.claude.com/docs/en/api/errors)
- [Chapter 30. Shipping Claude Applications: Files, Surfaces and Resilience](https://agentfactory.panaversity.org/building-ai-workers/shipping-claude-applications/)

---

← [Step 15: Invoices as Files](../step-15-files-in/) · [Roadmap](../README.md#roadmap) · [Step 17: Versioned Memory](../step-17-versioned-memory/) →
