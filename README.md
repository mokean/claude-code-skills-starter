# Claude Code & Cursor Skills Starter Pack (Free)

Drop-in Markdown skill files (with YAML frontmatter), a production `CLAUDE.md` rule template, and an import-ready n8n workflow blueprint for **Claude Code**, **Cursor**, and **Claude Projects**.

Stop rewriting the same engineering instructions on every session. Drop these into `.claude/skills/` or `.cursor/skills/` and get structured, repeatable output immediately.

## What's Included (Free Starter Pack)

| File | Category | What It Does |
| --- | --- | --- |
| [`pr-reviewer.md`](./pr-reviewer.md) | Engineering & Code Quality | Structured pull-request review catching correctness bugs, security holes, race conditions, and missing edge-case tests without nitpicking style. |
| [`bug-root-cause-investigator.md`](./bug-root-cause-investigator.md) | Engineering & Code Quality | Forces evidence-first debugging: reproduces, isolates root cause, lists falsifiable hypotheses, and proposes minimal verified fixes. |
| [`webhook-and-n8n-architect.md`](./webhook-and-n8n-architect.md) | Automation & Agents | Designs idempotent webhook pipelines with retry handling, payload validation, and clean error routing for n8n or serverless workers. |
| [`CLAUDE_nextjs_typescript.md`](./CLAUDE_nextjs_typescript.md) | Repo Rules (`CLAUDE.md`) | Strict Next.js + TypeScript repo conventions covering Server Actions, Zod validation, error boundaries, and zero-`any` discipline. |
| [`01_lead_capture_to_crm_and_slack.json`](./01_lead_capture_to_crm_and_slack.json) | n8n Blueprint | Import-ready JSON workflow using `$env.*` variables (zero hardcoded secrets) for webhook lead capture, enrichment, CRM upsert, and Slack alerts. |

## Quick Install

### Claude Code
```bash
mkdir -p .claude/skills
cp pr-reviewer.md bug-root-cause-investigator.md webhook-and-n8n-architect.md .claude/skills/
cp CLAUDE_nextjs_typescript.md ./CLAUDE.md
```

### Cursor
```bash
mkdir -p .cursor/skills
cp pr-reviewer.md bug-root-cause-investigator.md webhook-and-n8n-architect.md .cursor/skills/
```

### n8n
1. Open n8n -> **Workflows** -> **Import from File**
2. Select `01_lead_capture_to_crm_and_slack.json`
3. Set your environment variables (`$env.*`) and activate.

## Want All 30 Production Skills + 6 Repo Rules + 6 n8n Blueprints?

This repo is the free 5-file sample from the full **[Claude Code & AI Automation Starter Kit](https://ledgerstudiocompany.gumroad.com/l/pplcxo)** ($34), which includes:

- **30 production `.md` skills** across 5 packs (Engineering & Code Quality, Shipping & DevOps, Product & Growth, Automation & Agents, and Solopreneur Ops)
- **6 repository rule configs** (`CLAUDE.md` for Fullstack SaaS, Next.js/TS, Python/FastAPI + glob-scoped `.mdc` Cursor rules + strict `.cursorrules`)
- **6 validated n8n workflow JSON blueprints** (Lead Capture, AI Support Triage, Content Repurposing, Stripe Onboarding, Competitor Monitor, Weekly KPI Digest)
- **6-page Setup & Automation Playbook PDF**

Get the full kit here: **[Claude Code & AI Automation Starter Kit on Gumroad](https://ledgerstudiocompany.gumroad.com/l/pplcxo)**

Also from LedgerStudioCompany:
- **[Solopreneur AI Workflow & Prompt OS (2027 Edition)](https://ledgerstudiocompany.gumroad.com/l/kahawk)**
- **[2027 Life & Money Notion + Sheets OS](https://ledgerstudiocompany.gumroad.com/l/jcipg)**
- **[Browse all toolkits](https://ledgerstudiocompany.gumroad.com/)**

## License

MIT — use freely in personal and commercial repositories.
