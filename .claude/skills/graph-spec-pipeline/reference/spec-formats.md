# Spec Level Formats — Detailed Reference

## Contents
- L0 — Architecture format
- L0.5 — Interface format + checklist
- L1 — Flow format
- L2 — Contract format

---

## L0 — Architecture

One block per file:
```
FILE: [filename]
  TYPE:    [handler | stateful class | utility | config | types | entry]
  IMPORT:  [files/modules imported]
  EXPORT:  [what it exports]
  ROLE:    [one sentence]
```

Plus dependency graph:
```
DEPENDENCY GRAPH:
  entry.ts → config.ts, handlers/*.ts
  handlers/voice.ts → session.ts, security.ts
```

Rules:
- One file = one responsibility
- Max 5-6 internal imports per file
- No import cycles
- types file imports nothing internal

---

## L0.5 — Interface

### Functions
```
FUNCTION: [name]
SIGNATURE: [async?] ([exact params with types]) => [return type]
EXPORT:    [named | default]
```

### Classes
```
CLASS: [ClassName]

  INIT:
    [property] = [exact initial value]           — type

  PRIVATE STATE:
    [property] = [exact initial value]           — type

  DERIVED PROPERTIES:
    get [name](): [type]                         → [derivation logic]

  PUBLIC METHODS:
    [async?] [name]([exact params]): [return type]

  PRIVATE METHODS:
    [async?] [name]([exact params]): [return type]
```

### Types
```
TYPE: [TypeName] = {
  [field]: [type]     ← [notes]
  [field]: [type]
}
```

### L0.5 Per-file checklist
```
□ All public methods/properties listed?
□ Parameter order exact?
□ Optional parameters have ?
□ Async methods marked async?
□ Return types exact (Promise<X> for async)?
□ Init values of properties exact?
□ Field names in compound types exact?
□ Visibility (public/private) correct?
```

### Cross-file validation (run once after all L0.5)
- Every CALL in file A matches an EXPORT in file B
- Parameter types match across boundaries
- Return types match
- If A calls B with 3 params, B must accept 3

---

## L1 — Flow

Step-by-step per function:
```
### FUNCTION: functionName

STEP 1: description
  INPUT:  what comes in
  LOGIC: what happens
  OUTPUT: what goes out
  CALLS: [externalFunction] → from [file]

STEP 2: ...

ERROR: what happens if step N fails
```

Rules:
- Each step is one logical operation
- CALLS references must match L2 contracts
- Include error/edge case handling
- If conflict with L0.5, L0.5 wins

---

## L2 — Contracts

One block per external function called:
```
### functionName
SIGNATURE: exact signature including types
FILE:      where it comes from (module or path)
PURE:      yes | no (pure function or has side effects)
EFFECTS:   side effects description (if not pure)
OUTPUT:    what it returns, including error cases
```

Rules:
- Every function called from outside the file gets an L2 entry
- Signatures must match the real API/library
- Include error behaviors (what does it throw/return on failure)
