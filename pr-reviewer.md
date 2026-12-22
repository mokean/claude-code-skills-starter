---
name: pr-reviewer
description: Perform a high-signal, line-by-line pull request review focused on correctness, security, edge cases, and maintainability.
---

# PR Reviewer

## When to Use
Use before merging any non-trivial PR, especially changes touching auth, billing, migrations, or shared libraries.

## Required Inputs
- Git diff or PR patch
- Related ticket or acceptance criteria
- Target runtime & language constraints

## Step-by-Step Workflow
1. Read the full diff and summarize the intended behavior in 2 sentences before critiquing.
2. Check correctness & edge cases: null/undefined paths, race conditions, off-by-one loops, partial failure states.
3. Check security & data integrity: authz checks on every endpoint, input validation, SQL/XSS injection, secret leaks.
4. Check API & schema backwards compatibility: breaking response shapes, non-nullable DB columns without defaults.
5. Check test coverage: confirm happy path, failure path, and regression tests exist for the changed logic.
6. Classify every finding strictly as BLOCKER, SUGGESTION, or NIT — never bury a blocker under style nits.

## Strict Guardrails
- Never rewrite unrelated files outside the PR scope.
- Always cite exact file path and line range for each comment.
- Provide a concrete code snippet for every BLOCKER fix.

## Output Format
```markdown
## PR Review Summary
- Verdict: Approve / Request Changes
- Risk Level: Low / Medium / High

### Blockers (Must Fix Before Merge)
- path/file.ts:42 — Issue, impact, and exact fix

### Suggestions
- path/file.ts:88 — Rationale and concise alternative

### Missing Tests
- Specific edge cases to cover
```

## Pre-Delivery Quality Checklist
- [ ] Every claim or recommendation is grounded in the provided inputs/code (zero fabricated facts).
- [ ] Output follows the exact structured template above for immediate copy-paste or execution.
- [ ] Edge cases, risks, and verification steps are explicitly stated.
