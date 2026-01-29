# Borsibaar — Test Plan (v0)

> **Goal:** Define a minimal, realistic testing approach for Borsibaar that the team can follow consistently.
> This is a living document and will evolve as features and risks become clearer.

---

## 1. Testing objectives (overall)
- Catch regressions early and reduce production bugs.
- Ensure core user flows work.
- Keep tests fast enough to run frequently (locally + CI).
- Focus on the highest-value areas first (core flows, data integrity, critical calculations).

---

## 2. Testing levels (overall)
- **Unit tests:** Fast, isolated logic tests.
- **Integration tests:** Verify interactions with DB / APIs / external services (mocked where needed).
- **System / E2E tests (minimal):** Out of scope. 

> We start with unit tests as the baseline.

---

## 3. Test scope (minimal initial scope)
### In scope (v0)
- Core flows that are most used / most risky (see FE/BE sections).
- Basic validation and error handling for critical endpoints and screens.
- Data persistence correctness (backend).

### Out of scope (for v0)
- Performance/load testing (post-v0).
- Security testing beyond basic checks (post-v0).
- Extensive UI testing.

---

## 4. Test approach (overall)
- Prefer **small, deterministic tests** over large brittle ones.
- Test **behavior**, not implementation details.
- Mock external components in automated tests (unless specifically required).
- Add tests when fixing bugs (“test-first regression” habit).

---

## 5. Test environment
- **Local dev:** developer machine + local config.
- **CI:** run tests on every PR.
- **Test data:** keep a small dataset or seed scripts for repeatable integration tests.

---

## 6. Entry / exit criteria (overall)
### Entry criteria
- Feature has a clear definition of done (expected behavior + edge cases).
- Relevant endpoints / UI screens are implemented and runnable locally.

### Exit criteria (v0)
- Unit tests pass.
- Integration tests pass (if defined).
- No known critical bugs in core flows.

---

## 7. Roles & responsibilities
- **All developers:** write and maintain tests for features they implement (if critical to application).
- **PR reviewer:** confirms test coverage is reasonable for changed code.

---

## 8. Risks & assumptions
### Risks
- Tests become flaky (especially E2E) → we don't implement them initially.
- Over-testing UI details → focus on manual testing instead.
- Slow tests → avoid heavy integration tests where unit tests suffice.

### Assumptions
- CI pipeline exists (or will be added) to run tests on PRs.
- A consistent local environment is available (e.g., Docker for DB if needed).

---

## 9. Test deliverables
- Automated test suites (unit/integration).
- Minimal smoke test checklist (manual).
- CI configuration that runs tests on PRs.
- This test plan document (kept up-to-date).

---

# Frontend testing plan

## FE objectives
...

## FE scope (v0)
### In scope
...

### Out of scope (v0)
...

## FE approach
...

## FE environment
...

## FE entry/exit criteria (v0)
...

## FE deliverables
...

---

# Backend testing plan

## BE objectives
...

## BE scope (v0)
### In scope
...

### Out of scope (v0)
...

## BE approach
...

## BE environment
...

## BE entry/exit criteria (v0)
...

## BE deliverables
...
