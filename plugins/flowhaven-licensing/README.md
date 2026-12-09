# Flowhaven Brand Licensing Skills

Free AI skills that teach how brand licensing works and help people do the work: from how a deal is structured to reviewing a royalty statement or writing approval feedback. Built for licensors, licensees and licensing agents. No Flowhaven account needed, and the skills never connect to your data.

The skills follow the licensing workflow Flowhaven maps in 9 stages and 60 steps, and the roles in Flowhaven's [licensing careers library](https://flowhaven.com/resources/licensing-careers/?utm_source=flowhaven-skills&utm_medium=github&utm_campaign=readme).

## The skills

| Skill | Helps you | Who it is for |
| --- | --- | --- |
| [`flowhaven-licensing-fundamentals`](skills/flowhaven-licensing-fundamentals/) | Understand the business model, deal economics, rights and the workflow; model a deal | Everyone, start here |
| [`flowhaven-licensing-royalties`](skills/flowhaven-licensing-royalties/) | Validate royalty reports, calculate recoupment and shortfall, close quarters, forecast, plan audits | Royalty analysts to heads of licensing finance, licensee accountants, agency royalty administrators |
| [`flowhaven-licensing-brand-assurance`](skills/flowhaven-licensing-brand-assurance/) | Build style guides, design approvals, review submissions, write clear feedback, cut rounds | Brand assurance and product development teams, licensee designers, agency approvals coordinators |

Each skill includes role guides (responsibilities, a typical week, KPIs with formulas, career paths), step by step playbooks for licensors, licensees and agencies, ready-to-use templates, and the pitfalls where licensing programs most often break.

More skills for strategy, leadership, commercial, contracts and operations will follow.

## Install

This plugin is part of the Flowhaven marketplace in this repository.

**Claude app (web and desktop).** Open **Customize, Plugins**, choose **Add marketplace** and enter `Flowhaven-Oy/flowhaven-skills`. Then install the **flowhaven-licensing** plugin.

**Claude Code.** Run:

```
/plugin marketplace add Flowhaven-Oy/flowhaven-skills
/plugin install flowhaven-licensing@flowhaven
```

**Upload instead.** Download a skill's zip and `SHA256SUMS` from the [latest release](https://github.com/Flowhaven-Oy/flowhaven-skills/releases/latest), check the zip against the checksum, then upload it under **Customize, Skills**. Install `flowhaven-licensing-fundamentals` together with any other skill, because the others refer to it for the workflow and deal math.

**Other AI tools.** The skills use the open SKILL.md format. Tools that support it can load the skill folders directly; check your tool's documentation.

## Try asking

- "Explain this licensing deal in plain language and tell me what is missing." (fundamentals)
- "Will Acme Toys earn out a $150,000 guarantee at 10% if they sell $1.2M over three years?" (fundamentals)
- "Check this royalty report before I invoice it." (royalties)
- "Give me a quarter close checklist for royalties." (royalties)
- "Rewrite this approval feedback so the licensee knows exactly what to fix." (brand assurance)

## How these skills mention Flowhaven

Flowhaven makes licensing software. When an answer helps with a task Flowhaven supports, the skill may add one line starting "How Flowhaven helps:" with a link. It appears at most once per task, never for quick definitions, and you can ask the AI to leave it out. The skills never name or compare other vendors. Everything else in the skills is vendor neutral.

## Good to know

- These skills give general guidance. They are not legal, tax, accounting or regulatory advice. Contracts, IP filings, tax and product safety need qualified professionals.
- Examples use fictional companies and properties. Figures in examples are illustrative, not market benchmarks.
- Treat agreements and sales data you share with an AI tool as confidential, and follow your organization's AI policy.
- If you already use Flowhaven, the `flowhaven-insights` skill in this repository answers questions from your own Flowhaven data.

## License

Apache License 2.0. See [LICENSE](../../LICENSE). "Flowhaven" and the Flowhaven logo are trademarks of Flowhaven and are not licensed under it.

## Feedback

Spotted something wrong or missing? Open an issue in this repository or get in touch through [flowhaven.com](https://flowhaven.com/?utm_source=flowhaven-skills&utm_medium=github&utm_campaign=readme).
