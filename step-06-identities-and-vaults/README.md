# Step 06: Three Identities and a Vault per Person

The worker now serves many companies, so the question "who is it acting as?" has three answers, never one: Stockroom's product, the worker itself, and the person whose work it is doing. In this step you build Stockroom's portal on Cloudflare Workers, where a customer's AP clerk signs in and starts a run, and you keep each person's own connector token in a vault for that person and company, which the platform adds to connector calls so the model never sees it. One session serves one person at one company, and a session matrix proves it.

> 🏬 **Stockroom's ask:** Each customer's staff must start the worker from Stockroom's portal and see only their own company's runs. Stockroom's own keys must never let one customer's run touch another's data.

## Learn first

- [23.9 Who is the worker acting as?](https://agentfactory.panaversity.org/building-ai-workers/hosted-agents/three-identities-never-one/). The product, the worker and each person, each with only what it needs.
- [23.10 Where is each person's token kept?](https://agentfactory.panaversity.org/building-ai-workers/hosted-agents/a-vault-per-person-and-company/). A vault per person and company, never seen by the model.
- [23.11 What keeps one person's run away from another's?](https://agentfactory.panaversity.org/building-ai-workers/hosted-agents/one-session-one-person-one-company/). The server chooses the vault from the signed-in person, and a session matrix proves every rule.
- [23.12 Who may watch a run in the browser?](https://agentfactory.panaversity.org/building-ai-workers/hosted-agents/the-portals-own-pages/). A session belongs to the person who started it, and nothing from a session runs in the page.
- [23.13 What keeps a leaked key from working forever?](https://agentfactory.panaversity.org/building-ai-workers/hosted-agents/keys-that-expire-and-no-keys-at-all/). Keys with an end date, and workload identity.

**Official docs:**

- [Vaults](https://platform.claude.com/docs/en/managed-agents/vaults). Storing each person's connector credential.
- [Secure deployment](https://platform.claude.com/docs/en/managed-agents/secure-deployment). Anthropic's guidance for hosting agents for many users.
- [Better Auth organization plugin](https://better-auth.com/docs/plugins/organization). Companies, members and roles, as in Part I.
- [Neon row-level security](https://neon.com/docs/guides/row-level-security). The rule under every query the portal makes.

## Why this step matters

Most multi-tenant leaks in agent products come from one shortcut: a single powerful key that every run uses. If the product's key can reach every company, one bug or one injected instruction can reach every company too. Three separate identities, and a vault chosen by the server from the signed-in person, turn that one big risk into many small, contained ones.

## Why this technology in an AI Worker: per-person vaults

- **What it is.** A store, run by the platform, that holds one person's connector credential for one company, and adds it to that connector's calls on the platform's own servers.
- **Why an AI Worker uses it.** The worker acts with the person's own rights, not with a master key, and the credential never enters the model's context or your logs.
- **What it solves.** Cross-company access through a shared key, and tokens leaking through prompts or transcripts.
- **Alternatives.** A service identity per company (step 3, fine for reads with nobody behind them), or passing tokens through your own proxy.

## What you will learn

- Give the product, the worker and each person their own identity, each with only what it needs
- Create a vault per person and company, and choose it on the server from the signed-in person
- Start one session per person per company from the portal, and let only its owner watch it
- Build a session matrix that tries every person against every company and every session
- Give every stored key an end date
- Make your own design call (how long a stored credential lives), defend it against Claude's challenge, and record who decided what

## What you will build

`step-06-identities-and-vaults/portal/`, a Cloudflare Worker (`lsiw-step-06-portal`) with Better Auth sign-in and companies, copied from your Part I auth. A signed-in AP clerk can start a triage for their own company, watch only their own sessions, and see the run record. The portal creates or reuses that person's vault for the connector, starts a Managed Agents session with exactly that vault, and records the session in a `runs` table in Neon with `org_id` and `user_id`, under forced row-level security. Seed two people per company (a clerk and an AP manager). A `session-matrix` test suite proves the rules.

## Key concepts

- **Three identities**: The product (Stockroom's platform), the worker (the agent's own service identity) and the person (the clerk whose work it does).
- **Vault**: Where a person's connector credential lives, used by the platform and never shown to the model.
- **One session, one person, one company**: The rule that each session runs for exactly one signed-in person at one company.
- **Session matrix**: Tests of every person against every company and every session, each with its expected result.

## Outline

1. Three identities, never one
2. The portal and its sign-in
3. A vault per person and company
4. Starting a session from the portal
5. Who may watch a run
6. The session matrix
7. Keys that expire

## Prerequisites

- [Step 5](../step-05-hosted-worker/)

## Build it with Claude Code

> 🧭 **Work with the [Panaversity AI Method](../docs/panaversity-ai-method.md).** Read Stockroom's ask and the submission checklist first, paste the prompts below as your brief, then improve, check and commit with the [end-of-step prompt](../docs/panaversity-ai-method.md#a-prompt-for-the-end-of-each-step).

**1. Start a new thread for this step, then copy your step 5 code.**

```text
Copy my step-05 code into step-06-identities-and-vaults/, skipping README.md, NOTES.md, run.md, node_modules/, .wrangler/, dist/, traces/, .env and .dev.vars. Rename the connector Worker to lsiw-step-06-connector and the hosted resources to step 6, create a Neon branch step-06 from step-05 and point the connector at it. Run all tests.
```

**2. Plan the three identities.**

```text
From book lessons 23.9 to 23.11, plan the three identities for Stockroom: the product (the portal's own credentials), the worker (its service identity) and each person (their own token for the connector, in a vault). For each, list exactly what it can reach and what it can never reach, and where its credential is stored. Explain how the server chooses a session's vault from the signed-in person, so no input from the browser or the model can choose it. Wait for my approval.
```

**3. Your design call: how long a stored credential lives.** The rails: one session, one person, one company, and the server, never the browser or the model, chooses the vault. Yours: how long each stored credential lives, how it is renewed, and what a run does when a credential runs out halfway. Think it through yourself first: in the Decisions table of `NOTES.md`, write at least two ways to do it, the one you choose and why, and commit it in GitHub Desktop (`step-06: design call`) before you ask Claude, so your history shows you decided first ([how](../docs/design-calls.md)). Then let Claude challenge you.

```text
Read my design call on how long a stored credential lives in NOTES.md. Don't give me your answer. Tell me which sound options I missed, what each option costs and how it could fail for Stockroom, then ask me what a clerk sees when their credential runs out in the middle of a run, and the one question most likely to change my mind. When I have decided, record my final choice in the Decisions table, marked "Me", update ARCHITECTURE.md if it changes the shape I drew, and build that choice in the prompts that follow.
```

**4. Build the portal.**

```text
Create portal/ as a Cloudflare Worker named lsiw-step-06-portal, with Better Auth and the organization plugin copied from my Part I auth, and seed two people per company: an AP clerk and an AP manager. Add a runs table in Neon with org_id and user_id under forced row-level security. A signed-in person can start a triage for their own company, list only their own runs, and open a run's record. Nothing from a session's output is rendered as HTML.
```

**5. Vaults and sessions.**

```text
When a person starts a run, create or reuse a vault for that person and company holding their connector token, then start a Managed Agents session with exactly that one vault. Store the vault id against the person and company, never in the browser. Give every stored credential the end date and renewal from my design call. Show me in the session's events that the model never saw the token.
```

**6. The session matrix.**

```text
Write a session-matrix test suite: every person against every company and every session, with the expected result for each, as in book lesson 23.11. It must include a clerk trying to start a run for another company, to open another person's run, and to pass a vault id or company id in the request. Run it, and add the suite to the cross-tenant tests every later step must keep passing.
```

**7. Deploy and run.** When the tests pass, deploy the portal, sign in as the Karachi Foods clerk, start a triage, and save `portal.png`, `run.md` and `trace.png`.

## Testing targets

- The session matrix and the cross-tenant suite
- One real run started from the portal by a signed-in clerk

## Submission checklist

Submit through your **fork**, following [SUBMITTING.md](../SUBMITTING.md). ⛔ Do not open a pull request to the bootcamp repo.

- [ ] Your fork is synced with the bootcamp repo
- [ ] All code for this step is in `step-06-identities-and-vaults/` and pushed to your fork
- [ ] No secrets are committed
- [ ] The portal is deployed as `lsiw-step-06-portal`, and its URL is at the top of NOTES.md
- [ ] Tenant isolation: the session matrix passes, each session has exactly one vault, chosen on the server from the signed-in person, and no request can name a vault or a company
- [ ] The model never sees a person's token, as the session's events show
- [ ] `portal.png`, `run.md` and `trace.png` show a run started by a signed-in clerk
- [ ] **[Decisions](../docs/design-calls.md):** the Decisions table in `NOTES.md` has this step's design call, marked Me, with the options you weighed and why, committed before the code that builds it, and every other choice that matters, with who decided it
- [ ] **[Reflection](../docs/take-charge-of-your-own-learning.md#after-each-step-reflect):** `NOTES.md` ends with three lines in your own words: what you learned, what was hard and how you got past it, and what you will learn next on your own
- [ ] Tagged `step-06-done` and pushed

## References

- [Chapter 23. Hosted Agents](https://agentfactory.panaversity.org/building-ai-workers/hosted-agents/)
- [Managed Agents vaults](https://platform.claude.com/docs/en/managed-agents/vaults)

---

← [Step 05: A Hosted Worker on Claude Managed Agents](../step-05-hosted-worker/) · [Roadmap](../README.md#roadmap) · [Step 07: Schedules, Webhooks and the Outer Loop](../step-07-schedules-webhooks-and-loops/) →
