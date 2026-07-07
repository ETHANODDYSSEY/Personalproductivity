# Template — Coding (Tier 2–3)

**Version:** 1.0 · **Target tier:** T2 (T3 for small, well-spec'd functions) · **Skills:** S09, S10

## Purpose

Spec-driven code writing and the cheap half of debugging. Architecture and diagnosis planning
stay at T1 (`skill_chains/code_debugging_chain.md`).

## Copy-ready prompt — implementation (S09)

```
Write {LANG} {VERSION} code for the SPEC.

MUST:
1. Dependencies: standard library + {ALLOWED_DEPS} only. Do not invent APIs — if unsure
   an API exists, say so in ASSUMPTIONS instead of using it.
2. Match the style of EXISTING CODE.
3. Handle: {ERROR_CASES}.
4. Change nothing outside the spec; no unrequested refactors.

SPEC:
{SPEC}

EXISTING CODE (only the interfaces/functions touched):
{CODE}

Output: code block → "ASSUMPTIONS:" (≤5 lines) → "UNTESTED:" (paths not covered).
```

## Copy-ready prompt — debug test execution (S10-exec, T3)

```
Apply the test step to the code. Report only the table row.
STEP: {STEP}
CODE: {CODE}
Output: | step | expected | observed | hypothesis supported/eliminated |
```

## Variables

| Placeholder | Meaning |
|---|---|
| `{LANG} {VERSION}` | Language and version — always both (version drift causes invented APIs) |
| `{ALLOWED_DEPS}` | Explicit allow-list; "none" is a valid value |
| `{ERROR_CASES}` | Error handling that must exist |
| `{SPEC}` | Input/output behaviour, edge cases |
| `{CODE}` | Touched interfaces only — never whole files |
| `{STEP}` | One test step from the T1 diagnosis plan |

## Token-saving notes

- Interfaces-only context is the big saving: a 40-line interface extract versus an 800-line file.
- Multi-file changes: one call per file under a shared 5-line plan produced once at T1/T2.
- Test results as table rows, not pasted logs.

## Quality risks

- Invented APIs — MUST 1's "say so instead" clause plus compile/test verification. Code that was
  never run is never reported as working (system-wide rule).
- Silent behaviour changes outside the spec — diff review catches; MUST 4 deters.
- An empty ASSUMPTIONS section from a cheap model usually means it didn't look — treat as a
  yellow flag, not reassurance.

## Best use cases

Functions/classes against a clear spec; test writing from behaviour descriptions; mechanical
refactors with exact instructions; the edit-test-report debugging loop.

## Example (filled in, abbreviated)

```
Write Python 3.12 code for the SPEC.
MUST: 1. stdlib only … 4. [as above]
SPEC: Function parse_budget(lines: list[str]) -> dict[str, Decimal].
Each line "category: amount" (amount like "£12.50" or "12.50"). Ignore blank lines.
Raise ValueError naming the line number for malformed lines. Duplicate categories: sum them.
EXISTING CODE:
def parse_tasks(lines: list[str]) -> list[Task]:   # style reference: docstring + early raises
    ...
```
