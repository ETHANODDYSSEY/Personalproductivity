# Skill Card — Prompt Engineering

**Covers registry skills:** S12 (Prompt engineering), S02 (Context compression).
**Used in chains:** `skill_chains/prompt_creation_chain.md`; S02 appears in nearly every chain.

## Global constraints

- Every prompt produced must contain: output format, quality standard, constraints — and nothing
  that hasn't earned its tokens (`TOKEN_EFFICIENCY_RULES.md`, mandatory rule).
- Prompts are designed **for a stated tier**: lower tier ⇒ fewer rules, tighter structure,
  shorter context.

---

## S12 — Prompt engineering (T1 best — designing for cheap models is frontier work)

### Full prompt (T1)

```
Design a prompt.

TASK the prompt must perform: {TASK}
TARGET MODEL TIER: {TIER}   (T1 frontier / T2 mid / T3 cheap / T4 tiny / T5 local)
TOKEN BUDGET for the prompt: {N} tokens
KNOWN FAILURES from previous attempts (if any): {FAILURES}

Output:
1. PROMPT: copy-ready, within budget, containing output format + constraints
   (MUST list ≤7 for T3, ≤5 for T4).
2. VARIABLES: list of {PLACEHOLDERS} with one-line descriptions.
3. RATIONALE: ≤3 lines — why this structure for this tier.
4. RISKS: ≤3 known quality risks and what to watch for.

MUST: no vague quality words ("be excellent", "think hard") — concrete, checkable
constraints only.
```

### Compressed prompt (T2)

```
S12 for {TIER}, ≤{N}tok. Output: PROMPT (format+MUST list) / VARIABLES /
RATIONALE≤3 / RISKS≤3. Concrete constraints only. Task: {TASK}. Failures: {FAILURES}
```

### Tier-adaptation rules (embed these when designing)

| Target tier | MUST items | Context | Examples | Reasoning asked for |
|---|---|---|---|---|
| T2 | ≤10 | ≤30k | if format unusual | brief justifications |
| T3 | ≤7 | ≤4k ideal | one, only if zero-shot fails | 1-line justifications |
| T4 | ≤5 | ≤2k | avoid; schema is the example | none — artefacts only |

---

## S02 — Context compression (T2 best; T3 minimum)

### Full prompt (T2)

```
Compress the context below for the downstream task. This digest will be the ONLY
context the next model sees.

DOWNSTREAM TASK: {TASK}

MUST:
1. ≤{N} words.
2. Open with "MUST-KEEP:" — every name, number, date, and stated constraint the task
   needs, verbatim.
3. Then "DIGEST:" — task-relevant content only, bullets.
4. Add nothing; interpret nothing; if something is ambiguous in the source, keep the
   ambiguity visible.

CONTEXT:
{CONTEXT}
```

### Compressed prompt (T3)

```
S02 for task: {TASK}. ≤{N}w. MUST-KEEP (verbatim names/numbers/dates/constraints)
then DIGEST bullets. No additions. {CONTEXT}
```

### Notes
- Skip below ~300 tokens of context — the compression call costs more than it saves.
- **The digest becomes ground truth for every later step.** For high-stakes chains, verify the
  digest once (T1 or human) before proceeding — see `TOKEN_EFFICIENCY_RULES.md` §12.

---

## Typical flow

New repeated task appears → S12 designs the prompt (T1) → benchmark it
(`EVALUATION_HARNESS.md`) → failures logged → S12 revises (one change at a time) →
template stored in `prompt_templates/` with a version number.
