# Graph Spec Pipeline (GSP)

## What this is
A Claude Code skill + agents system that builds software through specs, not prompts. 7-phase pipeline, 13 specialized agents, 4 spec levels, empirically validated.

## Structure
```
.claude/
  skills/graph-spec-pipeline/     — SKILL.md (auto-triggers on "build", "new project")
    reference/                    — spec-formats, testing-phases, orchestration, ust, validation
    examples/                     — real-world spec examples
  agents/                         — 13 agent definitions with frontmatter
docs/                             — USAGE, QUICKSTART, IMPROVEMENTS
README.md                         — project overview
```

## Pipeline
```
Phase 0:   Orchestrator ↔ Human → BRIEF (checklist verified, design intent)
Phase 1-2: gsp-architect-agent (fresh) → L0 + L0.5
Phase 2.5: gsp-spec-reviewer (fresh) → APPROVE / REVISE / BLOCK
Phase 3:   gsp-spec-agent (fresh, parallel) → L1+L2 per file
Phase 4:   gsp-test-agent + gsp-code-agent (fresh, parallel, batched ≤10 files)
Phase 5:   gsp-ust-agent → multi-actor tests on LIVE app
```

## Agents (13)

| Agent | Role |
|-------|------|
| gsp-architect-agent | Fresh context: BRIEF → L0 + L0.5 |
| gsp-spec-reviewer | Gate: validates L0.5 vs L0 vs BRIEF (APPROVE/REVISE/BLOCK) |
| gsp-spec-agent | L1+L2 per file from specs |
| gsp-test-agent | Tests from spec only (blind to code) |
| gsp-code-agent | Code from spec only (blind to tests, max 10 files/batch) |
| gsp-review-agent | Two-stage review (graph compliance + quality) |
| gsp-debug-agent | Deep diagnosis after 3 failed attempts |
| gsp-e2e-agent | Cross-file integration tests |
| gsp-security-agent | Optional security review |
| gsp-ust-agent | User Scenario Testing on live app |
| gsp-supabase-agent | Supabase migrations, seed, config (9 rules) |
| gsp-project-init | Initialize project structure |
| gsp-create-agent | Create custom specialist agents |

## Rules for contributing
1. Agent definitions use Claude Code frontmatter format (name, description, model, maxTurns)
2. The SKILL.md is the source of truth for the methodology — agents reference it, not the other way around
3. Every claim in README.md must have empirical backing — no unvalidated promises
4. Agent prompts must be specific and actionable — "write good code" is not acceptable
5. L0.5 signatures are SACRED throughout all documentation — if an example shows a signature, it must be exact

## Key files
- `.claude/skills/graph-spec-pipeline/SKILL.md` — the full methodology (read this first)
- `.claude/agents/gsp-architect-agent.md` — produces L0+L0.5 from BRIEF in fresh context
- `.claude/agents/gsp-spec-reviewer.md` — gate with severity system + confidence threshold
- `.claude/agents/gsp-supabase-agent.md` — Supabase setup with 9 migration rules + 8 Postgres best practices
- `docs/GSP_IMPROVEMENTS.md` — lessons learned from 67 Hub V2, roadmap

## Testing locally
Open Claude Code from this directory — skill and agents are auto-discovered from `.claude/`.
Say "new project" or "build an app" — the skill should trigger automatically.

## Empirical validation
- v1.1: session.ts (650 lines) — 0 interface errors with L0.5 (8 without)
- v1.2: La Famiglia (50 files, 10K lines) — 8 spec bugs caught before code, 3h to production
- v1.3: 67 Hub V2 (93 files, 128 tests) — 100% first-pass on batches ≤10 files, 10 spec review criticalities caught
- v2.0: Architectural overhaul — architect-agent + spec-reviewer gate, auto-batching, Supabase agent
