# Operations templates

## Process map (per stage)

| Stage | Trigger | Key steps | Owner | Tools | Output | Hands off to | Volume per month | Cycle time | Wait time | Rework | Structured or document? |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |

## RACI by stage

| Stage | Leadership | Commercial | Contracts and IP | Brand assurance | Royalties and finance | Operations |
| --- | --- | --- | --- | --- | --- | --- |
| 1. Plan the program | A/R | C | C | C | C | I |
| 2. Protect the IP | I | C | A/R | I | C | I |
| 3. Build brand assets | I | C | I | A/R | I | I |
| 4. Prospect and negotiate | A | R | C | I | C | I |
| 5. Contract | I | A/R | R | I | C | I |
| 6. Develop and approve | I | C | C | A/R | I | I |
| 7. Launch and market | I | R | I | A/R | R | I |
| 8. Report and collect | I | I | I | C | A/R | C |
| 9. Manage and renew | A/R | R | R | C | R | C |

A starting point drawn from the stage owners on the Flowhaven teams page; adjust to your organization. A = accountable, R = responsible, C = consulted, I = informed.

## Data dictionary

| Entity | ID format | Required fields | Owner | Who can create or change | Source of truth |
| --- | --- | --- | --- | --- | --- |
| Property | | | | | |
| Partner | | | | | |
| Agreement | | | | | |
| Category | | | | | |
| Territory | ISO country code | | | | |
| Channel | | | | | |
| Approved product | | | | | |
| Licensee SKU map | | | | | |

## System requirements checklist

| Area | Requirement | Must / should / could | Option A | Option B |
| --- | --- | --- | --- | --- |
| Agreements and rights | Structured terms, rights by category, territory, channel; availability check | | | |
| Approvals | Stages, submissions, feedback, history, turnaround metrics | | | |
| Partner access | Portal for licensees and agents | | | |
| Royalties | Report intake, validation, recoupment and guarantees, invoicing | | | |
| Reporting | Dashboards from live data | | | |
| Integrations | Finance or ERP, CRM, file storage | | | |
| Security and compliance | Access control, audit trail, data protection | | | |
| AI readiness | Safe connection of AI tools with permissions | | | |
| Adoption | Ease of use, training, support | | | |

## Migration checklist

- [ ] Sources inventoried
- [ ] Scope decided (migrate vs archive)
- [ ] Data cleansed and mapped to IDs and taxonomy
- [ ] Field mapping agreed
- [ ] Pilot property loaded
- [ ] Totals verified against source (agreements, guarantees, royalties, counts)
- [ ] Remaining data loaded and verified
- [ ] Old files frozen read-only
- [ ] Users trained; adoption measured

## Performance pack (monthly)

```
Period: <month>
Headline KPIs: <from the leadership KPI dictionary>
By stage: deals signed, submissions and turnaround, reports received and validated, collections
Exceptions: late reports, overdue approvals, guarantee risks, data quality issues
Actions: <owner, date>
```

## AI use case register

| Use case | Team | Data used | Data class | Read or write | Safeguards (person confirms, sandbox, logging) | Policy and agreement check | Owner | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
