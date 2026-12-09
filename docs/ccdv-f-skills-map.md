# CCDV-F Skills Map: Where This Bootcamp Practises Each Exam Objective

This map lines up the bootcamp's 25 building steps with the 24 objectives of Anthropic's **Claude Certified Developer – Foundations (CCDV-F) exam guide, version 1.1** (effective December 7, 2026). Panaversity's PCDV-F mirrors the same objectives. The objective numbers, names and domain weights come from the guide. The scope lines are our short summaries, so read the [official exam guide](https://anthropic-partners.skilljar.com/path/claude-certified-developer-foundations) for the exact wording.

**Read this with Part I's map.** [Part I](https://github.com/panaversity/learn-mcp/blob/main/docs/ccdv-f-skills-map.md) practises the MCP, security and grounding objectives in depth. This bootcamp practises the agent, API, evaluation, model and context objectives that Part I leaves open. Together they cover the guide well, but finishing both doesn't by itself mean you are ready: check yourself against the official guide, and study the book's Part III.

**Coverage** means:

- **Practised**: you build it, and a submission checklist item checks it.
- **Partly**: you use it, but not every element the guide names.
- **Part I**: practised in Part I rather than here.

## Domain 1: Agents and Workflows (17%)

| Objective | Scope, in short | Coverage | Steps | Evidence in your fork |
| --- | --- | --- | --- | --- |
| 1.1 Architecture and Runtime Selection | Choosing a workflow or an agent, and where it runs | Practised | 1, 4, 5, 11, 25 | The step 11 table of rule, Workflow, agent and subagent, with measured cost; the capstone's architecture |
| 1.2 Agent SDK Construction and Hooks | Building agents and hooks with the Claude Agent SDK | Practised | 4 | The worker on the Agent SDK, its permission callback, its approval that resumes, and your map |
| 1.3 Agent Pattern Diagnosis | Finding the missing pattern in a misbehaving agent | Practised | 2, 7, 10, 11 | Stop reasons, the outer loop, the long-run comparison and the architecture comparison, each with its trace |

## Domain 2: Applications and Integration (20%)

| Objective | Scope, in short | Coverage | Steps | Evidence in your fork |
| --- | --- | --- | --- | --- |
| 2.1 Messages API Mechanics | Messages, tool use, streaming, caching, structured output, stop reasons, batch | Practised | 1, 2, 8, 9, 14, 15 | The loop by hand, prompt caching measured, the Batch API in the eval, structured outputs, PDF input |
| 2.2 Application Boundary and Surface Behavior | How each surface treats instructions, and what crosses the boundary | Partly | 3, 5, 6 | The MCP connector, the hosted session's sandbox and vaults, the portal's page rules | 
| 2.3 Configuration and SDLC Integration | CLAUDE.md, settings, pinning, CI, environments | Practised | 2, 5, 8, 14, 16 | Pinned model and prices, resources as code with a lock file, the eval in CI, canary releases |
| 2.4 Integration Resilience | Finding defects in failing integration code, retries and fallbacks | Practised | 2, 7, 16 | Failures sorted by cause, deduplicated webhooks, the fault drill and its runbook |

## Domain 3: Claude Code (8%)

| Objective | Scope, in short | Coverage | Steps | Evidence in your fork |
| --- | --- | --- | --- | --- |
| 3.1 Claude Code Operation | Surfaces, sessions, CLAUDE.md, settings, permission modes | Practised | 0, every step | Every step built in a Claude project thread with least access, plus practice questions on Code tab sessions, permission modes, worktrees and project threads |
| 3.2 Claude Code Customization and Extension | Choosing and authoring a skill, plugin, hook, subagent or command | Practised | 4, 11, 13 | Agent SDK hooks and a subagent, Claude Code deny rules and a `PreToolUse` hook guarding your own fork (step 13), plus practice questions on permission rules, settings files, hooks, subagents, `@` imports, MCP scopes, skills and project memory; packaging a plugin is Part I and the book's Chapter 16 |

## Domain 4: Eval, Testing, and Debugging (10%)

| Objective | Scope, in short | Coverage | Steps | Evidence in your fork |
| --- | --- | --- | --- | --- |
| 4.1 Evaluation Design | Golden sets, regression tests, judges, metrics | Practised | 8, 19, 21, 24 | A golden set you confirmed, a judge checked against your grades and against the review desk, regression runs on Neon branches, a customer golden set |
| 4.2 Failure-Mode Diagnosis | Reading a trace to find the cause, integration or model | Practised | 2, 5, 8, 22 | Traces with request ids, sessions read from their events, failures named by cause, a game day handled from the trace |

## Domain 5: Model Selection and Optimization (12%)

| Objective | Scope, in short | Coverage | Steps | Evidence in your fork |
| --- | --- | --- | --- | --- |
| 5.1 Generation Mechanics and Model Options | Tokens, context, sampling, thinking and effort | Practised | 2, 10, 14 | Tokens and cost per call, context growth measured, and the triage step measured at two effort levels (or thinking on and off) in step 14 |
| 5.2 Model Tier Selection and Release Planning | Choosing a model tier, and regression evals across releases | Practised | 14, 16 | The model table, the eval gate, the canary and the rollback |
| 5.3 Cost Diagnosis and Optimization | Finding the cost driver: caching, batching, token budgets | Practised | 2, 11, 14, 20 | Cost per invoice by part, caching and batching measured, budgets per company, the cost of learning |

## Domain 6: Prompt and Context Engineering (15%)

| Objective | Scope, in short | Coverage | Steps | Evidence in your fork |
| --- | --- | --- | --- | --- |
| 6.1 Context Management for Long-Running Sessions | Compaction, pruning, subagents, fresh sessions | Practised | 10, 11 | Three strategies compared on a long golden set, a restart from a progress file |
| 6.2 Prompt Revision | Revising a prompt to close a gap an eval found | Practised | 9, 19 | A prompt change backed by `eval:compare`, and lessons that pass a regression run |
| 6.3 Structured Output and Defensive Parsing | Strict schemas, validation, defensive parsing | Practised | 9, 15 | One schema, validated in code, with evidence checked; extracted invoices with field confidence |
| 6.4 Grounding and Source Citation | Answers grounded in documents, cited, or "not found" | Partly, and Part I | 9, 15 | Cited purchase order and receipt lines, checked; Part I step 8 practises search that cites or abstains |

## Domain 7: Security and Safety (8%)

| Objective | Scope, in short | Coverage | Steps | Evidence in your fork |
| --- | --- | --- | --- | --- |
| 7.1 Prompt Injection and Jailbreak Defense | Layered mitigations for agents that read untrusted content | Practised | 13, 17, 18 | The injection set from supplier text, a red-team round, memory that injected text can't write, dreams that mark outside sources |
| 7.2 Deterministic Guardrails and Least Privilege | Enforcement the model can't talk its way around | Practised | 4, 5, 6, 12, 19 | Permission callbacks and policies, the action layer, approvals as rows, the two fixed rules for lessons |
| 7.3 API Key and Credential Handling | Keys server-side, environment separation, rotation | Practised | 0, 6, 8 | A bootcamp workspace with a spending limit, vaults per person, keys with end dates, CI secrets |

## Domain 8: Tools and MCP (10%)

| Objective | Scope, in short | Coverage | Steps | Evidence in your fork |
| --- | --- | --- | --- | --- |
| 8.1 Tool Design and Response Shaping | Schema, description, small results, errors, approvals | Practised | 1, 3, 10, 12 | Strict tool definitions, paged summaries with detail on demand, governed custom tools |
| 8.2 MCP Server Development and Integration | Building, deploying and connecting an MCP server, with auth | Partly, and Part I | 3 | Your Part I server, extended and connected to the worker with a service identity |
| 8.3 Capability Mechanism Selection | Built-in tool, custom tool, skill or MCP server, and why | Practised | 4, 5, 12, 25 | Built-in tools turned off, read-only MCP tools against governed custom tools, the capstone's choices |

## Preparing for the exam itself

Every step from 1 to 25 ends with 10 to 14 practice questions in the CCDV-F 1.1 style, each answer naming its domain, objective and a book lesson. Then three exam steps prepare you directly:

- [Step 26: Know the Exam](../step-26-know-the-exam/) maps the guide's 24 objectives to the evidence in your Part I and Part II forks (this map and Part I's are where you start), gathers your practice-question scores by domain, and takes a timed baseline on the book's [PCDV-F Connector sample exam](https://agentfactory.panaversity.org/appendices/exams/developer-foundations/connector-sample-exam/), unless you met its readiness gate in Part I's [step 24](https://github.com/panaversity/learn-mcp/tree/main/step-24-timed-practice). If you did Part I's exam steps 22 to 24, it starts from Part I's blueprint and fills in the rows Part I left for Part II.
- [Step 27: Revise Your Weak Domains](../step-27-revise-weak-domains/) revises objective by objective, with a drill against the real API or tool for each.
- [Step 28: Timed Practice and Booking](../step-28-timed-practice/) ends with two full-length practice exams, Mock A and Mock B, 70 questions each in the guide's domain weights, and a readiness gate before you book.

The questions and mocks were written for this bootcamp by Claude and checked against the book; an exam expert has not yet reviewed them. Read the [official exam guide](https://cc.sj-cdn.net/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1794946771/Claude_Certified_Developer_-_Foundations_Exam_Guide_Updated_Dec_7.pdf) itself for the exact objectives.

## Beyond the exam

Chapter 31, self-improving AI Workers, isn't in CCDV-F. Panaversity's own PCDV-F questions cover it. Steps 17 to 20 practise it, and steps 21 to 25 practise running and selling the work, which no exam tests and every client asks about.
