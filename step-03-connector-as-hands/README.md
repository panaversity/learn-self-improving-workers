# Step 03: The Connector as the Worker's Hands

So far the worker reads local JSON files. A real worker reads the client's systems, and you already built the way in: your Part I MCP server. In this step you copy your own Part I server into this repo, add read-only accounts payable tools over Neon (suppliers, purchase orders, goods receipts and supplier invoices), and give the worker that server as its hands through the Claude API's MCP connector. The worker signs in as a service, for one company per run, and can only look.

> 🏬 **Stockroom's ask:** Stockroom's customers already connect its MCP server to Claude and ChatGPT. The AP worker must read the same records, through the same server, under the same row-level security, so there is one source of truth and one set of rules.

## Learn first

- [21.2 How do I describe a tool to the model?](https://agentfactory.panaversity.org/building-ai-workers/agent-loop-by-hand/a-tool-is-a-name-a-description-and-a-schema/). Strict tool use, and what it can never guarantee.
- [21.14 How today's tools realize it](https://agentfactory.panaversity.org/building-ai-workers/agent-loop-by-hand/how-todays-tools-realize-it/). How the Messages API reaches a remote MCP server.
- [22.4 Which tools can the worker see, and where does each call run?](https://agentfactory.panaversity.org/building-ai-workers/agent-sdks/tools-and-where-each-call-runs/). The four kinds of tool, and why a worker gets only the tools its job needs.
- [23.6 Which parts of my plugin can a hosted worker use?](https://agentfactory.panaversity.org/building-ai-workers/hosted-agents/what-travels/). Why the connector travels with the worker from here to the hosted runtime.

**Official docs:**

- [MCP connector](https://platform.claude.com/docs/en/agents-and-tools/mcp-connector). Giving a Messages API request a remote MCP server, with a token.
- [Strict tool use](https://platform.claude.com/docs/en/agents-and-tools/tool-use/strict-tool-use). Inputs that always match the schema.
- [Writing effective tools for agents](https://www.anthropic.com/engineering/writing-tools-for-agents). Designing tools a model uses well.
- [Neon branching](https://neon.com/docs/introduction/branching). One branch per step from here.

## Why this step matters

A worker that reads a copy of the data drifts from the truth, and a worker that reads the database directly skips every rule your server enforces. Reading through your MCP server keeps the worker inside the same tenant isolation, the same validation and the same audit as every person using it.

## Why this technology in an AI Worker: a remote MCP server as the worker's connector

- **What it is.** Your Part I server, reached by the model through the Claude API's MCP connector, with a token for one company.
- **Why an AI Worker uses it.** It gives the worker governed, typed, tenant-scoped lookups without a second copy of the business logic.
- **What it solves.** One set of tools for people in chat apps and for the worker, under the same row-level security.
- **Alternatives.** Local tools in your loop (steps 1 and 2), direct database access (no tenant rules), or a separate API for the worker (two sets of rules to keep in step).

## What you will learn

- Copy your Part I server into this step and give it read-only AP tools on Neon
- Give the worker the server through the MCP connector, with a service token scoped to one company
- Keep the worker's tool list to what its job needs
- Explain where each tool call now runs, and what that changes about your trace
- Make your own design call (how the tables record credits, short shipments and duplicates), defend it against Claude's challenge, and record who decided what

## What you will build

Two folders and your architecture in `step-03-connector-as-hands/`:

- `connector/`: a copy of your Part I server (from your highest `step-NN-done` tag, at least step 7), renamed `lsiw-step-03-connector`, with new tables in a Neon project for this bootcamp (`suppliers`, `purchase_orders`, `purchase_order_lines`, `goods_receipts`, `supplier_invoices`, `supplier_invoice_lines`), each with `org_id` and forced row-level security, seeded from step 1's data, and four read-only tools: `list_open_invoices`, `get_invoice`, `get_purchase_order` and `get_goods_receipt`.
- `ARCHITECTURE.md`: your own diagram and boundary rules for the worker, written before Claude builds, and kept up to date in every later step.
- `worker/`: the step 2 worker, now calling those tools through the MCP connector instead of local functions, with a service credential that names one company per run.

## Key concepts

- **MCP connector**: A Messages API feature that lets the model call tools on a remote MCP server directly.
- **Service identity**: A sign-in for the worker itself, not a person, scoped to one company and to read-only tools.
- **Least tools**: The worker sees only the tools its job needs, so it can't call the rest.
- **Server-side tool call**: A call the platform makes to your server for you, which your loop sees as a result, not as a call it made.

## Outline

1. Why the worker uses your server
2. Copying your Part I server
3. AP tables under row-level security
4. Four read-only tools
5. A service identity for the worker
6. The MCP connector in your loop
7. What the trace shows now

## Prerequisites

- [Step 2](../step-02-stops-failures-and-traces/)
- Your Part I fork, with `step-07-done` or later

## Build it with Claude Code

> 🧭 **Work with the [Panaversity AI Method](../docs/panaversity-ai-method.md).** Read Stockroom's ask and the submission checklist first, paste the prompts below as your brief, then improve, check and commit with the [end-of-step prompt](../docs/panaversity-ai-method.md#a-prompt-for-the-end-of-each-step).

**1. Start a new thread for this step, then copy your step 2 worker and your Part I server.**

```text
Copy my step-02 worker into step-03-connector-as-hands/worker/, skipping README.md, NOTES.md, run.md, node_modules/, dist/, traces/ and .env. Then copy my Part I server from my learn-mcp clone at <path to my learn-mcp folder>, step folder <my highest finished step>, into step-03-connector-as-hands/connector/, copying only source and config files and skipping README.md, NOTES.md, node_modules/, .wrangler/, dist/ and .dev.vars. Rename the Worker to lsiw-step-03-connector. Run npm install in both and confirm both build and the connector's tests pass.
```

**2. Be the architect: draw the shape first.** Before Claude builds anything, write `step-03-connector-as-hands/ARCHITECTURE.md` yourself: a diagram (boxes and arrows in Mermaid or ASCII is fine) of the worker, the MCP connector, Neon and the model API; which part may call which; where a run's company comes from; and three to five boundary rules in plain words, such as "only the connector touches the database" or "no tool takes a company id". It will grow with every step, so keep it short. Then let Claude check it, not rewrite it.

```text
Read my ARCHITECTURE.md and the rails in AGENTS.md. Don't rewrite it. Tell me where my diagram or rules are vague, where one breaks a rail, which boundary I've missed, and where my step 2 code already crosses a line I drew. Ask me one question at a time; I decide every change. From now on, build to ARCHITECTURE.md, and if a change would cross one of its rules, stop and tell me instead of changing the rule.
```

**3. Plan the AP tables and tools.**

```text
Plan AP tables for the connector in a new Neon project for this bootcamp, branch step-03: suppliers, purchase orders and lines, goods receipts, and supplier invoices and lines, each with org_id in its keys and forced row-level security, set per transaction through my existing tenant helper, as in Part I. Then plan four read-only tools (list_open_invoices, get_invoice, get_purchase_order, get_goods_receipt), paginated, with tight schemas, readOnlyHint set, and no company or user id in any input. Wait for my approval.
```

**4. Your design call: how the tables record credits, short shipments and duplicates.** The rails: every row has org_id in its keys and forced row-level security, set per transaction through your tenant helper. Yours: the shape of the AP tables. A supplier credit could be a negative invoice, a row in its own table or an adjustment line; a short shipment could live on the receipt or on the purchase order line; a duplicate invoice could be blocked by a unique key or left for the worker to catch. Each choice makes some of the worker's questions easy and others hard. Think it through yourself first: in the Decisions table of `NOTES.md`, write at least two ways to do it, the one you choose and why, and commit it in GitHub Desktop (`step-03: design call`) before you ask Claude, so your history shows you decided first ([how](../docs/design-calls.md)). Then let Claude challenge you.

```text
Read my design call on how the tables record credits, short shipments and duplicates in NOTES.md. Don't give me your answer. Tell me which sound options I missed, what each option costs and how it could fail for Stockroom, then ask me how my tables answer "what do we owe this supplier after credits?" in one query, and the one question most likely to change my mind. When I have decided, record my final choice in the Decisions table, marked "Me", update ARCHITECTURE.md if it changes the shape I drew, and build that choice in the prompts that follow.
```

**5. Build and seed them.**

```text
Write the migration and the tools, then a seed script that loads step 1's data for Karachi Foods and Lahore Traders into the step-03 branch. Add cross-tenant tests that prove a Karachi Foods token can't read any Lahore Traders invoice, through any tool. Run them, then deploy the connector when I say so.
```

**6. Give the worker a service identity.**

```text
Explain how my Part I auth can issue a token for a service identity, the AP worker, that belongs to one company and may call only the four read-only tools. Then add that, without weakening anything a person's sign-in does. The worker must pick its company from the command line, get a token for that company only, and never pass a company id to a tool.
```

**7. Use the MCP connector.**

```text
Change the worker to reach the connector through the Claude Messages API's MCP connector, with only the four tools allowed. Keep the step 2 budget, retries and trace, and add a span for each server-side tool call from the response. Run the triage for both companies, compare it with step 2's, and write run.md for the Karachi Foods run.
```

## Testing targets

- The connector's own tests, including the cross-tenant suite
- One real run per company through the MCP connector

## Submission checklist

Submit through your **fork**, following [SUBMITTING.md](../SUBMITTING.md). ⛔ Do not open a pull request to the bootcamp repo.

- [ ] Your fork is synced with the bootcamp repo
- [ ] All code for this step is in `step-03-connector-as-hands/` and pushed to your fork
- [ ] No secrets are committed (`.env.example` and `.dev.vars.example` only)
- [ ] The connector is deployed as `lsiw-step-03-connector`, and its URL is at the top of NOTES.md
- [ ] Tenant isolation: the cross-tenant tests pass, the worker's token names one company, and no tool takes a company id
- [ ] The worker can see only the four read-only tools
- [ ] `run.md` and `trace.png` show a real run through the MCP connector
- [ ] `ARCHITECTURE.md` is yours: a diagram and boundary rules you wrote before Claude built this step, and the code keeps to them
- [ ] **[Decisions](../docs/design-calls.md):** the Decisions table in `NOTES.md` has this step's design call, marked Me, with the options you weighed and why, committed before the code that builds it, and every other choice that matters, with who decided it
- [ ] **[Reflection](../docs/take-charge-of-your-own-learning.md#after-each-step-reflect):** `NOTES.md` ends with three lines in your own words: what you learned, what was hard and how you got past it, and what you will learn next on your own
- [ ] Tagged `step-03-done` and pushed

## References

- [MCP connector](https://platform.claude.com/docs/en/agents-and-tools/mcp-connector)
- [Build and Sell MCP Apps: The CCDV-F Bootcamp Part I](https://github.com/panaversity/learn-mcp)

---

← [Step 02: Stops, Failures and Traces](../step-02-stops-failures-and-traces/) · [Roadmap](../README.md#roadmap) · [Step 04: The Same Worker on the Claude Agent SDK](../step-04-agent-sdk/) →
