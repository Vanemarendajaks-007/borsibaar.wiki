# Borsibaar — Test Plan (v0)

> **Goal:** Define a minimal, realistic testing approach for Borsibaar that the team can follow consistently.
> This is a living document and will evolve as features and risks become clearer.

---

## 1. Testing objectives (overall)
- Catch regressions early and reduce production bugs.
- Ensure core user flows work.
- Keep tests fast enough to run frequently (locally + CI).
- Focus on the highest-value areas first (core flows, data integrity, critical calculations).


## 2. Testing levels (overall)
- **Unit tests:** Fast, isolated logic tests.
- **Integration tests:** Verify interactions with DB / APIs / external services (mocked where needed).
- **System / E2E tests (minimal):** Out of scope. 

> We start with unit tests as the baseline.


## 3. Test scope (minimal initial scope)
### In scope (v0)
- Core flows that are most used / most risky (see FE/BE sections).
- Basic validation and error handling for critical endpoints and screens.
- Data persistence correctness (backend).

### Out of scope (for v0)
- Performance/load testing (post-v0).
- Security testing beyond basic checks (post-v0).
- Extensive UI testing.


## 4. Test approach (overall)
- Prefer **small, deterministic tests** over large brittle ones.
- Test **behavior**, not implementation details.
- Mock external components in automated tests (unless specifically required).
- Add tests when fixing bugs (“test-first regression” habit).


## 5. Test environment
- **Local dev:** developer machine + local config.
- **CI:** run tests on every PR.
- **Test data:** keep a small dataset or seed scripts for repeatable integration tests.


## 6. Entry / exit criteria (overall)
### Entry criteria
- Feature has a clear definition of done (expected behavior + edge cases).
- Relevant endpoints / UI screens are implemented and runnable locally.

### Exit criteria (v0)
- Unit tests pass.
- Integration tests pass (if defined).
- No known critical bugs in core flows.


## 7. Roles & responsibilities
- **All developers:** write and maintain tests for features they implement (if critical to application).
- **PR reviewer:** confirms test coverage is reasonable for changed code.


## 8. Risks & assumptions
### Risks
- Tests become flaky (especially E2E) → we don't implement them initially.
- Over-testing UI details → focus on manual testing instead.
- Slow tests → avoid heavy integration tests where unit tests suffice.

### Assumptions
- CI pipeline exists (or will be added) to run tests on PRs.
- A consistent local environment is available (e.g., Docker for DB if needed).


## 9. Test deliverables
- Automated test suites (unit/integration).
- Minimal smoke test checklist (manual).
- CI configuration that runs tests on PRs.
- This test plan document (kept up-to-date).

---

# Frontend testing plan

## FE objectives
- Establish basic testing infrastructure for the Next.js frontend
- Verify that core UI components render correctly
- Catch obvious regressions early

## FE scope (v0)
### In Scope

**Utility Functions**
- `cn()` - class name merger utility (`lib/utils.ts`)

**Simplest UI Components** (`components/ui/`)
- `Skeleton` - renders a div with animation class
- `Input` - renders input element, accepts props
- `Button` - renders button, handles click


### Out of scope (v0)
- Complex Radix wrappers (Dialog, Select, Sheet, Tooltip)
- Page components (Dashboard, Inventory, POS)
- API route handlers
- Authentication flows
- Integration / E2E tests
- Visual regression testing

## FE approach

**Do**
- Test that components render without crashing
- Test basic props are passed through
- Use `getByRole` and `getByTestId` queries
- Keep tests simple and readable

**Don't**
- Test Radix UI library internals
- Test CSS/styling
- Over-mock dependencies
- Write snapshot tests

## FE environment

**Tools**

| Tool | Purpose |
|------|---------|
| Vitest | Test runner |
| React Testing Library | Component queries |
| jsdom | DOM environment |

**Installation**

```bash
npm install -D vitest @vitejs/plugin-react @testing-library/react @testing-library/jest-dom jsdom
```

**package.json scripts**

```json
{
  "scripts": {
    "test": "vitest",
    "test:run": "vitest run"
  }
}
```

**vitest.config.ts**

```typescript
import { defineConfig } from 'vitest/config'
import react from '@vitejs/plugin-react'
import path from 'path'

export default defineConfig({
  plugins: [react()],
  test: {
    environment: 'jsdom',
    globals: true,
    setupFiles: ['./vitest.setup.ts'],
  },
  resolve: {
    alias: {
      '@': path.resolve(__dirname, './')
    }
  }
})
```

**vitest.setup.ts**

```typescript
import '@testing-library/jest-dom'
```

**Running Tests**

| Command | Use |
|---------|-----|
| `npm test` | Watch mode (local dev) |
| `npm run test:run` | Single run (CI) |


## FE entry/exit criteria (v0)

**Entry Criteria**
- Vitest installed and configured
- One test file runs successfully

**Exit Criteria**
- `cn()` utility has unit tests
- `Skeleton`, `Input`, `Button` have render tests
- All tests pass locally
- Tests run in CI pipeline

## FE deliverables

**Test Files**

```
frontend/
├── lib/
│   └── utils.test.ts
├── components/ui/
│   ├── skeleton.test.tsx
│   ├── input.test.tsx
│   └── button.test.tsx
├── vitest.config.ts
└── vitest.setup.ts
```

**Smoke Checklist (Manual)**

- [ ] App loads without console errors
- [ ] Login page renders
- [ ] Dashboard loads after auth
- [ ] Navigation links work


---

# Backend testing plan

## BE objectives
- Protect **high-risk business logic** (inventory quantity + pricing adjustments).
- Ensure **API validation + error handling** is predictable (400/401/404).
- Keep tests **fast + low-maintenance** so they actually get written and run.

## BE scope (v0)
### In scope
- DTO / input validation
- Unit tests for high stake flows (probably no point to test simple CRUD operations)
- Consider adding integration tests for only most critical flows (**via HTTP**, if we do them)

> v0 rule of thumb:  
> **Don’t test “simple CRUD” unless it contains rules or constraints** (unique per org, soft delete, derived fields, etc.).

### Out of scope (v0)
- Load/performance testing
- Broad “full-stack integration suite”
- System/E2E tests
- OAuth2 “full flow” coverage (beyond “protected endpoint requires token”)

## BE core flows (v0)
We test the highest risk backend flows first (**1–2 tests per flow**: happy path + key invalid case).

- **Auth / Security**
  - Protected endpoints require auth (missing/invalid JWT → **401**)
  - Valid JWT → access is granted (happy path)

- **Onboarding / Organization setup** (if implemented)
  - Valid payload → success (e.g. **204/200**)
  - Invalid payload → **400** with validation error body

- **Inventory updates**
  - Stock in/out updates quantity correctly (and doesn’t go negative if that rule exists)
  - Invalid payload (negative qty, missing productId, etc.) → **400**

- **Sales / Transactions (POS)**
  - Create sale happy path updates inventory + price logic as expected (if coupled)
  - Invalid payload → **400**

- **Automated pricing**
  - Pricing worker/service adjusts price in the correct direction/step
  - Respects min/max boundaries (if configured)

- **Products & categories**
  - Create/update happy path
  - Duplicate name within same organization (if constraint exists) → **400/409**

## BE approach
- Prefer **unit tests** for rules/calculations; mock repos/clients (AssertJ preferred).
- Prefer **controller tests** for:
  - validation errors
  - auth requirement
  - correct status codes (200/201/204/400/401/404)

- Consider **HTTP integration tests** (Rest Assured) for only the most critical flows.
  - These are higher value than “calling controllers directly”, because they emulate real clients.
  - If we do integration tests, keep them few (e.g. 2–4 total) and flow-based.

- Use **integration/DB tests** only when it’s the cheapest way to catch real issues (constraints/mappings).
- Add tests when fixing bugs (“regression test” habit).
- Avoid brittle assertions:
  - don’t assert full JSON blobs unless needed
  - assert key fields + status code + validation error keys

- We do **not** optimize for code coverage in v0 — it’s enough that the **important functional logic is covered**.
- Quick sanity check: if a test is unlikely to ever fail, we skip it in v0.

## BE environment
- Run: `./mvnw test` (or `mvn test`)
- Test config: `src/test/resources/application.properties`
- DB for tests (pick the simplest that works):
  - **Default:** H2 in-memory with `MODE=PostgreSQL`
  - Liquibase: **disabled** in tests (unless the project already relies on it heavily)
  - Schema: either
    - JPA auto schema for tests (`ddl-auto=create-drop`), **or**
    - Liquibase enabled if H2 supports your changelogs cleanly
- Auth in tests:
  - Provide a test JWT secret/expiration
  - In controller tests, either:
    - generate a real JWT (preferred if easy), or
    - mock the security layer / use `@WithMockUser` (if Spring Security setup supports it)

## BE entry/exit criteria (v0)
### Entry
- Endpoint/service has defined behavior (happy path + 1–2 edge cases).
- Validation rules are known (required fields, bounds).

### Exit
- CI green (`./mvnw test`)
- Each core flow has **at least 1 happy-path + 1 invalid-case** test.
- No flaky tests.

## BE deliverables
- A small test suite covering the core flows above.

**Test Files**
```
backend/
└── src/
    └── test/
        ├── java/
        │   └── com/borsibaar/
        │       ├── config/
        │       │   └── JwtAuthenticationFilterTest.java
        │       ├── controller/
        │       │   ├── AccountControllerTest.java
        │       │   ├── AuthControllerTest.java
        │       │   ├── BarStationControllerTest.java
        │       │   ├── CategoryControllerTest.java
        │       │   ├── InventoryControllerTest.java
        │       │   ├── OrganizationControllerTest.java
        │       │   ├── ProductControllerTest.java
        │       │   ├── SalesControllerTest.java
        │       │   └── UserControllerTest.java
        │       └── service/
        │           ├── AuthServiceTest.java
        │           ├── BarStationServiceTest.java
        │           ├── CategoryServiceTest.java
        │           ├── InventoryServiceTest.java
        │           ├── JwtServiceTest.java
        │           ├── OrganizationServiceTest.java
        │           ├── ProductServiceTest.java
        │           └── SalesServiceTest.java
        └── resources/
            └── application.properties
```
**Smoke Checklist (Manual) — Backend (v0)**
- [ ] `mvn test` passes locally
- [ ] Protected endpoint without JWT is rejected/redirected
- [ ] Onboarding: valid payload succeeds; invalid payload returns 400
- [ ] Sales create: valid payload succeeds; invalid payload returns 400

