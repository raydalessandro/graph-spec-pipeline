# Model Routing and Custom Agents — Reference

## Contents
- Model routing table
- Custom agents overview
- How to create custom agents
- Integration with pipeline

---

## Model routing

Route agents to the right model based on task complexity:

| Agent | Default | Effort | When to upgrade |
|-------|---------|--------|----------------|
| gsp-spec-agent | sonnet | medium | Complex business logic |
| gsp-test-agent | sonnet | medium | Rarely |
| gsp-code-agent | sonnet | medium | Files > 300 lines |
| gsp-e2e-agent | sonnet | medium | Rarely |
| gsp-review-agent | sonnet | medium | Rarely |
| gsp-debug-agent | opus | high | Always (needs deep reasoning) |
| gsp-security-agent | sonnet | medium | Rarely |
| gsp-ust-agent | sonnet | medium | Complex multi-actor |
| gsp-create-agent | sonnet | medium | Rarely |

For CRUD files (simple GET/POST/PATCH/DELETE), use haiku as code-agent.
L0.5 signatures are specific enough for haiku to transcribe correctly.

---

## Custom agents

Project-specific specialist agents that carry pre-loaded knowledge
about your stack. Reduce token waste on pattern rediscovery.

**Why:** A generic code-agent writing a Supabase query spends tokens
figuring out join syntax every time. A Supabase specialist already knows it.

**Format:**
```markdown
---
name: gsp-[name]-agent
description: "[trigger description]"
model: [haiku|sonnet|opus]
maxTurns: [10-40]
---

[Role and expertise]

## Known Patterns
[Copy-pasteable code patterns]

## Gotchas
[Things that waste tokens when rediscovered]

## Rules
[Inherits all GSP rules + specialist additions]
```

**Integration:** Custom agents slot in by file pattern matching:
- Files importing `@supabase` → gsp-supabase-agent
- Files in `api/` → gsp-api-agent
- Files matching `use*.ts` → gsp-hooks-agent
- No match → default GSP agent for that phase

**Knowledge files:** Store reusable patterns in `agents/knowledge/[name]-patterns.md`.
Persists across projects.

Use the `gsp-create-agent` for guided creation through interview.
