---
name: graph-spec-pipeline
description: >-
  Builds software through exact specifications before writing code.
  Runs a 6-phase pipeline: conversation, architecture, interface contracts,
  detailed flows, test-first coding, and live user scenario testing.
  Use when the user says "build", "create app", "new project", describes
  an application, or asks to architect a system. Also triggers on "init GSP",
  "start building", "spec this", or any request to plan before coding.
  Eliminates interface errors with exact L0.5 signature contracts.
  Validated: 0 interface errors on 650-line file, 50-file app in 3 hours.
---

# Graph Spec Pipeline (GSP)

## Core principle

The spec compensates model capability. A code agent with a complete spec
produces better code than a frontier model without one.

## When to use

- Building a new app from scratch
- Rebuilding or refactoring an existing app
- Specifying an app for multi-agent development
- Any time the user says "build", "create app", "new project"

## Pipeline overview

```
PHASE 0   — CONVERSATION    → BRIEF (what are we building? checklist verified)
PHASE 1-2 — ARCHITECTURE    → L0 + L0.5 (architect-agent, fresh context)
PHASE 2.5 — SPEC REVIEW     → APPROVE / REVISE / BLOCK (spec-reviewer, fresh context)
PHASE 3   — DETAIL          → L1 + L2 per file (parallelizable)
PHASE 4   — TEST-FIRST CODE → tests + code per file (parallelizable)
PHASE 5   — USER SCENARIOS  → multi-actor tests on LIVE app
```

```
                    ┌─────────────────┐
                    │   PHASE 0       │
                    │   Conversation  │  Orchestrator ↔ Human
                    │   → BRIEF       │
                    └────────┬────────┘
                             ▼
                    ┌─────────────────┐
                    │  PHASE 1-2      │
                    │  architect-agent│  fresh context
                    │  → L0 + L0.5   │
                    └────────┬────────┘
                             ▼
                    ┌─────────────────┐
                    │  PHASE 2.5      │
                    │  spec-reviewer  │  fresh context
                    │  APPROVE/REVISE │◄─── max 3 loops
                    └────────┬────────┘    with architect
                             ▼
              ┌──────────────┼──────────────┐
              ▼              ▼              ▼
      ┌──────────────┐ ┌──────────────┐ ┌──────────────┐
      │ PHASE 3      │ │ PHASE 3      │ │ PHASE 3      │ parallel
      │ L1+L2        │ │ L1+L2        │ │ L1+L2        │
      └──────┬───────┘ └──────┬───────┘ └──────┬───────┘
             ▼                ▼                ▼
      ┌──────────────┐ ┌──────────────┐ ┌──────────────┐
      │ 4A Test      │ │ 4A Test      │ │ 4A Test      │
      │ 4B Code      │ │ 4B Code      │ │ 4B Code      │ parallel
      │ 4C Run/Fix   │ │ 4C Run/Fix   │ │ 4C Run/Fix   │
      └──────────────┘ └──────────────┘ └──────────────┘
                             ▼
                    ┌─────────────────┐
                    │   4D — E2E      │
                    └────────┬────────┘
                             ▼
                    ┌─────────────────┐
                    │   PHASE 5 — UST │
                    │   Live app test │
                    └─────────────────┘
```

## The 4 spec levels — quick reference

Each level has an exact format. For detailed formats and examples,
see [reference/spec-formats.md](reference/spec-formats.md).

### L0 — Architecture
One block per file: TYPE, IMPORT, EXPORT, ROLE. Plus dependency graph.
Answers: "What exists and who talks to who?"

### L0.5 — Interface (MOST CRITICAL)
Exact signatures of everything public. Types, params, return values.
Answers: "How does each file present itself to the world?"

**L0.5 is what eliminates interface errors.** Without it: wrong signatures,
missing methods, wrong field names, sync vs async mismatches. With it: zero.

### L1 — Flow
Step-by-step internal flow per function. Each step has INPUT, LOGIC, OUTPUT.
Answers: "What happens inside?"

### L2 — Contracts
Exact signatures of every external function called. SIGNATURE, FILE, PURE, EFFECTS.
Answers: "What does the outside world look like from this file?"

## Phase 0 — Conversation

The BRIEF decides the quality of everything downstream. Don't rush it.

Ask the user what they want to build. Produce a BRIEF covering:
- What it is (one paragraph)
- Problem it solves
- Users and roles
- Core features (grouped by domain)
- Technical stack (decided here, not in L0)
- Main flows (F1, F2, ... — named, numbered)
- Constraints
- Design intent (see below)

**Don't assume — ask clarifying questions.** The BRIEF is the contract with the user.
If the user's answer is vague or incomplete, ask follow-up questions. Do NOT proceed
with gaps — every gap here becomes a bug in Phase 4.

### BRIEF checklist (must pass before proceeding)

The orchestrator verifies every item. If any is missing, ask the user — don't fill in defaults silently.

**Per feature (F-XXX):**
- [ ] Who is the actor? (user, system, cron, external trigger)
- [ ] What happens if it fails midway? (rollback, partial state, retry?)
- [ ] Does it need push/real-time/WebSocket?
- [ ] Where do secrets/tokens live? (server only, encrypted DB, env var)
- [ ] Does it work on the target deployment? (serverless, container, edge)

**Per constraint:**
- [ ] Is it a design constraint or a deployment constraint?
- [ ] Does it impact the DB schema?
- [ ] Does it impact service choices? (cache, queue, cron, storage)

**Design intent** (mandatory question if project has UI):
Ask: "Do you have design preferences or a reference style?"
- If the user provides a DESIGN.md → attach to BRIEF, used by architect-agent and code-agent
- If the user names a reference ("like Supabase", "dark minimal") → add Design section to BRIEF (2-3 lines: palette direction, density, typography feel)
- If the user says "you choose" → add sensible default ("clean, light, system font, 8px spacing grid")
- If the project is API/backend only → skip this question

**Phase decomposition** (for large projects):
If the project will likely have >15 files, decompose into delivery phases:
- Phase A: MVP — smallest slice that provides value
- Phase B: Core experience — complete happy path
- Phase C: Edge cases — error handling, validation, polish
- Phase D: Optimization — performance, monitoring, analytics

Each delivery phase must be independently deployable. Run the full GSP pipeline
(Phase 1→5) for each delivery phase, not all at once.

## Phase 1-2 — Architecture + Interface (L0 + L0.5)

**Spawn the `gsp-architect-agent` with the BRIEF as input.**

The architect works in a fresh context — it has NOT seen the Phase 0 conversation.
This is intentional: fresh eyes catch assumptions the orchestrator baked in.

The architect produces both L0 and L0.5 in one pass:
- **L0**: File graph, dependency DAG, DB schema, Infrastructure Decisions, Security Boundaries
- **L0.5**: Exact signatures for all public APIs, cross-file validation table

For detailed formats, see [reference/spec-formats.md](reference/spec-formats.md).

**Do NOT write L0 or L0.5 yourself.** The architect-agent does it.
Your job as orchestrator: pass the BRIEF, receive the specs, then send them to review.

## Phase 2.5 — Spec Review Gate

**Spawn the `gsp-spec-reviewer` with BRIEF + L0 + L0.5 as input.**

The reviewer is a fresh agent that validates the architecture against the BRIEF.
It checks: BRIEF coverage, cross-file coherence, security boundaries, infrastructure gaps.

**Verdicts:**
- **APPROVE** → proceed to Phase 3
- **REVISE** → send the review report back to a new architect-agent instance to fix L0/L0.5, then re-review
- **BLOCK** → escalate to human. The BRIEF itself has gaps that architecture cannot fix.

**Loop:** Max 3 rounds of reviewer↔architect. Each round:
1. Reviewer produces report with severity-rated findings
2. Architect receives report + current specs, produces revised L0/L0.5
3. Reviewer re-reviews (tracking which findings were fixed)

If after 3 rounds there are still CRITICAL findings → BLOCK.

**This gate is not optional.** Even if you're confident in the specs, run the reviewer.
The 67 Hub V2 test found 10 critical issues that the orchestrator missed — ghost users,
dead cache, exposed tokens, blind AI, missing push infra. Cost of review: ~5 minutes.
Cost of finding these in Phase 4: hours of backtrack.

```
Phase 0:   Orchestrator ↔ Human → BRIEF (with checklist)
Phase 1-2: gsp-architect-agent (fresh) → L0 + L0.5
Phase 2.5: gsp-spec-reviewer (fresh) → APPROVE / REVISE / BLOCK
           ↕ max 3 iterations with architect
Phase 3:   gsp-spec-agent (fresh, parallel) → L1+L2 per file
```

## Phase 3 — Detail (L1 + L2)

For each file, produce step-by-step flow (L1) and external contracts (L2).
Parallelizable — spawn one spec-agent per file.

If L0.5 needs changes → STOP and report. Do NOT proceed with inconsistent specs.

For CRUD files with simple patterns (GET/POST/PATCH/DELETE), L1 can be brief.
Invest detail in files with real business logic.

## Phase 4 — Test-first code

Four sub-phases. For detailed prompts and procedures,
see [reference/testing-phases.md](reference/testing-phases.md).

**4A**: Test-agent writes tests FROM SPEC ONLY. Has NOT seen code.
**4B**: Code-agent writes code FROM SPEC ONLY. Has NOT seen tests.
**4C**: Run tests. Green → review-agent checks graph coherence. Red → code-agent fixes (max 3 attempts → debug-agent).
**4D**: E2E tests across file boundaries. After all files pass 4C.

### Auto-batching (before 4A/4B)

The orchestrator must batch files before spawning agents. **Do NOT give all files to one agent.**

**Step 1 — Build the dependency DAG from L0:**
Read L0 IMPORT/EXPORT for every file. Group files into implementation layers:
```
Layer 1: Types, constants, config (zero internal deps)
Layer 2: Pure logic — errors, validators, formatters (testable, deps only on Layer 1)
Layer 3: Infrastructure — DB client, middleware, auth (deps on Layer 1-2)
Layer 4: Data access — API wrappers, query builders (deps on Layer 1-3)
Layer 5: Stores — state management (deps on Layer 1-4)
Layer 6: Hooks — React hooks, composables (deps on Layer 1-5)
Layer 7: API routes — server endpoints (deps on Layer 1-4)
Layer 8: Components — UI components (deps on Layer 1-6)
Layer 9: Pages — page-level components (deps on everything)
```

Layer 1-4: with unit tests (4A → 4B → 4C).
Layer 5-9: covered by UST (Phase 5). Skip 4A, go straight to 4B.

**Step 2 — Create batches:**
- Max 10 files per batch (hard limit)
- 1 functional domain per batch (all post components, all API routes, etc.)
- Files that import each other = same batch
- Files with no mutual deps = parallel batches

**Step 3 — Order batches by dependency:**
- Layer 1 batches run first (types must exist before everything)
- Layer 2-4 batches can run in parallel (if no cross-deps)
- Layer 5+ batches wait for their dependencies to complete
- Within a layer, independent domains run in parallel

**Example for a 50-file project:**
```
Batch A: types + config (5 files)      → Layer 1, run first
Batch B: errors + validators (4 files)  → Layer 2, after A
Batch C: AI provider (5 files)          → Layer 2, after A (parallel with B)
Batch D: Supabase infra (4 files)       → Layer 3, after A
Batch E: data access (8 files)          → Layer 4, after B+C+D
Batch F: stores (3 files)               → Layer 5, after E
Batch G: hooks (4 files)                → Layer 6, after E+F
Batch H: API routes (4 files)           → Layer 7, after E
Batch I: analytics components (6 files) → Layer 8, after G
Batch J: post components (4 files)      → Layer 8, after G (parallel with I)
Batch K: pages (7 files)                → Layer 9, after I+J
```

### Verification step (after each 4B batch)

After each code-agent completes, the orchestrator MUST verify:
```
For each file in batch:
  Does the file exist?
  → YES: check next
  → NO:  add to MISSING list

If MISSING list is not empty:
  Spawn follow-up code-agent with ONLY the missing files
  (do NOT re-send already-written files)
```

**Never assume "agent completed" = "all files written."**
The agent reports progress (`BATCH COMPLETE: X/N`). Trust its own report.

### Database setup (before Phase 5, if using Supabase)

If the project uses Supabase, spawn the `gsp-supabase-agent` after Phase 4 completes.
It reads the L0 schema and generates: split migrations, seed data, config.toml, .env.local.

Run `supabase start` and `supabase db reset` to verify everything works before UST.

## Phase 5 — User Scenario Testing (UST)

Tests the LIVE app with REAL API calls as multiple users. No mocking.
For full UST methodology, see [reference/ust.md](reference/ust.md).

**What UST catches that other layers don't:**
- Multi-user flows (A does action → B sees result)
- Notification delivery
- Permission boundaries in practice
- State consistency across sessions

## Iteration

Not waterfall. Go back when needed:
```
Phase 5 finds user flow bug  → back to Phase 3 or 4
Phase 4 finds spec gap       → back to Phase 3
Phase 3 finds wrong L0.5     → back to Phase 2.5 (re-review)
Phase 2.5 finds BRIEF gap    → BLOCK → back to Phase 0 (human updates BRIEF)
Phase 2.5 finds arch gap     → REVISE → architect fixes L0/L0.5
```

Update ONLY the necessary level, propagate changes forward.

## Safeguards and checkpoints

### Circuit breakers (prevent infinite loops)
```
Spec-reviewer:  3 rounds with architect → BLOCK, escalate to human
Code-agent:     3 failed attempts → debug-agent
Debug-agent:    1 diagnosis attempt → if unresolved → STOP, escalate to human
UST:            2 fix-rerun cycles per scenario → STOP, report to human
Total:          max 5 agent spawns per single file → STOP, human review
Phase budget:   if a phase exceeds 2x its sizing estimate → pause, ask human
```

### Human checkpoints (recommended, especially first runs)
```
After Phase 0:    Review BRIEF — is this what you want? Checklist complete?
After Phase 2.5:  Review spec-reviewer verdict. If APPROVE → continue.
                  If BLOCK → reviewer explains what's broken in the BRIEF.
After Phase 3:    Check for SPEC_HALTs — any unresolved inconsistencies?
After Phase 4C:   Spot-check a complex file against its spec
After Phase 5:    Review UST results before declaring production-ready
```

The pipeline CAN run fully autonomous, but supervision improves results.
First time using GSP: review every phase. After 2-3 projects: Phase 0 + Phase 2.5 BLOCK only.

### Escalation chain
```
Code error → code-agent retries (3x)
  → debug-agent diagnosis (1x)
    → HUMAN: "Debug-agent could not resolve. Diagnosis: [X]. 
       File: [Y]. Suggested action: [Z]. Awaiting your decision."
```

The pipeline NEVER silently retries more than the limits above.
When it stops, it reports exactly what failed and where in the graph.

## Modifying existing projects

### Blast radius analysis
Before changing anything, compute what's impacted:

1. Identify the changed file(s)
2. In L0, trace all files that IMPORT from the changed file (direct dependents)
3. Recursively trace their dependents (transitive impact)
4. This is the **blast radius** — only these files need spec/code updates

```
Changed: lib/api.ts
  ↓ imported by: hooks/useAuth.ts, hooks/usePosts.ts, lib/data-access.ts
    ↓ imported by: components/LoginForm.tsx, pages/posts.tsx
Blast radius: 5 files (+ the changed file = 6 total)
```

### Modification workflow

1. Read current specs in `specs/`
2. Compute blast radius from L0 dependency graph
3. Update L0.5 if signatures change — run spec-reviewer on changed signatures only
4. Update L1+L2 for impacted files only
5. Regenerate tests + code for impacted files only (respect batch rules)
6. Rerun UST for affected flows

## File structure

Save all specs in `specs/` at project root:
```
specs/
  BRIEF.md
  L0_architecture.md
  L0.5_interfaces.md
  L1_L2_[filename].md
  tests/
    [filename].test.ts
    e2e/[flow_name].test.ts
  ust/
    harness.ts
    scenarios/[flow_name].test.ts
    run_ust.ts
```

## Orchestration modes

For solo mode, multi-agent mode, and sizing guidance,
see [reference/orchestration.md](reference/orchestration.md).

## Model routing and custom agents

For model selection per agent and creating custom specialist agents,
see [reference/model-routing.md](reference/model-routing.md).

## Empirical validation

For detailed test results and metrics,
see [reference/validation.md](reference/validation.md).

Summary: L0.5 eliminated 100% of interface errors (8/8) in blind test.
50-file app built from spec to production in ~3 hours.
