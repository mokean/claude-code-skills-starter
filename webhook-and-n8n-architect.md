---
name: webhook-and-n8n-architect
description: Design resilient, idempotent webhook and n8n/Make automation workflows with signature validation, retries, and dead-letter alerts.
---

# Webhook & n8n Architect

## When to Use
Use when connecting Stripe, Gumroad, Slack, Notion, HubSpot, or AI APIs via webhooks.

## Required Inputs
- Trigger source & payload sample
- Target systems & desired actions
- Failure notification channel (Slack/Email)

## Step-by-Step Workflow
1. Verify webhook authenticity (HMAC signature or shared secret header) at the very first node.
2. Design idempotency: deduplicate by event_id so retried webhooks never double-email or double-charge.
3. Normalize and validate payload fields cleanly before branching.
4. Add retry with exponential backoff on external HTTP calls and route fatal errors to a Slack/Email alert.
5. Document required environment variables/credentials and provide a sample curl test payload.

## Strict Guardrails
- Never hardcode API keys inside workflow JSON nodes — use named credentials or env vars.
- Always handle missing/null optional fields gracefully.

## Output Format
```markdown
## Automation Architecture
- Node Flow Diagram (Text)
- Idempotency & Error Handling Design
- Required Credentials & Env Vars
- Test Webhook curl Command
```

## Pre-Delivery Quality Checklist
- [ ] Every claim or recommendation is grounded in the provided inputs/code (zero fabricated facts).
- [ ] Output follows the exact structured template above for immediate copy-paste or execution.
- [ ] Edge cases, risks, and verification steps are explicitly stated.
