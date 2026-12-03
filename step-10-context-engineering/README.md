# Step 10: Context Engineering for Long Runs

Month-end is a long run: hundreds of invoices for one company, far more tool results than fit in the model's context. In this step you keep the right facts in view across that run. You load only what each part of the work needs, clear old tool results the worker no longer needs, write progress to a file the run can come back to, and measure what each choice does to accuracy and cost on a long version of the golden set.

> 🏬 **Stockroom's ask:** Its biggest customer sends 600 supplier invoices at month-end. The worker must close them in one job, without forgetting early decisions, without slowing to a crawl, and without the cost growing with the square of the pile.

## Learn first

- [26.1 Why long sessions drift and bloat](https://agentfactory.panaversity.org/building-ai-workers/context-engineering/why-long-sessions-drift-and-bloat/). Why a long run loses its rules, and why a bigger window cures neither problem.
- [26.2 Reading context use in a trace](https://agentfactory.panaversity.org/building-ai-workers/context-engineering/reading-context-use-in-a-trace/). Seeing what fills the window, and what was cut and when.
- [26.3 Tool-output pruning and context editing](https://agentfactory.panaversity.org/building-ai-workers/context-engineering/tool-output-pruning-and-context-editing/). Why old tool results are the safe thing to clear, and how the API clears them.
- [26.4 Compaction: by threshold and on demand](https://agentfactory.panaversity.org/building-ai-workers/context-engineering/compaction/). What a summary replaces and can lose, and how to check it.
- [26.5 Isolation with subagents](https://agentfactory.panaversity.org/building-ai-workers/context-engineering/isolation-with-subagents/). Keeping a side task's tokens out of the main run, and what that costs.
- [26.6 Memory outside the window, scoped per person and company](https://agentfactory.panaversity.org/building-ai-workers/context-engineering/memory-outside-the-window/). The progress file, and why a note is never a rule.
- [26.7 When to start a fresh session](https://agentfactory.panaversity.org/building-ai-workers/context-engineering/when-to-start-a-fresh-session/). When a fresh session beats clearing or a summary, and what makes it safe.
- [21.5 Who remembers the conversation?](https://agentfactory.panaversity.org/building-ai-workers/agent-loop-by-hand/the-conversation-is-an-array-you-own/). Everything you send, every turn, is the context.
- [21.12 What does each call cost, and how do I pay less?](https://agentfactory.panaversity.org/building-ai-workers/agent-loop-by-hand/tokens-caching-and-what-a-call-costs/). Why a growing context grows the cost of every later call.
- [22.7 Where does the conversation live?](https://agentfactory.panaversity.org/building-ai-workers/agent-sdks/where-the-conversation-lives/). What is left after a restart.
- [31.3 Memory in four layers](https://agentfactory.panaversity.org/building-ai-workers/self-improving-ai-workers/memory-in-four-layers/). What every run loads, and what it opens only when it needs it.
- [31.9 The always-on worker](https://agentfactory.panaversity.org/building-ai-workers/self-improving-ai-workers/the-always-on-worker/). Its "context window" part: write anything important down during the work.

**Official docs:**

- [Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents). Anthropic's guide to the ideas in this step.
- [Context editing](https://platform.claude.com/docs/en/build-with-claude/context-editing) and [Compaction](https://platform.claude.com/docs/en/build-with-claude/compaction). Clearing and condensing context automatically.
- [Memory tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/memory-tool). Files the worker reads and writes across a long task.
- [Effective harnesses for long-running agents](https://anthropic.com/engineering/effective-harnesses-for-long-running-agents). Progress files and fresh starts.

## Why this step matters

A worker that holds everything in context gets slower, dearer and less accurate as the job grows, because important facts drown in old tool results. A worker that throws context away forgets what it decided. Context engineering is choosing, on purpose, what stays in view, what is written down, and what is looked up again.

## Why this technology in an AI Worker: progress files and context editing

- **What it is.** A small file in the session's sandbox where the worker records its decisions as it goes, plus platform features that clear old tool results and condense the conversation.
- **Why an AI Worker uses it.** Long jobs outgrow the context, and a restarted session must pick up where it left off.
- **What it solves.** Forgetting, rising cost per call, and lost work after a restart.
- **Alternatives.** Splitting the job into smaller sessions (step 11), or a database table for progress (the case record, from step 12).

## What you will learn

- Measure how accuracy and cost change as a run grows
- Return small tool results, and fetch detail only on demand
- Clear old tool results with context editing, and condense with compaction
- Keep a progress file the worker writes as it goes and reads after a restart
- Choose a strategy by its numbers on a long golden set
- Make your own design call (which context strategy the worker uses), defend it against Claude's challenge, and record who decided what

## What you will build

A `month-end` job for one company: 600 generated invoices on the step 10 Neon branch, with planted problems throughout. The connector's `list_open_invoices` returns short summaries in pages, and `get_invoice` the detail. The worker writes `progress/<job>.md` in its sandbox (decided invoices, open questions, the next page) and reads it first on a restart. A long version of the golden set (`evals/long/`) runs the job three ways (everything in context, context editing, context editing plus a progress file and a forced restart halfway) and `eval-report.md` compares accuracy, tokens and cost.

## Key concepts

- **Context rot**: Accuracy falling as the context fills with material the current decision doesn't need.
- **Just-in-time retrieval**: Keeping a short reference and fetching the detail only when it is needed.
- **Context editing**: Clearing old tool results from the conversation automatically.
- **Compaction**: Replacing a long conversation with a shorter summary, which loses detail.
- **Progress file**: The worker's own notes on where a long job stands, which survive a restart.

## Outline

1. What a long run does to context
2. Measuring it
3. Small results, detail on demand
4. Clearing and condensing
5. A progress file
6. A restart halfway
7. Choosing by the numbers

## Prerequisites

- [Step 9](../step-09-prompts-and-structured-output/)

## Build it with Claude Code

> 🧭 **Work with the [Panaversity AI Method](../docs/panaversity-ai-method.md).** Read Stockroom's ask and the submission checklist first, paste the prompts below as your brief, then improve, check and commit with the [end-of-step prompt](../docs/panaversity-ai-method.md#a-prompt-for-the-end-of-each-step).

**1. Start a new thread for this step, then copy your step 9 code.**

```text
Copy my step-09 code into step-10-context-engineering/, skipping README.md, NOTES.md, run.md, eval-report.md, the screenshots, node_modules/, .wrangler/, dist/, traces/, .env and .dev.vars. Rename the Workers and hosted resources to step 10, create a Neon branch step-10 from step-09, and point everything at it. Run all tests and the eval.
```

**2. Measure the problem.**

```text
Generate a month-end set of 600 invoices for Karachi Foods on the step-10 branch, with problems spread through it, and a long golden set in evals/long/ covering 60 of them. Run the current worker on it with a high budget, and report tokens per call, cost and accuracy across the run, in thirds. Explain what you see, using Anthropic's context engineering article.
```

**3. Plan the strategies.**

```text
Plan three changes: smaller tool results (summaries in pages, detail on demand), context editing to clear old tool results, and a progress file the worker writes in its sandbox and reads first on any restart. Say what each one costs in accuracy or risk, and how compaction differs from context editing. Wait for my approval.
```

**4. Build them.**

```text
Make the connector's list tools return short summaries in pages and add get_invoice for detail. Turn on context editing for the hosted worker. Add the progress file to the worker's instructions: what to write, when, and to read it first. Then add a month-end job that can be restarted halfway, and a test that kills the session after 300 invoices and checks the restarted one doesn't decide any invoice twice.
```

**5. Your design call: choose by the numbers.** The numbers are Claude's to measure; the choice is yours. Write it in the Decisions table and commit it in GitHub Desktop (`step-10: design call`) before you ask Claude to challenge it ([how](../docs/design-calls.md)).

```text
Run the long golden set three ways: everything in context, context editing, and context editing with the progress file and a forced restart. Write eval-report.md comparing accuracy, tokens and cost for each, but don't recommend one. I'll choose, and record my choice and why in the Decisions table in NOTES.md, marked "Me". Then tell me how my choice could fail at month-end. Keep the normal golden set passing too. Then write run.md for one month-end job.
```

## Testing targets

- The long golden set, run three ways
- A forced restart halfway, with no invoice decided twice

## Submission checklist

Submit through your **fork**, following [SUBMITTING.md](../SUBMITTING.md). ⛔ Do not open a pull request to the bootcamp repo.

- [ ] Your fork is synced with the bootcamp repo
- [ ] All code for this step is in `step-10-context-engineering/` and pushed to your fork
- [ ] No secrets are committed
- [ ] `eval-report.md` compares three strategies on the long golden set, and the normal golden set still meets its target
- [ ] A restarted month-end job reads its progress file and decides no invoice twice
- [ ] Tenant isolation: progress files are per company and per job, and a job for one company can't read another's progress file
- [ ] `run.md` and `trace.png` show one month-end job
- [ ] **[Decisions](../docs/design-calls.md):** the Decisions table in `NOTES.md` has this step's design call, marked Me, with the options you weighed and why, committed before the code that builds it, and every other choice that matters, with who decided it
- [ ] **[Reflection](../docs/take-charge-of-your-own-learning.md#after-each-step-reflect):** `NOTES.md` ends with three lines in your own words: what you learned, what was hard and how you got past it, and what you will learn next on your own
- [ ] Tagged `step-10-done` and pushed

## References

- [Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
- [Chapter 26. Context Engineering for Long-Running Agents](https://agentfactory.panaversity.org/building-ai-workers/context-engineering/)

---

← [Step 09: Prompts and Structured Output](../step-09-prompts-and-structured-output/) · [Roadmap](../README.md#roadmap) · [Step 11: Workflows, Agents and Subagents](../step-11-workflows-agents-subagents/) →
