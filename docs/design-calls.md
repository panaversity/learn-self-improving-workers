# Be the architect, not Claude's orchestrator

A learner in the first bootcamp put the problem in one line: "right now Claude is brainstorming instead of students." If the bootcamp makes the decisions and Claude builds them, you end up orchestrating Claude: pasting prompts, approving plans and checking tests. That is useful, but it isn't what a client pays an FDE for. Be the **architect**: you decide the shape of the system and the choices inside it, and Claude builds what you decided.

Claude writes most of your code. That is the point of this bootcamp, and it is how FDEs work now. But if the bootcamp also makes every design decision, and Claude builds it, there is nothing left for you to decide. You would finish 28 steps able to follow a plan, not make one. A client pays an FDE for judgement: choosing between sound options, saying why, and standing behind the choice when it is questioned.

So every decision in this bootcamp is one of three kinds, and you should always know which one you are looking at.

## Rails, defaults and design calls

| Kind | Who decides | What you do | Examples |
| --- | --- | --- | --- |
| **Rail** | Fixed by the bootcamp, because getting it wrong hurts a client | Keep it, and be able to explain why it is there | The company comes from the sign-in, never from input; forced row-level security; one session, one person, one company; every governed action goes through the action layer; the worker never approves; supplier text is data; every run has a budget; memory never overrides policy |
| **Default** | Suggested by the bootcamp, so you have somewhere to start | Keep it or change it. If you change it, write why, and the step's tests must still pass | The tech stack in `AGENTS.md`, file and folder names, the tool names in a prompt, the order of the build |
| **Design call** | **You** | Think it through yourself first, let Claude challenge you, decide, and defend it | Marked **Your design call** in the step's Build it section |

The rails are listed in `AGENTS.md` under **Multi-tenancy** and **Safety rules for the worker**. They are fixed because a mistake there leaks one company's data to another, moves money without approval, or lets a lesson nobody tested change the worker. You still need to understand each one well enough to defend it.

When a step is about a technology (Durable Objects in step 20, Workflows in step 11), using that technology is the point of the step. Your design call is how you use it.

## Your architecture, from step 3

An architect owns the whole shape, not one choice at a time. In step 3, before Claude builds the connector, you write `ARCHITECTURE.md` yourself: a diagram of the parts (the worker, the MCP connector, Neon, and later the portal, the inbox and the action layer), which part may call which, where a run's company comes from, and a few boundary rules in plain words (for example, "only the connector touches the database"). Claude checks it against the rails but doesn't rewrite it, and follows it from then on. Every design call that changes the shape updates it. In step 12 you add the action layer's boundaries and a check in CI that fails any change that crosses one, because when coding agents write most of the code, nobody reads every line: the architecture you own is the control.

## How to make a design call

1. **Think first, without Claude.** Write the question in the Decisions table of the step's `NOTES.md`, at least two ways to answer it, the one you choose and why. Ten minutes with the book lesson and the official docs is enough. Don't ask Claude first: the first answer you see is the one you will keep. Then commit it in GitHub Desktop (`step-NN: design call`) before you ask Claude anything about it. Your history then shows the grader, and you, that the decision came first.
2. **Let Claude challenge you, not answer for you.** The step gives you a prompt that asks Claude for the options you missed, what each costs, how your choice could fail for Stockroom, and the one question most likely to change your mind. Claude is told (in `AGENTS.md`) never to make the call for you.
3. **Decide.** Keep your choice or change it. Either is fine. If you change it, don't rewrite your first entry: add a new dated row saying what changed, what made you change it, and who decided. Claude records your final choice and builds it.
4. **Defend it.** The grader reads the Decisions table, and at a milestone you explain one design call in your project defence.

## The Decisions table

Every step's `NOTES.md` has a Decisions table. List the step's design call and any other choice that matters: a default you changed, a suggestion from Claude you accepted, a rail you had to work around. A committed design call is one of the three gates in [SUBMITTING.md, section 9](../SUBMITTING.md#9-how-each-step-is-graded): a step without one is returned as incomplete, whatever its score.

```markdown
## Decisions

| Decision | Options I considered | Who decided | Why | What would change it |
| --- | --- | --- | --- | --- |
| Which actions need a person's approval (design call) | Every action; only payments over a threshold; payments over a threshold plus every credit | Me | Credits are rare but easy to abuse with a forged supplier form, so every credit gets a person; payments under 50,000 for a known supplier are low risk | A review desk error rate above 2% on unapproved payments |
| Idempotency key | Invoice id; hash of invoice and action | Claude's suggestion I accepted | The same invoice can need two different actions | Never, unless the action list changes |
| Forced row-level security on ledger tables | (none) | Rail | One company must never see another's ledger | Never |
```

For **Who decided**, write one of: **Me**, **Rail**, **Default I kept**, or **Claude's suggestion I accepted**. Be honest. Accepting a good suggestion is fine, and saying so is part of being a professional. But the step's design call must say **Me**, with options you actually weighed.

## How it is graded

- The rubric in [SUBMITTING.md](../SUBMITTING.md#9-how-each-step-is-graded) gives a point in every step for **Own decisions**: the design call is yours, the table shows what you weighed and rejected, and the code builds what you chose.
- Each [project defence](../SUBMITTING.md#10-defend-your-project) includes one decision you made yourself.
- In the step 25 capstone you write your own briefs for each part, so every decision is a design call.
- The exam steps (26 to 28) aren't graded out of 10, but each still has a design call: where your revision starts, your revision plan, and whether and when to book the exam. The evidence decides, and you decide what it means.

This is the same habit as [taking charge of your own learning](take-charge-of-your-own-learning.md): if you can't explain why it is built this way, you haven't learned it yet.

---

[Back to the bootcamp README](../README.md) · [The Panaversity AI Method](panaversity-ai-method.md)
