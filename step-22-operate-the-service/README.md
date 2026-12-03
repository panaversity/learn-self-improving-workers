# Step 22: Operate the Service

A worker in production is a service someone has to run. In this step you put Stockroom on duty: service levels each customer is promised, measured from the case record; alerts that fire on what customers feel, not on every log line; a way to pause one company's worker in one action and resume it safely; an incident process with a written review; and a status page each customer can see. Then you run a game day, a surprise fault while you are on duty, and handle it by the book.

> 🏬 **Stockroom's ask:** Customers ask what Stockroom promises and what happens when it breaks. Stockroom needs written service levels, someone who hears about a problem before the customer does, and a clear, honest status for each customer while it is being fixed.

## Learn first

- [30.4 Errors by class: retry, fall back or fix](https://agentfactory.panaversity.org/building-ai-workers/shipping-claude-applications/errors-by-class/). Which faults to retry, fall back on or fix while you are on duty.
- [30.6 One change, three environments](https://agentfactory.panaversity.org/building-ai-workers/shipping-claude-applications/one-change-three-environments/). Knowing what changed where, and how to roll it back during an incident.
- [24.6 Metrics you can defend](https://agentfactory.panaversity.org/building-ai-workers/evaluating-ai-workers/metrics-you-can-defend/). What a service level number must carry before a customer can trust it.
- [24.9 Recovering by cause, not symptom](https://agentfactory.panaversity.org/building-ai-workers/evaluating-ai-workers/recovering-by-cause/). The fix that removes an incident's cause, and the case you keep afterwards.
- [22.8 Where do traces go?](https://agentfactory.panaversity.org/building-ai-workers/agent-sdks/where-traces-go/). Traces as the raw material for measuring a service.
- [23.3 Why did the session go quiet?](https://agentfactory.panaversity.org/building-ai-workers/hosted-agents/reading-a-session/). Reading a stalled session when you are on duty.
- [23.16 Who checks the work when nobody is watching?](https://agentfactory.panaversity.org/building-ai-workers/hosted-agents/loops-check-feedback-and-stop/). Stopping cleanly, and reporting when nobody is there.
- [31.9 The always-on worker](https://agentfactory.panaversity.org/building-ai-workers/self-improving-ai-workers/the-always-on-worker/). An inbox that tells you what is waiting, and for how long.
- [31.12 What can go wrong](https://agentfactory.panaversity.org/building-ai-workers/self-improving-ai-workers/what-can-go-wrong/). The failures you will be paged for.

**Official docs:**

- [Workers observability](https://developers.cloudflare.com/workers/observability/) and [Workers Logs](https://developers.cloudflare.com/workers/observability/logs/workers-logs/).
- [Cloudflare Notifications](https://developers.cloudflare.com/notifications/). Alerts from the platform itself.
- [Claude status](https://status.claude.com/). Where an outage on the model's side shows first.

## Why this step matters

Selling the work means selling reliability. A customer forgives a slow day they were told about far more easily than a quiet failure they found themselves. Service levels turn "it usually works" into a promise you can measure, and a practised incident process turns a bad day into a short, well-explained one.

## Why this technology in an AI Worker: service levels from the case record

- **What it is.** Service level objectives (SLOs) measured from the case record and the inbox, such as the share of invoices triaged within four business hours, and alerts that fire when the objective is at risk.
- **Why an AI Worker uses it.** A worker's failures are often slow and silent (a stuck inbox, a run that never ends), so the measures must follow the customer's work, not the server's health.
- **What it solves.** Problems customers find first, alert floods nobody reads, and promises nobody can check.
- **Alternatives.** Uptime checks alone (the Worker can be up while no invoice moves), a third-party monitoring service (good later, the same measures still apply), or the platform's alerts alone.

## What you will learn

- Write service levels a customer can understand, and measure them from the case record
- Alert on what the customer feels: a growing inbox, stuck cases, error and hold rates, budget burn
- Pause and resume one company's worker in one action, recorded, without losing events
- Run an incident: declare it, tell customers, fix it, and write a blameless review
- Show each customer an honest status for their own company only
- Practise on duty with a game day
- Make your own design call (the service levels Stockroom promises), defend it against Claude's challenge, and record who decided what

## What you will build

`SERVICE.md`, the service levels per plan (time to triage, time to act on a clerk's answer, share closed first time right) and what Stockroom does when they are missed. An `slo` job that measures them per company from the case record and the inbox every few minutes and stores the results. Alerts (to a mocked pager channel) for a growing inbox, cases with no event for too long, a rising hold or error rate, a dead-letter queue that isn't empty and a company near its budget. A `pause_company` and `resume_company` operation for Stockroom staff, recorded in the case record, that stops new runs for one company while its inbox keeps collecting, and drains it in order on resume. An `incidents` table, an incident page, and a status page in the portal for each company's users. `INCIDENT.md`, the incident process, with the review of the game day.

## Key concepts

- **Service level objective (SLO)**: A measured promise, such as 95% of invoices triaged within four business hours.
- **Error budget**: How much the service may miss its objective before work on new features stops.
- **Symptom alert**: An alert on what the customer feels, not on a cause deep in the stack.
- **Pause**: Stopping one company's runs while its events keep arriving, so nothing is lost.
- **Blameless review**: A written account of an incident that fixes the system, not the person.

## Outline

1. Running a service, not a demo
2. Service levels, written down
3. Measuring them from the case record
4. Alerts worth waking for
5. Pausing a company
6. Incidents and their reviews
7. Status for each customer
8. The game day

## Prerequisites

- [Step 21](../step-21-the-review-desk/)

## Build it with Claude Code

> 🧭 **Work with the [Panaversity AI Method](../docs/panaversity-ai-method.md).** Read Stockroom's ask and the submission checklist first, paste the prompts below as your brief, then improve, check and commit with the [end-of-step prompt](../docs/panaversity-ai-method.md#a-prompt-for-the-end-of-each-step).

**1. Start a new thread for this step, then copy your step 21 code.**

```text
Copy my step-21 code into step-22-operate-the-service/, skipping README.md, NOTES.md, run.md, eval-report.md, the screenshots, node_modules/, .wrangler/, dist/, traces/, .env and .dev.vars. Rename the Workers, the R2 bucket and the hosted resources to step 22, create a Neon branch step-22 from step-21, and point everything at it. Run all tests and the eval.
```

**2. Your design call: the service levels Stockroom promises.** The rail: every service level is measured from the case record and the inbox, never estimated. Yours: which three or four service levels a customer would care about, the target for each plan, and the error budget. Promise too much and you break it every week; promise too little and nobody buys. Think it through yourself first: in the Decisions table of `NOTES.md`, write at least two ways to do it, the one you choose and why, and commit it in GitHub Desktop (`step-22: design call`) before you ask Claude, so your history shows you decided first ([how](../docs/design-calls.md)). Then let Claude challenge you.

```text
Read my design call on the service levels Stockroom promises in NOTES.md. Don't give me your answer. Tell me which sound options I missed, what each option costs and how it could fail for Stockroom, then ask me which of my service levels Stockroom would miss first in a bad week, and the one question most likely to change my mind. When I have decided, record my final choice in the Decisions table, marked "Me", update ARCHITECTURE.md if it changes the shape I drew, and build that choice in the prompts that follow.
```

**3. Write the service levels.**

```text
Help me write SERVICE.md for Stockroom: the service levels and targets from my design call, how each is measured from the case record and the inbox, the error budget, and what Stockroom does when one is missed. Then list the alerts we need, each tied to a symptom a customer would feel, with who is told and how fast. Wait for my approval.
```

**4. Measure and alert.**

```text
Add an slo job that measures each service level per company from the case record and the inbox every five minutes and stores the result with org_id under forced row-level security. Add the alerts from SERVICE.md to a mocked pager channel, each with a link to the trace or case behind it and the RUNBOOK.md section to follow. Add tests: a stuck case alerts once, not every five minutes, and a problem at one company never alerts as another.
```

**5. Pause, resume and status.**

```text
Add pause_company and resume_company for Stockroom staff only, written to the case record with who and why. A paused company's events keep arriving in its inbox but no run starts; on resume, the inbox drains in order, every recovery reads the case record and the ledger first, and no action repeats. Add an incidents table, an incident page for staff, and a status page in the portal where each company's users see only their own company's status and open incidents.
```

**6. The game day.**

```text
Write INCIDENT.md: how an incident is declared, who does what, what customers are told and when, and the template for a blameless review. Then run a game day on the step-22 branch: without telling me which, inject one of the step 16 faults at one company during a payment run. I'll be on duty and follow RUNBOOK.md and INCIDENT.md. Afterwards, write the review in INCIDENT.md, the service levels for that day in eval-report.md, and run.md for the run that recovered.
```

## Testing targets

- Service levels measured per company, with alert tests (once per problem, never across companies)
- Pause and resume with no lost events and no repeated action
- One game day, with its review

## Submission checklist

Submit through your **fork**, following [SUBMITTING.md](../SUBMITTING.md). ⛔ Do not open a pull request to the bootcamp repo.

- [ ] Your fork is synced with the bootcamp repo
- [ ] All code for this step is in `step-22-operate-the-service/` and pushed to your fork
- [ ] No secrets are committed
- [ ] `SERVICE.md` states the service levels and how each is measured from the case record
- [ ] Every alert is tied to a customer-felt symptom and links to its runbook section
- [ ] Pausing and resuming a company loses no event and repeats no action, and both are recorded
- [ ] `INCIDENT.md` holds the incident process and a blameless review of your game day
- [ ] Tenant isolation: service levels, alerts, pauses and status are per company, a company's users see only their own status, and the cross-tenant suite passes
- [ ] `eval-report.md`, `run.md`, `trace.png` and `portal.png` show the game day and the status page
- [ ] **[Decisions](../docs/design-calls.md):** the Decisions table in `NOTES.md` has this step's design call, marked Me, with the options you weighed and why, committed before the code that builds it, and every other choice that matters, with who decided it
- [ ] **[Reflection](../docs/take-charge-of-your-own-learning.md#after-each-step-reflect):** `NOTES.md` ends with three lines in your own words: what you learned, what was hard and how you got past it, and what you will learn next on your own
- [ ] Tagged `step-22-done` and pushed

## References

- [Workers observability](https://developers.cloudflare.com/workers/observability/)
- [Chapter 30. Shipping Claude Applications: Files, Surfaces and Resilience](https://agentfactory.panaversity.org/building-ai-workers/shipping-claude-applications/)
- [Chapter 24. Evaluating AI Workers: Golden Sets, Judges and Failure Modes](https://agentfactory.panaversity.org/building-ai-workers/evaluating-ai-workers/)

---

← [Step 21: The Review Desk](../step-21-the-review-desk/) · [Roadmap](../README.md#roadmap) · [Step 23: Price the Outcome](../step-23-price-the-outcome/) →
