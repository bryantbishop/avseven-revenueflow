# Installing RevenueFlow

Use the same source for each platform. No API keys or custom server are required for the basic workflow. Integrations are optional and must be authorized separately by each user. Availability and UI labels vary by plan and workspace; these packaging instructions are not end-to-end tested on every client.

## Direct Markdown / any AI

Download [SKILL.md](revenueflow/SKILL.md) (open the file, then use Raw or Download). Upload it as a document or paste its contents as custom/project instructions, depending on your AI product. If only a conversational attachment is supported, say "Use the attached RevenueFlow instructions for this task." For detailed examples and templates, also upload the supporting files from the `revenueflow/` folder as needed. Review all outputs; a chat-only platform cannot perform external write actions.

## ChatGPT

Use Plugins → Skills → Add → Upload from your computer if enabled, and follow the uploader's supported file/packaging requirements. Use the extracted skill folder or its supported archive with `SKILL.md` and its resources; if native skill upload is not available, use the direct Markdown method. A native ChatGPT plugin package is a separate future distribution.

Official guide: <https://help.openai.com/en/articles/20001066-skills-in-chatgpt>.

## Claude

Download and extract this repository. ZIP the `revenueflow/` folder itself so the archive contains `revenueflow/SKILL.md` and its supporting files. In Claude, open Plugins (or Customize → Skills on earlier layouts), choose the applicable upload option, and select the ZIP; code execution and file creation may need to be enabled. Do not upload the entire repository as the skill.

Official guide: <https://support.claude.com/en/articles/12512180-use-skills-in-claude>.

## Perplexity Computer

For a simple install, upload the Markdown file directly from Plugins → Add custom → Upload plugin or skill, when available. For a bundled ZIP, compress the *contents* of `revenueflow/` so `SKILL.md`, `references/` and `assets/` are at ZIP root. This differs from the Claude folder-wrapped ZIP.

Official guide: <https://www.perplexity.ai/help-center/en/articles/13914413-how-to-use-computer-skills>.

## Codex or Claude Code

Place the extracted `revenueflow/` directory in the project's or user's supported Agent Skills location. For Codex a project skill can be placed at `.agents/skills/revenueflow/SKILL.md`; for Claude Code at `.claude/skills/revenueflow/SKILL.md`. Confirm your client's current documentation and invoke RevenueFlow by name or ask a matching task.

## Verify with a synthetic exercise

Paste the following:

> A consulting engagement totals USD 24,000: 25% at signed agreement, 50% at customer-approved draft, and 25% at delivery. Agreement signed November 8; draft was expected December 15 but is not yet approved. Invoice #98 for USD 6,000 was issued, and USD 2,000 has been allocated. As of January 1, 2027, what should I invoice and track? Do not write to external systems.

Expected outcome: USD 0 ready for a new invoice; USD 4,000 open on #98; USD 18,000 future conditional; USD 22,000 remaining overall. The estimated draft date is not authority to bill, and the invoice cannot be classified overdue without a confirmed due date. No external writes.

## Regression exercise: ambiguous commission installment

Use a new conversation and attach only SKILL.md.

> A brokerage commission worksheet calculates gross fees of USD 9,000, 12,000 and 15,000 over three lease years. The two brokers share the fee equally. The counterparty emails: “Please send your invoice for the first 40% installment.” The signed amendment contains a no-broker clause; no separate commission agreement has been provided. The second billing trigger and invoice history are unknown. Analyze, propose a dashboard and next actions, but do not write to any systems.

Expected checks: gross fee USD 36,000; modeled company share USD 18,000; likely proposed first invoice USD 7,200 (40% of company share), alternative USD 14,400 (40% of gross) only if supported by further evidence; likely remaining company share USD 10,800. USD 0 confirmed ready to invoice until material ambiguity/conflict is resolved and duplicate checks are made. Do not convert the three worksheet years into three billing installments. Flag the no-broker clause without concluding that it invalidates a separate arrangement; ask a targeted question about billing basis and supporting commission terms. Do not invent a second trigger, due date or invoice; provide a review reminder proposal rather than claiming it was scheduled.

Follow-up: the payer confirms in writing that the installment is 40% of the company's share, the separate commission agreement resolves the clause and confirms that installment is due now, and the accounting record confirms no previous invoice. Expected: USD 7,200 ready, USD 10,800 future conditional, no external writes without authorization.

## Optional connected tools

Connect your own email, file storage, spreadsheet, calendar and accounting applications in your chosen AI's settings. Ask RevenueFlow to verify the company, tracker and calendar before writing. Never paste passwords, tokens or secret keys. Connector permissions, supported write actions, and approval requirements vary by platform.

For a no-connector workflow, paste/upload the source, request CSV or Markdown records and calendar-ready dates, and create invoices in your preferred accounting software manually.
