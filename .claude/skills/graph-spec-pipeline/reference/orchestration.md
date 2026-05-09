# Orchestration — Detailed Reference

## Contents
- Solo mode
- Multi-agent mode
- Resuming a project
- Modifying existing project
- Sizing guide

---

## Solo mode (no sub-agents)

1. Conversation with user → produce BRIEF
2. From BRIEF → produce L0
3. From L0 → produce L0.5 (checklist + cross-file validation)
4. For each file: produce L1 + L2
5. For each file: write tests from spec (4A), then code from spec (4B)
6. Run tests (4C), fix if red
7. After all files green: write E2E tests (4D)
8. Start app, generate UST harness + scenarios (5A+5B)
9. Run UST against live app (5C), diagnose and fix (5D)

---

## Multi-agent mode

Orchestrator handles Phases 0-2 centrally.

**Phase 3 — spawn spec-agents (parallel):**
```
You are a spec agent. Read:
- specs/L0_architecture.md
- specs/L0.5_interfaces.md
Write L1 + L2 for [filename]. Save to specs/L1_L2_[filename].md
If L0.5 needs changes → STOP and report. Do NOT proceed.
```

**Phase 4A+4B — spawn TWO agents per file (parallel, isolated):**

Test agent reads specs, writes tests. Has NOT seen code.
Code agent reads specs, writes code. Has NOT seen tests.

**Phase 4C:** Run tests. Red → code agent gets error + spec + its code.
NOT the test source. Max 3 attempts → debug-agent.

**Phase 4D — spawn E2E agent (after all green).**

**Phase 5 — spawn UST agent (after 4D, app running).**

---

## Resuming a project

1. Read `specs/` directory
2. Identify earliest incomplete phase
3. Resume from there, propagate forward

---

## Modifying existing project

1. Read current specs
2. Identify impacted files from L0 dependency graph
3. Update L0.5 if signatures change
4. Update L1+L2 for impacted files
5. Regenerate tests + code for impacted files only
6. Rerun UST for affected flows

---

## Sizing

| App size | Files | Ph 0-2 | Ph 3 | Ph 4 | Ph 5 |
|----------|-------|--------|------|------|------|
| Small    | 5-10  | 1 session | 1-2 parallel | 5-10 parallel | 1 session |
| Medium   | 15-30 | 1-2 sessions | parallel | parallel | 1 session |
| Large    | 50+   | 2-3 sessions | parallel | parallel | 1-2 sessions |

Bottleneck: Phase 2 (L0.5). If done right, everything flows.
Phase 5 scales with BRIEF flows, not file count.
