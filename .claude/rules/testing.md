# Testing rules — Photoshoot Calculator

TDD is mandatory. Pairs with architecture.md (layering) and code-standards.md (style).

## TDD workflow

Every feature, fix, or endpoint ships with tests written first.

1. Write the failing test — it must fail for the right reason (assertion failure, not missing file)
2. Run the test, confirm it fails
3. Write the minimum implementation to make it pass
4. Run the test, confirm it passes
5. Refactor if needed, tests stay green
6. Commit

No exceptions. A PR without tests for new code is not mergeable.

**Commit discipline:** The first commit on any feature branch must be a `test:` commit containing failing tests. `feat:` commits may only follow `test:` commits for the same behavior. This is the enforcement mechanism for tests-first — PR reviewers verify the pattern via commit history before squash-merging. The squash-merge commit body preserves the progression in the final history.

Example branch progression:
```
test(engine): add failing DoF tests for PocketCrit recipe
feat(engine): implement calcDoF to pass recipe tests
test(engine): add edge cases for zero and negative distance
feat(engine): handle edge cases in calcDoF
refactor(engine): extract hyperfocal calculation
```

Squash-merge preserves these as body text under a single `feat(engine):` commit.

**Tests-first applies to:**
- Engine formulas (all 6, pure functions)
- API route handlers (every endpoint)
- State store mutations (Zustand actions)
- Component behavior (render output, user interactions, error states)

**Tests-first does not apply to:**
- Pure markup/styling changes with no logic
- Type-only changes
- Config file edits

## Stack

- **Frontend unit + component:** Vitest + React Testing Library + `@testing-library/user-event`
- **Frontend integration:** Vitest (jsdom environment) with API mocked via MSW v2 (Mock Service Worker). v2 API only — no v1 patterns.
- **Accessibility:** `jest-axe` (works under Vitest) on critical screens — Settings CRUD dialogs, Shoot Card, Solver. iPad touch-target and contrast compliance matters here.
- **Backend:** pytest + FastAPI TestClient
- **No E2E in Phase 1.** No Playwright, no Cypress. Revisit when Phase 2 Excel reads or Phase 3 SmartShooter integration lands.

## File colocation

Test files live next to the code they test, not in a separate `tests/` folder (frontend). Backend uses a mirrored `tests/` tree.

**Frontend:**
```
src/engine/dof.ts
src/engine/dof.test.ts            ← next to source
src/components/CameraDialog.tsx
src/components/CameraDialog.test.tsx
```

**Backend:**
```
app/routes/settings.py
tests/routes/test_settings.py     ← mirrored path, test_ prefix
tests/conftest.py                 ← shared pytest fixtures
```

pytest discovers `test_*.py`. Vitest discovers `*.test.ts` and `*.test.tsx`.

## Test fixtures and shared utilities

**Frontend:** shared fixtures and helpers live in `src/test/`:
- `src/test/fixtures.ts` — sample Zod-valid objects (cameras, lenses, classes)
- `src/test/handlers.ts` — MSW v2 request handlers
- `src/test/setup.ts` — Vitest global setup (MSW server lifecycle, jest-axe extend)
- `src/test/render.tsx` — custom `render()` helper that wraps the component under test in required providers (QueryClientProvider, BrowserRouter, Sonner Toaster). All component tests use this helper, never RTL's raw `render`.

**Backend:** pytest `conftest.py` at `tests/` root provides shared fixtures (tmp settings.json, test FastAPI client with dependency overrides — see Backend tests section).

## Engine tests (Vitest, pure functions)

Pure math — no mocks, no setup, no async. Table-driven where possible.

```ts
// engine/dof.test.ts
import { describe, it, expect } from 'vitest';
import { calcDoF } from './dof';

describe('calcDoF', () => {
  // Representative values — update after first engine implementation
  // verifies exact floats against Python quick-start reference.
  it.each([
    // [N, d_mm, CoC, fl, expectedFrontMm, expectedBackMm]
    [11, 1402, 0.03, 100, 58.0, 63.0],  // PocketCrit recipe
    [16, 1547, 0.03, 100, 101.0, 116.0], // DeskCrit recipe
  ])('f/%s at %smm → front ≈%smm, back ≈%smm',
    (N, d, CoC, fl, expFront, expBack) => {
      const [front, back] = calcDoF(N, d, CoC, fl);
      expect(front).toBeCloseTo(expFront, 0); // ±0.5mm tolerance
      expect(back).toBeCloseTo(expBack, 0);
  });
});
```

**Every engine module must have:**
- Happy-path test with verified recipe values
- Edge cases (zero, negative, boundary conditions)
- One test per meaningful branch in the code

## Component tests (Vitest + RTL)

Test behavior, not implementation. Query by role, label, or text — not by class name or test-id unless no other option exists.

All component tests use the `render()` helper from `src/test/render.tsx`:

```tsx
// components/CameraDialog.test.tsx
import { render } from '@/test/render';
import userEvent from '@testing-library/user-event';

it('disables Save until form is valid and dirty', async () => {
  const user = userEvent.setup();
  render(<CameraDialog open onClose={vi.fn()} />);

  const save = screen.getByRole('button', { name: /save/i });
  expect(save).toBeDisabled();

  await user.type(screen.getByLabelText(/name/i), 'Sony A7R');
  // ...fill required fields
  expect(save).toBeEnabled();
});
```

**What to test at component level:**
- User interactions (click, type, select)
- Form validation (errors show, Save gates correctly)
- Conditional rendering (danger zone warning appears, f-stop highlighting applies)
- Loading and error states (skeleton while query pending, toast on mutation failure)

**What NOT to test at component level:**
- shadcn primitives themselves (they have their own tests)
- Formula math (covered by engine tests)
- API network layer (covered by integration tests with MSW)

## Accessibility tests

Critical screens have a `jest-axe` check as one of their tests:

```tsx
import { axe } from 'jest-axe';

it('has no accessibility violations', async () => {
  const { container } = render(<ShootCard />);
  expect(await axe(container)).toHaveNoViolations();
});
```

Apply to: every CRUD dialog, Settings shell, Solver, Shoot Card, F-Stop Matrix. One passing axe check per screen is the minimum bar — not a substitute for manual iPad review but catches regressions early.

## No snapshot tests

Snapshot tests (`toMatchSnapshot`, `toMatchInlineSnapshot`) are not used. They lock implementation rather than behavior, break on cosmetic changes, and train reviewers to rubber-stamp updates. Test behavior with explicit assertions instead.

Exception: deterministic generated output (e.g., a formatted report string) where the full output is the behavior being tested. Requires justification in the test file comment.

## Integration tests (Vitest + MSW v2)

MSW v2 intercepts `fetch` at the network layer, letting components render against realistic API responses without a running backend.

Use for:
- Full screen tests where a component orchestrates multiple queries
- Error recovery flows (API fails, toast shows, retry works)
- Zod schema validation at the API boundary (malformed response → error handling fires)

MSW handlers live in `src/test/handlers.ts`; server lifecycle (setup, reset between tests, teardown) in `src/test/setup.ts`.

## Backend tests (pytest + FastAPI TestClient)

Every route has tests covering:
- Happy path (200/201, correct response shape)
- Validation errors (422, Pydantic rejects bad input)
- Not-found cases (404 on unknown IDs)
- Settings persistence (after POST, GET returns the new state)

**Config isolation via dependency overrides.** `config.py` exposes the merged config singleton through a FastAPI dependency (e.g., `get_config()`). Tests override this dependency per-test using `app.dependency_overrides` to inject a throwaway config pointing at a tmp_path settings.json. This is the idiomatic FastAPI testing pattern — no singleton state leaks between tests.

```python
# tests/conftest.py
import pytest
from fastapi.testclient import TestClient
from app.main import app
from app.config import get_config, Config

@pytest.fixture
def client(tmp_path):
    test_settings = tmp_path / "settings.json"
    # copy defaults.json into test_settings, or leave empty

    def override_config():
        return Config(settings_path=test_settings)

    app.dependency_overrides[get_config] = override_config
    yield TestClient(app)
    app.dependency_overrides.clear()
```

```python
# tests/routes/test_settings.py
def test_add_camera_persists_across_get(client):
    response = client.post("/api/cameras", json={
        "name": "Test Camera",
        "coc_mm": 0.03,
        # ...
    })
    assert response.status_code == 201
    camera_id = response.json()["id"]

    listing = client.get("/api/cameras").json()
    assert any(c["id"] == camera_id for c in listing)
```

**Never touch the real settings.json from tests.** Always via tmp_path + dependency override.

## Coverage expectations

- **Engine formula modules** (`dof.ts`, `apparent-depth.ts`, `exposure.ts`, `canvas.ts`): **100% line coverage.** Pure math, fully testable.
- **Engine orchestration** (`solver.ts`): **90%+ line coverage.** Branching on pin/solve modes and error paths — 90% is the realistic target.
- **State stores:** 100% line coverage on actions. State mutation is business logic.
- **Routes:** 100% line coverage. Every endpoint has happy + validation + not-found tests.
- **Components:** 80%+ line coverage. Pragmatic target — covers behavior, not exhaustive edge cases.
- **Overall repo:** 85%+ as a soft gate. Not enforced in CI; reviewed during session close.

Coverage is measured via `vitest --coverage` and `pytest --cov`. Reports land in `coverage/` (gitignored).

## What not to mock

- **Never mock the engine.** It's pure — call it directly in tests.
- **Never mock Zod.** Use real schemas in tests.
- **Render real shadcn primitives.** Tests wrap them in required providers via the shared `render()` helper.

## What to mock

- **Fetch / API calls** — MSW v2 at the network layer, not by stubbing `fetch` directly.
- **Date.now() and timers** — `vi.useFakeTimers()` when testing timestamp behavior.
- **External I/O in backend tests** — tmp settings.json via dependency override, not the real file.

## Test naming

- **Describe blocks:** the subject under test (`describe('calcDoF', ...)`)
- **It blocks:** behavior in plain English, no "should" prefix (`it('returns zero when focus distance equals focal length', ...)`)
- **pytest functions:** `test_<behavior>` snake_case (`test_add_camera_persists_across_get`)

## Running tests

```bash
# Frontend — from repo root
cd frontend && npm test                # watch mode
cd frontend && npm test -- --run       # single run, CI-style
cd frontend && npm run test:coverage   # with coverage report

# Backend
cd backend && uv run pytest
cd backend && uv run pytest --cov=app --cov-report=term-missing
```

CI via GitHub Actions is deferred; timing to be determined.
