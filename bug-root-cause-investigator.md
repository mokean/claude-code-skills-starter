---
name: bug-root-cause-investigator
description: Systematically isolate the true root cause of a bug using reproducible hypotheses, log evidence, and minimal patches.
---

# Bug Root-Cause Investigator

## When to Use
Use when debugging flaky tests, production errors, silent data corruption, or regressions with unclear causes.

## Required Inputs
- Error message / stack trace / logs
- Reproduction steps or failing input
- Recent commits or deploy window

## Step-by-Step Workflow
1. Restate the symptom vs expected behavior clearly; confirm whether the bug is deterministic or timing-dependent.
2. Form 3 ranked hypotheses from most likely to least likely based on the stack trace and recent changes.
3. Design the fastest falsification check for Hypothesis #1 (log inspection, minimal repro script, or git bisect).
4. Trace backwards from the failing assertion to the exact state mutation or assumption violation.
5. Write a failing regression test that reproduces the exact bug BEFORE applying the fix.
6. Implement the smallest clean fix, verify the regression test passes, and check for sibling occurrences.

## Strict Guardrails
- Never apply a speculative try/catch that swallows the error without explaining why it occurred.
- Always verify the fix against the original reproduction case.

## Output Format
```markdown
## Root-Cause Report
- Symptom:
- Confirmed Root Cause (file:line):
- Why It Happened:
- Minimal Fix:
- Regression Test Added:
- Sibling Risk Check:
```

## Pre-Delivery Quality Checklist
- [ ] Every claim or recommendation is grounded in the provided inputs/code (zero fabricated facts).
- [ ] Output follows the exact structured template above for immediate copy-paste or execution.
- [ ] Edge cases, risks, and verification steps are explicitly stated.
