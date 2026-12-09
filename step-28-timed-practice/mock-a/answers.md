# CCDV-F 1.1 practice exam: Mock A, answers

> Open this only after you have answered all 70 questions in [questions.md](questions.md), against the clock. A choose-two question counts as right only when both of your answers are right.

## Score yourself by domain

Mark each question right or wrong, then count your right answers in each domain.

| Domain | Weight in the guide | Questions | Your right answers |
| --- | --- | --- | --- |
| 1. Agents and Workflows | 17% | 6, 7, 9, 10, 19, 26, 29, 36, 40, 58, 65, 70 | ___ of 12 |
| 2. Applications and Integration | 20% | 3, 11, 15, 20, 23, 28, 31, 32, 34, 43, 47, 50, 62, 68 | ___ of 14 |
| 3. Claude Code | 8% | 1, 4, 24, 42, 63, 67 | ___ of 6 |
| 4. Eval, Testing, and Debugging | 10% | 16, 25, 27, 30, 33, 46, 52 | ___ of 7 |
| 5. Model Selection and Optimization | 12% | 21, 22, 39, 49, 54, 56, 57, 59 | ___ of 8 |
| 6. Prompt and Context Engineering | 15% | 8, 14, 35, 37, 41, 44, 45, 51, 53, 66 | ___ of 10 |
| 7. Security and Safety | 8% | 13, 38, 48, 55, 61, 69 | ___ of 6 |
| 8. Tools and MCP | 10% | 2, 5, 12, 17, 18, 60, 64 | ___ of 7 |
| **Total** | 100% | 70 questions | ___ of 70 |

**Aim:** [step 28](../README.md)'s readiness gate asks for at least 80 percent overall on Mock B (56 of 70) with no domain below 70 percent, and at least 75 percent on Mock A. These are study targets, not the exam's pass mark: CCDV-F reports a scaled score from 100 to 1,000 and passes at 720, which no practice percentage predicts exactly.

## Answer key

| Q | Answer | Q | Answer | Q | Answer | Q | Answer | Q | Answer |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | B | 15 | B | 29 | C | 43 | A | 57 | D |
| 2 | D | 16 | D | 30 | B, D | 44 | B | 58 | C |
| 3 | C | 17 | D | 31 | A | 45 | D | 59 | A |
| 4 | A, D | 18 | C | 32 | B | 46 | C | 60 | D |
| 5 | A | 19 | B | 33 | A | 47 | A | 61 | B |
| 6 | B, C | 20 | A | 34 | D | 48 | C | 62 | C, D |
| 7 | A | 21 | B | 35 | C | 49 | B | 63 | A |
| 8 | C | 22 | C | 36 | B | 50 | D | 64 | B |
| 9 | B | 23 | A | 37 | C | 51 | C | 65 | A |
| 10 | C, D | 24 | D | 38 | A, D | 52 | A | 66 | B |
| 11 | B | 25 | B | 39 | A | 53 | B | 67 | C |
| 12 | D | 26 | A | 40 | C | 54 | B, D | 68 | D |
| 13 | A | 27 | C | 41 | B | 55 | A | 69 | D |
| 14 | A, C | 28 | D | 42 | D | 56 | C | 70 | A |

## Why each answer is right

For each question: why the right answer is right, why each wrong choice is wrong, the guide's domain and objective, and the book section to re-read if you missed it.

**1. B.** A repeated procedure becomes a skill: shared in the repository and loaded only when it is needed. (A) stays manual and drifts between people; (C) a hook enforces checks; it isn't for loading procedures; (D) every session pays for it, even sessions that never touch migrations. *Domain 3, Claude Code Customization and Extension. Read:* [16.1 From a prompt you repeat to a skill](https://agentfactory.panaversity.org/building-ai-workers/skills-and-plugins/from-a-prompt-to-a-skill/)

**2. D.** Shape tool responses for the task: concise by default, with a way to get detail when needed. (A) the context still fills with unused data; (B) caching cuts cost, but the context still fills with fields the agent doesn't use; (C) less structure and no fewer fields. *Domain 8, Tool Design and Response Shaping. Read:* [17.2 How does the model pick the right tool?](https://agentfactory.panaversity.org/building-ai-workers/connectors-and-mcp/a-tool-is-its-description/)

**3. C.** Token counting gives the model's own count for the exact request, without running it. (A) spends a full request just to count; (B) another rough estimate, wrong for code and other languages; (D) a rough rule, not the model's real count. *Domain 2, Messages API Mechanics. Read:* [29.1 Tokens, context windows and why output varies](https://agentfactory.panaversity.org/building-ai-workers/model-selection-and-cost/tokens-and-why-output-varies/)

**4. A, D.** Long sessions drift as they fill; a summary or a fresh session with a progress file keeps what matters in view. (B) brings back the bloat that caused the drift; (C) output length doesn't restore lost context. *Domain 3, Claude Code Operation. Read:* [12.5 Context, sessions and choosing the effort](https://agentfactory.panaversity.org/building-ai-workers/agentic-coding/context-sessions-effort/)

**5. A.** Skills carry procedures and reference material on demand; tools act, and instructions are always loaded. (B) a hook can check, but it doesn't teach the style; (C) the model must call it, and it fills the context with all 30 pages; (D) costs tokens in sessions that never write reports. *Domain 8, Capability Mechanism Selection. Read:* [16.2 Choosing the right piece](https://agentfactory.panaversity.org/building-ai-workers/skills-and-plugins/choosing-the-right-piece/)

**6. B, C.** Permissions are set per tool: safe reads run freely, and a consequential action waits for a person's approval. (A) the person sees the restart after it has happened; nothing asks before it; (D) then the agent can't restart even when a person approves. *Domain 1, Agent SDK Construction and Hooks. Read:* [22.5 Who decides whether a tool may run?](https://agentfactory.panaversity.org/building-ai-workers/agent-sdks/who-may-run-a-tool/)

**7. A.** An SDK reports each message, tool call and the final usage; the developer records them instead of trusting the model's summary. (B) shows processes, not the agent's turns, tool calls or token cost; (C) the model's own account is not a reliable record; (D) comparing outputs doesn't show tool calls or cost. *Domain 1, Agent SDK Construction and Hooks. Read:* [22.3 What does an SDK tell me about a run?](https://agentfactory.panaversity.org/building-ai-workers/agent-sdks/one-run-start-to-finish/)

**8. C.** Tool-output pruning and context editing keep stale results from crowding out what matters. (A) adds more to an already crowded context; (B) loses work instead of managing the context; (D) more room fills too, and drift continues. *Domain 6, Context Management for Long-Running Sessions. Read:* [26.3 Tool-output pruning and context editing](https://agentfactory.panaversity.org/building-ai-workers/context-engineering/tool-output-pruning-and-context-editing/)

**9. B.** Hooks run in code before or after a tool call; a PreToolUse hook can block the call deterministically. (A) runs after the command, when the damage is already done; (C) a model's opinion is not a deterministic check; (D) a prompt asks; it can't block a command. *Domain 1, Agent SDK Construction and Hooks. Read:* [28.5 Hooks as deterministic enforcement](https://agentfactory.panaversity.org/building-ai-workers/guardrails-and-agent-security/hooks-as-deterministic-enforcement/)

**10. C, D.** An SDK takes over the mechanics of the loop; the job's limits and its definition of a good result stay yours. (A) the SDK keeps the run's history; (B) the SDK's loop does this for you. *Domain 1, Agent SDK Construction and Hooks. Read:* [22.9 What does an SDK still leave to me?](https://agentfactory.panaversity.org/building-ai-workers/agent-sdks/what-an-sdk-still-leaves-to-you/)

**11. B.** A file that rarely changes is uploaded once and referenced by id, which removes the repeated upload and its faults. (A) keeps resending a large file that rarely changes; (C) still sends the whole manual every time; (D) loses the context across pages and multiplies requests. *Domain 2, Integration Resilience. Read:* [30.3 Images, documents and the Files API](https://agentfactory.panaversity.org/building-ai-workers/shipping-claude-applications/images-documents-and-files/)

**12. D.** A tool is its description: clear, distinct descriptions are how the model picks the right one. (A) it still can't tell the tools apart; (B) numbers carry no meaning about what each does; (C) one overloaded tool is harder to call correctly. *Domain 8, Tool Design and Response Shaping. Read:* [17.2 How does the model pick the right tool?](https://agentfactory.panaversity.org/building-ai-workers/connectors-and-mcp/a-tool-is-its-description/)

**13. A.** Keys are scoped per environment and stored as secrets, so a mistake in one can't spend another's limits. (B) still shares limits and blast radius; (C) caps spend, but the environments still share one rate limit; (D) more keys with production access, not fewer. *Domain 7, API Key and Credential Handling. Read:* [21.13 How do I keep the loop working next month?](https://agentfactory.panaversity.org/building-ai-workers/agent-loop-by-hand/versions-models-and-keys/)

**14. A, C.** A schema on the response plus validation before use makes output a program can trust. (B) a request improves the odds but guarantees nothing; (D) the downstream code still can't use the output. *Domain 6, Structured Output and Defensive Parsing. Read:* [25.9 Validate before downstream code uses it](https://agentfactory.panaversity.org/building-ai-workers/prompts-and-structured-output/validate-before-use/)

**15. B.** Rate limits are transient: back off, add jitter, and honour the server's suggested wait. (A) clients retry in step at the same interval, so spikes continue, and the server's suggested wait is ignored; (C) dodges limits instead of handling them, and may breach terms; (D) drops requests that would succeed after a short wait. *Domain 2, Integration Resilience. Read:* [30.4 Errors by class: retry, fall back or fix](https://agentfactory.panaversity.org/building-ai-workers/shipping-claude-applications/errors-by-class/)

**16. D.** Recover by cause: isolate one variable at a time and measure each against the same cases. (A) fixes the symptom but leaves the cause unknown; (B) piles a patch on top of an unknown cause; (C) the model can't reliably say why it changed. *Domain 4, Failure-Mode Diagnosis. Read:* [24.9 Recovering by cause, not symptom](https://agentfactory.panaversity.org/building-ai-workers/evaluating-ai-workers/recovering-by-cause/)

**17. D.** A remote MCP server for many users serves Streamable HTTP over the internet with authentication. (A) the HTTP+SSE transport is deprecated; new remote servers use Streamable HTTP; (B) local only, so it can't serve many remote users; (C) not a standard MCP transport, and it ties each client to one long-lived connection. *Domain 8, MCP Server Development and Integration. Read:* [17.1 How does an AI app ask a connector for help?](https://agentfactory.panaversity.org/building-ai-workers/connectors-and-mcp/mcp-in-one-picture/)

**18. C.** Errors should say what to do next, so the model can correct the call. (A) noise the model can't act on; (B) blames the server for the caller's mistake, so retries repeat the same bad date; (D) hides the failure and the agent acts on nothing. *Domain 8, Tool Design and Response Shaping. Read:* [17.3 What should a tool say when it fails?](https://agentfactory.panaversity.org/building-ai-workers/connectors-and-mcp/errors-that-say-what-to-do-next/)

**19. B.** Subagents isolate context: each works on a slice in its own window and hands back a short result to the orchestrator. (A) one line per report throws away the detail the question may need; (C) each sees one report, so none can answer a question that needs all of them; (D) the window may fit them, but quality still falls as it fills. *Domain 1, Architecture and Runtime Selection. Read:* [27.3 An orchestrator and its subagents](https://agentfactory.panaversity.org/building-ai-workers/agent-architecture/an-orchestrator-and-its-subagents/)

**20. A.** Resilience plans for overload: bounded retries, then a fallback that was tested in advance, logged so quality can be checked. (B) far too late for time-sensitive answers; (C) time-sensitive answers wait for as long as the outage lasts; (D) another user's answer may be wrong for this user, and may leak data. *Domain 2, Integration Resilience. Read:* [30.4 Errors by class: retry, fall back or fix](https://agentfactory.panaversity.org/building-ai-workers/shipping-claude-applications/errors-by-class/)

**21. B.** Generation samples tokens, so output varies; reliable systems check structure and values rather than exact wording. (A) the values match, so the input was read the same way; (C) sampling is normal behaviour, not a fault; (D) caching affects cost and speed, not the output's wording. *Domain 5, Generation Mechanics and Model Options. Read:* [29.1 Tokens, context windows and why output varies](https://agentfactory.panaversity.org/building-ai-workers/model-selection-and-cost/tokens-and-why-output-varies/)

**22. C.** The output limit is a ceiling on generation; billing follows the tokens actually produced. (A) output is billed by tokens generated, not by the cap; (B) the limit doesn't ask for length; (D) the cap is a ceiling, not a reservation that is billed. *Domain 5, Generation Mechanics and Model Options. Read:* [29.1 Tokens, context windows and why output varies](https://agentfactory.panaversity.org/building-ai-workers/model-selection-and-cost/tokens-and-why-output-varies/)

**23. A.** The key stays on a server the company controls; the client talks to that server, which applies its own checks and limits. (B) the app carries everything needed to decrypt it; (C) every user then holds the company's key; (D) anyone with the app can still rebuild the key. *Domain 2, Application Boundary and Surface Behavior. Read:* [30.2 What crosses the application boundary](https://agentfactory.panaversity.org/building-ai-workers/shipping-claude-applications/what-crosses-the-boundary/)

**24. D.** The same agent runs outside the app non-interactively, with permissions scoped to the job. (A) the job depends on one person's machine and access; (B) far wider than the job needs; (C) nobody is there to approve prompts, and it isn't a repeatable job. *Domain 3, Claude Code Operation. Read:* [12.7 The same agent outside the app](https://agentfactory.panaversity.org/building-ai-workers/agentic-coding/outside-the-app/)

**25. B.** Use code-based checks wherever the right answer is exact; a model judge is for what code can't check. (A) code checks exact values exactly, and for free; (C) then nothing anchors the score; (D) averaging a judge doesn't make exact checks exact. *Domain 4, Evaluation Design. Read:* [24.4 LLM-as-judge: a rubric and a separate model](https://agentfactory.panaversity.org/building-ai-workers/evaluating-ai-workers/llm-as-judge/)

**26. A.** A subagent gets its own context, its own instructions and a narrow tool set, and hands back only what the parent needs. (B) the main agent still reads and reasons over all of it first; (C) the main agent still does the work in its own context; (D) floods the main context with log text. *Domain 1, Agent SDK Construction and Hooks. Read:* [27.4 What a subagent gets, and what it hands back](https://agentfactory.panaversity.org/building-ai-workers/agent-architecture/what-a-subagent-gets/)

**27. C.** Compare prompts on the same golden set with the same scoring, so the difference is in the prompt, not the cases. (A) slow, noisy, and tests on customers; (B) hand-picked cases and impressions aren't a measure; (D) the model's opinion of a prompt isn't a measure of results. *Domain 4, Evaluation Design. Read:* [24.2 Golden sets, written with the expert](https://agentfactory.panaversity.org/building-ai-workers/evaluating-ai-workers/golden-sets/)

**28. D.** Pin versions in production and change them as a tested release, like any other dependency. (A) users find the problem the team should have caught; (B) production would still change without being tested; (C) finds the drop after users are hit, and an alias can't be rolled back to an old version. *Domain 2, Configuration and SDLC Integration. Read:* [21.13 How do I keep the loop working next month?](https://agentfactory.panaversity.org/building-ai-workers/agent-loop-by-hand/versions-models-and-keys/)

**29. C.** Done is checked against the world, not the agent's word: verify the artifact exists and is valid. (A) still trusts the summary's text; it never checks the files; (B) judging the summary doesn't check the files; (D) a request doesn't verify anything. *Domain 1, Agent Pattern Diagnosis. Read:* [23.16 Who checks the work when nobody is watching?](https://agentfactory.panaversity.org/building-ai-workers/hosted-agents/loops-check-feedback-and-stop/)

**30. B, D.** A judge needs a specific rubric and calibration against human labels before its scores are trusted. (A) shares the feature's blind spots; (C) a request doesn't define what to check. *Domain 4, Evaluation Design. Read:* [24.5 Calibrating the judge against human labels](https://agentfactory.panaversity.org/building-ai-workers/evaluating-ai-workers/calibrating-the-judge/)

**31. A.** One model, many surfaces: the core is shared, and each surface's adapter handles what that surface allows. (B) three copies drift apart and triple the maintenance; (C) the model can't reliably tell which surface it is serving; (D) the team's own surfaces still need shaping. *Domain 2, Application Boundary and Surface Behavior. Read:* [30.1 One model, many surfaces](https://agentfactory.panaversity.org/building-ai-workers/shipping-claude-applications/one-model-many-surfaces/)

**32. B.** The application owns the boundary: it validates what comes back and decides what to show when it isn't usable. (A) the model can still refuse or drift, and the page still breaks; (C) zero temperature doesn't prevent refusals or format drift; (D) a refusal or free text isn't a cut-off; a larger limit changes neither. *Domain 2, Application Boundary and Surface Behavior. Read:* [25.10 Defensive parsing: refusals, truncation and free text](https://agentfactory.panaversity.org/building-ai-workers/prompts-and-structured-output/defensive-parsing/)

**33. A.** Each stop reason calls for its own handling; a paused turn is continued, not treated as done or failed. (B) throws away the work done so far; (C) the turn was paused, not finished; (D) the run can simply be continued. *Domain 4, Failure-Mode Diagnosis. Read:* [21.3 How does my code know why the model stopped?](https://agentfactory.panaversity.org/building-ai-workers/agent-loop-by-hand/one-turn-request-response-and-stop-reason/)

**34. D.** Claude in CI runs on every change with the least access a review needs, so the review is consistent and recorded. (A) manual, easily skipped, and leaves no consistent record; (B) problems are found long after they shipped; (C) runs only where installed, can be skipped, and posts nothing on the pull request. *Domain 2, Configuration and SDLC Integration. Read:* [30.7 Claude in CI and the release pipeline](https://agentfactory.panaversity.org/building-ai-workers/shipping-claude-applications/claude-in-ci/)

**35. C.** For long inputs, put the document first and the question last, with clear tags around the document. (A) may cut the part that holds the answer; (B) still leaves the question far from where the answer is needed; (D) doesn't change how the prompt is laid out. *Domain 6, Prompt Revision. Read:* [25.2 System or user: where an instruction goes](https://agentfactory.panaversity.org/building-ai-workers/prompts-and-structured-output/system-or-user/)

**36. B.** Where the path is known, code runs it; a model is called only where judgement is needed. (A) a prompt can't guarantee the order a regulated process needs; (C) adds agents to steps that need no judgement at all; (D) the checks are deterministic and belong in code, not in a model's reply. *Domain 1, Architecture and Runtime Selection. Read:* [27.1 Workflow or agent](https://agentfactory.panaversity.org/building-ai-workers/agent-architecture/workflow-or-agent/)

**37. C.** Design schemas so "unknown" is a valid answer; a schema that forces a value invites invention. (A) length doesn't stop invention; (B) a default looks like a real value downstream; (D) more required fields push more invention. *Domain 6, Structured Output and Defensive Parsing. Read:* [25.7 Structured outputs: a schema on the response](https://agentfactory.panaversity.org/building-ai-workers/prompts-and-structured-output/structured-outputs/)

**38. A, D.** Least privilege limits what the agent's credentials and tools can do, not what it is asked to do. (B) the owner account can still change everything; (C) recovery isn't least privilege. *Domain 7, Deterministic Guardrails and Least Privilege. Read:* [28.4 Least privilege for tools, data and network](https://agentfactory.panaversity.org/building-ai-workers/guardrails-and-agent-security/least-privilege/)

**39. A.** Harder multi-step reasoning benefits from thinking or higher effort, at some cost in time and tokens. (B) randomness doesn't add careful reasoning; (C) cuts the reasoning short; (D) less room makes missed steps likelier. *Domain 5, Generation Mechanics and Model Options. Read:* [29.2 Thinking and effort](https://agentfactory.panaversity.org/building-ai-workers/model-selection-and-cost/thinking-and-effort/)

**40. C.** Runtime choice starts from hard constraints such as where data may be processed; convenience comes after. (A) tool count doesn't decide where the data may be processed; (B) familiarity doesn't meet the client's requirement; (D) cost can't outweigh a hard requirement on where data lives. *Domain 1, Architecture and Runtime Selection. Read:* [23.17 Which extras are worth their cost, and where should the worker run?](https://agentfactory.panaversity.org/building-ai-workers/hosted-agents/patterns-and-when-to-host-it-yourself/)

**41. B.** Citations tie each claim to a passage, and code checks the citation is real. (A) in the prompt doesn't mean every sentence is supported; (C) matches found afterwards may not be what the model used; (D) a title doesn't locate the supporting passage. *Domain 6, Grounding and Source Citation. Read:* [25.9 Validate before downstream code uses it](https://agentfactory.panaversity.org/building-ai-workers/prompts-and-structured-output/validate-before-use/)

**42. D.** Plan before you act: review the approach first, then let the agent make the changes. (A) still no plan for the whole refactor; (B) it then can't make the approved changes either; (C) guides how it edits, but it still edits at once with no plan to approve. *Domain 3, Claude Code Operation. Read:* [12.3 Permissions, and plan before you act](https://agentfactory.panaversity.org/building-ai-workers/agentic-coding/permissions-and-plan/)

**43. A.** The conversation is an array you own: each request carries every turn the model should see. (B) caching doesn't store a conversation for you; (C) the model can't remember turns it was never sent; (D) the window is large; nothing earlier was sent. *Domain 2, Messages API Mechanics. Read:* [21.5 Who remembers the conversation?](https://agentfactory.panaversity.org/building-ai-workers/agent-loop-by-hand/the-conversation-is-an-array-you-own/)

**44. B.** Examples teach a pattern the instructions don't convey; choose varied ones that include the hard case. (A) emphasis rarely fixes a pattern the model hasn't been shown; (C) discards what already works for most inputs; (D) a steady wrong label is still wrong; the model hasn't been shown the pattern. *Domain 6, Prompt Revision. Read:* [25.4 Zero, one or many examples](https://agentfactory.panaversity.org/building-ai-workers/prompts-and-structured-output/zero-one-or-many-examples/)

**45. D.** Defensive parsing handles refusals, truncation and free text before treating a response as data. (A) turns a refusal into fake data; (B) it may keep refusing, and the refusal is information; (C) downstream code acts on nothing. *Domain 6, Structured Output and Defensive Parsing. Read:* [25.10 Defensive parsing: refusals, truncation and free text](https://agentfactory.panaversity.org/building-ai-workers/prompts-and-structured-output/defensive-parsing/)

**46. C.** A fixed failure becomes a regression case, so it is checked on every change. (A) nothing checks it stays right after later changes; (B) the same wrong answer is still possible after a change; (D) manual checks get skipped. *Domain 4, Evaluation Design. Read:* [25.6 Revising from a failing regression case, and keeping it closed](https://agentfactory.panaversity.org/building-ai-workers/prompts-and-structured-output/revising-from-a-failing-case/)

**47. A.** Errors by class: transient ones are retried; errors that need a fix, like a bad key, fail fast and alert. (B) the key is wrong everywhere; (C) the error is about the key, not the model; (D) an invalid key stays invalid; only a fix helps. *Domain 2, Integration Resilience. Read:* [21.9 A call failed. Do I fix it, or try again?](https://agentfactory.panaversity.org/building-ai-workers/agent-loop-by-hand/when-the-loop-goes-wrong/)

**48. C.** Defences are tested like any feature: an injection set that runs on every change. (A) generic jailbreaks aren't this system's documents, and one run doesn't test later changes; (B) reviewing the prompt doesn't test the system; (D) its answer about itself isn't a test of its behaviour. *Domain 7, Prompt Injection and Jailbreak Defense. Read:* [28.3 Layers of defense that keep the agent working](https://agentfactory.panaversity.org/building-ai-workers/guardrails-and-agent-security/layers-of-defense/)

**49. B.** Release planning treats a model change as a tested release, scheduled ahead of the deadline. (A) newer isn't the same as passing your tests; (C) users become the test suite; (D) the switch still happens untested, on the provider's schedule. *Domain 5, Model Tier Selection and Release Planning. Read:* [29.5 Release planning](https://agentfactory.panaversity.org/building-ai-workers/model-selection-and-cost/release-planning/)

**50. D.** The stop reason tells code why the model stopped; max_tokens means the answer was cut off and must not be used as complete. (A) the limit, not the model, ended the response; (B) the same limit cuts off the same long answer; (C) the code still treats a cut-off answer as complete. *Domain 2, Messages API Mechanics. Read:* [21.3 How does my code know why the model stopped?](https://agentfactory.panaversity.org/building-ai-workers/agent-loop-by-hand/one-turn-request-response-and-stop-reason/)

**51. C.** Memory outside the window, such as a progress file, carries state across sessions without filling the context. (A) reloads all the bloat into the new session; (B) the context fills and drifts long before three days; (D) a growing prompt isn't a record of decisions and progress. *Domain 6, Context Management for Long-Running Sessions. Read:* [26.6 Memory outside the window, scoped per person and company](https://agentfactory.panaversity.org/building-ai-workers/context-engineering/memory-outside-the-window/)

**52. A.** Name the failure by its layer: here the integration worked and the model's use of the context failed. (B) the trace shows retrieval worked; (C) the trace shows the right text was retrieved; (D) the text arrived; the model ignored it. *Domain 4, Failure-Mode Diagnosis. Read:* [24.8 Integration layer or model output](https://agentfactory.panaversity.org/building-ai-workers/evaluating-ai-workers/integration-layer-or-model-output/)

**53. B.** Grounding means answering from sources, citing them, and abstaining when they don't cover the question. (A) irrelevant documents make ungrounded answers likelier; (C) that is what produces confident made-up answers; (D) fewer weak documents, but with none returned the model still answers from training. *Domain 6, Grounding and Source Citation. Read:* [19.15 What if the policies do not answer the question?](https://agentfactory.panaversity.org/building-ai-workers/business-data-and-retrieval/answers-that-cite-or-abstain/)

**54. B, D.** Read the usage report: flat requests with rising input point at prompt size or lost caching. (A) requests stayed flat; (C) output tokens are not what rose. *Domain 5, Cost Diagnosis and Optimization. Read:* [29.6 Reading a usage report](https://agentfactory.panaversity.org/building-ai-workers/model-selection-and-cost/reading-a-usage-report/)

**55. A.** A leaked key is revoked and replaced at once; deleting the commit doesn't un-leak it. (B) the leaked key keeps working until then; (C) anyone who copied it already has it; (D) it may have been copied during that hour, and history may keep it. *Domain 7, API Key and Credential Handling. Read:* [23.13 What keeps a leaked key from working forever?](https://agentfactory.panaversity.org/building-ai-workers/hosted-agents/keys-that-expire-and-no-keys-at-all/)

**56. C.** Caching matches an exact prefix; put stable content first and changing content after it. (A) the timestamp changes, so that prefix never matches; (B) every request still starts with different text; (D) length isn't the problem; the changing start is. *Domain 5, Cost Diagnosis and Optimization. Read:* [29.7 Caching by how often content changes](https://agentfactory.panaversity.org/building-ai-workers/model-selection-and-cost/caching-by-how-often-content-changes/)

**57. D.** Quantify the saving: pay for the output the product uses, and set limits that match it. (A) still pays for the 220 words nobody sees; (B) a larger tier costs more per token; (C) output is generated per request; the waste is its length. *Domain 5, Cost Diagnosis and Optimization. Read:* [29.9 Token budgets, and quantifying a saving](https://agentfactory.panaversity.org/building-ai-workers/model-selection-and-cost/token-budgets-and-a-saving/)

**58. C.** Repeated identical tool calls usually mean the tool's result doesn't tell the agent what happened or what to do next. (A) a lower limit stops the loop without fixing why it loops; (B) length is not the cause; the agent can't read the outcome; (D) a bigger model may loop too if the result is unclear. *Domain 1, Agent Pattern Diagnosis. Read:* [27.6 Diagnosing a misbehaving agent](https://agentfactory.panaversity.org/building-ai-workers/agent-architecture/diagnosing-a-misbehaving-agent/)

**59. A.** Each task has a binding constraint; tiers are chosen per task by measuring quality against latency and cost. (B) public scores don't measure these tasks or their constraints; (C) it misses the router's latency and cost constraint; (D) the report's quality need is ignored. *Domain 5, Model Tier Selection and Release Planning. Read:* [29.4 The binding constraint, and writing the justification](https://agentfactory.panaversity.org/building-ai-workers/model-selection-and-cost/the-binding-constraint/)

**60. D.** A token is checked for this server: signature, issuer, expiry and audience, and never passed through. (A) anyone can make a long string; (B) passing a token on is a known anti-pattern; (C) a name in a request is easy to fake. *Domain 8, MCP Server Development and Integration. Read:* [18.6 Is this token real, and is it for this connector?](https://agentfactory.panaversity.org/building-ai-workers/securing-connectors/a-token-made-for-one-door/)

**61. B.** Layered defence: mark untrusted content, and gate consequential actions in code with approval, so injected text can't trigger them. (A) trivially rephrased, and blocks real mail; (C) harder is not impossible, and the send is still unguarded; (D) helps, but a prompt alone can be overridden. *Domain 7, Prompt Injection and Jailbreak Defense. Read:* [28.2 Prompt injection and jailbreaks](https://agentfactory.panaversity.org/building-ai-workers/guardrails-and-agent-security/prompt-injection-and-jailbreaks/)

**62. C, D.** Configuration travels as one reviewed source, and a change must pass its tests in CI before it ships. (A) a review helps, but the copies still drift and nothing runs the tests; (B) relies on people to keep five copies the same, and adds no test. *Domain 2, Configuration and SDLC Integration. Read:* [30.5 Configuration that travels](https://agentfactory.panaversity.org/building-ai-workers/shipping-claude-applications/configuration-that-travels/)

**63. A.** Hooks run deterministically at points in the agent's work; instructions and skills depend on the model. (B) an instruction can be forgotten; a hook always runs; (C) it runs only when the model decides to use it; (D) depends on people remembering. *Domain 3, Claude Code Customization and Extension. Read:* [28.7 Guardrails in Claude Code settings, the Agent SDK and Managed Agents](https://agentfactory.panaversity.org/building-ai-workers/guardrails-and-agent-security/guardrails-in-each-place/)

**64. B.** Live data and actions in another system need a connector; a skill carries know-how, not access. (A) a skill can't reach the live CRM; (C) the model can't call an API it has no tool for; (D) stale, and it can't create tasks. *Domain 8, Capability Mechanism Selection. Read:* [17.5 When is a connector worth writing?](https://agentfactory.panaversity.org/building-ai-workers/connectors-and-mcp/built-in-custom-skill-or-connector/)

**65. A.** Independent, non-urgent items suit a single call each, sent as a batch at lower cost; no agent loop is needed. (B) one judgement per email needs no agent loop, and the loop adds cost and risk; (C) twelve calls per email where one would do; (D) the context fills with unrelated emails, and nothing needs to be remembered. *Domain 1, Architecture and Runtime Selection. Read:* [29.8 Realtime or batch](https://agentfactory.panaversity.org/building-ai-workers/model-selection-and-cost/realtime-or-batch/)

**66. B.** Clear instructions state the constraint itself, such as length and sections, rather than conflicting adjectives. (A) moving them doesn't make them clear; (C) emphasis doesn't resolve the contradictions; (D) an example helps, but the contradictory pairs still pull the output different ways. *Domain 6, Prompt Revision. Read:* [25.3 Clear instructions and output constraints](https://agentfactory.panaversity.org/building-ai-workers/prompts-and-structured-output/clear-instructions-and-output-constraints/)

**67. C.** Project-scoped configuration travels with the repository, so every developer gets the same servers. (A) drifts between people, and new joiners miss it; (B) instructions don't configure a connection; (D) each person runs it once, so later changes to the server never reach them. *Domain 3, Claude Code Customization and Extension. Read:* [17.11 How do you connect it in your own coding agent?](https://agentfactory.panaversity.org/building-ai-workers/connectors-and-mcp/both-ai-vendors/)

**68. D.** When the model asks for several tools in one turn, every result goes back together in the next user message, each keyed to its tool use id. (A) the ids are how each result is matched to its request; (B) it hides the bug and slows every run down; (C) results belong in the next user message, as tool result blocks. *Domain 2, Messages API Mechanics. Read:* [21.4 What do I send back after I run a tool?](https://agentfactory.panaversity.org/building-ai-workers/agent-loop-by-hand/running-the-tools-and-sending-back-the-results/)

**69. D.** Deterministic guardrails enforce limits in code at the point of action; prompts can't guarantee them. (A) finds the breach after the money has moved; (B) still relies on the model obeying; (C) a prompt asks; it can't refuse a call. *Domain 7, Deterministic Guardrails and Least Privilege. Read:* [28.6 Fail closed](https://agentfactory.panaversity.org/building-ai-workers/guardrails-and-agent-security/fail-closed/)

**70. A.** A subagent gets only what its brief gives it; anything it needs must be in the hand-off. (B) the writer never received the right name to follow; (C) subagents don't inherit the parent's conversation at all; (D) each subagent's context is separate. *Domain 1, Agent Pattern Diagnosis. Read:* [27.4 What a subagent gets, and what it hands back](https://agentfactory.panaversity.org/building-ai-workers/agent-architecture/what-a-subagent-gets/)
