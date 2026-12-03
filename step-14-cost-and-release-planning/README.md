# Step 14: Model Selection, Cost and Release Planning

Stockroom will charge per invoice closed, so it needs to know what an invoice costs to close, and how to make that number smaller without making the worker worse. In this step you measure the cost of every part of the job, try smaller and larger models where each fits, add a per-company monthly budget, and plan releases: no new model, prompt or setting reaches customers until the eval says it is at least as good, and every release can be rolled back.

> 🏬 **Stockroom's ask:** Stockroom's price per invoice must leave a healthy margin. Find the cheapest set-up that still meets the accuracy target, cap what any one customer can cost in a month, and never ship a "cheaper" change that quietly makes the worker worse.

## Learn first

- [29.1 Tokens, context windows and why output varies](https://agentfactory.panaversity.org/building-ai-workers/model-selection-and-cost/tokens-and-why-output-varies/). Why acceptance is a rate over several runs, not one result.
- [29.2 Thinking and effort](https://agentfactory.panaversity.org/building-ai-workers/model-selection-and-cost/thinking-and-effort/). What effort costs, and how a lower effort is proved a saving on the golden set.
- [29.3 Tiers: quality, latency and cost](https://agentfactory.panaversity.org/building-ai-workers/model-selection-and-cost/tiers/). Comparing two models on one step by cost per accepted result.
- [29.4 The binding constraint, and writing the justification](https://agentfactory.panaversity.org/building-ai-workers/model-selection-and-cost/the-binding-constraint/). The one requirement a cheaper choice must still meet, recorded per step.
- [29.5 Release planning](https://agentfactory.panaversity.org/building-ai-workers/model-selection-and-cost/release-planning/). Pinned model ids, migrations, and switching models one step at a time.
- [29.6 Reading a usage report](https://agentfactory.panaversity.org/building-ai-workers/model-selection-and-cost/reading-a-usage-report/). Grouping usage by step and finding the cost that dominates.
- [29.7 Caching by how often content changes](https://agentfactory.panaversity.org/building-ai-workers/model-selection-and-cost/caching-by-how-often-content-changes/). Where cache breakpoints go, and what breaks the cache.
- [29.8 Realtime or batch](https://agentfactory.panaversity.org/building-ai-workers/model-selection-and-cost/realtime-or-batch/). When a batch is cheaper and still on time.
- [29.9 Token budgets, and quantifying a saving](https://agentfactory.panaversity.org/building-ai-workers/model-selection-and-cost/token-budgets-and-a-saving/). Budgets per accepted result, and how a saving is written down.
- [21.12 What does each call cost, and how do I pay less?](https://agentfactory.panaversity.org/building-ai-workers/agent-loop-by-hand/tokens-caching-and-what-a-call-costs/). Tokens, caching and the cost of a call.
- [21.13 How do I keep the loop working next month?](https://agentfactory.panaversity.org/building-ai-workers/agent-loop-by-hand/versions-models-and-keys/). Pinning the model, the prompt and the prices.
- [23.5 What stops a run from spending too much?](https://agentfactory.panaversity.org/building-ai-workers/hosted-agents/a-budget-on-every-run/). A dollar cap on every session.
- [31.10 Build it in order, and count the cost](https://agentfactory.panaversity.org/building-ai-workers/self-improving-ai-workers/build-it-in-order-and-count-the-cost/). Counting what a worker really costs.

**Official docs:**

- [Choosing a model](https://platform.claude.com/docs/en/about-claude/models/choosing-a-model) and [Models overview](https://platform.claude.com/docs/en/about-claude/models/overview).
- [Pricing](https://platform.claude.com/docs/en/about-claude/pricing), [Prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching) and [Batch processing](https://platform.claude.com/docs/en/build-with-claude/batch-processing).
- [Managed Agents budgets](https://platform.claude.com/docs/en/managed-agents/budgets).
- [Gradual deployments](https://developers.cloudflare.com/workers/configuration/versions-and-deployments/gradual-deployments/) on Cloudflare Workers.

## Why this step matters

An AI-native service earns its margin in this step. The same job can cost ten times more on one set-up than another, and the cheapest set-up is worthless if it closes invoices wrongly. Only the golden set lets you tell a saving from a loss.

## Why this technology in an AI Worker: model routing behind an eval gate

- **What it is.** Choosing a model for each part of the job (the exceptions agent, the subagent, the judge) by its measured accuracy and cost, and releasing a change only when the eval passes.
- **Why an AI Worker uses it.** The worker runs thousands of times a month, so small per-run savings matter, and so do small drops in accuracy.
- **What it solves.** Surprise bills, margins that disappear with growth, and changes that make the worker worse.
- **Alternatives.** One model for everything (simple, often dear), or the cheapest model everywhere (often wrong).

## What you will learn

- Compute the cost per invoice closed, from the trace, for each part of the job
- Compare models for each part on the golden set, by accuracy and cost
- Cut cost with caching, batching and the step 11 rules, and measure each saving
- Add a monthly budget per company, and a clear message when it is reached
- Plan a release: an eval gate, a canary company, a rollback in one step
- Make your own design call (a model for each part), defend it against Claude's challenge, and record who decided what

## What you will build

A `cost` report (`npm run cost`) that reads a week of traces and the runs table and shows the cost per invoice closed, per company, split by part (Workflow, agent, subagent, judge). A `models.yaml` that names the model for each part, and a sweep (`npm run eval:models`) that runs the golden set on each candidate and writes a table of accuracy against cost. A `company_budgets` table and a check before each session. A `RELEASE.md` plan and a `release` script: run the eval, refuse below target, release to a canary company first, compare a week, then release to all, with `rollback` restoring the last release's lock file.

## Key concepts

- **Cost per outcome**: What it costs to close one invoice, the number Stockroom's price rests on.
- **Model routing**: A different model for each part of the job, chosen by measurement.
- **Eval gate**: A release that runs only if the eval meets its target.
- **Canary**: Releasing to one company first, and comparing before releasing to all.
- **Rollback**: Returning to the last release in one step.

## Outline

1. What does an invoice cost to close?
2. Cost by part, from the trace
3. A model for each part
4. Caching and batching, measured
5. A budget per company
6. The release plan
7. Canary and rollback

## Prerequisites

- [Step 13](../step-13-guardrails-and-injection/)

## Build it with Claude Code

> 🧭 **Work with the [Panaversity AI Method](../docs/panaversity-ai-method.md).** Read Stockroom's ask and the submission checklist first, paste the prompts below as your brief, then improve, check and commit with the [end-of-step prompt](../docs/panaversity-ai-method.md#a-prompt-for-the-end-of-each-step).

**1. Start a new thread for this step, then copy your step 13 code.**

```text
Copy my step-13 code into step-14-cost-and-release-planning/, skipping README.md, NOTES.md, run.md, eval-report.md, the screenshots, node_modules/, .wrangler/, dist/, traces/, .env and .dev.vars. Rename the Workers and hosted resources to step 14, create a Neon branch step-14 from step-13, and point everything at it. Run all tests and the eval.
```

**2. Measure the cost.**

```text
Write npm run cost: from the traces and the runs table, compute the cost per invoice closed for each company, split by the Workflow, the agent, the subagent and the judge, with tokens, cache reads and request counts. Use the prices in my versioned prices file. Run it on a week of runs and tell me which part costs most and why.
```

**3. Your design call: a model for each part.** Claude measures the candidates; you choose. Write your choice in the Decisions table and commit it in GitHub Desktop (`step-14: design call`) before you ask Claude to challenge it ([how](../docs/design-calls.md)).

```text
Read Anthropic's choosing-a-model page. Put the model for each part in models.yaml. Then write npm run eval:models, which runs the golden set and the injection set with each candidate model for one part at a time and writes a table of accuracy, failures by cause and cost per invoice. Don't recommend a set-up. I'll choose from the table and record my choice and why in the Decisions table in NOTES.md, marked "Me". Then tell me how my choice could fail, and only then change models.yaml.
```

**4. Budgets per company.**

```text
Add a company_budgets table (monthly dollars, with org_id and forced row-level security) and a check before every session and every Workflow run. When a company reaches its budget, stop new runs, record why, notify the AP manager in the portal, and never start a run on Stockroom's own account instead. Add tests.
```

**5. The release plan.**

```text
Write RELEASE.md and a release script: run the golden set, injection set and cross-tenant suite, refuse below target, apply the new lock file to a canary company first, compare a week of its cost and accuracy with the rest, then release to all. Add a rollback command that restores the previous lock file in one step. Do a real release of the set-up I chose to the Karachi Foods canary, then write eval-report.md and run.md.
```

## Testing targets

- `npm run cost` and `npm run eval:models`
- A company that reaches its budget
- A release to a canary, and a rollback

## Submission checklist

Submit through your **fork**, following [SUBMITTING.md](../SUBMITTING.md). ⛔ Do not open a pull request to the bootcamp repo.

- [ ] Your fork is synced with the bootcamp repo
- [ ] All code for this step is in `step-14-cost-and-release-planning/` and pushed to your fork
- [ ] No secrets are committed
- [ ] NOTES.md states your cost per invoice closed, per company, before and after this step
- [ ] `eval-report.md` has the model table, and your chosen set-up meets the accuracy target
- [ ] A company that reaches its monthly budget gets no new runs, and the manager is told
- [ ] The release script refuses a set-up below target, releases to a canary first, and rolls back in one step
- [ ] Tenant isolation: budgets and costs are per company, and one company's spend can never be billed to another
- [ ] `run.md` and `trace.png` show a run on the released set-up
- [ ] **[Decisions](../docs/design-calls.md):** the Decisions table in `NOTES.md` has this step's design call, marked Me, with the options you weighed and why, committed before the code that builds it, and every other choice that matters, with who decided it
- [ ] **[Reflection](../docs/take-charge-of-your-own-learning.md#after-each-step-reflect):** `NOTES.md` ends with three lines in your own words: what you learned, what was hard and how you got past it, and what you will learn next on your own
- [ ] Tagged `step-14-done` and pushed

## References

- [Pricing](https://platform.claude.com/docs/en/about-claude/pricing)
- [Chapter 29. Model Selection, Cost and Release Planning](https://agentfactory.panaversity.org/building-ai-workers/model-selection-and-cost/)

---

← [Step 13: Guardrails and Prompt Injection](../step-13-guardrails-and-injection/) · [Roadmap](../README.md#roadmap) · [Step 15: Invoices as Files](../step-15-files-in/) →
