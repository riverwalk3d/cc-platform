# Code standards — Photoshoot Calculator

Style, patterns, and conventions for all code in this repo. Pairs with architecture.md (layering) and testing.md (test rules).

## TypeScript

- **Strict mode** required. `strict: true` in `tsconfig.json`.
- **No `any`.** Use `unknown` when the type is genuinely unknown, then narrow. ESLint `no-explicit-any` is error-level.
- **No non-null assertion operator** (`!`) except in test files. Prefer optional chaining, nullish coalescing, or explicit guards.
- **Types from Zod.** Never hand-write an interface that duplicates a Zod schema — use `z.infer<typeof Schema>`.
- **Functions prefer named exports.** Default exports only for React components in `screens/` (enables lazy loading later).
- **Return types explicit on exported functions.** Inferred returns are fine for local/private helpers.
- **No enums.** Use `as const` objects or union string literals.
- **async/await over promise chains.** Reserve `.then()` for specific cases like `Promise.all([...]).then(...)`.

## Python

- **Python 3.12+** (uv pins via `pyproject.toml`).
- **Type hints on all function signatures.** Return types included.
- **Pydantic v2** for all schemas. `model_config = ConfigDict(...)` over `class Config:`.
- **`ruff` for linting and formatting.** Config in `pyproject.toml`. No separate `black` or `isort` — ruff handles both.
- **No bare `except:`.** Catch specific exceptions or `Exception` with logging.
- **`pathlib.Path` over `os.path`.** Always.
- **async/await for FastAPI route handlers** by default.

## React

- **Function components only.** No class components.
- **Hooks only for state, effects, and custom logic.** Follow Rules of Hooks — top-level, no conditionals.
- **No `React.FC` type.** Declare components as regular functions with typed props.

## Styling — Tailwind only

- **No inline `style={}`** when a Tailwind class achieves the same result. Inline styles are reserved for truly dynamic values (computed pixel offsets, user-entered colors).
- **No CSS files** beyond `index.css` (Tailwind directives + shadcn theme tokens). No CSS modules, no styled-components.
- **No arbitrary values** when a standard Tailwind scale value works. `text-lg` not `text-[18px]`. Arbitrary values are allowed for project-specific measurements (iPad viewport breakpoints, canvas dimensions).
- **Class ordering enforced by `prettier-plugin-tailwindcss`.** Installed as a devDependency. Auto-sorts on save.
- **Dark mode deferred.** Phase 1 ships light theme only. Do not add `dark:` variants speculatively.

## Components — shadcn/ui only

Per ADR-011 (Component Hierarchy):

1. **Standard shadcn/ui component** — first choice, always
2. **Composed shadcn** (wrapping/customizing) — when standard doesn't fit
3. **Custom** — last resort, requires architectural justification

No hand-rolled buttons, dialogs, inputs, selects, tabs, toasts, alerts, or tables. Install via CLI, use it, customize via composition.

**Install location:**
- shadcn primitives land in `components/ui/` (CLI default)
- CC-specific composed components (CameraDialog, FStopMatrix, ShootCard) live in `components/` root

**Icons:** Lucide React only. No mixed icon libraries. Import individually for tree-shaking: `import { Camera } from 'lucide-react'`.

## CRUD pattern — list + dialog

All entity CRUD screens (cameras, lenses, product classes, canvas templates) follow this pattern:

- **List view:** shadcn `Table` with inline "Edit" and "Delete" buttons per row; "Add" button above table
- **Create/Edit:** shadcn `Dialog` with form fields; same component handles both modes (presence of `initialValues` distinguishes)
- **Delete:** shadcn `AlertDialog` confirmation
- **Save button:** shadcn default primary variant (info ramp per Session 3 decision), outline for Cancel
- **Form library:** `react-hook-form` with `@hookform/resolvers/zod` adapter. Zod schema from `types/` drives validation.
- **Submit:** disabled until form is valid and dirty

One dialog component per entity (CameraDialog, LensDialog, etc.) — no generic "EntityDialog" abstraction in Phase 1.

## Responsive — iPad vertical first

Primary target: **10-inch iPad vertical, viewport approximately 810×1080 CSS pixels** (varies by device).

- **Base styles target iPad vertical.** No breakpoint prefix = iPad.
- **`md:` and up = desktop.** Mark's planning/settings workflow.
- **No mobile phone support in Phase 1.** Smaller breakpoints are not targeted. Don't add `sm:` variants speculatively.
- **Shoot Card specifically:** large type (min `text-2xl` for primary values), high contrast.
- **Touch targets:** all interactive elements ≥44×44pt per Apple HIG (≈44 CSS pixels at standard zoom). Use `min-h-11 min-w-11` on buttons that don't naturally meet this.

## Date and time

- **Storage format:** ISO 8601 strings in JSON (`"2026-04-17T15:40:00-05:00"`).
- **Parse to `Date`** on read at the API boundary (in `lib/api.ts`).
- **Display format:** locale-aware via `Intl.DateTimeFormat`. No custom format strings in component code.

## Naming conventions

- **Files:** kebab-case for TS modules (`apparent-depth.ts`), PascalCase for React components (`CameraDialog.tsx`). Test files append `.test.ts` or `.test.tsx`.
- **Python files:** snake_case.
- **Variables:** camelCase in TS, snake_case in Python.
- **Types/interfaces/components:** PascalCase.
- **Constants:** SCREAMING_SNAKE_CASE for truly immutable module-level values (`PHOTOROOM_SUBJECT_FILL_RATIO = 0.5`).
- **Zustand stores:** `useSession`, `useUI` — hook naming convention.
- **Custom hooks:** `use` prefix, camelCase.
- **Booleans:** prefix with `is`/`has`/`can`/`should` (`isDirty`, `hasEfcs`). Never ambiguous names.
- **Event handlers:** `handle` prefix in component scope (`handleSubmit`), `on` prefix in props (`onSubmit`).

## Import ordering

Enforced by ruff (Python) and by convention in TS (ESLint rule deferred):

**TypeScript order:**
1. External packages (`react`, `zod`, `lucide-react`, `react-hook-form`)
2. shadcn components (`@/components/ui/*`)
3. Internal aliases (`@/types/*`, `@/lib/*`, `@/engine/*`, `@/state/*`)
4. Relative imports (`./`, `../`)
5. Type-only imports last, with `import type`

Blank line between groups.

**Python order (ruff default):**
1. Standard library
2. Third-party
3. Local (`app.*`)

## Comments

- **Explain why, not what.** Code shows what; comments show intent.
- **No commented-out code** committed to main. Delete it — git has history.
- **TODO comments** include owner; include issue reference when an issue exists: `// TODO(mark): Phase 2 — wire Excel reads`.
- **JSDoc on exported functions** when the type signature alone is insufficient (e.g., formulas with physical units).

## Magic numbers

- **No magic numbers in calculations.** Extract to named constants in `lib/constants.ts` or engine module.
- **Acceptable inline:** `0`, `1`, `-1`, indices, and values defined inline immediately adjacent to use with obvious context.
- **Physical constants** always named (`PHOTOROOM_SUBJECT_FILL_RATIO = 0.5`, `ETSY_MIN_CANVAS_PX = 2000`).
- **Per-entity values** (CoC, sensor dimensions, focal length) are read from active camera/lens state — not constants.

## Error messages

- **User-facing:** plain English, no technical jargon, no stack traces, no error codes. "Camera name is required" not "Validation failed: name must be non-empty string."
- **Logged/developer-facing:** include context (function name, input values). No sensitive data.

## Git commit messages

Conventional Commits format:

```
<type>(<scope>): <subject>

[optional body]
```

Types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`, `perf`, `build`, `ci`.

Scope is optional; use for module-specific changes (`feat(engine): add coverage calculation`). Subject is imperative mood, no trailing period.

Squash-merge via PR — the squash commit message follows this format. See testing.md for the TDD-specific commit discipline (`test:` before `feat:`).
