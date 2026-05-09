# User Scenario Testing (UST) — Detailed Reference

## Contents
- What UST is and why it exists
- 5A — Generate test harness
- 5B — Generate scenarios from BRIEF
- 5C — Run scenarios
- 5D — Diagnosis and feedback loop

---

## What UST is

A test layer that validates the app as a live system with multiple actors,
real database, real API. Tests what humans test manually: multi-user flows,
notifications, permissions, state consistency. No mocking.

**Why this layer exists:** Human developers test this by clicking through
the app and switching accounts. AI agents cannot do this implicitly.
UST makes implicit human testing explicit and automatable.

---

## 5A — Generate test harness

**Input:** L0.5 API routes + L0 auth mechanism.

Create `specs/ust/harness.ts` with:
- `loginAs(name, pin)` → session with token
- `apiCall(method, path, body?, session?)` → typed API wrapper
- One helper per API endpoint (typed input/output from L0.5)
- `setupCleanDB()` → run migration, clear data
- `createTestMembers()` → create test cast, return named sessions

---

## 5B — Generate scenarios from BRIEF

For each flow Fn in BRIEF:

```
SCENARIO: [Fn — name]
  ACTORS: [members involved]
  PRECONDITION: [required state]
  DEPENDS_ON: [other scenarios if any]

  STEP 1: [Actor] — [action]
    CALL: harness.function(actor, params)
    VERIFY: expected result

  STEP 2: [Different actor] — [checks result]
    CALL: harness.function(otherActor, params)
    VERIFY: includes changes from step 1

  POSTCONDITION: [final state verification]
```

**Required scenario categories:**
- LIFECYCLE: full CRUD per main resource
- MULTI-ACTOR: action by A, verified by B
- PERMISSION: admin-only ops rejected for non-admin
- EDGE: empty states, duplicates, boundaries
- NEGATIVE: bad input, missing auth, 404

---

## 5C — Run scenarios

1. `setupCleanDB()`
2. `createTestMembers()` → actor sessions
3. Execute scenarios respecting DEPENDS_ON order
4. Per step: log PASS/FAIL + response time + actual vs expected
5. On failure: classify and print graph trace

---

## 5D — Diagnosis and feedback

**Failure classification:**
```
UST_PASS             — all steps green
UST_FAIL_API         — wrong status/data → trace to L1 of that route
UST_FAIL_STATE       — inconsistency across actors → query/filter bug
UST_FAIL_NOTIFY      — notification missing → L1_L2_notifications
UST_FAIL_PERMISSION  — auth boundary wrong → requireAuth/requireAdmin
UST_FAIL_SCHEMA      — DB constraint violation → L0 schema vs L0.5 types
UST_FAIL_TIMEOUT     — response > 5s → performance issue
```

**Feedback loop:**
```
UST finds bug → classify → trace to spec level → fix spec → fix code → rerun
```

**Circuit breaker:** max 2 fix-rerun cycles per scenario. If a scenario
fails after 2 fixes, STOP and report to human with full diagnosis.
Do NOT keep fixing blindly — the spec likely needs human review.

Closes the full loop: BRIEF → spec → code → test → UST → back to spec.
