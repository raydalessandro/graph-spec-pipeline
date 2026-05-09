# Empirical Validation — Reference

## Test 1: session.ts (v1.1)

**Subject:** Claude Telegram Bot, session.ts (~650 lines)
**Model:** Deepseek base (not frontier)

| Metric | Without L0.5 | With L0.5 |
|--------|-------------|-----------|
| Interface errors | 8 | 0 |

**Error types eliminated:** wrong signatures, missing methods,
wrong field names, sync vs async, wrong init values, wrong visibility.

**Result:** 100% elimination of interface error category.

---

## Test 2: La Famiglia (v1.2)

**Subject:** Family social network PWA
**Scale:** ~50 files, 10K+ lines of code
**Design:** Claude.ai (Opus) for Phases 0-2
**Coding:** Claude Code (Opus) with multi-agent parallel execution

### Phase 3 findings (before any code)
8 spec inconsistencies caught:
1. compressImage in L0 but missing from L0.5
2. middleware 302 redirect breaking API fetch (should be 401 JSON)
3. useChat realtime INSERT payload without author join
4. 'use client' directive missing on all hooks (App Router)
5. Album photos DELETE route needed nested [photoId] file
6. Offline queue can't handle image File objects
7. deleteImage fire-and-forget not documented as design choice
8. Spec files saved in wrong directory by parallel agents

### Phase 4 findings
- Code agents produced production-grade code on first pass
  for ALL files with complete L1+L2 specs
- Remaining bugs only in files coded from L0.5 alone (no L1+L2)
- FormData key naming bug (`images[]` vs `images`) caught by test,
  classified SPEC_BUG + CODE_BUG, fixed in spec + code + test

### Metrics
| Metric | Value |
|--------|-------|
| Total dev time (spec to running app) | ~3 hours |
| Spec bugs caught before code | 8 |
| First-pass success (files with L1+L2) | ~95% |
| First-pass success (files with L0.5 only) | ~80% |
| Token cost vs no-spec approach | ~10x reduction (estimated) |

### Key finding
Spec quality directly predicts code quality. Files with L0.5 + L1 + L2
had near-zero bugs. Files with only L0.5 had minor bugs fixable in minutes
because the graph traced them to exact locations.
