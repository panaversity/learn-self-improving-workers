# Step 19: The Promotion Protocol

A candidate is plausible, not proven. In this step you build the gate between "the dream noticed something" and "every run now relies on it": the promotion protocol. Each candidate passes seven stages: an observation, a candidate, evidence counted by your rules, validation against company policy, a regression run on its own Neon branch, approval at the tier its risk sets, and publication as a new read-only version, watched afterwards and rolled back in one step if a later run shows a new failure.

> 🏬 **Stockroom's ask:** Stockroom is responsible for every invoice the worker closes, so it can't let a lesson in on the dream's word. Every lesson must be shown to fix what it claims, break nothing, and be approved by the right person, and a bad one must come out the same day.

## Learn first

- [31.6 From proposal to trusted lesson](https://agentfactory.panaversity.org/building-ai-workers/self-improving-ai-workers/from-proposal-to-trusted-lesson/). The seven stages, the rules for edits and rollbacks, and how to tell whether a regression run is enough.
- [31.7 Who approves: tiers by risk](https://agentfactory.panaversity.org/building-ai-workers/self-improving-ai-workers/who-approves-tiers-by-risk/). Three tiers, five factors and two fixed rules.
- [31.8 Memory never overrides policy](https://agentfactory.panaversity.org/building-ai-workers/self-improving-ai-workers/memory-never-overrides-policy/). Validation against policy, and where a policy-shaped lesson really belongs.
- [Lab 31, Sitting 2](https://agentfactory.panaversity.org/building-ai-workers/self-improving-ai-workers/lab/#sitting-2-learning-with-a-gate), Tasks 5 to 8. Evidence, policy, regression, tier, approval, publish and roll back.

**Official docs:**

- [Neon branching](https://neon.com/docs/introduction/branching). A short-lived branch for each regression run.
- [Memory stores](https://platform.claude.com/docs/en/managed-agents/memory). Publishing a new version for sessions to mount.

## Why this step matters

This is the step that makes the bootcamp's title honest. A worker that rewrites its own memory without a gate isn't improving, it is drifting. The promotion protocol is what lets you tell a client "it learns from its mistakes" and also "nothing it learned was untested or unapproved".

## Why this technology in an AI Worker: regression runs on Neon branches

- **What it is.** A copy-on-write branch of the database, made in seconds, where the golden set runs against the candidate memory with mocked outside services and test credentials.
- **Why an AI Worker uses it.** A lesson must be tested on real-shaped data without touching production or any customer.
- **What it solves.** Lessons that fix one case and break three others, tested where a mistake can't move money.
- **Alternatives.** A separate test database seeded by script (slower to keep in step), or testing on production data with writes switched off (risky).

## What you will learn

- Count evidence by the rules written in step 18, never by the dream's own count
- Validate a candidate against the company's policy, and route a policy-shaped lesson to the policy owner instead of memory
- Run the golden set with the candidate on a fresh Neon branch, and require its target cases to pass and every passing case to stay passing
- Decide the tier from five factors, the most restrictive one winning, and keep the two fixed rules
- Publish a new read-only version, monitor it, and roll back in one step
- Make your own design call (the tier table), defend it against Claude's challenge, and record who decided what

## What you will build

A `promote` pipeline in the portal Worker that takes each candidate through the stages and records each result in a `promotions` table (org_id, candidate, stage, result, evidence, time) under forced row-level security. Validation reads `ap_policies` and refuses any candidate that contradicts policy or widens what the worker may do. The regression stage creates a Neon branch per candidate, runs the golden set with the candidate memory mounted, and deletes the branch afterwards. Low-tier candidates that pass are published automatically and a share you choose is sampled for a person; medium and high go to an approvals page for the company's AP manager (or Stockroom's owner for the shared layer). Publishing writes the next version; a monitor compares the next week's runs with the last; `rollback` restores the previous version in one step and starts a new dream.

## Key concepts

- **Promotion protocol**: The seven stages a candidate passes before any run relies on it.
- **Validation**: Checking a candidate against an authoritative source, such as company policy, not the worker's word.
- **Regression run**: The golden set run with the candidate, which must fix its targets and break nothing.
- **Tier**: Low, medium or high, decided by scope, source, impact, reversibility and evidence, the most restrictive winning.
- **Two fixed rules**: No lesson may give the worker a new permission, and the worker may never approve its own lesson.
- **Rollback**: Restoring the previous published version, in one step.

## Outline

1. A proposal is not a lesson
2. Evidence, counted by your rules
3. Validation against policy
4. A regression run on its own branch
5. Who approves
6. Publish, monitor, roll back
7. One lesson, end to end

## Prerequisites

- [Step 18](../step-18-dreaming/)

## Build it with Claude Code

> 🧭 **Work with the [Panaversity AI Method](../docs/panaversity-ai-method.md).** Read Stockroom's ask and the submission checklist first, paste the prompts below as your brief, then improve, check and commit with the [end-of-step prompt](../docs/panaversity-ai-method.md#a-prompt-for-the-end-of-each-step).

**1. Start a new thread for this step, then copy your step 18 code.**

```text
Copy my step-18 code into step-19-promotion-protocol/, skipping README.md, NOTES.md, run.md, eval-report.md, the screenshots, node_modules/, .wrangler/, dist/, traces/, .env and .dev.vars. Keep docs/promotion-rules.md unchanged. Rename the Workers, the R2 bucket and the hosted resources to step 19, create a Neon branch step-19 from step-18, and point everything at it. Run all tests and the eval.
```

**2. Plan the pipeline.**

```text
Read book lessons 31.6 to 31.8. Plan a promote pipeline with the seven stages for Stockroom's AP worker: how each stage decides pass or fail, what it records in a promotions table, and what happens on fail. Include how a candidate that is really a company rule goes to the AP manager as a proposed policy change instead of into memory, Leave the tier table to me: it is my design call. Wait for my approval.
```

**3. Your design call: the tier table.** The rails: the book's two fixed rules always hold, and the worker can never approve. Yours: using the five factors of book lesson 31.7, which of Stockroom's kinds of candidate are low, medium and high tier, and how often a person samples the low tier. Think it through yourself first: in the Decisions table of `NOTES.md`, write at least two ways to do it, the one you choose and why, and commit it in GitHub Desktop (`step-19: design call`) before you ask Claude, so your history shows you decided first ([how](../docs/design-calls.md)). Then let Claude challenge you.

```text
Read my design call on the tier table in NOTES.md. Don't give me your answer. Tell me which sound options I missed, what each option costs and how it could fail for Stockroom, then ask me which kind of candidate in my low tier could still move money wrongly, and the one question most likely to change my mind. When I have decided, record my final choice in the Decisions table, marked "Me", update ARCHITECTURE.md if it changes the shape I drew, and build that choice in the prompts that follow.
```

**4. Evidence and validation.**

```text
Build the evidence and validation stages. Evidence re-counts independent sessions from the session records using docs/promotion-rules.md, never the dream's count. Validation checks the candidate against ap_policies and refuses any candidate that contradicts policy, comes only from outside text, or would widen what the worker may do, recording the reason.
```

**5. The regression run.**

```text
Build the regression stage: create a Neon branch for the candidate, mount the candidate memory, run the golden set and injection set with mocked outside services and test credentials, and require that the candidate's target cases now pass and every case that passed before still passes. Record the results, delete the branch, and refuse on any regression.
```

**6. Tiers, approval and publishing.**

```text
Build the tier and approval stages: low tier publishes automatically and is sampled for a person at the rate from my design call; medium and high go to a page for the company's AP manager, or for Stockroom's owner for the shared layer, and are approved as a row by that signed-in person. The worker can never approve. Publishing writes the next version and updates the versions table. Add a monitor that compares the next week's runs with the last, and a rollback command that restores the previous version in one step and schedules a dream.
```

**7. One lesson, end to end.**

```text
Take the Lahore Traders supplier-credit candidate through every stage: show me the evidence, the validation, the regression results and the tier, let me approve it as the AP manager, and publish it. Then run a week, plant a case the lesson gets wrong, let the monitor catch it, roll back, and show the next dream's candidate. Write eval-report.md with the golden set before and after the lesson, and run.md for the promotion.
```

## Testing targets

- Every stage's pass and fail cases, with tests
- One lesson promoted, monitored and rolled back
- The golden set before and after

## Submission checklist

Submit through your **fork**, following [SUBMITTING.md](../SUBMITTING.md). ⛔ Do not open a pull request to the bootcamp repo.

- [ ] Your fork is synced with the bootcamp repo
- [ ] All code for this step is in `step-19-promotion-protocol/` and pushed to your fork
- [ ] No secrets are committed
- [ ] Every candidate's path through the seven stages is recorded in the promotions table
- [ ] Regression runs use their own Neon branch, and a regression refuses the candidate
- [ ] A medium or high lesson is never published without an approvals row made by a signed-in person, and no lesson widens the worker's permissions
- [ ] Rollback restores the previous version in one step
- [ ] Tenant isolation: a lesson learned from one company can't reach another company's memory, and only Stockroom's owner can publish to the shared layer
- [ ] `eval-report.md` shows the golden set before and after one published lesson, and `run.md` and `trace.png` show its promotion
- [ ] **[Decisions](../docs/design-calls.md):** the Decisions table in `NOTES.md` has this step's design call, marked Me, with the options you weighed and why, committed before the code that builds it, and every other choice that matters, with who decided it
- [ ] **[Reflection](../docs/take-charge-of-your-own-learning.md#after-each-step-reflect):** `NOTES.md` ends with three lines in your own words: what you learned, what was hard and how you got past it, and what you will learn next on your own
- [ ] Tagged `step-19-done` and pushed

## References

- [31.6 From proposal to trusted lesson](https://agentfactory.panaversity.org/building-ai-workers/self-improving-ai-workers/from-proposal-to-trusted-lesson/)
- [Lab 31](https://agentfactory.panaversity.org/building-ai-workers/self-improving-ai-workers/lab/)

---

← [Step 18: Dreaming](../step-18-dreaming/) · [Roadmap](../README.md#roadmap) · [Step 20: The Always-On Worker](../step-20-always-on-worker/) →
