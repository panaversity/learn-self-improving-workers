# Step 25: Capstone: A Self-Improving Worker, Sold as Work

This is the bootcamp's final project. You build a new self-improving AI Worker, from a brief rather than ready-made prompts, for a job you choose, and you sell what it does as finished work. You decide the problem, the outcome a client pays for, the parts of the stack it really needs and the evidence that it is safe, measured and getting better. You start from a new folder and a new Neon project or branch, and you may reuse your own code from steps 1 to 24.

> 🏬 **Stockroom's ask:** The AP desk is selling. Stockroom now wants its next desk, or, if you bring your own client, that client wants theirs. Either way, the client pays for outcomes, so show them a worker that does the job, learns from its mistakes under a gate, and earns a margin.

## Choose your job

Pick one, and write your choice and why at the top of `CLIENT.md`:

- **Stockroom's next desk** (the default): collections for its customers' unpaid customer invoices, purchase-order follow-up with late suppliers, or month-end reconciliation of payments to bank lines.
- **An AI-native services vertical** from the kinds Y Combinator has asked founders to build ([Requests for Startups](https://www.ycombinator.com/rfs)): accounting, tax or audit preparation; insurance brokerage paperwork; compliance evidence collection; or healthcare administration such as prior authorisations. Use made-up data only, and never real health or personal data.
- **Your own client**, with their written permission, working only on made-up or anonymised data.

## Learn first

Re-read the lessons behind the parts you use, and these:

- [31.10 Build it in order, and count the cost](https://agentfactory.panaversity.org/building-ai-workers/self-improving-ai-workers/build-it-in-order-and-count-the-cost/). Build in the six steps' order, and dream last.
- [31.11 From agent to AI worker](https://agentfactory.panaversity.org/building-ai-workers/self-improving-ai-workers/from-agent-to-ai-worker/). The job definition and the three governed records.
- [31.12 What can go wrong](https://agentfactory.panaversity.org/building-ai-workers/self-improving-ai-workers/what-can-go-wrong/). Your risk list.
- [Chapter 31 reference](https://agentfactory.panaversity.org/building-ai-workers/self-improving-ai-workers/reference/). The reference stack, and how to test the whole design.
- [From Skills to Income](https://agentfactory.panaversity.org/from-skills-to-income/overview/) and [Selling the work](../docs/selling-the-work.md).

## Why this step matters

Clients and investors don't hire you for a tutorial you followed. They hire you for a worker you designed for a problem you understood, with numbers that show it works and a price that shows it pays. This capstone is that portfolio piece, and a rehearsal for the company you may start.

## What you will build

A complete, deployed self-improving AI Worker for your chosen job, built from the core below plus at least two extras you justify for your client.

| Requirement | Core or extra | What it means | Bootcamp steps |
| --- | --- | --- | --- |
| A verified loop with a budget | Core | Every run stops by itself within turns, time and dollars, with a trace and a run record | 1, 2 |
| Governed reads through a connector | Core | The worker reads the client's records through an MCP server with tenant-scoped, read-only tools | 3 |
| A hosted worker, as reviewed files | Core | The agent, environment and policies are files applied with a plan and a lock file | 5 |
| One session, one person, one company | Core | Three identities, vaults chosen by the server, and a session matrix that passes | 6 |
| Triggers with nobody there | Core | A schedule or webhook, deduplicated, with an outer loop that checks the result | 7 |
| A golden set and a checked judge | Core | At least 40 cases you confirmed, failures named by cause, in CI | 8 |
| Output a program can trust | Core | A schema, validated in code, with evidence checked against the data | 9 |
| Governed actions | Core | Every outside action goes through an action layer with idempotency, approvals as rows, layered guardrails and an injection set | 12, 13 |
| Versioned, read-only memory | Core | Per company, mounted read-only, scratch per run, with a flag tool | 17 |
| Dreaming and the promotion protocol | Core | Candidates with evidence, validation, a regression run on a Neon branch, tiers, approval and rollback | 18, 19 |
| Priced by the outcome | Core | A defined billable outcome, metered from the record, in Stripe test mode, with a margin per company | 23 |
| Long runs | Extra | A progress file and context editing, measured on a long golden set | 10 |
| A Workflow around the agent | Extra | Rules and fixed steps in a Workflow, the agent only for judgement | 11 |
| Model routing and a release gate | Extra | A model per part, chosen by measurement, released to a canary first | 14 |
| Files in | Extra | Documents read into validated records, unsure fields sent to a person | 15 |
| Faults survived | Extra | A fault drill that ends every case in one known state, and a runbook | 16 |
| Always on | Extra | An inbox per company, a lease per case, timers and answers as events | 20 |
| A review desk | Extra | A sampled human review of finished work, with corrections fed to the dream | 21 |
| Service levels | Extra | Written service levels measured from the case record, with alerts and a status page | 22 |
| A second company's pilot | Extra | A company onboarded by data, with its own golden set and a pilot report | 24 |
| A port | Extra | The same worker, or one part of it, on OpenAI or an open model, with what changed | 1, 4 |

Your capstone folder also holds:

- `CLIENT.md`: the client, the job, the outcome they pay for, and their acceptance tests (at least five, each pass or fail)
- `JOB.md`: the job definition, with what enforces each line
- `ARCHITECTURE.md`: a diagram and one paragraph per part, with why each extra was worth its cost
- `PRICING.md`: the billable outcome, the price, the margin per company and what you credit when the worker is wrong
- `eval-report.md`: the golden set before learning and after at least one promoted lesson
- `HANDOVER.md`: how to run, release, roll back and pause the worker, for the person who takes it over
- A demo video of up to three minutes, for the client

## Prerequisites

- [Step 24](../step-24-pilot-for-a-new-company/), or at least steps 1 to 23

## Build it with Claude Code

> 🧭 **Work with the [Panaversity AI Method](../docs/panaversity-ai-method.md).** In the capstone you define the problem and write the briefs yourself. Save each brief as Markdown in `briefs/`, so it is versioned with the work.

**1. Start a new thread for the capstone, and define the problem.**

```text
I'm starting my capstone in step-25-capstone-self-improving-worker/. Read AGENTS.md and this step's README. Interview me, as a cautious client would, about the job I chose: who does it today, what one finished outcome is, what a mistake costs, what the worker may never do, and how the client will judge the pilot. Then draft CLIENT.md with at least five pass-or-fail acceptance tests, and JOB.md. Don't write code yet. Never commit or push.
```

**2. Choose the parts, and justify the extras.** Choose your extras yourself first, in the Decisions table of `NOTES.md`, with the reason your client needs each, and commit them in GitHub Desktop before you ask Claude ([how](../docs/design-calls.md)).

```text
From the capstone requirements table, plan the core for my job. Then read the extras I chose in the Decisions table of NOTES.md. Don't propose your own: challenge mine, tell me what each costs, and name anything I should leave out. I decide. Draft ARCHITECTURE.md with a diagram. Wait for my approval.
```

**3. Build in the book's order.** Write your own briefs, one per part, in `briefs/`, in the order of lesson 31.10: the verified loop, the instructions file, the trigger, memory with its guardrails, then dreaming last. For each brief, ask Claude to plan before it writes code, and to run the tests, the golden set and the cross-tenant suite after each part.

**4. Learn one lesson, properly.** Run enough simulated work for a dream to find a real pattern, and take one candidate through every stage of the promotion protocol, with your approval as the client. Record the golden set before and after in `eval-report.md`.

**5. Price it and hand it over.**

```text
Using my cost and eval reports, help me finish PRICING.md with the margin per company, and write HANDOVER.md for the person who will run this worker after me: how to run it, release a change, roll back memory or a release, pause one company, and read a trace when something goes wrong. Then go through CLIENT.md's acceptance tests one by one and report pass or fail with evidence.
```

**6. Improve, review and defend.** Use the [end-of-step prompt](../docs/panaversity-ai-method.md#a-prompt-for-the-end-of-each-step), get a second AI's independent review, record your demo video and your project defence ([SUBMITTING.md](../SUBMITTING.md#10-defend-your-project)), then commit, tag and push yourself.

## Testing targets

- Every acceptance test in `CLIENT.md`
- The golden set, the injection set, the session matrix and the cross-tenant suite
- One promoted lesson, and one rollback

## Submission checklist

Submit through your **fork**, following [SUBMITTING.md](../SUBMITTING.md). ⛔ Do not open a pull request to the bootcamp repo.

- [ ] Your fork is synced with the bootcamp repo
- [ ] All code for the capstone is in `step-25-capstone-self-improving-worker/` and pushed to your fork
- [ ] No secrets are committed, and all data is made up or anonymised with permission
- [ ] Every Core row of the requirements table is built, and at least two extras are justified in `ARCHITECTURE.md`
- [ ] `CLIENT.md`, `JOB.md`, `ARCHITECTURE.md`, `PRICING.md`, `HANDOVER.md` and `eval-report.md` are committed
- [ ] Every acceptance test in `CLIENT.md` is reported pass or fail with evidence
- [ ] Tenant isolation: the session matrix and cross-tenant suite pass, memory and lessons stay per company, and no company can be billed for another's outcomes
- [ ] No governed action can happen without its approval, or twice
- [ ] `run.md`, `trace.png` and `portal.png` show one run end to end
- [ ] Demo video (up to three minutes) and **project defence** (up to ten minutes) linked in NOTES.md
- [ ] **Required reading:** you read [Sell the work, not the software](https://agentfactory.panaversity.org/from-skills-to-income/sell-the-work-not-the-software/) and the three pages after it, and `NOTES.md` says in a short paragraph which service you would sell first, to whom, and at what price per result
- [ ] **[Decisions](../docs/design-calls.md):** the Decisions table in `NOTES.md` covers your capstone's main choices, each with the options you weighed, who decided it and why
- [ ] **[Reflection](../docs/take-charge-of-your-own-learning.md#after-each-step-reflect):** `NOTES.md` ends with three lines in your own words: what you learned, what was hard and how you got past it, and what you will learn next on your own
- [ ] Tagged `step-25-done` and pushed, and the submission form updated

## References

- [Part III. Building AI Workers](https://agentfactory.panaversity.org/building-ai-workers/overview/)
- [Chapter 31 reference](https://agentfactory.panaversity.org/building-ai-workers/self-improving-ai-workers/reference/)
- [Y Combinator Requests for Startups](https://www.ycombinator.com/rfs)

---

← [Step 24: A Pilot for a New Company](../step-24-pilot-for-a-new-company/) · [Roadmap](../README.md#roadmap)
