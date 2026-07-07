# Skill Card — Coding Support

**Covers registry skills:** S09 (Coding support), S10 (Debugging support).
**Used in chains:** `skill_chains/code_debugging_chain.md`.

## Global constraints

- Never invent APIs, flags, or library behaviour. If unsure, say so in the assumptions list.
- No unrequested refactors; match existing style.
- Architecture decisions (new components, data models, API shape) are **Tier 1 work** —
  escalation trigger 7 in `MODEL_ROUTING_MATRIX.md`.

---

## S09 — Coding support

### Full prompt (T2)

```
Write {LANG} {VERSION} code for the spec below.

MUST:
1. Dependencies: standard library plus {ALLOWED_DEPS} only.
2. Match the style of the existing code sample.
3. Handle these error cases: {ERROR_CASES}.
4. Do not modify behaviour outside the spec.

SPEC:
{SPEC}

RELEVANT EXISTING CODE (interfaces/functions touched only):
{CODE}

Output: code block, then "ASSUMPTIONS:" (≤5 lines) listing anything you assumed
or could not verify, then "UNTESTED:" listing paths not covered.
```

### Compressed prompt (T3)

```
S09 {LANG}{VERSION}. Deps: stdlib+{ALLOWED_DEPS}. Match style. Handle: {ERROR_CASES}.
Code + ASSUMPTIONS≤5 + UNTESTED. SPEC: {SPEC} /// CODE: {CODE}
```

### Token notes
- Send only the interfaces/functions being touched — never whole files.
- For multi-file changes, one prompt per file with a shared 5-line change plan at the top
  (produced once by T1/T2).

---

## S10 — Debugging support

Two modes. **Diagnosis** (T1 best — this is where frontier reasoning pays for itself) and
**execution** (T3 — running defined test steps and reporting results).

### Diagnosis prompt (T1/T2)

```
Diagnose this bug. Do not propose fixes yet.

Output: up to 4 hypotheses, ranked by likelihood. For each:
- Hypothesis (1 line)
- Why it fits the evidence (1–2 lines)
- One discriminating test that would confirm or eliminate it

MUST: every hypothesis must be testable; tests must discriminate BETWEEN hypotheses,
not just "add logging".

ERROR OUTPUT (trimmed to informative lines):
{ERROR}

EXPECTED vs ACTUAL:
{EXPECTED} / {ACTUAL}

MINIMAL REPRODUCING CODE:
{REPRO}

ALREADY TRIED:
{TRIED}
```

### Execution prompt (T3)

```
S10-exec. Apply test step below to the code, report result in the fixed format.
STEP: {STEP}
CODE: {CODE}
Output: | step | expected | observed | hypothesis supported/eliminated |
```

### Compressed diagnosis prompt (T2)

```
S10. ≤4 ranked hypotheses + 1 discriminating test each. No fixes yet.
ERR: {ERROR} / EXP: {EXPECTED} / ACT: {ACTUAL} / REPRO: {REPRO} / TRIED: {TRIED}
```

### Token notes
- Trim stack traces to the frames in your code plus the first library frame.
- The minimal repro is the compression: reducing the failing case *is* most of the diagnosis.

---

## Typical flow

S01 intake → (bug?) S10 diagnosis (T1) → S10-exec test loop (T3, repeat) → S09 fix (T2/T3)
→ tests pass? → S22 gate. (Feature?) T1 change plan → S09 per file (T2/T3) → S22.
