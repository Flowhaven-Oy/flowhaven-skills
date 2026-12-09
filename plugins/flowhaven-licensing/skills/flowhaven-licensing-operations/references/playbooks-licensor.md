# Operations playbooks for licensors

## 1. Map the licensing process and find the delays

- **Inputs:** how work happens today, by stage; volumes; any dates you can export.

**Steps**
1. Use the 9 stages as columns and the six teams as lanes (process map template).
2. For each stage write: trigger, steps, owner, tools, output, handoff to whom.
3. Measure: volume per month, cycle time, wait time between handoffs, rework (rounds, corrections).
4. Mark the 10 known breaking handoffs (fundamentals workflow) and score each: is it structured data or a document or email?
5. Rank problems by cost: time lost × volume, plus risk (double licensing, royalty leakage).
6. Pick the top three fixes; assign owners and dates; measure again after 60 days.

**Output:** process map, problem ranking and an improvement plan.

## 2. Assign ownership with a RACI

- **Steps:** list the 9 stages and key steps; mark Responsible, Accountable, Consulted, Informed per team (template); resolve any step with no accountable owner or two; publish it.
- **Output:** RACI table.

## 3. Set data standards

- **Steps:** define master data and one ID for each: properties and assets, partners (licensees, agents, manufacturers, retailers), agreements, categories (a shared category taxonomy with levels), territories (use ISO country codes), channels, SKUs (licensee SKU mapped to the approved product ID), currencies; write the data dictionary (template); decide who can create or change each type; run a monthly data quality check.
- **Output:** data dictionary, taxonomy and data ownership rules.

## 4. Choose and roll out a licensing system

- **Inputs:** process map, volumes, current tools, budget, IT constraints.

**Steps**
1. Write requirements by stage using the system requirements checklist (agreements and rights, approvals, partner portal, royalties and guarantees, reporting, integrations, security, AI readiness).
2. Weight requirements: must, should, could.
3. Evaluate options with scripted demos built from your own scenarios (a real royalty report, a real submission, a rights check), not generic demos.
4. Check references from organizations of similar size and property types.
5. Build the business case: hours saved by stage from your volumes, leakage recovered, risk reduced; label estimates.
6. Plan the rollout: phase by stage (often agreements and rights first, then approvals, then royalties), train, set adoption measures.

**Output:** requirements matrix, evaluation scorecard, business case, rollout plan. Stay vendor neutral.

## 5. Migrate from spreadsheets

- **Steps:** inventory every source (sheets, folders, email templates); decide what migrates (active agreements and rights, open approvals, guarantee positions, recent reports) and what is archived; cleanse (duplicates, names to IDs, categories to taxonomy); map fields; load a pilot property; verify totals (guarantees, royalties, counts) against the source; fix and load the rest; freeze old files read-only.
- **Output:** migration checklist completed and a verification report.

## 6. Build reporting and performance packs

- **Stage:** all, especially 9. Prevents handoff 10.
- **Steps:** start from the leadership KPI list (`flowhaven-licensing-leadership`); define each metric from the data standards; automate from the system of record; publish on a fixed day; add commentary and actions; retire manual packs.
- **Output:** performance pack template and a publishing calendar.

## 7. Onboard licensees at scale

- **Steps:** standard onboarding kit (with commercial); one checklist per partner; portal or shared access set up; first-90-day milestones tracked; a monthly onboarding cohort call for small partners.
- **Output:** onboarding tracker.

## 8. Use AI in licensing work safely

- **Principle:** AI proposes, a person confirms. AI can read, summarize, check and draft. A person decides, changes records and sends anything to partners.
- **Steps:** list use cases (template), such as answering questions about agreements, pre-checking royalty reports, summarizing submissions, drafting partner messages and building dashboards; classify the data each uses (public, internal, partner confidential, personal); check your AI policy and partner agreements for restrictions on AI processing; prefer read-only access to start; pilot in a sandbox or with test data; log what AI suggested and what a person confirmed; review quarterly.
- **Output:** AI use case register with data class, safeguards and owner.
