# Step 07: Schedules, Webhooks and the Outer Loop

A worker that only runs when someone clicks a button is a tool, not a worker. In this step the AP worker starts work with nobody there: a morning triage on a schedule in each company's own time zone, and a run when a supplier's invoice arrives by webhook, checked, deduplicated and queued. An outer loop checks each run's result with code, sends specific feedback when it falls short, and stops by itself. And when a person's access ends, the portal turns the refused refresh into "sign in again", not an error. This step ends the second milestone.

> 🏬 **Stockroom's ask:** Customers expect their invoices triaged before the office opens, and new invoices picked up as they arrive. Nobody at Stockroom will be watching, so the worker must check its own work, and stop when a customer's access is gone.

## Learn first

- [23.14 What happens when a person's access ends?](https://agentfactory.panaversity.org/building-ai-workers/hosted-agents/when-a-refresh-is-refused/). Refresh, rotation and a refusal for good.
- [23.15 How does work start and report with nobody there?](https://agentfactory.panaversity.org/building-ai-workers/hosted-agents/schedules-and-webhooks/). Schedules in a named time zone, and webhooks that are checked, deduplicated, fetched and reconciled.
- [23.16 Who checks the work when nobody is watching?](https://agentfactory.panaversity.org/building-ai-workers/hosted-agents/loops-check-feedback-and-stop/). A trigger, a check by code, specific feedback, and every way the loop stops.
- [23.18 What is still mine to design?](https://agentfactory.panaversity.org/building-ai-workers/hosted-agents/designing-a-hosted-worker/). Context, harness, graph and loop design on a hosted worker.

**Official docs:**

- [Scheduled deployments](https://platform.claude.com/docs/en/managed-agents/scheduled-deployments) and [Webhooks](https://platform.claude.com/docs/en/managed-agents/webhooks) in Managed Agents.
- [Define outcomes](https://platform.claude.com/docs/en/managed-agents/define-outcomes). A checked result for a session.
- [Cron Triggers](https://developers.cloudflare.com/workers/configuration/cron-triggers/) and [Queues](https://developers.cloudflare.com/queues/) on Cloudflare, as in Part I.

## Why this step matters

Unattended work is where agents go wrong quietly: a webhook delivered twice becomes two runs, a schedule in UTC runs at midnight for a company in Karachi, a run that "finished" was never checked, and a run keeps going for a clerk who left last week. This step closes each of those gaps before the worker ever touches money.

## Why this technology in an AI Worker: an event inbox on Queues

- **What it is.** Cloudflare Queues, which you used for bulk imports in Part I, now as the worker's inbox: every event that should wake the worker becomes a message.
- **Why an AI Worker uses it.** Events arrive in bursts and sometimes twice. A queue lets the webhook answer at once, and lets the worker take events one at a time, deduplicated.
- **What it solves.** Lost events, duplicate runs and webhook timeouts.
- **Alternatives.** The hosted platform's own schedules and webhooks alone, a database table polled on a timer, or Workflows when one event starts a long job (step 11).

## What you will learn

- Schedule a run for each company in its own time zone
- Receive a webhook, check its signature, drop duplicates by the rule you choose, and fetch the real record before acting
- Put events on a queue with the tenant envelope, and start one session per event
- Build an outer loop: a check by code, specific feedback, and a limit on attempts
- Handle a refused refresh by stopping and asking the person to sign in again
- Make your own design call (how duplicates are caught and how often the outer loop retries), defend it against Claude's challenge, and record who decided what

## What you will build

The step 6 portal Worker gains: a cron trigger that, every 15 minutes, finds the companies whose morning has come and queues their triage; a `/webhooks/invoice` endpoint that checks a signature, drops duplicates, fetches the invoice from the connector and queues a run for that company; and a queue consumer (`ap-inbox`, with a dead-letter queue) that starts a session for each event under the tenant envelope. An outer loop checks every finished triage with code (every open invoice covered once, every mismatch has a reason) and gives the session the feedback rounds you chose before marking the run failed. A test revokes a clerk's access mid-week and shows the next run refusing and asking them to sign in again.

## Key concepts

- **Trigger**: What starts a run with nobody there: a schedule, a webhook or a timer.
- **Deduplication**: Dropping an event you have already seen (by its source id, a hash of its content, or both), because webhooks arrive more than once.
- **Fetch, don't trust**: Reading the real record from the source before acting on a webhook's body.
- **Outer loop**: Code around the worker that checks its result, gives feedback and stops.
- **Refused refresh**: A token that can't be renewed because access has ended, which must stop the work cleanly.

## Outline

1. Work that starts with nobody there
2. A schedule in each company's time zone
3. Webhooks: checked, deduplicated, fetched
4. The inbox queue and the tenant envelope
5. The outer loop: check, feedback, stop
6. When access ends
7. Reading a night of runs

## Prerequisites

- [Step 6](../step-06-identities-and-vaults/)

## Build it with Claude Code

> 🧭 **Work with the [Panaversity AI Method](../docs/panaversity-ai-method.md).** Read Stockroom's ask and the submission checklist first, paste the prompts below as your brief, then improve, check and commit with the [end-of-step prompt](../docs/panaversity-ai-method.md#a-prompt-for-the-end-of-each-step).

**1. Start a new thread for this step, then copy your step 6 code.**

```text
Copy my step-06 code into step-07-schedules-webhooks-and-loops/, skipping README.md, NOTES.md, run.md, the screenshots, node_modules/, .wrangler/, dist/, traces/, .env and .dev.vars. Rename the Workers to lsiw-step-07-connector and lsiw-step-07-portal and the hosted resources to step 7, create a Neon branch step-07 from step-06, and point both Workers at it. Run all tests, including the session matrix.
```

**2. Plan the triggers.**

```text
From book lessons 23.15 and 23.16, plan three triggers for the AP worker: a morning triage per company in its own time zone, a webhook when a supplier invoice arrives, and a retry from the outer loop. For each, say how it is checked, how a duplicate is dropped, what goes on the queue (with the tenant envelope: orgId, the person or service identity, requestId), and what identity the run uses. Add a time_zone column for each company. Wait for my approval.
```

**3. Your design call: how duplicates are caught and how often the outer loop retries.** The rails: every webhook is checked, a duplicate never starts a second run, and the consumer re-checks the tenant envelope. Yours: what makes two events the same (the source id, a hash of the invoice, or both), where that is remembered and for how long, and how many feedback rounds the outer loop gets before it gives up. Think it through yourself first: in the Decisions table of `NOTES.md`, write at least two ways to do it, the one you choose and why, and commit it in GitHub Desktop (`step-07: design call`) before you ask Claude, so your history shows you decided first ([how](../docs/design-calls.md)). Then let Claude challenge you.

```text
Read my design call on how duplicates are caught and how often the outer loop retries in NOTES.md. Don't give me your answer. Tell me which sound options I missed, what each option costs and how it could fail for Stockroom, then ask me what my rule does when a supplier resends the same invoice with a corrected total, and the one question most likely to change my mind. When I have decided, record my final choice in the Decisions table, marked "Me", update ARCHITECTURE.md if it changes the shape I drew, and build that choice in the prompts that follow.
```

**4. Build the inbox.**

```text
Add the cron trigger, the signed /webhooks/invoice endpoint (with a test signing secret in .dev.vars), and an ap-inbox queue with a dead-letter queue. The webhook drops duplicates the way my design call chose, fetches the invoice from the connector instead of trusting the body, and queues the event. The consumer re-checks the tenant envelope and starts one session per event. Add tests for a duplicate webhook, a bad signature and a webhook naming a company the sender doesn't belong to.
```

**5. The outer loop.**

```text
Add an outer loop around each triage session: a check by code that every open invoice appears exactly once and every mismatch has a reason, the number of feedback rounds from my design call, each with specific feedback to the same session, if the check fails, and a final status of passed or failed with the reason. Record each attempt in the runs table.
```

**6. When access ends.**

```text
Add a test that removes the Lahore Traders clerk from their company, then triggers their next run. The refresh must be refused, the run must stop before any tool call, the runs table must record why, and the portal must show the clerk "sign in again", not an error. Then run a night of triggers for both companies and write run.md for one webhook-started run.
```

**7. Record your project defence** for milestone 2 ([SUBMITTING.md](../SUBMITTING.md#10-defend-your-project)).

## Testing targets

- Tests for duplicates, signatures, the outer loop and a refused refresh
- The session matrix and the cross-tenant suite, still passing
- A night of scheduled and webhook-started runs

## Submission checklist

Submit through your **fork**, following [SUBMITTING.md](../SUBMITTING.md). ⛔ Do not open a pull request to the bootcamp repo.

- [ ] Your fork is synced with the bootcamp repo
- [ ] All code for this step is in `step-07-schedules-webhooks-and-loops/` and pushed to your fork
- [ ] No secrets are committed (the webhook signing secret is in `.dev.vars` only)
- [ ] Each company's triage runs in its own time zone, and a duplicate webhook never starts a second run
- [ ] Tenant isolation: every queue message carries the tenant envelope, the consumer re-checks it, the session matrix passes, and a webhook can't start a run for another company
- [ ] Authority at run time: a removed clerk's next run stops before any tool call, with a recorded reason
- [ ] `run.md`, `trace.png` and `portal.png` show a webhook-started run checked by the outer loop
- [ ] **Project defence** recorded and linked in NOTES.md (milestone 2)
- [ ] **[Decisions](../docs/design-calls.md):** the Decisions table in `NOTES.md` has this step's design call, marked Me, with the options you weighed and why, committed before the code that builds it, and every other choice that matters, with who decided it
- [ ] **[Reflection](../docs/take-charge-of-your-own-learning.md#after-each-step-reflect):** `NOTES.md` ends with three lines in your own words: what you learned, what was hard and how you got past it, and what you will learn next on your own
- [ ] Tagged `step-07-done` and pushed

## References

- [Chapter 23. Hosted Agents](https://agentfactory.panaversity.org/building-ai-workers/hosted-agents/)
- [Lab 23](https://agentfactory.panaversity.org/building-ai-workers/hosted-agents/lab/)

---

← [Step 06: Three Identities and a Vault per Person](../step-06-identities-and-vaults/) · [Roadmap](../README.md#roadmap) · [Step 08: Golden Sets, Judges and Failure Modes](../step-08-golden-sets-and-judges/) →
