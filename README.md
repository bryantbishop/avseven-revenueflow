# RevenueFlow by AVseven

**From agreement to payment.** A portable AI skill for turning emails, spreadsheets, contracts and statements of work into actionable business revenue, verified billing milestones, reminders and invoice-ready records.

RevenueFlow is not specific to any one AI provider, CRM, accounting platform or industry. It uses the open [Agent Skills](https://agentskills.io/) format.

## Start here

- [Universal SKILL.md](revenueflow/SKILL.md): the core workflow; download it or copy its instructions into an AI system.
- [Register template](revenueflow/assets/commission-register.csv): one record per receivable or installment.
- [Invoice preparation template](revenueflow/assets/invoice-summary.md)
- [Calculation conventions and examples](revenueflow/references/register.md)
- [Installation guide](INSTALL.md)

For the full experience, download this repository from **Code → Download ZIP**, extract it, and install the `revenueflow/` folder as directed by your platform. The repository itself is not an installable ChatGPT plugin.

## How to use it

1. Give the AI a commission spreadsheet, client email, signed agreement, or statement of work. Connect a supported app or upload/paste the source manually.
2. Ask it to determine what can be invoiced now, what is conditional or future, and what is already invoiced or paid.
3. Review the calculations and source evidence. Confirm ambiguous payment triggers.
4. Ask it to maintain your revenue register and schedule reminders.
5. If your accounting integration supports invoices, approve the proposed invoice before it is created. Sending an invoice requires separate authorization.

Example prompt:

> Use RevenueFlow to review this consulting agreement, determine which payments are ready to invoice and which depend on future milestones, and prepare a revenue register with follow-up dates. Do not create or send invoices yet.

## Applicable revenue types

| Business | Revenue events |
| --- | --- |
| Real estate | Sale or lease commissions, referrals, installment commissions |
| Consulting | Retainers, project milestones, acceptance and sign-off |
| Construction | Progress payments, approved change orders |
| Sales | Contractual commissions and performance fees |
| Agencies and service businesses | Recurring services, fixed fees and deliverable-based billing |

## Design principles

- One source of truth: the same skill instructions across platforms.
- Source-linked calculations; do not infer missing payment conditions.
- Separate forecast, invoice eligibility, invoiced balances and actual payments.
- Prevent duplicate billings and reminders; preserve existing records.
- No mandatory connectors or credentials bundled with the skill.
- With integrations, use each user's own authorized accounts; without them, produce portable CSV, invoice summaries and calendar-ready dates.

## Version 1.1.0

Evidence-first billing analysis, separate calculation periods and payment installments, proposed invoices that remain pending verification, conflict handling, transaction isolation, and a standalone register schema. The initial cross-platform workflow was exercised in ChatGPT and Claude; v1.1 has structural validation, but fresh platform regression runs and connector execution are still pending. See [the changelog](CHANGELOG.md) and [verification exercises](INSTALL.md).

RevenueFlow does not replace accounting software, review of legal agreements or your professional judgment. Review all billing terms and proposed financial actions. Never upload private client records to this public repository.

## License

[MIT](LICENSE). Contributions and reproducible, anonymized examples are welcome. Do not open issues containing confidential client or financial data.
