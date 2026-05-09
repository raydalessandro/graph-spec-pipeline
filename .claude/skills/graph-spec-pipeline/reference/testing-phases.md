# Testing Phases — Detailed Reference

## Contents
- 4A — Test agent (spec-blind to code)
- 4B — Code agent (spec-blind to tests)
- 4C — Run, fix, review
- 4D — E2E cross-file tests

---

## 4A — Test Agent

**Input:** L0 + L0.5 + L1 + L2 for the target file. Does NOT see code.

Generates: interface tests (L0.5 compliance), unit tests (L1 flows),
integration tests (L2 contracts). Mocks external dependencies from L2.

**Prompt:**
```
Write tests for [filename] FROM THE SPEC ONLY.
You have NOT seen the code. Your tests verify that
ANY correct implementation will pass.
Mock external dependencies based on L2 contracts.
```

---

## 4B — Code Agent

**Input:** L0 + L0.5 + L1 + L2 for the target file. Does NOT see tests.

**Prompt:**
```
Write file [name] following this specification.
RULES:
1. Signatures in L0.5 are EXACT — copy them verbatim
2. Parameter order is EXACT
3. If a method is async, it IS async
4. Init values from L0.5 are EXACT
5. If conflict between L0.5 and L1, L0.5 wins
6. Field names in types are EXACT
7. ALL methods in L0.5 must exist in code
8. If spec has a gap: // SPEC_GAP: [description]
```

---

## 4C — Run, Fix, Review

Run tests against code. Three outcomes:

**ALL GREEN →**
1. Run review-agent (two-stage: graph compliance then quality)
   - GRAPH_OK: advance to next file
   - GRAPH_DRIFT_MINOR: update spec, advance
   - GRAPH_DRIFT_MAJOR: stop, return to Phase 2
2. Optionally run security-agent
3. Advance to next file or to 4D

**RED →**
Code-agent receives:
- The spec (L0 + L0.5 + L1 + L2)
- The error message from failing test
- Its own code
Code-agent does NOT see test source code.
Max 3 attempts → escalate to debug-agent.

**DEBUG ESCALATION (after 3 failures) →**
Debug-agent receives spec + code + test file + all 3 error messages.
Produces diagnosis: SPEC_BUG / TEST_BUG / CODE_BUG / INTEGRATION_BUG.

**HUMAN ESCALATION (if debug-agent diagnosis doesn't resolve) →**
Pipeline STOPS. Reports to human:
- The diagnosis classification
- The file and spec section involved
- All error messages
- Suggested action
Human decides: fix spec, fix code, skip file, or redesign.
Pipeline NEVER silently continues past this point.

---

## 4D — E2E Tests

**After all files pass 4C.** Input: ALL specs.

Extract every cross-file CALL from L1 flows. Each edge gets:
- One happy-path test
- One error-path test

For each main flow in BRIEF, trace the complete data path
from entry to exit. Write full pipeline tests.

**Prompt:**
```
Write end-to-end tests. Read ALL specs.
For each main flow in BRIEF, trace data path through L1 flows.
List all cross-file edges. Write one happy-path and one error-path
test per edge. Mock external dependencies ONLY.
Do NOT mock internal files — test their real integration.
```
