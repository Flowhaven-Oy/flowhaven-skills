# Changelog

## Repository (December 2026): connection guide tested

- The connection guide was walked through in a production Flowhaven org, up to registering Claude as an agent. It now uses the read-only **SObject Reads** MCP server instead of SObject All, copies the server URL from Salesforce, makes the permission set required, and shows the read-only scope settings step by step. The Agent ID and client secret go into Claude's connector.

## Repository (December 2026): connection guide

- [Connect Claude to your Flowhaven org](docs/connect-claude-to-flowhaven.md) now follows Salesforce's new flow: register Claude as an agent in the Headless Toolkit app instead of creating an External Client App by hand, which Salesforce no longer allows for MCP. Covers preparing the org, usage-based billing in production, Agent Actions, the new MCP server names and moving an existing External Client App before 8 December 2027.
- Admin guardrails, pilot playbook and SECURITY.md updated to match. The skills are unchanged.

## flowhaven-licensing 1.1.0 (December 2026)

Adds five skills, so the plugin now covers all 8 areas of licensing work.

- `flowhaven-licensing-strategy`: licensability, category and territory priorities, licensee portfolio and exclusivity, business case, market sizing method.
- `flowhaven-licensing-commercial`: target lists, licensee due diligence, pitches, term sheets and deal memos, onboarding, partner reviews, underperforming licensees, renewals.
- `flowhaven-licensing-contracts`: IP planning, agreement abstracts, deal memo checks, rights maps and double licensing checks, obligations calendars, amendments and termination.
- `flowhaven-licensing-operations`: process mapping, RACI, data standards and taxonomy, choosing licensing software, reporting, AI in licensing, onboarding at scale.
- `flowhaven-licensing-leadership`: KPIs with formulas, P&L and budget, board updates, team design and job descriptions, portfolio reviews, agency economics.
- The skills give no market sizes, rates or benchmarks from general knowledge, list no real companies or people as prospects, and keep country law as questions for counsel.
- fundamentals, royalties and brand-assurance are unchanged. Existing installs update from `/plugin`, Marketplaces, flowhaven.

## flowhaven-licensing 1.0.0 (December 2026)

Initial release of the Brand Licensing Skills, a second plugin in this marketplace.

- `flowhaven-licensing-fundamentals`: business model, deal economics, rights, the 9 stage licensing workflow, glossary and deal modeling.
- `flowhaven-licensing-royalties`: royalty report validation, recoupment and shortfall, quarter close, chasing, forecasting and audits.
- `flowhaven-licensing-brand-assurance`: style guides, approval stages, submission review and clear feedback.
- Licensor, licensee and agency playbooks in every skill. No Flowhaven account needed.
- Zips for upload are in `dist/` with updated `SHA256SUMS`. flowhaven-insights is unchanged.

## Repository (December 2026)

- Added the Apache License 2.0 (`LICENSE`). The skill itself is unchanged.

## flowhaven-insights 1.0.0 (November 2026)

Initial release.

- Read-only questions about agreements, minimum guarantees, granted rights, submissions, design approvals and royalty reports in a connected Flowhaven org.
- Org survey on first use: org name, sandbox or production, Flowhaven package check and connected user access.
- Health checks for minimum guarantees, royalty reports and coverage.
- Summaries, tables and dashboards built from query results, with the query basis shown.
- Requests to change data are declined with an offer to draft the record instead.
- Installable from this repository as a Claude plugin marketplace (plugin `flowhaven-suite`), or by uploading the zip.
