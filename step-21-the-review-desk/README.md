# Step 21: The Review Desk

A service that sells closed invoices is accountable for each one, so a person must check the work, not just approve the risky actions before they happen. In this step you build Stockroom's review desk: a sample of closed invoices from every company is checked by a reviewer against the original file and the ledger, every finding is recorded with a reason, and corrections flow back to the worker as observations for the next dream. The sample grows when the error rate rises and shrinks when the work has earned it.

> 🏬 **Stockroom's ask:** Customers are paying Stockroom to be responsible for their invoices. Stockroom needs its own people to check a fair share of the work every week, catch what the worker got wrong before the customer does, and show each customer how often that happens.

## Learn first

- [Agree the checks](https://agentfactory.panaversity.org/managing-ai-workers/the-review-contract/agree-the-checks/). What a reviewer checks, written down before the work starts.
- [23.16 Who checks the work when nobody is watching?](https://agentfactory.panaversity.org/building-ai-workers/hosted-agents/loops-check-feedback-and-stop/). Checks, feedback and stopping, with nobody there.
- [31.6 From proposal to trusted lesson](https://agentfactory.panaversity.org/building-ai-workers/self-improving-ai-workers/from-proposal-to-trusted-lesson/). How a correction becomes a lesson only through the gate.
- [31.11 From agent to AI worker](https://agentfactory.panaversity.org/building-ai-workers/self-improving-ai-workers/from-agent-to-ai-worker/). Who the worker reports to, and goals measured over weeks.
- [31.12 What can go wrong](https://agentfactory.panaversity.org/building-ai-workers/self-improving-ai-workers/what-can-go-wrong/). Reviewers who rubber-stamp, and lessons learned from the wrong feedback.

**Official docs:**

- [Neon row-level security](https://neon.com/docs/guides/row-level-security). Reviewers are Stockroom staff, so their access across companies must be explicit and recorded.
- [Cloudflare Workflows](https://developers.cloudflare.com/workflows/). The weekly sampling job.

## Why this step matters

Approvals stop a bad action before it happens, but most mistakes in AP are quiet: the right supplier, a slightly wrong amount, a credit line missed. Only checking finished work finds those. A sampled review is also how Stockroom earns the right to say "first time right 98%" to a customer, because the number comes from people who looked, not from the worker grading itself.

## Why this technology in an AI Worker: a sampled review queue

- **What it is.** A weekly job that picks closed invoices per company (at random, plus every invoice the risk rules flag), a queue of them in the portal for Stockroom reviewers, and a `reviews` table of findings tied to the case record.
- **Why an AI Worker uses it.** The worker closes far more invoices than people can check, so the checking must be a fair, measured sample, sized by risk.
- **What it solves.** Errors the customer finds first, accuracy claims nobody can back, and corrections that never reach the worker.
- **Alternatives.** Reviewing everything (safe, but the service then costs what a clerk costs), reviewing nothing (until a customer complains), or the judge alone (useful as a first pass, never the final word on money).

## What you will learn

- Write a review contract: what a reviewer checks, and what counts as an error
- Sample closed invoices per company, at random and by risk, and size the sample from the error rate
- Give Stockroom reviewers access across companies that is explicit, minimal and recorded
- Record each finding with a reason, and correct the case through the action layer
- Feed every correction to the next dream as an observation, never straight into memory
- Measure the error rate per company with a confidence range, and check the judge against reviewers
- Make your own design call (how much the review desk samples), defend it against Claude's challenge, and record who decided what

## What you will build

`REVIEW.md`, the review contract (what is checked, error types, the sampling rule). A `reviewer` role for Stockroom staff, separate from every company's roles, whose access to a company's cases is granted per review item and written to the case record. A weekly `ReviewSample` Workflow that picks closed invoices per company (a random share, plus every invoice over a threshold, from a new supplier, or touched by a newly promoted lesson) into a `review_queue`. A review page that shows the original file, the TriageResult, the action and the case history side by side, with outcomes *correct*, *minor error* and *wrong*. A *wrong* finding opens a correction through the action layer, tells the company's AP manager, and becomes an observation for the dream. A weekly `quality` report per company: error rate with its range, sample size, and how often the step 8 judge agreed with the reviewer.

## Key concepts

- **Review contract**: The written list of what a reviewer checks and what counts as an error.
- **Sampled review**: Checking a fair share of finished work instead of all of it.
- **Risk-based sampling**: Checking more of the work most likely to be wrong.
- **Correction**: Putting a wrong outcome right through the action layer, with the reason recorded.
- **Judge agreement**: How often the automated judge reached the same verdict as the reviewer.

## Outline

1. Approvals before, reviews after
2. The review contract
3. Who may review, and how it's recorded
4. Picking the sample
5. The review page
6. From a finding to a correction to a lesson
7. Error rates a customer can trust

## Prerequisites

- [Step 20](../step-20-always-on-worker/)

## Build it with Claude Code

> 🧭 **Work with the [Panaversity AI Method](../docs/panaversity-ai-method.md).** Read Stockroom's ask and the submission checklist first, paste the prompts below as your brief, then improve, check and commit with the [end-of-step prompt](../docs/panaversity-ai-method.md#a-prompt-for-the-end-of-each-step).

**1. Start a new thread for this step, then copy your step 20 code.**

```text
Copy my step-20 code into step-21-the-review-desk/, skipping README.md, NOTES.md, run.md, eval-report.md, the screenshots, node_modules/, .wrangler/, dist/, traces/, .env and .dev.vars. Rename the Workers, the R2 bucket and the hosted resources to step 21, create a Neon branch step-21 from step-20, and point everything at it. Run all tests and the eval.
```

**2. Your design call: how much the review desk samples.** The rails: a reviewer opens only queued cases, every open is recorded, and a correction goes through the action layer. Yours: the sampling rule per company: what share is sampled at random, which risk rules always pull an invoice in (a new supplier? a large amount? a lesson just promoted?), and how the sample grows or shrinks with the error rate. Think it through yourself first: in the Decisions table of `NOTES.md`, write at least two ways to do it, the one you choose and why, and commit it in GitHub Desktop (`step-21: design call`) before you ask Claude, so your history shows you decided first ([how](../docs/design-calls.md)). Then let Claude challenge you.

```text
Read my design call on how much the review desk samples in NOTES.md. Don't give me your answer. Tell me which sound options I missed, what each option costs and how it could fail for Stockroom, then ask me how many invoices a month my rule samples at the smallest company, and whether that is enough to measure an error rate, and the one question most likely to change my mind. When I have decided, record my final choice in the Decisions table, marked "Me", update ARCHITECTURE.md if it changes the shape I drew, and build that choice in the prompts that follow.
```

**3. Write the review contract.**

```text
Read the book page "Agree the checks" and lessons 31.6 and 31.12. Help me write REVIEW.md for Stockroom's review desk: what a reviewer checks on a closed invoice, the error types (wrong amount, wrong supplier, missed credit, wrong action, should have been held), the sampling rule from my design call, and what happens after a wrong finding. Then plan a reviewer role for Stockroom staff whose access to each company is granted per review item and recorded. Wait for my approval.
```

**4. The sample and the queue.**

```text
Add the reviewer role, a review_queue and a reviews table with org_id under forced row-level security, and a weekly ReviewSample Workflow that fills the queue per company by the rule in REVIEW.md. A reviewer can open a queued case only, and every open is written to the case record. Add tests: a reviewer can't open a case that isn't queued, a company's own users can't see the queue, and the sample for one company never includes another's invoices.
```

**5. The review page and corrections.**

```text
Add a review page: the original file, the TriageResult, the action and the case history side by side, and outcomes correct, minor error or wrong, each with a reason. A wrong finding opens a correction through the action layer (with the company's approval where policy requires it), tells the AP manager in the portal, and writes an observation for the next dream. The reviewer must have no way to change memory directly.
```

**6. Measure quality.**

```text
Seed a month of closed invoices on the step-21 branch with known errors I choose, run two weekly samples, and review them. Write a quality report per company: error rate with a confidence range, sample size, judge agreement with the reviewer, and how the next sample size changed. Then run a dream and show that a correction became a candidate lesson that went through the step 19 gate. Write eval-report.md and run.md for one wrong finding, from review to correction to lesson.
```

## Testing targets

- Reviewer access tests: queued cases only, recorded, never across companies by accident
- A wrong finding that becomes a correction and a candidate lesson through the gate

## Submission checklist

Submit through your **fork**, following [SUBMITTING.md](../SUBMITTING.md). ⛔ Do not open a pull request to the bootcamp repo.

- [ ] Your fork is synced with the bootcamp repo
- [ ] All code for this step is in `step-21-the-review-desk/` and pushed to your fork
- [ ] No secrets are committed
- [ ] `REVIEW.md` defines what is checked, the error types and the sampling rule
- [ ] Every reviewer's access to a case is granted per review item and recorded in the case record
- [ ] A wrong finding is corrected through the action layer, and reaches memory only through the promotion gate
- [ ] The quality report gives an error rate with its range per company, and judge agreement
- [ ] Tenant isolation: the review queue, findings and corrections are per company, a company's users can't see the queue, and the cross-tenant suite passes
- [ ] `eval-report.md`, `run.md`, `trace.png` and `portal.png` show one wrong finding from review to lesson
- [ ] **[Decisions](../docs/design-calls.md):** the Decisions table in `NOTES.md` has this step's design call, marked Me, with the options you weighed and why, committed before the code that builds it, and every other choice that matters, with who decided it
- [ ] **[Reflection](../docs/take-charge-of-your-own-learning.md#after-each-step-reflect):** `NOTES.md` ends with three lines in your own words: what you learned, what was hard and how you got past it, and what you will learn next on your own
- [ ] Tagged `step-21-done` and pushed

## References

- [Agree the checks](https://agentfactory.panaversity.org/managing-ai-workers/the-review-contract/agree-the-checks/)
- [Chapter 31. Self-Improving AI Workers](https://agentfactory.panaversity.org/building-ai-workers/self-improving-ai-workers/)

---

← [Step 20: The Always-On Worker](../step-20-always-on-worker/) · [Roadmap](../README.md#roadmap) · [Step 22: Operate the Service](../step-22-operate-the-service/) →
