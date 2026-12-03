# Step 08: Golden Sets, Judges and Failure Modes

"It looked right" is not a measure. In this step you measure the AP worker: a golden set of invoices whose right answer a person has checked, code checks for everything code can decide, a model judge for what it can't, checked against a person's own grades before you trust it, and a name for every failure by its cause. The eval runs in CI, and from now on no change to the worker is accepted without its report.

> 🏬 **Stockroom's ask:** Stockroom will sell closed invoices and stand behind each one. Before it signs a customer, it needs a number for how often the worker is right, which mistakes it makes, and proof that a change doesn't make it worse.

## Learn first

- [24.1 From a quality goal to a measure](https://agentfactory.panaversity.org/building-ai-workers/evaluating-ai-workers/from-a-quality-goal-to-a-measure/). Turning what the AP expert says about quality into a check, a set of cases and a number.
- [24.2 Golden sets, written with the expert](https://agentfactory.panaversity.org/building-ai-workers/evaluating-ai-workers/golden-sets/). Which cases belong in the set, who may write one, and where the set lives.
- [24.3 Behavioral checks and regression tests in CI](https://agentfactory.panaversity.org/building-ai-workers/evaluating-ai-workers/checks-and-regression-tests-in-ci/). What code can check on every pull request, and why code stays the gate.
- [24.4 LLM-as-judge: a rubric and a separate model](https://agentfactory.panaversity.org/building-ai-workers/evaluating-ai-workers/llm-as-judge/). A second model for what code can't check, and why its mark is never the gate.
- [24.5 Calibrating the judge against human labels](https://agentfactory.panaversity.org/building-ai-workers/evaluating-ai-workers/calibrating-the-judge/). Measuring the judge against a person's marks before its marks count.
- [24.6 Metrics you can defend](https://agentfactory.panaversity.org/building-ai-workers/evaluating-ai-workers/metrics-you-can-defend/). What the eval's number must carry before anyone can trust it.
- [24.7 Naming the failure](https://agentfactory.panaversity.org/building-ai-workers/evaluating-ai-workers/naming-the-failure/). Six names for a failed answer, read from its trace.
- [24.8 Integration layer or model output](https://agentfactory.panaversity.org/building-ai-workers/evaluating-ai-workers/integration-layer-or-model-output/). Telling a fault in your code from a fault in what the model wrote.
- [24.9 Recovering by cause, not symptom](https://agentfactory.panaversity.org/building-ai-workers/evaluating-ai-workers/recovering-by-cause/). Fixing the cause, rerunning the whole set, and keeping the failure as a new case.
- [22.6 What ends a run, and is its answer good enough?](https://agentfactory.panaversity.org/building-ai-workers/agent-sdks/what-counts-as-done/). An acceptance check is a different thing from a limit.
- [23.16 Who checks the work when nobody is watching?](https://agentfactory.panaversity.org/building-ai-workers/hosted-agents/loops-check-feedback-and-stop/). A check by code, before a person.
- [31.6 From proposal to trusted lesson](https://agentfactory.panaversity.org/building-ai-workers/self-improving-ai-workers/from-proposal-to-trusted-lesson/). The golden set as the regression run every lesson must pass, which you build in step 19.
- [Chapter 31 reference: How do you know it works?](https://agentfactory.panaversity.org/building-ai-workers/self-improving-ai-workers/reference/#how-do-you-know-it-works). What to compare, how to keep it fair, and what to measure.

**Official docs:**

- [Define success criteria and build evaluations](https://platform.claude.com/docs/en/test-and-evaluate/develop-tests). Code-graded, model-graded and human-graded evals.
- [Demystifying evals for AI agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents). Anthropic's guide to evaluating agents.
- [Batch processing](https://platform.claude.com/docs/en/build-with-claude/batch-processing). Running a whole eval at lower cost.

## Why this step matters

Everything after this step changes the worker: new prompts, new context, new architecture, guardrails, cheaper models and, in steps 17 to 19, lessons it learns by itself. Each change needs a fixed set of cases to prove it helped and broke nothing. Without a golden set, a self-improving worker is just a worker that changes.

## Why this technology in an AI Worker: a golden set with a checked judge

- **What it is.** A fixed set of cases, each with the answer a person checked, scored by code where code can decide and by a model judge where it can't.
- **Why an AI Worker uses it.** A worker's quality is a rate across many cases, not one good demo, and it moves every time the worker changes.
- **What it solves.** Changes that feel better but are worse, and a judge that agrees with itself rather than with your client.
- **Alternatives.** Hand review of each run (doesn't scale), production metrics alone (too late), or an eval platform (fine, but keep your cases and grades in your repo).

## What you will learn

- Build a golden set from real-looking cases, with the right answer checked by a person
- Score what code can decide (match, mismatch, the reason code, the amount) with code
- Use a model judge for the rest, and check it against a person's grades before trusting it
- Name each failure by its cause, and count failures by name
- Run the eval in CI and fail the build when it falls below its target
- Make your own design call (the release target), defend it against Claude's challenge, and record who decided what

## What you will build

`step-08-golden-sets-and-judges/evals/`: a golden set of at least 40 invoice cases across both companies (every planted problem from step 1, plus new ones), each with its expected decision, reason code and notes, checked and signed off by you in `golden/README.md`. `npm run eval` runs the worker on each case on a fresh Neon branch, scores decisions and amounts by code, scores the clarity of the reason sent to the clerk with a judge whose agreement with your own grades on 20 cases is reported, and writes `eval-report.md`: accuracy per decision, failures by named cause, cost per case. A CI workflow runs it on each push and fails below your target.

## Key concepts

- **Golden set**: Cases with an answer a person checked, kept fixed so runs can be compared.
- **Code check**: A score that code decides, such as "the decision is mismatch and the reason is price".
- **Model judge**: A model that grades what code can't, trusted only as far as it agrees with people.
- **Judge agreement**: How often the judge's grade matches a person's on the same cases.
- **Failure mode**: A named cause of failure, such as "matched the wrong purchase order" or "missed a duplicate".

## Outline

1. Why "it looked right" isn't a measure
2. Choosing the cases
3. Checking the answers yourself
4. Scoring by code
5. A judge, checked against you
6. Naming every failure
7. The eval in CI

## Prerequisites

- [Step 7](../step-07-schedules-webhooks-and-loops/)

## Build it with Claude Code

> 🧭 **Work with the [Panaversity AI Method](../docs/panaversity-ai-method.md).** Read Stockroom's ask and the submission checklist first, paste the prompts below as your brief, then improve, check and commit with the [end-of-step prompt](../docs/panaversity-ai-method.md#a-prompt-for-the-end-of-each-step).

**1. Start a new thread for this step, then copy your step 7 code.**

```text
Copy my step-07 code into step-08-golden-sets-and-judges/, skipping README.md, NOTES.md, run.md, the screenshots, node_modules/, .wrangler/, dist/, traces/, .env and .dev.vars. Rename the Workers and hosted resources to step 8, create a Neon branch step-08 from step-07, and point everything at it. Run all tests.
```

**2. Plan the golden set.**

```text
Read the Anthropic evals docs and the Chapter 31 reference section "How do you know it works?". Plan a golden set of at least 40 AP cases across both companies: every planted problem from step 1, normal matches, and harder cases (a partial delivery, a credit on a supplier's own form, a currency rounding difference). For each case, plan what code can score and what needs a judge. Wait for my approval.
```

**3. Build the cases, then I check them.**

```text
Write the cases in evals/golden/ with seed data, the expected decision, reason code and amount, and a short note. Then list them for me one by one so I can confirm or correct each answer, and record my sign-off in evals/golden/README.md. Don't mark any case checked that I didn't confirm.
```

**4. Score by code and by a checked judge.**

```text
Write npm run eval: it seeds each case on a fresh Neon branch, runs the worker, and scores the decision, reason code and amount by code. For the clarity of the message to the clerk, add a model judge with a written rubric. Then show me 20 of the clerk messages, take my own grades, and report the judge's agreement with me. If agreement is below 80 percent, improve the rubric with me and check again.
```

**5. Your design call: the release target.** The rail: the eval runs in CI, and a release below target is refused. Yours: the targets. Paying a wrong invoice costs Stockroom far more than holding a right one for a person, so one accuracy number may not be enough. Set a target for each decision, and say which mistakes must never happen at all. Think it through yourself first: in the Decisions table of `NOTES.md`, write at least two ways to do it, the one you choose and why, and commit it in GitHub Desktop (`step-08: design call`) before you ask Claude, so your history shows you decided first ([how](../docs/design-calls.md)). Then let Claude challenge you.

```text
Read my design call on the release target in NOTES.md. Don't give me your answer. Tell me which sound options I missed, what each option costs and how it could fail for Stockroom, then ask me how many wrongly paid invoices a month my targets allow at Karachi Foods' volume, and the one question most likely to change my mind. When I have decided, record my final choice in the Decisions table, marked "Me", update ARCHITECTURE.md if it changes the shape I drew, and build that choice in the prompts that follow.
```

**6. Name the failures and report.**

```text
Give every failure a named cause from a short list we agree on, and write eval-report.md: accuracy per decision, failures by cause with one example each, judge agreement, cost per case and total. Use the Batch API where it lowers the cost. Then add a CI workflow that runs the eval on push with a test key from repository secrets, and fails below the targets from my design call, kept in evals/target.json.
```

## Testing targets

- `npm run eval`, locally and in CI
- Judge agreement with your own grades

## Submission checklist

Submit through your **fork**, following [SUBMITTING.md](../SUBMITTING.md). ⛔ Do not open a pull request to the bootcamp repo.

- [ ] Your fork is synced with the bootcamp repo
- [ ] All code for this step is in `step-08-golden-sets-and-judges/` and pushed to your fork
- [ ] No secrets are committed (CI reads its key from repository secrets)
- [ ] At least 40 golden cases, each confirmed by you, as `golden/README.md` records
- [ ] `eval-report.md` shows accuracy per decision, failures by named cause, judge agreement and cost per case
- [ ] The CI workflow runs the eval and fails below your target
- [ ] Tenant isolation: each case runs for one company only, and a case that asks about the other company's invoice is refused
- [ ] `run.md` and `trace.png` show one eval case end to end
- [ ] **[Decisions](../docs/design-calls.md):** the Decisions table in `NOTES.md` has this step's design call, marked Me, with the options you weighed and why, committed before the code that builds it, and every other choice that matters, with who decided it
- [ ] **[Reflection](../docs/take-charge-of-your-own-learning.md#after-each-step-reflect):** `NOTES.md` ends with three lines in your own words: what you learned, what was hard and how you got past it, and what you will learn next on your own
- [ ] Tagged `step-08-done` and pushed

## References

- [Define success criteria and build evaluations](https://platform.claude.com/docs/en/test-and-evaluate/develop-tests)
- [Chapter 24. Evaluating AI Workers: Golden Sets, Judges and Failure Modes](https://agentfactory.panaversity.org/building-ai-workers/evaluating-ai-workers/)

---

← [Step 07: Schedules, Webhooks and the Outer Loop](../step-07-schedules-webhooks-and-loops/) · [Roadmap](../README.md#roadmap) · [Step 09: Prompts and Structured Output](../step-09-prompts-and-structured-output/) →
