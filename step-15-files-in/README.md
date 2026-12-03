# Step 15: Invoices as Files

Real supplier invoices arrive as PDFs, photos and scans, not as tidy rows. In this step the worker takes them in: an uploaded or emailed file is stored in R2 under the company's key, read with Claude's PDF and vision support, and turned into a validated invoice record with a confidence for every field. When the reading is unsure, the worker asks the clerk instead of guessing, and the same invoice sent twice is caught by its fingerprint.

> 🏬 **Stockroom's ask:** Customers forward supplier invoices as PDFs, and some are poor scans. The worker must read them reliably, never guess a total it can't read, and keep the original as evidence for every decision.

## Learn first

- [30.3 Images, documents and the Files API](https://agentfactory.panaversity.org/building-ai-workers/shipping-claude-applications/images-documents-and-files/). How Claude reads an image or a PDF, uploading once and reusing an id, and which faults come from the file.
- [30.2 What crosses the application boundary](https://agentfactory.panaversity.org/building-ai-workers/shipping-claude-applications/what-crosses-the-boundary/). What leaves your systems in a request, what comes back and must be checked, and what is kept.
- [21.2 How do I describe a tool to the model?](https://agentfactory.panaversity.org/building-ai-workers/agent-loop-by-hand/a-tool-is-a-name-a-description-and-a-schema/). What a schema can and can't guarantee, now for extracted fields.
- [21.12 What does each call cost, and how do I pay less?](https://agentfactory.panaversity.org/building-ai-workers/agent-loop-by-hand/tokens-caching-and-what-a-call-costs/). Why a PDF's pages cost tokens, and how to keep that down.
- [31.8 Memory never overrides policy](https://agentfactory.panaversity.org/building-ai-workers/self-improving-ai-workers/memory-never-overrides-policy/). Memory is not evidence; the original document and the business system are.

**Official docs:**

- [PDF support](https://platform.claude.com/docs/en/build-with-claude/pdf-support) and [Files API](https://platform.claude.com/docs/en/build-with-claude/files).
- [Structured outputs](https://platform.claude.com/docs/en/build-with-claude/structured-outputs). The extracted invoice as a schema.
- [Cloudflare R2](https://developers.cloudflare.com/r2/). Storing the originals.

## Why this step matters

Reading documents is where an AP worker is most often wrong in a way that costs money: a misread total, a missed credit line, the same scan sent twice. A worker that guesses when it can't read is worse than one that asks, because a confident wrong number goes straight to the ledger.

## Why this technology in an AI Worker: R2 and Claude's PDF support

- **What it is.** Cloudflare R2 object storage for the original files, and Claude's PDF and vision input to read them.
- **Why an AI Worker uses it.** The original document is the evidence behind every decision, so it is kept, and Claude can read text, tables and scans in one call.
- **What it solves.** Lost originals, brittle template-based parsing, and numbers nobody can trace back to the page.
- **Alternatives.** A dedicated OCR service before the model, a supplier portal with structured data (best when available), or the MCP File Uploads extension once clients support it.

## What you will learn

- Store each file in R2 under `org:<orgId>:...`, with its content hash, so a duplicate is caught
- Read a PDF or image into a validated invoice record, with a confidence and a page reference for each field
- Ask a person when a field is unsure, instead of guessing
- Check every extracted record against its purchase order before it becomes an invoice
- Measure extraction on a golden set of files, including poor scans
- Make your own design call (when the clerk is asked), defend it against Claude's challenge, and record who decided what

## What you will build

An `/upload` page in the portal and an `invoices@` email route (mocked) that store files in R2 and queue an `extract` job. A Workflow step sends the file to Claude, gets a structured `ExtractedInvoice` with a confidence and page reference per field, validates it with Zod and against the purchase order, checks the hash for duplicates, and either creates the invoice record or asks the clerk in the portal to confirm the unsure fields, with the page shown beside them. A golden set of 20 files, including two poor scans, a duplicate and an invoice with a credit line, joins the eval.

## Key concepts

- **Original as evidence**: The stored file every decision about an invoice can point back to.
- **Field confidence**: How sure the extraction is of each field, which decides whether a person is asked.
- **Page reference**: Where on the document each field was read, so a person can check it in seconds.
- **Content hash**: A fingerprint of the file, which catches the same invoice sent twice.

## Outline

1. Invoices as files
2. Storing originals in R2
3. Reading a PDF into a record
4. Confidence and page references
5. When the reading is unsure
6. Duplicates by fingerprint
7. Measuring extraction

## Prerequisites

- [Step 14](../step-14-cost-and-release-planning/)

## Build it with Claude Code

> 🧭 **Work with the [Panaversity AI Method](../docs/panaversity-ai-method.md).** Read Stockroom's ask and the submission checklist first, paste the prompts below as your brief, then improve, check and commit with the [end-of-step prompt](../docs/panaversity-ai-method.md#a-prompt-for-the-end-of-each-step).

**1. Start a new thread for this step, then copy your step 14 code.**

```text
Copy my step-14 code into step-15-files-in/, skipping README.md, NOTES.md, run.md, eval-report.md, the screenshots, node_modules/, .wrangler/, dist/, traces/, .env and .dev.vars. Rename the Workers and hosted resources to step 15, create a Neon branch step-15 from step-14, and point everything at it. Run all tests and the eval.
```

**2. Plan the files path.**

```text
Read the PDF support, Files API and R2 docs. Plan how an uploaded or emailed invoice file becomes an invoice record: where it is stored (an R2 key starting org:<orgId>:), how duplicates are caught by hash, an ExtractedInvoice schema with a confidence and page reference per field, the threshold below which the clerk is asked, the check against the purchase order, and which Workflow step does each part. Wait for my approval.
```

**3. Your design call: when the clerk is asked.** The rails: the worker never invents a field, everything read from a file is untrusted, and an unsure field goes to a person. Yours: how sure is sure enough. A total may need a higher bar than a supplier's name, so decide the confidence threshold for each kind of field, and what makes two files the same invoice. Think it through yourself first: in the Decisions table of `NOTES.md`, write at least two ways to do it, the one you choose and why, and commit it in GitHub Desktop (`step-15: design call`) before you ask Claude, so your history shows you decided first ([how](../docs/design-calls.md)). Then let Claude challenge you.

```text
Read my design call on when the clerk is asked in NOTES.md. Don't give me your answer. Tell me which sound options I missed, what each option costs and how it could fail for Stockroom, then ask me what my threshold does with a clear scan whose total is handwritten, and the one question most likely to change my mind. When I have decided, record my final choice in the Decisions table, marked "Me", update ARCHITECTURE.md if it changes the shape I drew, and build that choice in the prompts that follow.
```

**4. Build it.**

```text
Add the R2 bucket, the portal /upload page, a mocked email route, and an extract step in the PaymentRun Workflow. Validate every extracted record with Zod and against the purchase order, never invent a field, and send unsure fields to the clerk in the portal with the page beside them. Treat everything read from a file as untrusted supplier text, as in step 13. Write a case event for every file received and every field confirmed.
```

**5. Measure it.**

```text
Generate 20 sample invoice files in evals/files/, including two poor scans, one duplicate and one with a credit line, with the right answer for each field confirmed by me. Add them to npm run eval, report field accuracy, how often the clerk was asked, and the cost per file, and tune the threshold with me. Then write eval-report.md and run.md for one run that started from an uploaded PDF.
```

## Testing targets

- The files golden set, including scans, a duplicate and a credit line
- A test that an unsure field is never written without the clerk

## Submission checklist

Submit through your **fork**, following [SUBMITTING.md](../SUBMITTING.md). ⛔ Do not open a pull request to the bootcamp repo.

- [ ] Your fork is synced with the bootcamp repo
- [ ] All code for this step is in `step-15-files-in/` and pushed to your fork
- [ ] No secrets are committed, and no sample file holds real data
- [ ] Files are stored in R2 under the company's key, and a duplicate file is caught by hash
- [ ] No extracted field is guessed: unsure fields go to the clerk, with a page reference
- [ ] `eval-report.md` reports field accuracy, how often the clerk was asked and cost per file
- [ ] Tenant isolation: one company's files can't be read, listed or extracted by another, and the cross-tenant suite passes
- [ ] `run.md`, `trace.png` and `portal.png` show a run from an uploaded PDF
- [ ] **[Decisions](../docs/design-calls.md):** the Decisions table in `NOTES.md` has this step's design call, marked Me, with the options you weighed and why, committed before the code that builds it, and every other choice that matters, with who decided it
- [ ] **[Reflection](../docs/take-charge-of-your-own-learning.md#after-each-step-reflect):** `NOTES.md` ends with three lines in your own words: what you learned, what was hard and how you got past it, and what you will learn next on your own
- [ ] Tagged `step-15-done` and pushed

## References

- [PDF support](https://platform.claude.com/docs/en/build-with-claude/pdf-support)
- [Chapter 30. Shipping Claude Applications: Files, Surfaces and Resilience](https://agentfactory.panaversity.org/building-ai-workers/shipping-claude-applications/)

---

← [Step 14: Model Selection, Cost and Release Planning](../step-14-cost-and-release-planning/) · [Roadmap](../README.md#roadmap) · [Step 16: Resilience and the Production Release](../step-16-resilience-and-production/) →
