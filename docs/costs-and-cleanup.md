# Costs and Cleanup

Unlike Part I, where the user's AI client paid for the model, the worker in this bootcamp calls the model itself, so the bootcamp costs a little money. This guide lists every service, what could cost money, how to keep it small, and what you may delete after a step is graded. Prices change, so check each provider's pricing page before you start, and set your limits first.

## Before step 1

1. **Make a Console workspace for the bootcamp** and set a monthly spending limit on it ([Workspaces](https://platform.claude.com/docs/en/manage-claude/workspaces)). Keep its key in `.env` only.
2. **Note today's prices** for the models you use from [Pricing](https://platform.claude.com/docs/en/about-claude/pricing) in your step 2 prices file, with the date.
3. **Keep every run capped.** From step 2, every run has a dollar cap; from step 5, every hosted session has a budget; from step 14, every company has a monthly budget.

## Services

| Service | Steps | What could cost money | How to keep it small |
| --- | --- | --- | --- |
| Claude API (Messages, Batch) | 1 to 25 | Every model call | Small seed data, prompt caching (step 2), the Batch API for evals (step 8), the cheapest model that meets the target (step 14) |
| Claude Managed Agents | 5 to 25 | Model use in sessions and dreams, and any runtime charges in Anthropic's pricing | A budget on every session, few sessions per test, dreams weekly not daily |
| Cloudflare Workers, Queues, Durable Objects, Workflows, R2 | 3 to 25 | Usage beyond the free allowances | The bootcamp's volumes fit the free plans; delete old steps' Workers and buckets after grading |
| Neon | 3 to 25 | Branches and storage beyond the Free plan | One branch per step from step 3, plus short-lived regression branches in step 19 that are deleted after each run |
| GitHub Actions | 8 to 25 | Minutes beyond the free allowance, and the eval's model calls | Run the full eval on pushes to `main`, and a small subset on other branches |
| Stripe | 23 to 25 | Nothing in test mode | Never use live keys |
| Exam steps | 26 to 28 | Step 27's drills call the API; the sample exam and mocks are free. The CCDV-F exam fee itself ($125 per attempt) is paid at registration | Run each drill on the cheapest tier that shows the behaviour, with a hard cap on calls; no Workers, Managed Agents or Neon branches are needed |

## The eval is the biggest recurring cost

From step 8, every push runs the golden set. Keep it affordable: run it with the Batch API where it fits, cache the fixed start of every request, keep the golden set to the cases that teach something, and record the cost of each eval run in `eval-report.md`, so you see it grow.

## Neon branches

The bootcamp uses one branch per step from step 3 (`step-03` to `step-25`), which is more than Neon's Free plan allows at once. Delete a step's branch as soon as its grade is in, keeping only the step you are working on and the one before it. Regression runs in step 19 on create and delete their own branches, so check none are left behind.

**Why so many branches?** A Neon branch is a full copy of a database, made in seconds without copying the data. Because Claude writes your migrations and can be wrong, each step and each regression run gets its own copy: a bad migration damages only that branch, which is deleted and made again from its parent, and no two runs collide. An idle branch scales to zero, and Neon can delete a branch on its own at a time you set, at most 30 days ahead ([branch expiration](https://neon.com/docs/guides/branch-expiration)). A branch never merges back, so the migration file, not the branch, moves forward. And it copies its parent's data, roles and passwords, so you branch from sample data, never from a client's production data. AWS previewed the same idea for Aurora PostgreSQL in December 2026, and one AWS engineer's [post](https://builder.aws.com/content/3MISi36HkFzQjTRWcLL8kPvDAOf/introducing-database-branching-for-amazon-aurora-postgresql) presents it as a fit for AI agents that work in parallel and make mistakes.

## After a step is graded

You may delete:

- that step's Workers (`lsiw-step-NN-*`), queues, Durable Object namespaces and R2 bucket
- that step's Managed Agents agents, environments, memory stores and vaults
- that step's Neon branch

Keep the last step you submitted live until the bootcamp's grading has finished, and keep your capstone live for your portfolio if you want to demo it.

---

[Back to the bootcamp README](../README.md#what-it-costs)
