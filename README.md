# Claude Code & Cursor Skills Starter Pack (Free, MIT)

Drop-in Markdown skill files (with YAML frontmatter), a production `CLAUDE.md` rule template, and an import-ready n8n workflow blueprint for **Claude Code**, **Cursor**, and **Claude Projects**.

Stop rewriting the same engineering instructions every session. Drop these into `.claude/skills/` or `.cursor/skills/` and get structured, repeatable output.

[![License: MIT](https://img.shields.io/badge/License-MIT-34D399.svg)](./LICENSE)
[![Works with Claude Code](https://img.shields.io/badge/Claude%20Code-skills-A78BFA.svg)](https://code.claude.com/docs/en/skills)
[![Works with Cursor](https://img.shields.io/badge/Cursor-rules%20%26%20skills-60A5FA.svg)](https://cursor.com/)
[![n8n blueprint](https://img.shields.io/badge/n8n-import--ready%20JSON-EA4B71.svg)](./01_lead_capture_to_crm_and_slack.json)

![Sample n8n lead capture workflow: webhook, normalize and score, CRM record and Slack alert](./assets/lead_capture_workflow_sample.png)

*Sample diagram of the included n8n blueprint. Built with sample data.*
> **Check your rules in the browser:** [Agent Rules Studio](https://mokean.github.io/agent-rules-studio/) is a free in-browser auditor & converter for `CLAUDE.md`, `AGENTS.md`, and Cursor `.mdc` rules. Optional [$29 Pro tier](https://ledgerstudiocompany.gumroad.com/l/agent-rules-studio-pro) adds drift reports, slimming & a 7-agent ZIP bundle.


## What's Included (Free Starter Pack)

| File | Category | What It Does |
| --- | --- | --- |
| [`pr-reviewer.md`](./pr-reviewer.md) | Engineering & Code Quality | Structured pull-request review catching correctness bugs, security holes, race conditions, and missing edge-case tests without nitpicking style. |
| [`bug-root-cause-investigator.md`](./bug-root-cause-investigator.md) | Engineering & Code Quality | Forces evidence-first debugging: reproduces, isolates root cause, lists falsifiable hypotheses, and proposes minimal verified fixes. |
| [`webhook-and-n8n-architect.md`](./webhook-and-n8n-architect.md) | Automation & Agents | Designs idempotent webhook pipelines with retry handling, payload validation, and clean error routing for n8n or serverless workers. |
| [`CLAUDE_nextjs_typescript.md`](./CLAUDE_nextjs_typescript.md) | Repo Rules (`CLAUDE.md`) | Strict Next.js + TypeScript repo conventions covering Server Actions, Zod validation, error boundaries, and zero-`any` discipline. |
| [`01_lead_capture_to_crm_and_slack.json`](./01_lead_capture_to_crm_and_slack.json) | n8n Blueprint | Import-ready JSON workflow using `$env.*` variables (zero hardcoded secrets) for webhook lead capture, lead scoring, CRM record creation, and Slack alerts. |

## Quick Install

```bash
git clone https://github.com/mokean/claude-code-skills-starter.git
cd claude-code-skills-starter
```

### Claude Code
```bash
mkdir -p .claude/skills
cp pr-reviewer.md bug-root-cause-investigator.md webhook-and-n8n-architect.md .claude/skills/
cp CLAUDE_nextjs_typescript.md ./CLAUDE.md   # skip if your repo already has a CLAUDE.md you want to keep
```
Then start `claude` in the repo and ask, for example: "Use the pr-reviewer skill on my current diff."

### Cursor
```bash
mkdir -p .cursor/skills
cp pr-reviewer.md bug-root-cause-investigator.md webhook-and-n8n-architect.md .cursor/skills/
```
If your Cursor version does not load `.cursor/skills/`, paste the skill body into a Project Rule under `.cursor/rules/` or attach the file in chat.

### n8n
1. Open n8n -> **Workflows** -> **Import from File**
2. Select `01_lead_capture_to_crm_and_slack.json`
3. Set the environment variables it reads: `CRM_API_URL`, `CRM_API_KEY`, `SLACK_WEBHOOK_URL`
4. Send a test POST to the `lead-capture` webhook path, check the CRM record and Slack message, then activate.

## Want All 30 Production Skills + 6 Repo Rules + 6 n8n Blueprints?

This repo is the free 5-file sample from the full **[Claude Code & AI Automation Starter Kit](https://ledgerstudiocompany.gumroad.com/l/pplcxo)** ($34, or **25% off through Jan 1, 2027 with code `NEWYEAR25`**), which includes:

- **30 production `.md` skills** across 5 packs (Engineering & Code Quality, Shipping & DevOps, Product & Growth, Automation & Agents, and Solopreneur Ops)
- **6 repository rule configs** (`CLAUDE.md` for Fullstack SaaS, Next.js/TS, Python/FastAPI + glob-scoped `.mdc` Cursor rules + strict `.cursorrules`)
- **6 n8n workflow JSON blueprints** (Lead Capture, AI Support Triage, Content Repurposing, Stripe Onboarding, Competitor Monitor, Weekly KPI Digest)
- **6-page Setup & Automation Playbook PDF**

## More Toolkits from LedgerStudioCompany

| Toolkit | Best for | Link |
| --- | --- | --- |
| Solopreneur AI Workflow & Prompt OS (2027 Edition) | 120+ business prompts, reusable AI skills, ROI tracker | [Gumroad](https://ledgerstudiocompany.gumroad.com/l/kahawk) |
| 2027 Life & Money Notion + Sheets OS | Goals, habits, cashflow, subscriptions, net worth | [Gumroad](https://ledgerstudiocompany.gumroad.com/l/jcipg) |
| 2026-2027 1099 & Freelancer Tax Season Toolkit | 2026 tax estimate, deductions, 2027 quarterly plan | [Gumroad](https://ledgerstudiocompany.gumroad.com/l/myupuh) |
| Reseller & Side-Hustle Profit OS | Inventory, COGS, marketplace fees, tax tracking | [Gumroad](https://ledgerstudiocompany.gumroad.com/l/nqxlne) |
| FREE 25 High-ROI AI Prompts for Solopreneurs | Free download | [Gumroad](https://ledgerstudiocompany.gumroad.com/l/mbril) |

Browse everything: **[ledgerstudiocompany.gumroad.com](https://ledgerstudiocompany.gumroad.com/)** | Spreadsheet templates and planners: **[LedgerStudioCompany on Etsy](https://www.etsy.com/shop/LedgerStudioCompany)**

## Need a Custom Setup? Book Ledger Studio Co. on Fiverr

Need custom n8n, Claude Code/Cursor, or Sheets automation? Book Ledger Studio Co. on Fiverr:

- **[n8n, Zapier or Make automation workflows](https://www.fiverr.com/ledgerstudioco/build-n8n-zapier-or-make-automation-workflows-for-your-business)**
- **[Claude Code or Cursor rules, skills and AI coding workflows](https://www.fiverr.com/ledgerstudioco/set-up-claude-code-or-cursor-rules-skills-and-ai-coding-workflows)**
- **[Automated Excel or Google Sheets dashboard and KPI tracker](https://www.fiverr.com/ledgerstudioco/create-an-automated-excel-or-google-sheets-dashboard-and-kpi-tracker)**

## Contributing

Issues and pull requests that improve a skill, fix a bug in the n8n blueprint, or add a tested example are welcome.

## Star This Repo

If this starter pack saved you setup time, a star helps other developers find it.

## License

MIT. Use freely in personal and commercial repositories.
