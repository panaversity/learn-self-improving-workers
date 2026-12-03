# Step 12: The Action Layer

Until now the worker could only read and propose. In this step it gets real actions, marking an invoice ready to pay and applying a supplier credit, and every one of them goes through an action layer you build: a Worker that checks the company's policy, requires the right approval, writes an idempotency key, a ledger row and an outbox row, and only then carries the action out. Every step of every case is also written to an append-only case record, so you can always say where an invoice stands and how it got there.

> 🏬 **Stockroom's ask:** Stockroom will now be responsible for money moving. No invoice may be marked ready to pay without the approval its policy requires, no action may happen twice, and for every invoice Stockroom must be able to show who decided what, and when.

## Learn first

- [28.1 An agent that reads untrusted content and can act](https://agentfactory.panaversity.org/building-ai-workers/guardrails-and-agent-security/an-agent-that-reads-and-acts/). What changes when the worker that reads supplier text can also pay.
- [28.4 Least privilege for tools, data and network](https://agentfactory.panaversity.org/building-ai-workers/guardrails-and-agent-security/least-privilege/). Who may propose a payment, why approving is never a scope, and how one approval pays once.
- [28.5 Hooks as deterministic enforcement](https://agentfactory.panaversity.org/building-ai-workers/guardrails-and-agent-security/hooks-as-deterministic-enforcement/). A check in code that every payment must pass, and the route it can miss.
- [22.5 Who decides whether a tool may run?](https://agentfactory.panaversity.org/building-ai-workers/agent-sdks/who-may-run-a-tool/). Authorization in layers, and approvals that hand the call back.
- [23.8 Which tools may run without asking?](https://agentfactory.panaversity.org/building-ai-workers/hosted-agents/permission-policies/). Why only "ask" puts a person behind the call.
- [31.8 Memory never overrides policy](https://agentfactory.panaversity.org/building-ai-workers/self-improving-ai-workers/memory-never-overrides-policy/). The four kinds of state, and who is the authority for each.
- [31.11 From agent to AI worker](https://agentfactory.panaversity.org/building-ai-workers/self-improving-ai-workers/from-agent-to-ai-worker/). The three governed records: the action layer, the case record and the knowledge record.
- [Chapter 31 reference: How does one action stay safe?](https://agentfactory.panaversity.org/building-ai-workers/self-improving-ai-workers/reference/#how-does-one-action-stay-safe). The lifecycle of one action through the action layer.

**Official docs:**

- [Custom tools in Managed Agents](https://platform.claude.com/docs/en/managed-agents/tools). A tool that runs in your own application, not on the platform.
- [Neon row-level security](https://neon.com/docs/guides/row-level-security). The rule under the ledger, the outbox and the approvals.
- [Durable Objects](https://developers.cloudflare.com/durable-objects/). An option for serialising actions on one case, which step 20 uses fully.

## Why this step matters

A worker that can act is only as safe as the place its actions pass through. If policy lives only in the prompt, the model can be talked out of it. If an action can be retried, a timeout can pay a supplier twice. If nothing records how a case got where it is, nobody can answer a customer's "why?". The action layer moves all three guarantees out of the model and into code you can test.

## Why this technology in an AI Worker: an action layer (DSoR)

- **What it is.** A Worker service that offers the agent governed actions as custom tools, and carries each action through a fixed lifecycle: check, approve, record, do, confirm.
- **Why an AI Worker uses it.** Every outside action must obey policy and happen exactly once, whatever the model says or however often a call is retried.
- **What it solves.** Policy bypass, double actions, missing approvals and actions nobody can trace.
- **Alternatives.** Permission policies alone (step 5, which only say whether a tool may run), or a well-secured MCP server with the same lifecycle (the book notes either works, as long as policy is enforced apart from the agent).

## What you will learn

- Build an action layer with idempotency keys, an action ledger and an outbox in Neon
- Keep each company's AP policy in the knowledge record, and check every action against it
- Record every approval as a row made by a signed-in person, never by the worker
- Keep an append-only case record of every step of every invoice
- Re-check the person's authority at the moment of each write
- Make your own design call (which actions need a person's approval), defend it against Claude's challenge, and record who decided what

## What you will build

`step-12-action-layer/actions/`, a Worker (`lsiw-step-12-actions`) offering two custom tools to the hosted worker, `mark_ready_to_pay` and `apply_supplier_credit`. Each call gets an idempotency key, is checked against the company's `ap_policies` (approval thresholds, a supplier on hold, an amount over the purchase order), waits for an `approvals` row made by the AP manager in the portal when policy requires it, and writes the action and its outbox row in one transaction. A dispatcher sends the outbox to the company's (mocked) accounting system and records its confirmation. A `case_events` table, append-only, records every step of every invoice: received, matched, held, asked, approved, acted, confirmed.

## Key concepts

- **Action layer (DSoR)**: The service every governed action passes through, outside the model.
- **Idempotency key**: A key per intended action, so a retry is recognised and done once.
- **Outbox**: A row written with the action, then delivered, so an action is never done without a record or recorded without being done.
- **Approval as a row**: A person's approval, with who, when and for what, made by that person signed in.
- **Case record (SSoR)**: The append-only history of each piece of work, the authority on where it stands.
- **Knowledge record (KSoR)**: The company's policies, the authority on what is allowed.

## Outline

1. From proposing to acting
2. The lifecycle of one action
3. Idempotency, the ledger and the outbox
4. Policy in the knowledge record
5. Approvals as rows
6. The case record
7. Authority at the moment of the write
8. The action layer as a boundary a check enforces

## Prerequisites

- [Step 11](../step-11-workflows-agents-subagents/)
- Part I step 16 (security hardening) is helpful

## Build it with Claude Code

> 🧭 **Work with the [Panaversity AI Method](../docs/panaversity-ai-method.md).** Read Stockroom's ask and the submission checklist first, paste the prompts below as your brief, then improve, check and commit with the [end-of-step prompt](../docs/panaversity-ai-method.md#a-prompt-for-the-end-of-each-step).

**1. Start a new thread for this step, then copy your step 11 code.**

```text
Copy my step-11 code into step-12-action-layer/, skipping README.md, NOTES.md, run.md, eval-report.md, the screenshots, node_modules/, .wrangler/, dist/, traces/, .env and .dev.vars. Rename the Workers and hosted resources to step 12, create a Neon branch step-12 from step-11, and point everything at it. Run all tests and the eval.
```

**2. Plan the action lifecycle.**

```text
Read the Chapter 31 reference sections "What does a complete stack look like?" and "How does one action stay safe?", book lesson 31.11, and the Managed Agents custom tools docs. Plan an action layer Worker for two actions, mark_ready_to_pay and apply_supplier_credit: the lifecycle of one action, the idempotency key, the ledger, outbox and approvals tables, an ap_policies table as the knowledge record and an append-only case_events table as the case record, all with org_id and forced row-level security. Explain why policy must live here and not in the prompt. Wait for my approval.
```

**3. Your design call: which actions need a person's approval.** The rails: every governed action goes through the action layer with an idempotency key, an outbox and an approvals row, and the worker can never approve. Yours: what needs a person. Every action? Payments over a threshold you set? Every credit, however small? A second approver above some amount? Write the answer as rows in ap_policies, so each company can differ. Think it through yourself first: in the Decisions table of `NOTES.md`, write at least two ways to do it, the one you choose and why, and commit it in GitHub Desktop (`step-12: design call`) before you ask Claude, so your history shows you decided first ([how](../docs/design-calls.md)). Then let Claude challenge you.

```text
Read my design call on which actions need a person's approval in NOTES.md. Don't give me your answer. Tell me which sound options I missed, what each option costs and how it could fail for Stockroom, then ask me what stops someone splitting one large payment into several below my threshold, and the one question most likely to change my mind. When I have decided, record my final choice in the Decisions table, marked "Me", update ARCHITECTURE.md if it changes the shape I drew, and build that choice in the prompts that follow.
```

**4. Build the action layer.**

```text
Build actions/ as lsiw-step-12-actions, offered to the hosted worker as custom tools. Each call: derive an idempotency key, check the company's ap_policies, create a pending action, wait for an approval row when policy requires one, re-check the person behind the run, then write the action and its outbox row in one transaction. Add a dispatcher that delivers the outbox to a mocked accounting API, records its confirmation, and is safe on retry. Remove propose_ready_to_pay. Add tests: the same action sent three times runs once, and a crash between the ledger and the dispatcher loses nothing.
```

**5. Approvals in the portal.**

```text
Add an approvals page to the portal for the AP manager role only: pending actions for their company, with the evidence from the TriageResult, and approve or reject buttons that write an approvals row as that signed-in person. The worker must have no way to write an approval. Add tests: a clerk can't approve, a manager can't approve for another company, an action over the threshold never runs without an approval, and a manager demoted after approving is refused at the moment of the write.
```

**6. The case record.**

```text
Add the append-only case_events table and write an event at every step of every invoice, from the Workflow, the agent's tools, the action layer and the portal. Add a case page in the portal that shows one invoice's full history. Make updates and deletes on case_events impossible for the connector role. Then run a payment run, approve one action and reject one, and write eval-report.md and run.md for the approved one.
```

**7. Make the action layer a boundary a check enforces.** First add the action layer's boundaries to your `ARCHITECTURE.md` yourself, in plain words.

```text
Read the rules I added to my ARCHITECTURE.md. Don't add rules yourself: compare mine with this list and tell me what I missed, then I'll decide. The list: only actions/ writes ledger, outbox or approvals rows; only the dispatcher calls the accounting API; no file outside actions/ imports its database or accounting client; nothing the worker can call writes an approvals row; case_events is only ever inserted into. I decide each rule. Then write scripts/check-architecture.sh, which searches the source for each rule a search can check and fails, naming the rule, file and line, when it finds the thing outside the files the rule allows. It must fail, not pass, if a folder is missing or a search fails, and its top comment must say what it cannot catch. Run it in CI with the tests. Then, on purpose, add a direct call to the accounting API in one of the worker's tools without committing it, run the check to show it fails, and undo that edit.
```

Coding agents will write most of the changes to this worker from here on, and a policy check inside the action layer protects only the calls that go through it. The architecture check protects the route around it: it blocks any change that lets money move without passing the action layer. Write the failure it printed in `NOTES.md`. `ARCHITECTURE.md` and the check are yours: an agent may propose a change to a rule, but never change a rule and the code it governs in one commit.

## Testing targets

- Idempotency: the same action sent three times runs once
- Approvals: role, company, threshold and demotion tests
- The case record: every step of a payment run recorded, and no update or delete possible

## Submission checklist

Submit through your **fork**, following [SUBMITTING.md](../SUBMITTING.md). ⛔ Do not open a pull request to the bootcamp repo.

- [ ] Your fork is synced with the bootcamp repo
- [ ] All code for this step is in `step-12-action-layer/` and pushed to your fork
- [ ] No secrets are committed
- [ ] Every governed action goes through the action layer, with an idempotency key, a ledger row and an outbox row
- [ ] An action that policy requires approval for never runs without an approvals row made by a signed-in manager
- [ ] The case record holds every step of every invoice and can't be changed
- [ ] `ARCHITECTURE.md` makes the action layer a boundary, the architecture check runs in CI, and `NOTES.md` shows the failure it printed for your deliberate call around it
- [ ] Tenant isolation: actions, approvals, outbox rows and case events are per company under forced row-level security, and a manager can't approve for another company
- [ ] Authority at run time: a demoted manager's approval is refused at the moment of the write
- [ ] `eval-report.md`, `run.md`, `trace.png` and `portal.png` show one approved action and its case history
- [ ] **[Decisions](../docs/design-calls.md):** the Decisions table in `NOTES.md` has this step's design call, marked Me, with the options you weighed and why, committed before the code that builds it, and every other choice that matters, with who decided it
- [ ] **[Reflection](../docs/take-charge-of-your-own-learning.md#after-each-step-reflect):** `NOTES.md` ends with three lines in your own words: what you learned, what was hard and how you got past it, and what you will learn next on your own
- [ ] Tagged `step-12-done` and pushed

## References

- [Chapter 31 reference](https://agentfactory.panaversity.org/building-ai-workers/self-improving-ai-workers/reference/)
- [Chapter 28. Guardrails and Agent Security](https://agentfactory.panaversity.org/building-ai-workers/guardrails-and-agent-security/)

---

← [Step 11: Workflows, Agents and Subagents](../step-11-workflows-agents-subagents/) · [Roadmap](../README.md#roadmap) · [Step 13: Guardrails and Prompt Injection](../step-13-guardrails-and-injection/) →
