# Changelog

## v2.0.0 — 2026-04-08

### New agents
- **gsp-architect-agent** — Produces L0 + L0.5 from BRIEF in fresh context. Includes Infrastructure Decisions and Security Boundaries sections.
- **gsp-spec-reviewer** — Mandatory gate between Phase 2 and Phase 3. Validates L0.5 against L0 and BRIEF. Severity system (CRITICAL/HIGH/MEDIUM/LOW) with 80% confidence threshold. Verdicts: APPROVE / REVISE / BLOCK. Max 3 iteration loop with architect.
- **gsp-supabase-agent** — Generates Supabase migrations, seed, config. 9 migration rules ($$-quoting, auth.users seed, prepared statement limits) + 8 Postgres best practices (index FK, timestamptz, cursor pagination, RLS patterns).

### Updated agents
- **gsp-code-agent** — Hard limit 10 files per batch. Progress tracking (reports written X/Y). BATCH_OVERFLOW detection. DESIGN.md awareness for UI files.

### Pipeline changes
- **Phase 0**: BRIEF checklist mandatory (actors, failure modes, secrets, serverless, design intent). Phase decomposition for projects >15 files.
- **Phase 1-2**: Now handled by gsp-architect-agent (fresh context) instead of orchestrator.
- **Phase 2.5**: New spec review gate. No code written until reviewer approves.
- **Phase 4**: Auto-batching from L0 dependency DAG. 9 implementation layers. Verification step after each code-agent batch.
- **Phase 5**: Supabase setup step before UST via gsp-supabase-agent.
- **Modifying projects**: Blast radius analysis from L0 dependency graph.

### Internationalization
- L1/L2 terms translated to English: CHIAMA→CALLS, FIRMA→SIGNATURE, PURA→PURE, EFFETTI→EFFECTS, LOGICA→LOGIC
- All spec formats, agent prompts, and examples updated

### SKILL.md
- Rewritten Phase 0, 1-2, added Phase 2.5
- Auto-batching rules with dependency layers and examples
- Updated circuit breakers, checkpoints, iteration paths
- Blast radius section for project modifications

### Documentation
- CLAUDE.md updated (13 agents, new pipeline diagram)
- README.md rewritten for v2.0
- Separated from ORGANON — standalone directory at `GSP/`

### Pattern sources
- `code-review-graph`: blast radius, risk scoring, community detection for batching
- `ClawTeam`: DAG execution with blocked-by dependencies
- `everything-claude-code`: severity-based review, phase decomposition, Postgres best practices
- `awesome-design-md`: design intent as BRIEF input, ambiguity reduction across pipeline

---

## v1.3.0 — 2026-04-07

- 67 Hub V2 build: 93 files, 128 tests, 100% first-pass on batches ≤10 files
- GSP_IMPROVEMENTS.md: 9 Supabase migration rules, 10-file limit discovery, spec reviewer proposal
- Installed in ORGANON (junction + agent copies)

## v1.2.0 — 2026-04-06

- La Famiglia build: 50 files, 10K lines, 3h to production
- 8 spec bugs caught before code
- 10 agents complete

## v1.1.0

- session.ts validation: 0 interface errors with L0.5 (8 without)
- L0.5 cross-file validation table introduced

## v1.0.0

- Initial pipeline: 6 phases, 4 spec levels
- Core agents: spec, test, code, review, debug, e2e, security, ust, project-init, create
