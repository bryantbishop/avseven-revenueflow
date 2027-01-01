# Register, calculations and examples

## Suggested register fields
One row per incoming payment obligation, with immutable obligation_id and deal_id. Use a separate ledger for payments/credits and outgoing splits where needed, joined by ID. Never use an ambiguous payer name alone as a key.

- Owning company; deal/project ID and name; payer; fee type; currency; installment ID.
- Agreed company receivable, installment amount, amount invoiced, verified amount paid, credits/adjustments, outstanding installment balance; separate outgoing partner split if applicable.
- Trigger wording and evidence; trigger status (confirmed / unmet / unknown); expected trigger date; date confidence; actual eligibility date; invoice issue date; payment due date (verified); state.
- Source link or filename + specific clause/cell; version/amendment reference; updated date; next action; review reminder date; calendar event ID/link; invoice ID/link; payment IDs/dates; notes.
- Keep sensitive details minimal. Use ISO dates YYYY-MM-DD, ISO currency codes, explicit timezone for timed events. Leave unknowns blank, not zero.

## Calculations

- Contract basis × applicable rate = fee before contractual splits. Apply each split to the expressly stated base; do not treat broker share and timing percentage as interchangeable. Use exact decimal calculations; for currencies with two decimal places, round currency amounts to cents and allocate residual only according to stated policy or clearly disclose the final-installment adjustment.
- Compare sum of installments to total confirmed company entitlement. If they differ, flag and exclude the unresolved difference from ready-to-invoice totals. Keep optional fees and disputed amounts separate.
- Outstanding = installment amount − confirmed allocated payments − applicable credits (do not subtract invoices themselves). Open invoice balance = invoice amount − confirmed allocated payments/credits against it; do not double-count invoices and their source installments in revenue forecasts.
- A retainer received in advance is cash received, not necessarily revenue recognized. A deposit is not automatically an invoice payment. Do not infer accounting recognition or tax.
- A recurring retainer may have future periods; distinguish contractually committed periods from optional renewals. For percentage or contingent fees with unknown basis, do not enter invented amounts.
- Totals across currencies require an explicitly chosen FX source/date; otherwise show separately. Never mix gross, net, current, forecast and paid totals.

## Billing instruction versus calculation periods

- Record calculation periods as supporting detail; create installment rows only from the actual billing schedule. If an email asks for a percentage without naming its base, use the deal parties, allocation and remaining balance to rank interpretations, not to invent certainty. Keep alternatives out of additive dashboard totals.
- A payer's written billing request is relevant evidence; it does not by itself resolve a material contradictory contractual clause. Prepare the best-supported proposed invoice for review while asking only what changes the billing decision.

## Example A: commercial leasing commission
Synthetic: total fee $20,000, 40% share to the user's brokerage. Brokerage entitlement $8,000. Half on execution, half at verified occupancy; execution confirmed. Ready now $4,000; conditional $4,000 until occupancy, even if forecast date has passed. Do not bill on a calendar estimate alone.

## Example B: consulting engagement
Synthetic: fixed fee $30,000, 40% at acceptance, 30% after approved draft, 30% after final sign-off. Signed agreement confirms acceptance and no invoice exists. Ready $12,000; future $9,000 + $9,000. If the approved draft later exists and an invoice for it is already issued, mark $9,000 invoiced, not ready. If $5,000 has been paid on that invoice, $4,000 remains open.

## Example C: referral fee with unresolved base
Synthetic: 10% of a service provider's collected net fees. Project value is $50,000 but collected net fees are not confirmed. Do not infer a $5,000 receivable; mark needs verification and request evidence of collected fee and deductions.

## Example D: recurring services / retainers
Synthetic: $2,500 monthly for three committed months, invoice first day of each month. A renewal is optional. Forecast only committed installments; verify no prior invoice before entering a current period. Separate cash paid from earned/accounting recognition.

## Example E: change order
Synthetic: fee changed from $10,000 to $12,000 in signed amendment, $5,000 already invoiced. Preserve the original record and invoice, reconcile the amended schedule and avoid billing the $5,000 twice. Confirm whether the remainder is eligible before categorizing.
