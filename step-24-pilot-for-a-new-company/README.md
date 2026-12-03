# Step 24: A Pilot for a New Company

A service is sold one pilot at a time. In this step Stockroom signs a third customer, Multan Wholesale, a distributor with its own suppliers, its own AP policy and its own odd documents, and you run the pilot as its Forward Deployed Engineer. You onboard the company in a day without touching code, load its policy into the knowledge record, build its own golden set from its own invoices with its AP manager's answers, run two weeks of real-shaped work, and hand over a pilot report with measured accuracy, cost per invoice, margin and what the worker learned.

> 🏬 **Stockroom's ask:** Multan Wholesale will sign a year's contract only if a two-week pilot shows the worker closes its invoices accurately, at the agreed price, without risk to its money or its data. Run the pilot, and give its owner a report she can decide on.

## Learn first

- [From Skills to Income](https://agentfactory.panaversity.org/from-skills-to-income/overview/). What an FDE needs: learn how the client's work really runs, and ship a small pilot their team trusts.
- [Where the book teaches this](https://agentfactory.panaversity.org/from-skills-to-income/where-the-book-teaches-this/). Why selling through AI apps lowers the cost of a first customer.
- [31.7 Who approves: tiers by risk](https://agentfactory.panaversity.org/building-ai-workers/self-improving-ai-workers/who-approves-tiers-by-risk/). Who at the new company approves which lessons.
- [31.12 What can go wrong](https://agentfactory.panaversity.org/building-ai-workers/self-improving-ai-workers/what-can-go-wrong/). The failure list to check a pilot against.

**Official docs:** no new technology in this step. Keep the [Managed Agents](https://platform.claude.com/docs/en/managed-agents/overview), [Neon branching](https://neon.com/docs/introduction/branching) and [Stripe testing](https://docs.stripe.com/testing) docs to hand.

## Why this step matters

Steps 1 to 23 built a service for two companies you invented at the start. A new company always breaks something: a document format, a policy rule, a supplier who does things differently. A pilot is where you find out, safely, whether your service is a product or a one-off, and whether its numbers hold for a customer you didn't design it around.

## Why this technology in an AI Worker: onboarding as configuration

- **What it is.** Adding a company through data (its organization, people and roles, policy, memory store, budget, price and golden set), with no code change.
- **Why an AI Worker uses it.** An AI-native service grows by adding customers, and each one must start isolated, governed and measured from day one.
- **What it solves.** Custom code per customer, pilots that leak into other customers, and claims about accuracy no one measured on that customer's own work.
- **Alternatives.** A dedicated deployment per customer (Part I step 7's enterprise tier, for customers who need it), or a manual set-up checklist (slow and error-prone).

## What you will learn

- Onboard a new company in a day, through an onboarding script, with no code change
- Load its AP policy into the knowledge record, and check it against the worker's job definition
- Build a golden set from its own invoices with its AP manager's answers
- Run a time-boxed pilot under its own budget, price and approval tiers
- Write a pilot report a business owner can decide on
- Make your own design call (the pilot's success criteria), defend it against Claude's challenge, and record who decided what

## What you will build

An `onboard` script that creates Multan Wholesale (organization, an owner, an AP manager and a clerk, its time zone, its `ap_policies`, an empty memory store at v1, a monthly budget, its price in Stripe test mode and its webhook secret) and runs the session matrix and cross-tenant suite with three companies. Generated pilot data for Multan Wholesale with problems of its own (a supplier that invoices in two currencies, a policy requiring two approvers above a threshold). A golden set of 30 Multan cases with answers from a "customer review" you hold with Claude playing the AP manager, then confirm yourself. Two simulated weeks of work, a dream and any promotions, and `PILOT-REPORT.md`.

## Key concepts

- **Pilot**: A short, time-boxed run on a customer's own work, with agreed measures of success.
- **Onboarding as data**: Adding a company by configuration, never by code.
- **Customer golden set**: Cases from the customer's own work, with their own answers.
- **Success criteria**: The numbers agreed before the pilot that decide whether it passed.
- **Pilot report**: The evidence a customer decides on: accuracy, cost, margin, risks and what was learned.

## Outline

1. A third customer
2. Success criteria, agreed first
3. Onboarding in a day
4. Its policy, its memory, its tiers
5. A golden set from its own work
6. Two weeks of pilot
7. The pilot report

## Prerequisites

- [Step 23](../step-23-price-the-outcome/)

## Build it with Claude Code

> 🧭 **Work with the [Panaversity AI Method](../docs/panaversity-ai-method.md).** Read Stockroom's ask and the submission checklist first, paste the prompts below as your brief, then improve, check and commit with the [end-of-step prompt](../docs/panaversity-ai-method.md#a-prompt-for-the-end-of-each-step).

**1. Start a new thread for this step, then copy your step 23 code.**

```text
Copy my step-23 code into step-24-pilot-for-a-new-company/, skipping README.md, NOTES.md, run.md, eval-report.md, the screenshots, node_modules/, .wrangler/, dist/, traces/, .env and .dev.vars. Rename the Workers, the R2 bucket and the hosted resources to step 24, create a Neon branch step-24 from step-23, and point everything at it. Run all tests and the eval.
```

**2. Agree the success criteria.**

```text
Play Multan Wholesale's owner in a short kick-off meeting with me. Ask me the questions a cautious owner would ask about accuracy, money, data and cost. Don't suggest numbers yet: I'll set the success criteria myself next.
```

**3. Your design call: the pilot's success criteria.** The rails: no cross-company access, and no invoice closed wrongly without a credit. Yours: the numbers Multan's owner will judge the pilot on (first-time-right rate, cost per invoice, how long the pilot runs) and what happens if one is missed. Set them from your own eval and cost reports, not from what sounds impressive. Think it through yourself first: in the Decisions table of `NOTES.md`, write at least two ways to do it, the one you choose and why, and commit it in GitHub Desktop (`step-24: design call`) before you ask Claude, so your history shows you decided first ([how](../docs/design-calls.md)). Then let Claude challenge you.

```text
Read my design call on the pilot's success criteria in NOTES.md. Don't give me your answer. Tell me which sound options I missed, what each option costs and how it could fail for Stockroom, then ask me what I would tell Multan's owner if one criterion is missed by a small margin, and the one question most likely to change my mind. When I have decided, record my final choice in the Decisions table, marked "Me", update ARCHITECTURE.md if it changes the shape I drew, and build that choice in the prompts that follow. Then write PILOT-PLAN.md with my criteria, the pilot's length, who approves what at Multan, and what happens if a criterion fails. Wait for my approval.
```

**4. Onboard without code.**

```text
Write an onboard script that adds a company entirely through data: the organization, an owner, an AP manager and a clerk, its time zone, its ap_policies, an empty memory store at v1, a monthly budget, its price in Stripe test mode and its webhook secret. Onboard Multan Wholesale with it. If anything needs a code change, stop and tell me why, then make the change general for every company, not for Multan only. Run the session matrix and cross-tenant suite with three companies.
```

**5. Its own golden set.**

```text
Generate pilot data for Multan Wholesale with problems of its own: a supplier that invoices in two currencies, and a policy that needs two approvers above a threshold. Then hold a customer review: play Multan's AP manager and give me your answer for each of 30 cases, and let me confirm or correct each one. Save them as evals/golden/multan/ with my sign-off, and run the eval on them before the pilot starts as the baseline.
```

**6. Run the pilot and report.**

```text
Run two simulated weeks of Multan's work: scheduled runs, webhooks, approvals by its two approvers, a dream at the end of week one and the promotion of anything that passes. Then write PILOT-REPORT.md for Multan's owner: each success criterion with its measured result and pass or fail, cost per invoice and Stockroom's margin, what the worker learned and how it was approved, the risks found, and a recommendation. Use plain language and no internal jargon. Write run.md for one pilot run.
```

## Testing targets

- The session matrix and cross-tenant suite with three companies
- Multan's golden set, before and after the pilot

## Submission checklist

Submit through your **fork**, following [SUBMITTING.md](../SUBMITTING.md). ⛔ Do not open a pull request to the bootcamp repo.

- [ ] Your fork is synced with the bootcamp repo
- [ ] All code for this step is in `step-24-pilot-for-a-new-company/` and pushed to your fork
- [ ] No secrets are committed
- [ ] Multan Wholesale was onboarded by the script, with any code change made general for every company
- [ ] `PILOT-PLAN.md` sets success criteria before the pilot, and `PILOT-REPORT.md` reports each one with its measured result
- [ ] Multan's golden set has 30 cases you confirmed, with results before and after the pilot
- [ ] Tenant isolation: the session matrix and cross-tenant suite pass with three companies, and nothing Multan's worker learned reached another company
- [ ] `eval-report.md`, `run.md`, `trace.png` and `portal.png` are committed
- [ ] **[Decisions](../docs/design-calls.md):** the Decisions table in `NOTES.md` has this step's design call, marked Me, with the options you weighed and why, committed before the code that builds it, and every other choice that matters, with who decided it
- [ ] **[Reflection](../docs/take-charge-of-your-own-learning.md#after-each-step-reflect):** `NOTES.md` ends with three lines in your own words: what you learned, what was hard and how you got past it, and what you will learn next on your own
- [ ] Tagged `step-24-done` and pushed

## References

- [From Skills to Income](https://agentfactory.panaversity.org/from-skills-to-income/overview/)
- [Selling the work](../docs/selling-the-work.md)

---

← [Step 23: Price the Outcome](../step-23-price-the-outcome/) · [Roadmap](../README.md#roadmap) · [Step 25: Capstone: A Self-Improving Worker, Sold as Work](../step-25-capstone-self-improving-worker/) →
