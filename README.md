# Graph Spec Pipeline (GSP)

**Transform ideas into production code through specs, not prompts.**

A Claude Code skill + agents system that runs a 7-phase pipeline with 4 spec levels and 13 specialized agents. Instead of asking AI to "build me an app" and hoping for the best, GSP produces exact interface contracts that eliminate errors before any code is written.

## The Problem

AI coding tools generate code fast but break fast. The typical loop:
```
write code → error → send error + full context back → try again → different error → bigger context → ...
```

Each iteration costs more tokens than the last. Complex projects hit token limits, context degradation, and cascading interface mismatches between files.

## The Solution

Separate thinking from execution, with fresh-context agents at every stage:
```
conversation → architecture (fresh) → spec review (fresh) → detailed flows → test-first code → user scenario testing
```

The spec is the product. Code is just the spec compiled into a programming language.

## Results

### Empirical Validation

| Metric | Without GSP | With GSP |
|--------|------------|---------|
| Interface errors (session.ts, 650 lines) | 8 | 0 |
| Time from idea to running app (50 files, 10K lines) | — | ~3 hours |
| Spec bugs caught before code (by spec-reviewer) | 0 | 10 |
| Code-agent first-pass success (batches ≤10 files) | ~60% | 100% |
| Token cost for equivalent project | baseline | ~10x reduction |

### Validated on real projects
- **Claude Telegram Bot** — session.ts (650 lines): 100% elimination of interface errors
- **La Famiglia** — Family social network PWA (50 files, 10K+ lines): built from spec to production in 3 hours
- **67 Hub V2** — Artist management platform (93 files, 128 tests): 100% first-pass on all batches ≤10 files, 10 architectural criticalities caught by spec review before any code was written

## How It Works

### The 7 Phases

```
Phase 0   — Conversation    → BRIEF (checklist verified, design intent)
Phase 1-2 — Architecture    → L0 + L0.5 (architect-agent, fresh context)
Phase 2.5 — Spec Review     → APPROVE / REVISE / BLOCK (spec-reviewer, fresh context)
Phase 3   — Detail          → L1 + L2 per file (parallelizable)
Phase 4   — Test-First Code → batched ≤10 files, DAG-ordered, with verification
Phase 5   — User Scenarios  → multi-actor tests on LIVE app
```

### The 4 Spec Levels

- **L0 — Architecture**: What files exist, who imports who, dependency graph, infrastructure decisions, security boundaries
- **L0.5 — Interface**: EXACT function signatures, types, return values. The contract that prevents errors. This is the most critical document.
- **L1 — Flow**: Step-by-step internal logic per function
- **L2 — Contracts**: Exact signatures of every external dependency called

### The Key Insight

**L0.5 eliminates the most expensive error category**: code that compiles but breaks all callers at runtime (wrong parameter order, wrong return type, missing async, wrong field names). When every file is coded against exact signatures, files integrate correctly on first try.

### The Spec Review Gate (v2.0)

Phase 2.5 is the highest-ROI step in the pipeline. A fresh-context reviewer validates L0.5 against L0 and the BRIEF:
- Checks that every feature in the BRIEF has implementation in L0/L0.5
- Catches security gaps (exposed tokens, missing RLS)
- Catches infrastructure impossibilities (in-memory cache on serverless)
- Uses severity levels (CRITICAL/HIGH/MEDIUM/LOW) with 80% confidence threshold
- Max 3 iterations with the architect → then BLOCK for human review

Cost: ~5 minutes. Savings: hours of backtrack from architectural bugs in code.

### The 13 Agents

| Agent | Phase | Role |
|-------|-------|------|
| `gsp-project-init` | 0 | Initialize project with CLAUDE.md and specs/ |
| `gsp-architect-agent` | 1-2 | Fresh context: BRIEF → L0 + L0.5 |
| `gsp-spec-reviewer` | 2.5 | Gate: validates specs vs BRIEF (APPROVE/REVISE/BLOCK) |
| `gsp-spec-agent` | 3 | Write L1+L2 specs from L0.5 |
| `gsp-test-agent` | 4A | Write tests from spec (never sees code) |
| `gsp-code-agent` | 4B | Write code from spec (never sees tests, max 10 files/batch) |
| `gsp-e2e-agent` | 4D | Cross-file integration tests |
| `gsp-review-agent` | 4C | Two-stage: graph compliance + quality |
| `gsp-debug-agent` | escalation | Diagnosis on 3x test failure |
| `gsp-security-agent` | optional | Security review via L2 attack surface |
| `gsp-supabase-agent` | pre-5 | Supabase migrations, seed, config (9 rules + Postgres best practices) |
| `gsp-ust-agent` | 5 | Multi-actor live app testing |
| `gsp-create-agent` | any | Create custom specialist agents |

### Auto-Batching (v2.0)

Phase 4 automatically batches files by dependency layer:
```
Layer 1: Types, config          → run first
Layer 2: Pure logic             → after Layer 1 (with tests)
Layer 3: Infrastructure         → after Layer 1-2
Layer 4: Data access            → after Layer 1-3 (with tests)
Layer 5-9: Stores → Hooks → Routes → Components → Pages
```
Max 10 files per batch, 1 domain per batch. Verification step after each batch ensures no missing files.

### User Scenario Testing (UST)

Tests what humans test manually but AI agents can't test implicitly:
- **Multi-user flows**: User A confirms an activity → User B sees the change
- **Notification delivery**: Action triggers correct notification to correct user
- **Permission boundaries**: Admin-only operations fail for non-admin
- **State consistency**: Data persists correctly across sessions

UST runs against the LIVE app with REAL API calls. No mocking.

## Installation

Copy the `.claude/` directory into your project:
```bash
git clone https://github.com/earlab/graph-spec-pipeline.git
cp -r graph-spec-pipeline/.claude/ your-project/.claude/
```

Or open Claude Code from this directory — skill and agents are auto-discovered.

## Usage

Just start a project:

```
> I want to build a family social network PWA with recurring activity management
```

The GSP skill triggers automatically and starts Phase 0 (conversation). It will:
1. Ask clarifying questions + verify BRIEF checklist (including design intent)
2. Spawn architect-agent to produce L0 + L0.5 (fresh context)
3. Spawn spec-reviewer to validate (up to 3 rounds)
4. Generate L1+L2 per file (spec-agents in parallel)
5. Auto-batch and write tests then code (DAG-ordered, ≤10 files/batch)
6. Run UST on the live app

### Modifying an existing project

GSP traces the **blast radius** from L0 dependencies:
```
Changed: lib/api.ts
  → imported by: hooks/useAuth.ts, hooks/usePosts.ts, lib/data-access.ts
    → imported by: components/LoginForm.tsx, pages/posts.tsx
Blast radius: 5 files — only these need spec/code updates
```

## Project Structure

```
GSP/
├── .claude/
│   ├── skills/graph-spec-pipeline/
│   │   ├── SKILL.md               # Full methodology (auto-triggers)
│   │   ├── reference/             # Spec formats, testing, orchestration, UST
│   │   └── examples/              # Real-world spec examples
│   └── agents/                    # 13 agent definitions
├── docs/
│   ├── GSP_IMPROVEMENTS.md        # Lessons learned, roadmap
│   ├── USAGE.md                   # Manual workflow guide
│   └── QUICKSTART.md              # Quick start guide
├── CLAUDE.md                      # Project instructions for Claude
├── README.md
└── LICENSE
```

## Philosophy

> The spec compensates model capability. A small coder model with a complete spec produces better code than a frontier model without one.

GSP was born from a practical need: build reliable software with AI agents. The discovery was that the bottleneck isn't code generation — it's specification. When you specify exactly what each file does, what it exports, what it calls, and what it returns, code generation becomes transcription.

Every rule in the pipeline exists because its absence caused a specific, documented failure.

## License

MIT — see [LICENSE](LICENSE)

## Credits

Created by **EAR LAB** — AI orchestration and multi-agent systems.

v2.0 — April 2026
