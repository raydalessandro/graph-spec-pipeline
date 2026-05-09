# GSP Usage Guide — Manual Workflow via Bot

**Purpose:** Reproduce GSP plugin native workflow when invoked manually (e.g., via Telegram bot) instead of as Claude Code plugin.

---

## Quick Start

When user says: **"Build [something]"** or **"New project: [description]"**

→ **Start Phase 0** (conversation to produce BRIEF)

---

## The 6 Phases (Manual Invocation)

### Phase 0 — Conversation → BRIEF

**Goal:** Understand what we're building through clarifying questions.

**Steps:**
1. Read: `tools/gsp/skills/graph-spec-pipeline/SKILL.md` (section: Phase 0)
2. Ask clarifying questions to user
3. Write: `specs/BRIEF.md` in project directory

**Output:** BRIEF.md with:
- What we're building
- Key features
- Stack/constraints
- User flows

**Example questions:**
- Who are the users?
- What are the 3 most important features?
- What's the tech stack? (or should I choose?)
- Any existing code/design constraints?

---

### Phase 1 — Architecture → L0

**Goal:** Design file structure, dependencies, DB schema.

**Steps:**
1. Read: `tools/gsp/skills/graph-spec-pipeline/SKILL.md` (section: Phase 1)
2. Spawn agent: `gsp-project-init`
   ```
   Agent tool with:
   - description: "Initialize project with CLAUDE.md and L0 architecture"
   - prompt: Read `tools/gsp/agents/gsp-project-init.md` + pass BRIEF context
   ```
3. Agent generates:
   - `CLAUDE.md` (project rules)
   - `specs/L0_architecture.md` (file graph + DB schema)

**Output:** L0 with:
- File list (what exists)
- Import graph (who imports who)
- DB schema (tables, fields, relations)
- Dependency graph visualization (optional)

**Key principle:** L0 is the MAP. Every file decision flows from this.

---

### Phase 2 — Interface → L0.5

**Goal:** EXACT function signatures, types, exports. The sacred document.

**Steps:**
1. Read: `tools/gsp/skills/graph-spec-pipeline/SKILL.md` (section: Phase 2)
2. Generate manually (no agent for this — I do it directly)
3. Write: `specs/L0.5_interfaces.md`

**L0.5 Format (per file):**

```markdown
## src/api/tasks/route.ts

### Exports
- `POST /api/tasks` → `{ task: TaskWithDetails }` (201) | `{ error: string }` (400)
- `GET /api/tasks` → `{ tasks: TaskWithDetails[] }` (200)

### Types Used
- `TaskWithDetails` from `@/types/database.ts`
- `CreateTaskInput` from `@/types/api.ts`

### Dependencies
- imports: `createClient` from `@/lib/supabase/server`
- calls: `supabase.from('tasks').insert()`
```

**CRITICAL:** Signatures must be EXACT:
- Parameter names + types
- Return types
- Status codes (for APIs)
- Field names (for objects)

**Why L0.5 is sacred:** Code-agents write files against these signatures. If L0.5 is wrong, ALL code is wrong. If L0.5 is exact, files integrate on first try.

---

### Phase 3 — Detail → L1 + L2 (per file)

**Goal:** Internal flow + external contracts for EACH file.

**Steps:**
1. Read: `tools/gsp/skills/graph-spec-pipeline/SKILL.md` (section: Phase 3)
2. For each file in L0, spawn agent: `gsp-spec-agent`
   ```
   Agent tool with:
   - description: "Write L1+L2 spec for [filename]"
   - prompt: Read `tools/gsp/agents/gsp-spec-agent.md` + pass L0 + L0.5 context
   ```
3. Agent generates: `specs/L1_L2_[filename].md`

**Spawn agents in PARALLEL** (10 files = 10 agents concurrently).

**L1+L2 Format:**

```markdown
# L1+L2 Spec: src/api/tasks/route.ts

## L1 — Internal Flow

### POST /api/tasks
1. Parse request body → `CreateTaskInput`
2. Validate: required fields (title, family_id)
3. Create Supabase client (server-side)
4. Insert into `tasks` table
5. Return: `{ task: TaskWithDetails }` (201) or `{ error }` (400)

## L2 — External Contracts

### Supabase Client
- Function: `createClient()` from `@/lib/supabase/server`
- Returns: `SupabaseClient<Database>`

### Database Insert
- Table: `tasks`
- Method: `.from('tasks').insert(data).select().single()`
- Input: `{ title, description, family_id, created_by }`
- Returns: `{ data: Task, error: null }` | `{ data: null, error: PostgrestError }`
```

**Key insight:** L1 = step-by-step logic. L2 = exact signatures of everything you CALL. Together, they prevent "imported wrong function" or "called with wrong params" errors.

---

### Phase 4 — Test-First Code

**Goal:** Write tests (blind to code) + code (blind to tests) from spec.

**Steps:**

**4A. Test Agent (first)**
1. Spawn: `gsp-test-agent`
   ```
   - description: "Write tests for [filename] from L1+L2 spec"
   - prompt: Read `tools/gsp/agents/gsp-test-agent.md` + pass L0.5 + L1+L2
   ```
2. Agent writes: `tests/[filename].test.ts`
3. **CRITICAL:** Test-agent NEVER sees code. Only spec.

**4B. Code Agent (second)**
1. Spawn: `gsp-code-agent`
   ```
   - description: "Write code for [filename] from L1+L2 spec"
   - prompt: Read `tools/gsp/agents/gsp-code-agent.md` + pass L0.5 + L1+L2
   ```
2. Agent writes: `src/[filename]`
3. **CRITICAL:** Code-agent NEVER sees tests. Only spec.

**Why blind?** If code-agent sees tests, it writes code to pass tests (gaming). If both work from spec independently, passing tests = spec is correct.

**4C. Review (after both)**
1. Spawn: `gsp-review-agent`
   ```
   - description: "Review [filename] for graph compliance + quality"
   - prompt: Read `tools/gsp/agents/gsp-review-agent.md`
   ```
2. Two-stage review:
   - **Stage 1:** Does code match L0.5? (exact signatures, imports, exports)
   - **Stage 2:** Quality (error handling, edge cases, clarity)

**4D. Run Tests**
1. Execute: `bun test tests/[filename].test.ts`
2. If PASS → file complete ✅
3. If FAIL → escalate to `gsp-debug-agent`

**4E. Debug (on 3x failure)**
1. After 3 failed attempts to fix a file, spawn: `gsp-debug-agent`
   ```
   - description: "Deep diagnosis for [filename] test failures"
   - prompt: Read `tools/gsp/agents/gsp-debug-agent.md` + pass test output
   ```
2. Agent performs root cause analysis:
   - Is spec ambiguous?
   - Is test wrong?
   - Is code wrong?
   - Is L0.5 wrong?

**Spawn all file agents in PARALLEL** (20 files = 20 test-agents + 20 code-agents concurrently).

**E2E Integration Tests:**
After all files pass unit tests, spawn: `gsp-e2e-agent`
```
- description: "Write cross-file integration tests"
- prompt: Read `tools/gsp/agents/gsp-e2e-agent.md` + pass L0 graph
```
Tests: multi-file flows (e.g., API → DB → Hook → UI).

---

### Phase 5 — User Scenario Testing (UST)

**Goal:** Test what humans test manually but AI can't test implicitly.

**What UST tests:**
- **Multi-user flows:** User A confirms activity → User B sees notification
- **Permission boundaries:** Admin action fails for non-admin
- **State consistency:** Data persists across sessions
- **Notification delivery:** Correct user gets correct notification

**Steps:**
1. Spawn: `gsp-ust-agent`
   ```
   - description: "Generate UST scenarios from BRIEF"
   - prompt: Read `tools/gsp/agents/gsp-ust-agent.md` + pass BRIEF + L0
   ```
2. Agent writes:
   - `specs/ust/harness.ts` (API test harness, no mocks)
   - `specs/ust/scenarios/[flow].test.ts` (multi-actor scenarios)
   - `specs/ust/run_ust.ts` (UST runner)

**Example UST scenario:**

```typescript
// specs/ust/scenarios/family_activity_notification.test.ts

test("User A confirms activity → User B receives notification", async () => {
  // Setup: 2 users in same family
  const { userA, userB, family } = await harness.createFamily();
  
  // User A creates activity
  const activity = await harness.api(userA).post('/api/activities', {
    title: "Family dinner",
    family_id: family.id
  });
  
  // User A confirms participation
  await harness.api(userA).post(`/api/activities/${activity.id}/confirm`);
  
  // Assert: User B receives notification
  const notifications = await harness.api(userB).get('/api/notifications');
  expect(notifications.data).toContainEqual(
    expect.objectContaining({
      type: 'activity_confirmed',
      activity_id: activity.id,
      user_id: userA.id
    })
  );
});
```

**Run UST:**
```bash
cd specs/ust
bun run run_ust.ts
```

**UST runs against LIVE app** (not mocks). Starts dev server, makes real API calls, verifies end-to-end behavior.

---

## Modifications (After Initial Build)

When you need to change something in a GSP project, **the graph tells you exactly what to touch**.

### Example: "Add priority field to tasks"

**Step 1 — Trace impact via L0.5**

Read `specs/L0.5_interfaces.md` → find all uses of `Task` type:
- `POST /api/tasks` (CreateTaskInput)
- `PATCH /api/tasks/:id` (UpdateTaskInput)
- `GET /api/tasks` (TaskWithDetails response)
- `useTasks` hook (reads/writes tasks)
- `TasksPage` (displays tasks)

Read `specs/L0_architecture.md` → DB table `tasks` needs `ALTER TABLE`.

**Step 2 — Update specs (top-down)**

1. **L0:** Add `priority INT DEFAULT 0` to tasks table schema
2. **L0.5:** Add `priority: number` to:
   - `Task`
   - `TaskWithDetails`
   - `CreateTaskInput`
   - `UpdateTaskInput`
3. **L1+L2:** Update `L1_L2_api_tasks_route.md` flow:
   - Insert includes `priority`
   - Sort by priority in GET

**Step 3 — Regenerate impacted files only**

1. Migration: `ALTER TABLE tasks ADD COLUMN priority INT DEFAULT 0;`
2. Spawn code-agent for:
   - `api/tasks/route.ts`
   - `api/tasks/[id]/route.ts`
   - `hooks/useTasks.ts`
   - `app/tasks/page.tsx`
3. Regenerate tests:
   - `tests/api_tasks_route.test.ts`
   - `tests/useTasks.test.ts`
   - `tests/tasks_page.test.ts`

**Everything else: UNTOUCHED.** Feed, chat, activities, albums — zero changes.

**Step 4 — Run tests on impacted files only**

```bash
bun test tests/api_tasks_route.test.ts tests/useTasks.test.ts tests/tasks_page.test.ts
```

Then run UST to verify end-to-end.

---

## Agent Invocation Pattern

**For every agent spawn:**

```typescript
Agent tool with:
- description: "[3-5 word task description]"
- prompt: `
${Read('tools/gsp/agents/gsp-[name]-agent.md')}

Context:
- BRIEF: ${Read('specs/BRIEF.md')}
- L0: ${Read('specs/L0_architecture.md')}
- L0.5: ${Read('specs/L0.5_interfaces.md')}
- L1+L2 (if applicable): ${Read('specs/L1_L2_[filename].md')}

Task: [specific task for this agent]
`
```

**Key:** Always pass relevant spec context to agent. Don't make agent search for it.

---

## File Structure (Generated)

After running GSP pipeline, your project looks like:

```
your-project/
├── CLAUDE.md                   # Project rules (auto-generated)
├── specs/
│   ├── BRIEF.md                # What we're building
│   ├── L0_architecture.md      # File graph + DB schema
│   ├── L0.5_interfaces.md      # EXACT signatures (sacred)
│   ├── L1_L2_[filename].md     # Per-file flows + contracts
│   ├── tests/
│   │   ├── [filename].test.ts  # Unit tests (from spec)
│   │   └── e2e/
│   │       └── [flow].test.ts  # Integration tests
│   └── ust/
│       ├── harness.ts          # API test harness
│       ├── scenarios/
│       │   └── [flow].test.ts  # Multi-actor scenarios
│       └── run_ust.ts          # UST runner
└── src/                        # Your application code
```

---

## Validation Metrics

Track these metrics to validate GSP effectiveness:

| Metric | Target | How to measure |
|--------|--------|----------------|
| Interface errors | 0 | Count signature mismatches in code review |
| First-pass success (files with full spec) | >90% | % files passing tests without code changes |
| Spec bugs caught before code | >5 | Count ambiguities found during L1+L2 writing |
| Token cost vs no-spec | ~10x reduction | Compare token usage (spec+code) vs (code+iterations) |
| Time to production (50 files) | <4 hours | From BRIEF to passing UST |

---

## Troubleshooting

### "Code-agent didn't follow hook X from spec"

→ Check L1+L2 spec: Is hook explicitly mentioned in flow?
→ If yes: spec is clear, agent error (retry or debug-agent)
→ If no: spec is ambiguous, update L1 step-by-step flow

### "Test-agent wrote tests that don't match L0.5"

→ L0.5 signature is not exact enough
→ Fix L0.5 → regenerate tests

### "Files don't integrate (import errors)"

→ L0.5 import graph is wrong
→ Update L0.5 exports/imports → regenerate files

### "UST fails but unit tests pass"

→ Multi-file integration issue (L0 graph problem)
→ Run e2e-agent to identify cross-file contract mismatch

---

## Philosophy Recap

> The spec compensates model capability. A small coder model with a complete spec produces better code than a frontier model without one.

**GSP insight:** The bottleneck isn't code generation — it's specification. When you specify exactly what each file does, what it exports, what it calls, and what it returns, code generation becomes transcription.

**L0.5 eliminates the most expensive error category:** code that compiles but breaks all callers at runtime (wrong parameter order, wrong return type, missing async, wrong field names).

---

## Quick Commands

```bash
# Start new GSP project
> new project: [description]

# During modification
> trace impact of [change] via L0.5 graph

# Debug persistent failures
> spawn gsp-debug-agent for [filename] test failures

# Custom agent
> create a [stack] agent with my [patterns]
```

---

**Version:** 1.2.0  
**Last updated:** 2026-04-07  
**Author:** EAR LAB
