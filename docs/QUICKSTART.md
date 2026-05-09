# GSP Quick Start — For AILA

**Location:** `ORGANON_TECH/tools/gsp/`  
**Purpose:** Reproduce GSP plugin native workflow manually (e.g., via Telegram bot)

---

## When to Use

User says:
- "Build [something]"
- "New project: [description]"
- "Create [app/feature] from spec"

→ **Trigger GSP workflow**

---

## The 6 Phases (Summary)

| Phase | Output | Tool |
|-------|--------|------|
| 0 — Conversation | `specs/BRIEF.md` | Ask clarifying questions |
| 1 — Architecture | `specs/L0_architecture.md` | Spawn `gsp-project-init` |
| 2 — Interface | `specs/L0.5_interfaces.md` | Write manually (EXACT signatures) |
| 3 — Detail | `specs/L1_L2_[file].md` | Spawn `gsp-spec-agent` (parallel) |
| 4 — Code | Tests + Code | Spawn `gsp-test-agent` + `gsp-code-agent` (blind) |
| 5 — UST | Multi-actor scenarios | Spawn `gsp-ust-agent` |

---

## Files to Read

**For methodology:**
- `skills/graph-spec-pipeline/SKILL.md` (256 lines — full pipeline)

**For manual workflow:**
- `USAGE.md` (detailed step-by-step guide)

**For agents:**
- `agents/gsp-[name]-agent.md` (10 agent definitions)

---

## Agent Spawn Pattern

```
Agent tool with:
- description: "[task]"
- prompt: |
    ${Read('ORGANON_TECH/tools/gsp/agents/gsp-[name]-agent.md')}
    
    Context:
    - BRIEF: ${Read('specs/BRIEF.md')}
    - L0: ${Read('specs/L0_architecture.md')}
    - L0.5: ${Read('specs/L0.5_interfaces.md')}
    
    Task: [specific task]
```

---

## Key Principles

1. **L0.5 is sacred** — EXACT signatures prevent integration errors
2. **Blind testing** — Test-agent never sees code, code-agent never sees tests
3. **Parallel execution** — Spawn 10+ agents concurrently for speed
4. **Spec bugs caught first** — Fix spec, regenerate files (not vice versa)
5. **Graph-driven modifications** — L0.5 tells you exactly what to touch

---

## Quick Commands

```bash
# Read full methodology
cat ORGANON_TECH/tools/gsp/skills/graph-spec-pipeline/SKILL.md

# Read usage guide
cat ORGANON_TECH/tools/gsp/USAGE.md

# List agents
ls ORGANON_TECH/tools/gsp/agents/

# Read specific agent
cat ORGANON_TECH/tools/gsp/agents/gsp-code-agent.md
```

---

## Empirical Validation

| Project | Files | Lines | Time | Interface Errors | Spec Bugs Caught |
|---------|-------|-------|------|------------------|------------------|
| session.ts | 1 | 650 | — | 0 (vs 8 without GSP) | — |
| La Famiglia | 50 | 10K+ | 3h | 0 | 8 (before code) |

**Target metrics:**
- Interface errors: **0**
- First-pass success: **>90%**
- Token cost: **~10x reduction** vs no-spec

---

## Test Case (To Validate)

**Project:** Simple blog API  
**Goal:** Verify code-agent follows hooks/spec exactly  
**Expected:** 0 interface errors, <1h to production

---

**Version:** 1.2.0  
**Status:** Ready for testing (2026-04-07)
