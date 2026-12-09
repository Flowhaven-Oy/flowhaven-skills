# Royalties playbooks for licensors

Not accounting or tax advice. Every formula uses the agreement's own definitions.

## 1. Set up the financial schedule for a new agreement

- **Stage:** 5, steps 33 to 34. Prevents handoff 5 (agreement to finance).
- **Inputs:** the agreement abstract (from `flowhaven-licensing-contracts`).
- **Steps:** capture as data: royalty base and allowed deductions (with caps), rates by category, territory and channel, tiers and reset rules, marketing fund, advance and due date, guarantee periods, amounts and instalment dates, carry forward and cross-collateralization rules, reporting frequency and due days, currency and exchange rate rule, late payment interest, audit terms; set up the instalment invoices and reporting reminders.
- **Output:** a financial schedule ready for validation and invoicing.

## 2. Design the royalty report template and calendar

- **Stage:** 8. Prevents handoff 9 (partner to royalty).
- **Steps:** use the report fields in `templates.md`; require line level detail (SKU, category, territory, channel, units, gross sales, deductions, net sales, rate, royalty); provide the template in a fixed format; publish the calendar with due dates; explain zero reports (report even when there are no sales).
- **Output:** template and calendar for the onboarding kit.

## 3. Review a royalty statement before invoicing

- **Stage:** 8, steps 48 to 49.
- **Inputs:** the report, the financial schedule, prior reports, approved product list.

**Steps** (validation checklist in `templates.md`)
1. **Complete and on time:** right period, every agreement and territory covered, signed off.
2. **Arithmetic:** units × price = gross; gross − deductions = net; net × rate = royalty, per line and in total.
3. **Units:** compare with prior periods and with the licensee's plan; unusually round or flat numbers deserve a question.
4. **Prices:** average price per unit within an expected range; very low prices may hide related-party or off-price sales.
5. **Deductions:** within the agreement's cap and types.
6. **Rates and tiers:** correct rate per category and channel; tier step-ups applied once thresholds pass.
7. **Scope:** every line in granted categories, territories and channels.
8. **SKUs:** every SKU approved (hand exceptions to brand assurance).
9. **Currency:** the agreement's exchange rate source and date.
10. **Guarantee:** recoupment and any shortfall or overage (playbook 4).
11. Record exceptions; resolve with the licensee before invoicing, or invoice the undisputed amount and query the rest, per your policy.

**Output:** validation result with exceptions, the corrected royalty due, and queries to the licensee.

## 4. Calculate recoupment, shortfall and overage, then invoice

**Worksheet** (in `templates.md`)
```
Guarantee for period                               G
Paid on account so far (advance + instalments)     P
Earned royalties for period                        E
Total owed for the period                          = max(E, G)
Balance still due at period end                    = max(E, G) − P
   of which royalties earned beyond payments       = max(0, E − P)
   of which shortfall                              = max(0, G − max(E, P))
Recouped                                           = min(E, P)
Unrecouped (paid but not yet earned)               = max(0, P − E)
Overage (earned above the guarantee)               = max(0, E − G)
```
- If P exceeds what is owed, advances and guarantee payments are usually not refundable; follow the agreement.
- Agreements differ on timing: some require royalties beyond payments as they are earned each quarter, others settle at period end. Follow the agreement.
- Apply carry forward and cross-collateralization only if the agreement allows.

**Example:** G = $50,000, P = $30,000 (the advance; no instalments), E = $42,000 at period end. Total owed = max(42,000, 50,000) = $50,000. Balance due = 50,000 − 30,000 = $20,000, made up of $12,000 royalties earned beyond payments and an $8,000 shortfall. Recouped $30,000; overage $0. If scheduled instalments had brought P to $50,000, the balance due would be $0.

**Output:** the worksheet per agreement and the invoice list.

## 5. Run a quarter close

- **Steps:** follow the close checklist in `templates.md`: reports received or chased, validated, invoices raised, guarantee tracker updated, payments matched, accruals for missing reports estimated with finance, exceptions logged, close pack to leadership.
- **Output:** close pack: royalties by partner, category and territory; guarantee position; exceptions; collections.

## 6. Chase late or missing reports

- **Steps:** escalation ladder: reminder before due date; friendly chase at due date + 1 day; firm chase at + 7 with the agreement clause; escalation to commercial at + 14; formal notice through contracts at + 30 (adjust to your agreement and policy). Use the drafts in `templates.md`.
- **Output:** chase list with stage per licensee.

## 7. Forecast royalty income

- **Steps:** per agreement, take the run rate from recent reports, adjust for seasonality and known retail programs; floor at contracted guarantee payments; add weighted pipeline; subtract expiring agreements; compare with budget; explain variance by licensee, category and territory.
- **Output:** forecast table and variance explanation.

## 8. Rank licensees by audit risk and plan audits

- **Stage:** 9, step 53.
- **Steps:** score each licensee on the audit risk scorecard in `templates.md` (size, late or corrected reports, deduction levels, price anomalies, unapproved SKUs, growth that does not match retail evidence, time since last audit, previous findings); pick the top risks that justify audit cost; plan the audit (scope, period, notice per agreement, auditor, documents requested); review findings; agree settlement; feed lessons into validation rules.
- **Output:** ranked list, audit plan, findings log.

## 9. Pay participations to underlying rights owners

- **Steps:** from the rights-in register, compute each participation from the agreed base; prepare statements; pay on schedule; keep the audit trail.
- **Output:** participation statements.
