# Step 09: Prompts and Structured Output

The worker's triage is still prose that the outer loop has to pick apart. In this step you make its output something a program can trust: a typed triage, defined once as a schema, produced with structured outputs, and validated in code before anything acts on it. And you treat the worker's instructions as code: versioned files, reviewed in diffs, and changed only when the golden set says the change helped.

> 🏬 **Stockroom's ask:** Stockroom's systems, not people, will read the worker's results from now on: to settle invoices, bill customers and report. Every result must have the same shape every time, and every change to the worker's instructions must be proven before it ships.

## Learn first

- [25.1 A prompt is code: versioned, reviewed and tested](https://agentfactory.panaversity.org/building-ai-workers/prompts-and-structured-output/a-prompt-is-code/). One versioned file, reviewed in a diff, with the golden set run on every change.
- [25.2 System or user: where an instruction goes](https://agentfactory.panaversity.org/building-ai-workers/prompts-and-structured-output/system-or-user/). Where each instruction belongs when code writes every turn, and where the invoice goes.
- [25.3 Clear instructions and output constraints](https://agentfactory.panaversity.org/building-ai-workers/prompts-and-structured-output/clear-instructions-and-output-constraints/). What a clear instruction says, and why the check in code stays.
- [25.6 Revising from a failing regression case, and keeping it closed](https://agentfactory.panaversity.org/building-ai-workers/prompts-and-structured-output/revising-from-a-failing-case/). From one red case to one change, with the whole set run before the merge.
- [25.7 Structured outputs: a schema on the response](https://agentfactory.panaversity.org/building-ai-workers/prompts-and-structured-output/structured-outputs/). A schema the API holds, and how the model says a value isn't on the invoice.
- [25.8 Strict tool use or structured output](https://agentfactory.panaversity.org/building-ai-workers/prompts-and-structured-output/strict-tool-use-or-structured-output/). A strict tool for an action, a structured output for data.
- [25.9 Validate before downstream code uses it](https://agentfactory.panaversity.org/building-ai-workers/prompts-and-structured-output/validate-before-use/). The value checks code runs after the schema, and where an answer goes when a retry can't help.
- [25.10 Defensive parsing: refusals, truncation and free text](https://agentfactory.panaversity.org/building-ai-workers/prompts-and-structured-output/defensive-parsing/). Reading the stop reason first, and handling a refusal or a cut answer.
- [21.2 How do I describe a tool to the model?](https://agentfactory.panaversity.org/building-ai-workers/agent-loop-by-hand/a-tool-is-a-name-a-description-and-a-schema/). What strict schemas guarantee, and what they never can.
- [21.13 How do I keep the loop working next month?](https://agentfactory.panaversity.org/building-ai-workers/agent-loop-by-hand/versions-models-and-keys/). Pinning the prompt along with the model.
- [22.6 What ends a run, and is its answer good enough?](https://agentfactory.panaversity.org/building-ai-workers/agent-sdks/what-counts-as-done/). Checking the answer before it is handed over.
- [31.3 Memory in four layers](https://agentfactory.panaversity.org/building-ai-workers/self-improving-ai-workers/memory-in-four-layers/). Why the instructions every run loads must stay short.

**Official docs:**

- [Structured outputs](https://platform.claude.com/docs/en/build-with-claude/structured-outputs). Output that matches a JSON Schema.
- [Prompt engineering overview](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview). How to write and test instructions.
- [Reduce hallucinations](https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/reduce-hallucinations). Asking for evidence and allowing "I don't know".

## Why this step matters

A schema guarantees shape, not truth. A worker that returns a well-formed "match" for an invoice it never checked is more dangerous than one that returns messy prose, because the program downstream believes it. So the schema carries evidence (which purchase order and receipt lines it compared), and code checks that evidence against the data before anything acts.

## Why this technology in an AI Worker: structured outputs, validated in code

- **What it is.** A model response constrained to a JSON Schema, then parsed and checked by your own code with the same schema.
- **Why an AI Worker uses it.** Other programs act on the worker's result, so its shape must be fixed and its claims checkable.
- **What it solves.** Parsing prose, missing fields, and results that look right but cite nothing.
- **Alternatives.** A "submit result" tool with a strict schema (equivalent, and useful in a hosted session), or prose checked by a second model (slow and unreliable).

## What you will learn

- Define the triage result once, as a Zod schema, and derive the JSON Schema from it
- Produce it with structured outputs, and validate it again in code
- Require evidence in every result, and check that evidence against the data
- Keep instructions in versioned files, with a changelog
- Accept a prompt change only when the golden set improves and nothing regresses
- Make your own design call (the reason codes), defend it against Claude's challenge, and record who decided what

## What you will build

A `TriageResult` schema in `step-09-prompts-and-structured-output/shared/`: per invoice, the decision, a reason code from a fixed list, the purchase order and receipt lines compared, the amounts, and a message to the clerk; plus "needs a person" with the question to ask. The hosted worker returns it through a strict `submit_triage` tool, the outer loop validates it with the same schema and checks every cited line against the connector, and the runs table stores it as JSON. The worker's instructions move to `agent/prompts/instructions.md`, with `prompts/CHANGELOG.md`, and an `npm run eval:compare` script runs the golden set on two prompt versions and shows the difference.

## Key concepts

- **Structured output**: A response constrained to a schema.
- **Validate again in code**: Parsing the result with your own schema, because the program, not the model, is responsible for what it accepts.
- **Evidence field**: The data the worker says it compared, which code can check.
- **Prompt as code**: Instructions kept in versioned files, reviewed in diffs and tested by the eval.
- **Eval comparison**: Two versions run on the same golden set, compared case by case.

## Outline

1. Output a program can trust
2. One schema, in one place
3. Structured outputs and a submit tool
4. Evidence, checked
5. Instructions as code
6. Comparing two prompt versions
7. Shipping only what the eval supports

## Prerequisites

- [Step 8](../step-08-golden-sets-and-judges/)

## Build it with Claude Code

> 🧭 **Work with the [Panaversity AI Method](../docs/panaversity-ai-method.md).** Read Stockroom's ask and the submission checklist first, paste the prompts below as your brief, then improve, check and commit with the [end-of-step prompt](../docs/panaversity-ai-method.md#a-prompt-for-the-end-of-each-step).

**1. Start a new thread for this step, then copy your step 8 code.**

```text
Copy my step-08 code into step-09-prompts-and-structured-output/, skipping README.md, NOTES.md, run.md, eval-report.md, the screenshots, node_modules/, .wrangler/, dist/, traces/, .env and .dev.vars. Rename the Workers and hosted resources to step 9, create a Neon branch step-09 from step-08, and point everything at it. Run all tests and the eval, and keep the eval report as my baseline.
```

**2. Your design call: the reason codes.** The rail: the output is checked by a schema in code, never trusted because the model was asked nicely. Yours: the fixed list of reason codes, and exactly when the worker must say it needs a person instead of picking one. Too few codes hide the problem; too many, and neither the worker nor the clerk can tell them apart. Think it through yourself first: in the Decisions table of `NOTES.md`, write at least two ways to do it, the one you choose and why, and commit it in GitHub Desktop (`step-09: design call`) before you ask Claude, so your history shows you decided first ([how](../docs/design-calls.md)). Then let Claude challenge you.

```text
Read my design call on the reason codes in NOTES.md. Don't give me your answer. Tell me which sound options I missed, what each option costs and how it could fail for Stockroom, then ask me which two of my reason codes a clerk would most easily confuse, and the one question most likely to change my mind. When I have decided, record my final choice in the Decisions table, marked "Me", update ARCHITECTURE.md if it changes the shape I drew, and build that choice in the prompts that follow.
```

**3. Plan the result.**

```text
Read the structured outputs docs. Plan a TriageResult schema in Zod for one company's triage: per invoice the decision, a reason code from the fixed list in my design call, the purchase order and receipt lines it compared, the amounts, and a message to the clerk, plus a needs_person case with the question to ask. Explain what the schema guarantees and what only my own checks can. Wait for my approval.
```

**4. Produce and validate it.**

```text
Add the schema in shared/, derive the JSON Schema from it, and give the hosted worker a strict submit_triage tool that takes it. In the outer loop, parse the result with the same Zod schema, then check every cited purchase order and receipt line against the connector, and send specific feedback for any that don't match. Store accepted results in the runs table as JSON.
```

**5. Instructions as code.**

```text
Move the worker's instructions into agent/prompts/instructions.md, keep it under 40 lines, and start prompts/CHANGELOG.md. Make the apply script refuse instructions that differ from the committed file. Then add npm run eval:compare, which runs the golden set on two prompt versions and reports, case by case, what got better and what got worse.
```

**6. Improve one thing, with proof.**

```text
Look at the failures in my baseline eval report and propose one change to the instructions. Run eval:compare on it. If nothing regresses and the target failures improve, keep it and record it in the changelog with the numbers; otherwise, discard it and say why. Then write eval-report.md and run.md for the new version.
```

## Testing targets

- Schema validation and evidence checks, with tests for a malformed result and a false citation
- `npm run eval:compare` on two prompt versions

## Submission checklist

Submit through your **fork**, following [SUBMITTING.md](../SUBMITTING.md). ⛔ Do not open a pull request to the bootcamp repo.

- [ ] Your fork is synced with the bootcamp repo
- [ ] All code for this step is in `step-09-prompts-and-structured-output/` and pushed to your fork
- [ ] No secrets are committed
- [ ] One `TriageResult` schema, used by the tool and by the outer loop's validation
- [ ] Every cited line is checked against the connector, and a test proves a false citation is refused
- [ ] Instructions live in a versioned file with a changelog, and one change is backed by `eval:compare` numbers
- [ ] Tenant isolation: a result citing a line from another company's purchase order is refused, and the cross-tenant suite passes
- [ ] `eval-report.md`, `run.md` and `trace.png` are committed
- [ ] **[Decisions](../docs/design-calls.md):** the Decisions table in `NOTES.md` has this step's design call, marked Me, with the options you weighed and why, committed before the code that builds it, and every other choice that matters, with who decided it
- [ ] **[Reflection](../docs/take-charge-of-your-own-learning.md#after-each-step-reflect):** `NOTES.md` ends with three lines in your own words: what you learned, what was hard and how you got past it, and what you will learn next on your own
- [ ] Tagged `step-09-done` and pushed

## References

- [Structured outputs](https://platform.claude.com/docs/en/build-with-claude/structured-outputs)
- [Chapter 25. Prompts and Structured Output for Applications](https://agentfactory.panaversity.org/building-ai-workers/prompts-and-structured-output/)

---

← [Step 08: Golden Sets, Judges and Failure Modes](../step-08-golden-sets-and-judges/) · [Roadmap](../README.md#roadmap) · [Step 10: Context Engineering for Long Runs](../step-10-context-engineering/) →
