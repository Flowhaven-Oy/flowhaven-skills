# Flowhaven skills for Claude

Claude skills from Flowhaven, the licensing and merchandising platform built on Salesforce.

| Plugin | Skills | For |
| --- | --- | --- |
| `flowhaven-suite` | [flowhaven-insights](#flowhaven-insights) | Teams using Flowhaven: read-only questions about your own org |
| `flowhaven-licensing` | [Brand Licensing Skills](#brand-licensing-skills) | Anyone in licensing: licensors, licensees and agents. No Flowhaven account needed |

## flowhaven-insights

**Read-only.** flowhaven-insights helps you understand and query your Flowhaven org through a Salesforce connector in Claude. Ask about agreements, minimum guarantees, granted rights, submissions, design approvals and royalty reports in plain language, and turn the answers into summaries, tables and dashboards. Claude shows the query behind every number.

## Install

### 1. Connect your org

Follow [Connect Claude to your Flowhaven org](docs/connect-claude-to-flowhaven.md). Start with a sandbox and a read-only user.

### 2. Add the skill

This repository is a Claude plugin marketplace. Pick one way in:

**Claude app (web and desktop).** Open **Customize, Plugins**, choose **Add marketplace** and enter:

```
Flowhaven-Oy/flowhaven-skills
```

Then install the **flowhaven-suite** plugin. On Team and Enterprise plans an Owner can add it once for the whole organization.

**Claude Code.** Run:

```
/plugin marketplace add Flowhaven-Oy/flowhaven-skills
/plugin install flowhaven-suite@flowhaven
```

**Upload instead.** Download `flowhaven-insights-v1.0.0.zip` and `SHA256SUMS` from the [latest release](https://github.com/Flowhaven-Oy/flowhaven-skills/releases/latest), check the zip against the checksum, then upload it under **Customize, Skills**.

### 3. Ask a first question

Start a new chat with the Flowhaven connector on and ask: *"Which Flowhaven org are you connected to?"*

### Updates

New versions are published to this repository. If you installed through the marketplace, update the plugin from Claude. If you uploaded the zip, download and upload the new one.

## Example questions

- Which licensees are behind on their minimum guarantee?
- What is Acme Toys allowed to sell in Germany, and through which channels?
- Which royalty reports for last quarter are still missing?
- Which submissions have been waiting for approval more than 10 days?
- Build a table of MG status for all active agreements, with the query behind each number.

More, grouped by role, in [question-patterns.md](plugins/flowhaven-suite/skills/flowhaven-insights/references/question-patterns.md).

## What v1 does not do

- It does not create, edit, delete or import records.
- It does not approve or reject submissions, validate or invoice royalty reports, or bill installments.
- It does not run Apex, Flows or other automation, change configuration or send email.
- It does not export contacts or personal data in bulk.
- It does not work with Salesforce orgs that don't have Flowhaven installed.

If you ask for a change, Claude offers to draft what the record would contain so you can enter it yourself.

## Brand Licensing Skills

Skills that teach how brand licensing works and help people do the work, for licensors, licensees and licensing agents. They need no Flowhaven account and never connect to your data.

- `flowhaven-licensing-fundamentals`: the business model, deal economics, rights and the licensing workflow; model a deal. Start here.
- `flowhaven-licensing-strategy`: licensability, categories and territories, licensee portfolio, business case.
- `flowhaven-licensing-commercial`: target lists, licensee due diligence, term sheets, onboarding, partner reviews, renewals.
- `flowhaven-licensing-contracts`: agreement abstracts, deal memo checks, rights maps, obligations and renewal calendars.
- `flowhaven-licensing-brand-assurance`: style guides, approval stages, submission reviews and clear feedback.
- `flowhaven-licensing-royalties`: validate royalty reports, calculate recoupment and shortfall, close quarters, plan audits.
- `flowhaven-licensing-operations`: process mapping, data standards, choosing systems, reporting, using AI safely.
- `flowhaven-licensing-leadership`: KPIs, P&L and budget, board updates, team design, portfolio reviews.

Install in Claude Code with:

```
/plugin marketplace add Flowhaven-Oy/flowhaven-skills
/plugin install flowhaven-licensing@flowhaven
```

In the Claude app, add the same marketplace under **Customize, Plugins** and install **flowhaven-licensing**. Already installed? Update from `/plugin`, Marketplaces, flowhaven. Details, example questions, update steps and zip downloads are in the [plugin README](plugins/flowhaven-licensing/README.md).

## Safety

The skill is read-only by design, but the real control is the Salesforce user you connect with. Read [admin guardrails](docs/admin-guardrails.md) before connecting, and see [SECURITY.md](SECURITY.md) for how to report a problem. Running a pilot? See the [pilot playbook](docs/pilot-playbook.md).

## About Flowhaven

Flowhaven is a licensing and merchandising platform built on Salesforce. Learn more at [flowhaven.com](https://flowhaven.com), or see [Flowhaven and AI](https://flowhaven.com/platform/ai).

## Repository layout

```
.claude-plugin/marketplace.json              the marketplace listing
plugins/flowhaven-suite/                     the Flowhaven org plugin
  skills/flowhaven-insights/                 the skill source
plugins/flowhaven-licensing/                 the Brand Licensing Skills plugin
  skills/flowhaven-licensing-*/              the skill sources
docs/                                        setup, guardrails and pilot guides for flowhaven-insights
dist/                                        each skill as a zip, with checksums
```

## License

Apache License 2.0. See [LICENSE](LICENSE).
