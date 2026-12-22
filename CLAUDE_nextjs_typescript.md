# CLAUDE.md — Next.js (App Router) + TypeScript Production Rules

## Stack & Commands
- **Framework:** Next.js 15+ (App Router), React 19, TypeScript (strict mode), Tailwind CSS
- **Install:** `pnpm install`
- **Dev:** `pnpm dev`
- **Verify before finishing:** `pnpm typecheck && pnpm lint && pnpm test`

## Architecture Conventions
- Default to **React Server Components**; add `"use client"` only for interactive leaf components.
- Keep all database queries and secret API calls strictly inside `src/server/` or Route Handlers — never import server modules into client components.
- Validate every request payload, query param, and Server Action input with **Zod** before touching the database.
- Place shared domain types in `src/types/` and pure helper functions in `src/lib/`.

## Engineering Guardrails
- Never use `any` or `@ts-ignore`; narrow unknown values with type guards or Zod.
- Never commit `.env*` secrets or hardcode API keys.
- Every new API route or Server Action must verify authentication and resource ownership (tenant/user scoping) first.
- Prefer small, targeted diffs. Do not reformat unrelated files.

## Testing & PR Hygiene
- Add unit tests for pure logic in `src/lib/` and integration tests for critical API routes.
- Before reporting completion, run typecheck, lint, and tests and report exact pass/fail output.
