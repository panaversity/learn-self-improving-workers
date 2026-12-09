# CCDV-F 1.1 practice exam: Mock B, answers

> Open this only after you have answered all 70 questions in [questions.md](questions.md), against the clock. A choose-two question counts as right only when both of your answers are right.

## Score yourself by domain

Mark each question right or wrong, then count your right answers in each domain.

| Domain | Weight in the guide | Questions | Your right answers |
| --- | --- | --- | --- |
| 1. Agents and Workflows | 17% | 9, 12, 19, 22, 23, 33, 39, 40, 56, 62, 65, 70 | ___ of 12 |
| 2. Applications and Integration | 20% | 1, 3, 5, 24, 25, 28, 32, 34, 35, 42, 45, 55, 66, 68 | ___ of 14 |
| 3. Claude Code | 8% | 13, 14, 30, 31, 50, 58 | ___ of 6 |
| 4. Eval, Testing, and Debugging | 10% | 2, 27, 36, 38, 51, 54, 69 | ___ of 7 |
| 5. Model Selection and Optimization | 12% | 8, 16, 18, 21, 26, 29, 46, 49 | ___ of 8 |
| 6. Prompt and Context Engineering | 15% | 6, 15, 20, 37, 47, 48, 61, 63, 64, 67 | ___ of 10 |
| 7. Security and Safety | 8% | 7, 11, 17, 41, 53, 57 | ___ of 6 |
| 8. Tools and MCP | 10% | 4, 10, 43, 44, 52, 59, 60 | ___ of 7 |
| **Total** | 100% | 70 questions | ___ of 70 |

**Aim:** [step 28](../README.md)'s readiness gate asks for at least 80 percent overall on Mock B (56 of 70) with no domain below 70 percent, and at least 75 percent on Mock A. These are study targets, not the exam's pass mark: CCDV-F reports a scaled score from 100 to 1,000 and passes at 720, which no practice percentage predicts exactly.

## Answer key

| Q | Answer | Q | Answer | Q | Answer | Q | Answer | Q | Answer |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | D | 15 | C | 29 | C | 43 | C | 57 | A |
| 2 | A | 16 | C | 30 | A | 44 | A, D | 58 | B |
| 3 | C | 17 | B, D | 31 | D | 45 | A | 59 | C |
| 4 | B | 18 | A | 32 | C | 46 | D | 60 | A |
| 5 | B | 19 | C | 33 | B | 47 | B | 61 | C |
| 6 | C | 20 | D | 34 | A | 48 | C | 62 | D |
| 7 | D | 21 | A | 35 | C | 49 | C | 63 | B |
| 8 | A | 22 | B | 36 | B | 50 | D | 64 | D |
| 9 | D | 23 | C | 37 | D | 51 | B | 65 | A |
| 10 | B | 24 | B, D | 38 | C | 52 | A | 66 | C |
| 11 | A, C | 25 | A | 39 | D | 53 | C | 67 | B |
| 12 | B | 26 | D | 40 | B | 54 | A, D | 68 | A, D |
| 13 | D | 27 | B | 41 | A | 55 | B | 69 | B |
| 14 | A | 28 | A | 42 | B | 56 | D | 70 | A, C |

## Why each answer is right

For each question: why the right answer is right, why each wrong choice is wrong, the guide's domain and objective, and the book section to re-read if you missed it.

**1. D.** Observability records what is needed to debug and audit, without spreading sensitive content. (A) encrypted, but personal data is still kept in full, far beyond what debugging needs; (B) stores personal data far beyond what debugging needs; (C) leaves no way to debug or audit. *Domain 2, Application Boundary and Surface Behavior. Read:* [22.8 Where do traces go?](https://agentfactory.panaversity.org/building-ai-workers/agent-sdks/where-traces-go/)

**2. A.** Evaluation starts by turning a quality goal into specific, checkable measures. (B) the model's view isn't the team's goal; (C) impressions aren't a repeatable measure; (D) length alone isn't "better". *Domain 4, Evaluation Design. Read:* [24.1 From a quality goal to a measure](https://agentfactory.panaversity.org/building-ai-workers/evaluating-ai-workers/from-a-quality-goal-to-a-measure/)

**3. C.** A canary release limits the blast radius of a change while real traffic proves it. (A) staging can't show every real-world case; (B) doubles the cost with no decision; (D) a quiet week still exposes every user at once. *Domain 2, Configuration and SDLC Integration. Read:* [29.5 Release planning](https://agentfactory.panaversity.org/building-ai-workers/model-selection-and-cost/release-planning/)

**4. B.** Annotations tell clients about a tool's behaviour, so they can confirm destructive calls. (A) the model answers its own question; the client and the user are never told; (C) the model can fill in `confirm: true` itself, and the client still isn't told the tool is destructive; (D) guessing is unreliable. *Domain 8, Tool Design and Response Shaping. Read:* [17.8 How do you put a connector online safely?](https://agentfactory.panaversity.org/building-ai-workers/connectors-and-mcp/securing-a-remote-server/)

**5. B.** Errors by class: a request that is too large must be changed, not retried. (A) the same request is rejected every time; (C) the request stays too large; (D) size limits don't depend on speed. *Domain 2, Integration Resilience. Read:* [30.4 Errors by class: retry, fall back or fix](https://agentfactory.panaversity.org/building-ai-workers/shipping-claude-applications/errors-by-class/)

**6. C.** Defensive parsing checks for truncation before treating output as complete data. (A) the JSON is cut off, not misquoted; (B) streamed pieces join into the full text; streaming doesn't cut the output short; (D) it did; the limit cut it off. *Domain 6, Structured Output and Defensive Parsing. Read:* [25.10 Defensive parsing: refusals, truncation and free text](https://agentfactory.panaversity.org/building-ai-workers/prompts-and-structured-output/defensive-parsing/)

**7. D.** Keys that expire limit the damage of a leak even before anyone notices it. (A) works only if the thief spends heavily; a quiet thief keeps the key; (B) a year is a long time for a stolen key; (C) doesn't make a stolen key expire. *Domain 7, API Key and Credential Handling. Read:* [23.13 What keeps a leaked key from working forever?](https://agentfactory.panaversity.org/building-ai-workers/hosted-agents/keys-that-expire-and-no-keys-at-all/)

**8. A.** Lower temperature makes output more consistent; it never removes the need to validate. (B) makes output more variable, not less; (C) length doesn't make labels consistent; (D) stops generation; doesn't make the label consistent. *Domain 5, Generation Mechanics and Model Options. Read:* [29.1 Tokens, context windows and why output varies](https://agentfactory.panaversity.org/building-ai-workers/model-selection-and-cost/tokens-and-why-output-varies/)

**9. D.** Delegation depends on clear, distinct descriptions, just as tool choice does. (A) order doesn't affect which one is chosen; (B) the orchestrator chooses by description; (C) a larger model faces the same overlapping descriptions. *Domain 1, Agent Pattern Diagnosis. Read:* [27.6 Diagnosing a misbehaving agent](https://agentfactory.panaversity.org/building-ai-workers/agent-architecture/diagnosing-a-misbehaving-agent/)

**10. B.** When steps always go together in a fixed order, one well-designed tool does them in code. (A) the model can still skip a step; (C) an example lowers the odds of a skip; the model can still skip a step; (D) more steps for the model to get wrong. *Domain 8, Tool Design and Response Shaping. Read:* [17.2 How does the model pick the right tool?](https://agentfactory.panaversity.org/building-ai-workers/connectors-and-mcp/a-tool-is-its-description/)

**11. A, C.** Text from tools is untrusted; actions that can do harm need controls the text can't reach. (B) the model is the target of the attack; (D) an approved server can still return text written by anyone. *Domain 7, Prompt Injection and Jailbreak Defense. Read:* [17.7 What if a record tells the AI what to do?](https://agentfactory.panaversity.org/building-ai-workers/connectors-and-mcp/untrusted-output/)

**12. B.** Independent subtasks can run in parallel (sectioning) and be combined, which is faster and keeps each call focused. (A) all three are always required; (C) slower, and no review needs the others' results; (D) one long answer mixes three focused tasks. *Domain 1, Architecture and Runtime Selection. Read:* [27.2 Workflow patterns](https://agentfactory.panaversity.org/building-ai-workers/agent-architecture/workflow-patterns/)

**13. D.** Parallel sessions each get their own working copy so their changes don't collide. (A) edits collide during the day; (B) no parallel work, and the context mixes both; (C) nothing stops them touching the same files or build output. *Domain 3, Claude Code Operation. Read:* [12.6 Many sessions at once: a coordinator, threads and side chats](https://agentfactory.panaversity.org/building-ai-workers/agentic-coding/many-sessions/)

**14. A.** A subagent has its own instructions, tools and context, and the main session can delegate to it. (B) mixes the reviewer's role into every task; (C) a hook runs fixed checks; it isn't a reviewer with judgement; (D) still runs in the main session's context. *Domain 3, Claude Code Customization and Extension. Read:* [27.4 What a subagent gets, and what it hands back](https://agentfactory.panaversity.org/building-ai-workers/agent-architecture/what-a-subagent-gets/)

**15. C.** Revise from a failing case one change at a time, with the whole suite as the check. (A) ships two new regressions to fix one case; (B) still changes many things at once, untested; (D) gives up on fixing the case. *Domain 6, Prompt Revision. Read:* [25.6 Revising from a failing regression case, and keeping it closed](https://agentfactory.panaversity.org/building-ai-workers/prompts-and-structured-output/revising-from-a-failing-case/)

**16. C.** Work that can wait suits batch processing, at a lower price. (A) the dashboard needs all of them; (B) saves a little and misses the bigger discount; (D) time of day doesn't change the price. *Domain 5, Cost Diagnosis and Optimization. Read:* [29.8 Realtime or batch](https://agentfactory.panaversity.org/building-ai-workers/model-selection-and-cost/realtime-or-batch/)

**17. B, D.** Jailbreaks change what the model says; real limits live in code, and outputs are checked before use. (A) trivially avoided; (C) attackers find new wording. *Domain 7, Prompt Injection and Jailbreak Defense. Read:* [28.2 Prompt injection and jailbreaks](https://agentfactory.panaversity.org/building-ai-workers/guardrails-and-agent-security/prompt-injection-and-jailbreaks/)

**18. A.** Caching pays when the cache lives longer than the gap between requests; the lifetime can be chosen. (B) a longer lifetime could make it work; (C) a cache that expires still misses; (D) may lose instructions the feature needs. *Domain 5, Cost Diagnosis and Optimization. Read:* [29.7 Caching by how often content changes](https://agentfactory.panaversity.org/building-ai-workers/model-selection-and-cost/caching-by-how-often-content-changes/)

**19. C.** When clear criteria can judge a draft, an evaluator-optimizer loop improves it in bounded rounds. (A) the known failures stay, with no check; (B) search doesn't check the guide; (D) "reads best" isn't the style guide, and no draft is revised against the rules it broke. *Domain 1, Architecture and Runtime Selection. Read:* [27.2 Workflow patterns](https://agentfactory.panaversity.org/building-ai-workers/agent-architecture/workflow-patterns/)

**20. D.** Retrieval should cite or abstain; a threshold, measured on known questions, decides when to say "not found". (A) reordering five irrelevant passages still leaves nothing relevant to answer from; (B) the passages still don't hold the answer; (C) more irrelevant text makes bad answers likelier. *Domain 6, Grounding and Source Citation. Read:* [19.16 How do you know the search still works?](https://agentfactory.panaversity.org/building-ai-workers/business-data-and-retrieval/measuring-retrieval/)

**21. A.** Thinking and effort are tools with a cost; measure whether they help each task. (B) more thinking adds more cost for no gain; (C) still pays for thinking that the measurement shows adds nothing; (D) it works; it just adds nothing here. *Domain 5, Generation Mechanics and Model Options. Read:* [29.2 Thinking and effort](https://agentfactory.panaversity.org/building-ai-workers/model-selection-and-cost/thinking-and-effort/)

**22. B.** Latency is a binding constraint; the simplest design that meets it wins. (A) each hand-off adds latency the target can't afford; (C) two calls in a row double the wait the target can't afford; (D) planning on every turn adds seconds. *Domain 1, Architecture and Runtime Selection. Read:* [27.5 Where it runs](https://agentfactory.panaversity.org/building-ai-workers/agent-architecture/where-it-runs/)

**23. C.** Give an agent only the tools its job needs, set in configuration, not in the prompt. (A) duplicates code to do what a setting does; (B) the other seventeen can still be called; (D) logs the call instead of preventing it. *Domain 1, Agent SDK Construction and Hooks. Read:* [22.4 Which tools can the worker see, and where does each call run?](https://agentfactory.panaversity.org/building-ai-workers/agent-sdks/tools-and-where-each-call-runs/)

**24. B, D.** Side effects need idempotency: a stable key and a recorded state checked before retrying. (A) avoids this duplicate but drops emails that never went out, with no way to tell which; (C) makes duplicates rarer, not impossible. *Domain 2, Integration Resilience. Read:* [31.9 The always-on worker](https://agentfactory.panaversity.org/building-ai-workers/self-improving-ai-workers/the-always-on-worker/)

**25. A.** In a stream, text arrives in content block delta events; the app appends each one as it comes. (B) waiting for the end defeats the purpose of streaming; (C) usage reports token counts, not text; (D) it opens the message; the text comes later. *Domain 2, Messages API Mechanics. Read:* [21.11 How do I read an answer that arrives in pieces?](https://agentfactory.panaversity.org/building-ai-workers/agent-loop-by-hand/streaming/)

**26. D.** Tool definitions are input tokens on every request; send what the task needs. (A) makes tool choice worse; (B) they don't; and the waste is the unused tools; (C) one vague tool is harder to use. *Domain 5, Cost Diagnosis and Optimization. Read:* [29.9 Token budgets, and quantifying a saving](https://agentfactory.panaversity.org/building-ai-workers/model-selection-and-cost/token-budgets-and-a-saving/)

**27. B.** Naming failures by cause turns a pile of errors into a ranked list of fixes. (A) throws away what works without knowing why it fails; (C) changes everything without naming any cause; (D) effort goes to whatever came first, not what matters most. *Domain 4, Failure-Mode Diagnosis. Read:* [24.7 Naming the failure](https://agentfactory.panaversity.org/building-ai-workers/evaluating-ai-workers/naming-the-failure/)

**28. A.** A stop sequence ends generation when the model produces that text, and the stop reason says so. (B) temperature doesn't stop generation; (C) the model may still continue; (D) cuts by length, not at the marker. *Domain 2, Messages API Mechanics. Read:* [21.3 How does my code know why the model stopped?](https://agentfactory.panaversity.org/building-ai-workers/agent-loop-by-hand/one-turn-request-response-and-stop-reason/)

**29. C.** A model choice is justified by measurements against the task's binding constraint. (A) preference isn't evidence; (B) not the client's task; (D) general, with no measurement. *Domain 5, Model Tier Selection and Release Planning. Read:* [29.4 The binding constraint, and writing the justification](https://agentfactory.panaversity.org/building-ai-workers/model-selection-and-cost/the-binding-constraint/)

**30. A.** Sessions can be resumed, so a task can continue in the same conversation. (B) brings back noise, not the session; (C) slow, and may not reproduce the same state; (D) a new session has no record of yesterday. *Domain 3, Claude Code Operation. Read:* [12.5 Context, sessions and choosing the effort](https://agentfactory.panaversity.org/building-ai-workers/agentic-coding/context-sessions-effort/)

**31. D.** Instructions are layered: personal preferences in the user's file, team rules in the project's. (A) easy to forget; (B) preferences aren't a procedure; (C) imposes one person's preferences on the whole team. *Domain 3, Claude Code Customization and Extension. Read:* [12.4 Rules the agent reads](https://agentfactory.panaversity.org/building-ai-workers/agentic-coding/rules-the-agent-reads/)

**32. C.** The application controls its own users; per-user limits protect the shared account. (A) the volume is the problem, not each request; (B) one user can still use it all up; (D) nothing enforces it. *Domain 2, Application Boundary and Surface Behavior. Read:* [30.2 What crosses the application boundary](https://agentfactory.panaversity.org/building-ai-workers/shipping-claude-applications/what-crosses-the-boundary/)

**33. B.** A PostToolUse hook runs in code after every call, so the record is complete whatever the model does. (A) the model's own list may be incomplete; (C) final answers don't show the tool calls behind them; (D) the model can't write to the audit log itself. *Domain 1, Agent SDK Construction and Hooks. Read:* [28.5 Hooks as deterministic enforcement](https://agentfactory.panaversity.org/building-ai-workers/guardrails-and-agent-security/hooks-as-deterministic-enforcement/)

**34. A.** Tool choice can force a specific tool, which guarantees the response is a call to it. (B) gives up the schema the tool provides; (C) the model may still answer in text; (D) it then can't call the tool at all. *Domain 2, Messages API Mechanics. Read:* [25.8 Strict tool use or structured output](https://agentfactory.panaversity.org/building-ai-workers/prompts-and-structured-output/strict-tool-use-or-structured-output/)

**35. C.** The Messages API takes the system prompt as a top-level parameter; the messages list holds user and assistant turns. (A) they then mix with the user's turn instead of setting the role; (B) tool definitions describe tools, not the assistant's role; (D) the model would read them as something it already said. *Domain 2, Messages API Mechanics. Read:* [25.2 System or user: where an instruction goes](https://agentfactory.panaversity.org/building-ai-workers/prompts-and-structured-output/system-or-user/)

**36. B.** Check what the model actually received before blaming the model: truncation is a common integration failure. (A) check what the model actually received first; (C) temperature doesn't drop text; (D) the facts are missing from the answers, not the questions. *Domain 4, Failure-Mode Diagnosis. Read:* [24.8 Integration layer or model output](https://agentfactory.panaversity.org/building-ai-workers/evaluating-ai-workers/integration-layer-or-model-output/)

**37. D.** Grounding improves when the model extracts supporting quotes before answering from them. (A) quotes found afterwards don't constrain the answer; (B) more detail gives more room to invent; (C) a summary can drift from the text too. *Domain 6, Grounding and Source Citation. Read:* [25.3 Clear instructions and output constraints](https://agentfactory.panaversity.org/building-ai-workers/prompts-and-structured-output/clear-instructions-and-output-constraints/)

**38. C.** A golden set must cover the real distribution and the hard cases, or its score misleads. (A) those unusual questions belong in the set; (B) a judge needs a representative set too; (D) more easy cases hide the problem further. *Domain 4, Evaluation Design. Read:* [24.2 Golden sets, written with the expert](https://agentfactory.panaversity.org/building-ai-workers/evaluating-ai-workers/golden-sets/)

**39. D.** An agent can only use tools it is given; code must handle a call to an unknown tool and never treat an invented result as real. (A) temperature isn't the cause of a missing definition; (B) the fault is in the tools and the code, not the user; (C) the tool doesn't exist for the agent. *Domain 1, Agent Pattern Diagnosis. Read:* [21.2 How do I describe a tool to the model?](https://agentfactory.panaversity.org/building-ai-workers/agent-loop-by-hand/a-tool-is-a-name-a-description-and-a-schema/)

**40. B.** Routing sends each input to a specialist; it suits inputs that fall into distinct kinds. (A) triples the cost, and the handlers aren't answering the same question; (C) two of the three handlers do useless work on each question; (D) a crowded prompt and tool list make wrong choices likelier. *Domain 1, Architecture and Runtime Selection. Read:* [27.2 Workflow patterns](https://agentfactory.panaversity.org/building-ai-workers/agent-architecture/workflow-patterns/)

**41. A.** Each person's access is their own, held in a vault and selected by the server, never by the model. (B) memory isn't a vault, and any session could read another user's token; (C) still reaches every account between rotations; (D) one mistake reaches every user's account. *Domain 7, API Key and Credential Handling. Read:* [23.10 Where is each person's token kept?](https://agentfactory.panaversity.org/building-ai-workers/hosted-agents/a-vault-per-person-and-company/)

**42. B.** The application boundary is where input is checked, on the server the company controls. (A) the request fails before the model sees anything; (C) the output limit doesn't change the size of the upload; (D) anyone can bypass checks in the browser. *Domain 2, Application Boundary and Surface Behavior. Read:* [30.2 What crosses the application boundary](https://agentfactory.panaversity.org/building-ai-workers/shipping-claude-applications/what-crosses-the-boundary/)

**43. C.** A screen beats text for comparing and choosing; an MCP App adds one, with a text answer behind it. (A) leaves the conversation; (B) still hard to compare; (D) still text, with no way to sort or pick. *Domain 8, Capability Mechanism Selection. Read:* [20.2 When does a screen beat text?](https://agentfactory.panaversity.org/building-ai-workers/mcp-apps/when-a-screen-beats-text/)

**44. A, D.** Large results are paginated and filterable, so the agent gets what it needs a page at a time. (B) the agent can't act on a count; (C) still returns all 8,000 and floods the context. *Domain 8, Tool Design and Response Shaping. Read:* [17.2 How does the model pick the right tool?](https://agentfactory.panaversity.org/building-ai-workers/connectors-and-mcp/a-tool-is-its-description/)

**45. A.** One change moves through three environments; only configuration differs between them. (B) easy to ship test values to production; (C) puts secrets in the repository's history; (D) copies drift, so staging stops proving production. *Domain 2, Configuration and SDLC Integration. Read:* [30.6 One change, three environments](https://agentfactory.panaversity.org/building-ai-workers/shipping-claude-applications/one-change-three-environments/)

**46. D.** The context window holds input and output together; both must fit. (A) 190,000 tokens of input alone fits; (B) the sum exceeds the window; (C) 20,000 output tokens alone is allowed. *Domain 5, Generation Mechanics and Model Options. Read:* [29.1 Tokens, context windows and why output varies](https://agentfactory.panaversity.org/building-ai-workers/model-selection-and-cost/tokens-and-why-output-varies/)

**47. B.** A schema can be on the response or on a tool's input; pick by whether the output is data or a tool call. (A) gives up the schema guarantee; (C) speed isn't what separates them: one constrains the response, the other a tool call; (D) structured outputs also give a schema on the response. *Domain 6, Structured Output and Defensive Parsing. Read:* [25.8 Strict tool use or structured output](https://agentfactory.panaversity.org/building-ai-workers/prompts-and-structured-output/strict-tool-use-or-structured-output/)

**48. C.** Tags separate instructions from data, so the model can tell what to follow and what to read. (A) the parts stay mixed together; (B) the problem is the mixing, not the length; (D) doesn't separate data from instructions. *Domain 6, Prompt Revision. Read:* [25.3 Clear instructions and output constraints](https://agentfactory.panaversity.org/building-ai-workers/prompts-and-structured-output/clear-instructions-and-output-constraints/)

**49. C.** Tiers are chosen per step by measurement: quality, latency and cost. (A) trims the input cost but still pays top price for a simple task; (B) there is no tier above the top; (D) pays top price for a simple task. *Domain 5, Model Tier Selection and Release Planning. Read:* [29.3 Tiers: quality, latency and cost](https://agentfactory.panaversity.org/building-ai-workers/model-selection-and-cost/tiers/)

**50. D.** A plugin bundles skills, commands and connections so they can be shared and versioned. (A) describing them isn't installing them; (B) copies drift, with no versioning; (C) ten forks to keep in step. *Domain 3, Claude Code Customization and Extension. Read:* [16.5 What a plugin bundles](https://agentfactory.panaversity.org/building-ai-workers/skills-and-plugins/what-a-plugin-bundles/)

**51. B.** Tuning on the test set inflates its score; a held-out set shows real performance. (A) the gap comes from tuning on the test set; (C) hides the failures; (D) bends the truth to fit the prompt. *Domain 4, Evaluation Design. Read:* [24.2 Golden sets, written with the expert](https://agentfactory.panaversity.org/building-ai-workers/evaluating-ai-workers/golden-sets/)

**52. A.** A stateless server keeps state outside the instance, so any copy can answer the next call. (B) gives up scaling and availability; (C) other instances still can't see it; (D) breaks when that instance restarts or scales. *Domain 8, MCP Server Development and Integration. Read:* [17.4 What if a different copy answers the next call?](https://agentfactory.panaversity.org/building-ai-workers/connectors-and-mcp/stateless-servers/)

**53. C.** A guardrail that can't run must fail closed, so a fault never lets through what it was built to stop. (A) removes the protection altogether; (B) the user waits with no end; (D) unchecked responses may leak personal data. *Domain 7, Deterministic Guardrails and Least Privilege. Read:* [28.6 Fail closed](https://agentfactory.panaversity.org/building-ai-workers/guardrails-and-agent-security/fail-closed/)

**54. A, D.** Behavioral checks test properties of free text; a calibrated judge covers what code can't. (B) a snapshot is an exact match by another name, so harmless rewording fails it; (C) leaves regressions unseen. *Domain 4, Evaluation Design. Read:* [24.3 Behavioral checks and regression tests in CI](https://agentfactory.panaversity.org/building-ai-workers/evaluating-ai-workers/checks-and-regression-tests-in-ci/)

**55. B.** Configuration travels in the repository; secrets never do. (A) anyone with repository access, now or later, has the key; (C) the encrypted key stays in the history, and the password unlocks it; (D) still a key in git history, readable by anyone with access to that repository. *Domain 2, Configuration and SDLC Integration. Read:* [30.5 Configuration that travels](https://agentfactory.panaversity.org/building-ai-workers/shipping-claude-applications/configuration-that-travels/)

**56. D.** An SDK keeps a conversation as a session that can be resumed by its id. (A) the model has no record of yesterday to remember; (B) it depends on the user remembering what mattered; (C) a new run starts with nothing unless the session is resumed. *Domain 1, Agent SDK Construction and Hooks. Read:* [22.7 Where does the conversation live?](https://agentfactory.panaversity.org/building-ai-workers/agent-sdks/where-the-conversation-lives/)

**57. A.** Least privilege for the network: allow only what the job needs. (B) anything not on the list is still reachable; (C) the job needs those two hosts; (D) a log records a leak; it doesn't prevent it. *Domain 7, Deterministic Guardrails and Least Privilege. Read:* [23.7 Where can the worker send data?](https://agentfactory.panaversity.org/building-ai-workers/hosted-agents/the-sandbox-and-its-network/)

**58. B.** Permissions are set narrowly in settings: allow the exact safe command, and keep asking for the rest. (A) each person repeats it, and new teammates start with the prompts again; (C) instructions don't change permissions; (D) allows far more than the test command. *Domain 3, Claude Code Operation. Read:* [12.3 Permissions, and plan before you act](https://agentfactory.panaversity.org/building-ai-workers/agentic-coding/permissions-and-plan/)

**59. C.** Choose the lightest piece that works: a built-in tool before a custom connector. (A) a skill doesn't give access to the web; (B) slow, costly and always behind; it isn't a lookup; (D) stale and large. *Domain 8, Capability Mechanism Selection. Read:* [17.5 When is a connector worth writing?](https://agentfactory.panaversity.org/building-ai-workers/connectors-and-mcp/built-in-custom-skill-or-connector/)

**60. A.** Return structured content for code and a text summary for the model, from one tool. (B) fragile for the program; (C) harder for the model and the user; (D) duplicates the work. *Domain 8, MCP Server Development and Integration. Read:* [17.2 How does the model pick the right tool?](https://agentfactory.panaversity.org/building-ai-workers/connectors-and-mcp/a-tool-is-its-description/)

**61. C.** Compaction by threshold replaces old turns with a summary so a long run can continue. (A) output adds to the context; (B) loses the work already done; (D) doesn't address the growing history. *Domain 6, Context Management for Long-Running Sessions. Read:* [26.4 Compaction: by threshold and on demand](https://agentfactory.panaversity.org/building-ai-workers/context-engineering/compaction/)

**62. D.** A subagent's value is a condensed result; returning raw material defeats the isolation. (A) repeats the work the subagents were for; (B) the context fills just the same; (C) still floods the orchestrator's context. *Domain 1, Agent Pattern Diagnosis. Read:* [27.4 What a subagent gets, and what it hands back](https://agentfactory.panaversity.org/building-ai-workers/agent-architecture/what-a-subagent-gets/)

**63. B.** An enum makes the allowed values part of the schema, so only valid categories come back. (A) reduces variation but doesn't guarantee it; (C) guesses can be wrong; (D) the model may still vary the wording. *Domain 6, Structured Output and Defensive Parsing. Read:* [25.7 Structured outputs: a schema on the response](https://agentfactory.panaversity.org/building-ai-workers/prompts-and-structured-output/structured-outputs/)

**64. D.** Instructions go where they belong; untrusted content is supplied as data, separate from the rules. (A) the text and rules are still mixed; (B) the rules lose their standing; (C) still mixes untrusted text with the rules. *Domain 6, Prompt Revision. Read:* [25.2 System or user: where an instruction goes](https://agentfactory.panaversity.org/building-ai-workers/prompts-and-structured-output/system-or-user/)

**65. A.** An approval is a permission check in code that pauses the call and resumes with the person's decision. (B) the job needs deletions, just with approval; (C) the record is already gone; (D) the agent may skip asking, and nothing enforces the answer. *Domain 1, Agent SDK Construction and Hooks. Read:* [22.5 Who decides whether a tool may run?](https://agentfactory.panaversity.org/building-ai-workers/agent-sdks/who-may-run-a-tool/)

**66. C.** Long outputs should be streamed, so a long generation doesn't hit an idle network timeout. (A) the same long wait hits the same timeout; (B) the length, not the model, causes the wait; (D) the reports need their full length. *Domain 2, Integration Resilience. Read:* [21.11 How do I read an answer that arrives in pieces?](https://agentfactory.panaversity.org/building-ai-workers/agent-loop-by-hand/streaming/)

**67. B.** When the task changes, a fresh session keeps the context relevant. (A) the old context stays in the way; (C) it stays in the context it reads; (D) unrelated context distracts the model. *Domain 6, Context Management for Long-Running Sessions. Read:* [26.7 When to start a fresh session](https://agentfactory.panaversity.org/building-ai-workers/context-engineering/when-to-start-a-fresh-session/)

**68. A, D.** Resilience limits the harm of a failing dependency: time out fast, stop calling it, and degrade gracefully. (B) adds load to a service that is already failing; (C) every request waits even longer. *Domain 2, Integration Resilience. Read:* [30.4 Errors by class: retry, fall back or fix](https://agentfactory.panaversity.org/building-ai-workers/shipping-claude-applications/errors-by-class/)

**69. B.** A trace with a span per step shows where the time goes. (A) volume doesn't locate the slow step; (C) one possible cause, without evidence; (D) answers don't show where time went. *Domain 4, Failure-Mode Diagnosis. Read:* [21.10 How do I know which steps really ran?](https://agentfactory.panaversity.org/building-ai-workers/agent-loop-by-hand/reading-a-trace/)

**70. A, C.** Every run needs hard limits, and tools need errors the agent can act on. (B) the prompt can't stop the loop; (D) a larger model costs more per turn and may loop too. *Domain 1, Agent Pattern Diagnosis. Read:* [21.8 What stops a loop that never finishes?](https://agentfactory.panaversity.org/building-ai-workers/agent-loop-by-hand/the-stops-you-add-yourself/)
