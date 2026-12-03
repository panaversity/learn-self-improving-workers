# Step 23: Price the Outcome

Stockroom doesn't sell seats of software here. It sells closed supplier invoices, and it stands behind each one. In this step you turn the worker into that service: you define exactly what counts as one closed invoice, meter each one per company from the case record, bill it through Stripe in test mode with a monthly minimum, credit any invoice a customer disputes and Stockroom got wrong, and send each customer a weekly report of what was closed, what was held and what it cost.

> 🏬 **Stockroom's ask:** Price the service by the outcome the customer cares about, closed invoices, at a price that leaves Stockroom a healthy margin. Bill only what was really done, refund what was done wrong, and show each customer the proof every week.

## Learn first

- [From Skills to Income](https://agentfactory.panaversity.org/from-skills-to-income/overview/). The four ways to earn, and what client work and a product each need first.
- [Why the value stays on your server](https://agentfactory.panaversity.org/from-skills-to-income/why-the-value-stays-on-your-server/). The check on who has paid stays on your server, and who pays for the model's reasoning.
- [How it works on Claude and on OpenAI](https://agentfactory.panaversity.org/from-skills-to-income/how-it-works-on-claude-and-openai/). How one server reaches customers on each platform.
- [Case 4: Friday's decision](https://agentfactory.panaversity.org/claude-and-chatgpt-2/case-4-nishas-month-end/fridays-decision/). Three ways to price the same month-end work. "Preparing got cheap. Being responsible for it did not."
- [31.11 From agent to AI worker](https://agentfactory.panaversity.org/building-ai-workers/self-improving-ai-workers/from-agent-to-ai-worker/). Goals measured over weeks, and the cost per finished outcome.
- [Selling the work](../docs/selling-the-work.md), this bootcamp's guide to AI-native services.

**Official docs:**

- [Stripe usage-based billing](https://docs.stripe.com/billing/subscriptions/usage-based) and [Recording usage](https://docs.stripe.com/billing/subscriptions/usage-based/recording-usage-api).
- [Stripe testing](https://docs.stripe.com/testing). Test mode, test cards and test clocks.

## Why this step matters

Selling the work changes what you are responsible for. A software seat is paid for whether or not it helps. A closed invoice is paid for only if it was closed, and closed correctly. So the meter must count from the record of the work, not from the model's claims, and the price must cover the mistakes you agree to put right.

## Why this technology in an AI Worker: outcome metering from the case record

- **What it is.** A count of finished outcomes (closed invoices) per company, taken from the action ledger and the case record, and reported to Stripe as usage.
- **Why an AI Worker uses it.** The price follows the work done, which is what an AI-native service sells.
- **What it solves.** Billing for runs instead of results, disputes with no evidence, and margins nobody measured.
- **Alternatives.** Seats or plans (Part I step 20), billing per run or per token (passes your costs and your inefficiency to the customer), or a fixed monthly fee for a fixed volume.

## What you will learn

- Define one billable outcome precisely, with what doesn't count
- Meter outcomes per company from the ledger and case record, idempotently
- Bill through Stripe in test mode, with a monthly minimum and a price per invoice
- Credit a disputed invoice that Stockroom got wrong, with the evidence
- Compute the margin per company: price minus model, platform and human review cost
- Send a weekly report each customer can check
- Make your own design call (the price), defend it against Claude's challenge, and record who decided what

## What you will build

`PRICING.md` (what one closed invoice is: matched or resolved, its action dispatched and confirmed by the accounting system, not later reversed by Stockroom; what never counts: held invoices, duplicates caught, re-runs), and code that enforces it. An `outcomes` table filled from confirmed outbox rows, with an idempotency key per invoice; a daily job that reports each company's new outcomes to a Stripe meter (test mode) and a monthly minimum; a `disputes` page in the portal where the AP manager disputes a closed invoice, and a review that credits it if the evidence shows Stockroom was wrong; a weekly report per company (closed, held with reasons, disputed, credited, cost); and a `margin` report per company.

## Key concepts

- **Billable outcome**: The precisely defined result a customer pays for, here one closed invoice.
- **Meter from the record**: Counting outcomes from the ledger and the accounting system's confirmation, never from what the model said.
- **Monthly minimum**: A floor that covers the fixed cost of serving a customer.
- **Credit on dispute**: Putting right an outcome Stockroom got wrong, which is the accountability the price includes.
- **Gross margin per company**: The price, minus model, platform and human review costs, for each customer.

## Outline

1. What Stockroom actually sells
2. One closed invoice, defined
3. The meter, from the record
4. Stripe in test mode
5. Disputes and credits
6. The weekly report
7. Margin, per company

## Prerequisites

- [Step 22](../step-22-operate-the-service/)
- Part I step 20 (billing and distribution) is helpful

## Build it with Claude Code

> 🧭 **Work with the [Panaversity AI Method](../docs/panaversity-ai-method.md).** Read Stockroom's ask and the submission checklist first, paste the prompts below as your brief, then improve, check and commit with the [end-of-step prompt](../docs/panaversity-ai-method.md#a-prompt-for-the-end-of-each-step).

**1. Start a new thread for this step, then copy your step 22 code.**

```text
Copy my step-22 code into step-23-price-the-outcome/, skipping README.md, NOTES.md, run.md, eval-report.md, the screenshots, node_modules/, .wrangler/, dist/, traces/, .env and .dev.vars. Rename the Workers, the R2 bucket and the hosted resources to step 23, create a Neon branch step-23 from step-22, and point everything at it. Run all tests and the eval.
```

**2. Your design call: the price.** The rails: only an outcome the accounting system confirmed is billed, never twice, and never to the wrong company. Yours: the monthly minimum, the price per invoice closed, the credit when Stockroom gets one wrong, and the target margin, checked against your step 20 cost report. A price is a decision you will have to defend to a customer. Think it through yourself first: in the Decisions table of `NOTES.md`, write at least two ways to do it, the one you choose and why, and commit it in GitHub Desktop (`step-23: design call`) before you ask Claude, so your history shows you decided first ([how](../docs/design-calls.md)). Then let Claude challenge you.

```text
Read my design call on the price in NOTES.md. Don't give me your answer. Tell me which sound options I missed, what each option costs and how it could fail for Stockroom, then ask me what my price earns at the smallest company's volume after model and review costs, and the one question most likely to change my mind. When I have decided, record my final choice in the Decisions table, marked "Me", update ARCHITECTURE.md if it changes the shape I drew, and build that choice in the prompts that follow.
```

**3. Define the outcome and the price.**

```text
Read the From Skills to Income pages linked in this step and docs/selling-the-work.md. Help me write PRICING.md: exactly what counts as one closed invoice and what never counts, and the minimum, price per invoice, credit and target margin from my design call. Use my step 20 cost report to check the price leaves that margin at each company's volume. Wait for my approval.
```

**4. Meter from the record.**

```text
Add an outcomes table (org_id, invoice, idempotency key, confirmed time, under forced row-level security) filled only from outbox rows the mocked accounting system confirmed. Then a daily job that reports each company's new outcomes to a Stripe meter in test mode, safely on retry, with the monthly minimum on the subscription. Keep every Stripe key in secrets. Add tests: a re-run never bills twice, a held invoice never bills, and one company's outcomes can never be billed to another.
```

**5. Disputes and credits.**

```text
Add a disputes page for the AP manager: dispute a closed invoice with a reason. A review compares the TriageResult, the original file and the action with the reason, and when Stockroom was wrong it issues a Stripe credit and records it, and when it wasn't, explains why with the evidence. Every dispute feeds the next dream as an observation.
```

**6. Report and margin.**

```text
Add a weekly report per company in the portal and as an email draft (not sent): invoices closed, held with reasons, disputed and credited, and the bill so far. Then a margin report per company: price billed, minus model cost (from traces), platform cost (an estimate from my Cloudflare and Neon usage) and human review minutes at a rate I set. Run a simulated month with Stripe test clocks, and write run.md for the billing run.
```

## Testing targets

- Metering tests: no double billing, no billing for held invoices, no cross-company billing
- A simulated month in Stripe test mode, with one dispute credited

## Submission checklist

Submit through your **fork**, following [SUBMITTING.md](../SUBMITTING.md). ⛔ Do not open a pull request to the bootcamp repo.

- [ ] Your fork is synced with the bootcamp repo
- [ ] All code for this step is in `step-23-price-the-outcome/` and pushed to your fork
- [ ] No secrets are committed, and Stripe is in test mode only
- [ ] `PRICING.md` defines one closed invoice and what never counts, and the code enforces it
- [ ] Outcomes are metered from confirmed records, and a re-run never bills twice
- [ ] A disputed invoice that Stockroom got wrong is credited, with the evidence recorded
- [ ] NOTES.md states the margin per company for the simulated month
- [ ] Tenant isolation: outcomes, invoices, disputes and credits are per company, and one company can never be billed for, or see, another's outcomes
- [ ] `run.md`, `trace.png` and `portal.png` show the billing run and the weekly report
- [ ] **[Decisions](../docs/design-calls.md):** the Decisions table in `NOTES.md` has this step's design call, marked Me, with the options you weighed and why, committed before the code that builds it, and every other choice that matters, with who decided it
- [ ] **[Reflection](../docs/take-charge-of-your-own-learning.md#after-each-step-reflect):** `NOTES.md` ends with three lines in your own words: what you learned, what was hard and how you got past it, and what you will learn next on your own
- [ ] Tagged `step-23-done` and pushed

## References

- [From Skills to Income](https://agentfactory.panaversity.org/from-skills-to-income/overview/)
- [Stripe usage-based billing](https://docs.stripe.com/billing/subscriptions/usage-based)

---

← [Step 22: Operate the Service](../step-22-operate-the-service/) · [Roadmap](../README.md#roadmap) · [Step 24: A Pilot for a New Company](../step-24-pilot-for-a-new-company/) →
