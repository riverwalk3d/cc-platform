# CLAUDE.md — CC Platform (stack-level)

This file governs all CC apps under `cc-platform/`. Project-specific CLAUDE.md
files in each app inherit from this — they extend, not override.

## Stack (locked)
- **Frontend:** React + Vite + TypeScript (strict) + Tailwind CSS + shadcn/ui
  + Lucide + TanStack Query + Zustand + Zod + react-hook-form
- **Backend:** FastAPI + uv (Python 3.12+)
- **Database:** Supabase — local via `supabase` CLI + Docker for dev,
  Supabase Cloud for staging/prod. Same client/API across environments.
  Apps adopt Supabase when they outgrow local file persistence
  (JSON/Excel). Project topology (per-app vs shared+RLS) is a separate
  architecture decision.
- **Testing — frontend:** Vitest + React Testing Library +
  `@testing-library/user-event` + MSW v2 + jest-axe
- **Testing — backend:** pytest + FastAPI TestClient

## Non-negotiables
- **TDD mandatory.** Failing tests before implementation. `test:` commits
  precede `feat:` commits on every branch. No exceptions. See testing.md for
  commit discipline.
- **shadcn/ui only** for UI primitives (ADR-011). Standard → composed →
  custom, in that order. No hand-rolled buttons, dialogs, inputs, selects,
  tabs, toasts, alerts, or tables.
- **Zod schemas are source of truth** for data shapes. TS types via
  `z.infer<>`. Backend Pydantic models mirror Zod field-for-field.
- **No inline styles** when Tailwind classes exist.
- **Icons:** Lucide React only. No mixed icon libraries.

## Git & deploy
- Feature branches off `main`, squash-merge via PR
- **Conventional Commits** format: `<type>(<scope>): <subject>` — types:
  `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`, `perf`,
  `build`, `ci`
- **M4 pulls with `git pull --ff-only`** (no merge commits on production)
- Private GitHub under `riverwalk3d` org
- Dev server ports assigned per ADR-017 (strictPort for Vite, strict bind
  for uvicorn)

## Rules (read in order)
@.claude/rules/code-standards.md
@.claude/rules/testing.md

## Per-project extensions
Each app under cc-platform/ has its own CLAUDE.md and
`.claude/rules/architecture.md` for project-specific layering, file
placement, and data flow. Stack-level standards above apply to every app.
