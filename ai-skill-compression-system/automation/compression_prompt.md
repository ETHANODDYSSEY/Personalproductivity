# Automation — Prompt Compressor + Token-Budget Enforcer

Two copy-ready prompts. Compressor runs at **T2** (compression quality matters); enforcer at
**T4**.

---

## 1. Prompt Compressor

Shrinks an existing prompt while preserving every constraint. Used in
`skill_chains/prompt_creation_chain.md` step 4.

```
Compress this prompt for a {TARGET_TIER} model. Target: ≤{N} tokens.

RULES:
1. Every MUST/constraint survives — reworded shorter is fine, dropped is a defect.
2. Output format specification survives exactly.
3. Delete: politeness, role-play padding, explanations of why, duplicate rules,
   examples (unless marked KEEP), meta-commentary.
4. Convert prose instructions to compact rule lists.
5. Keep placeholders {LIKE_THIS} unchanged.
6. If the prompt cannot fit {N} tokens without dropping a constraint, say so and
   output the smallest compliant version instead.

Output:
COMPRESSED PROMPT:
<the prompt>
DROPPED: <what was removed, by category>
KEPT-CONSTRAINT COUNT: <original count> → <new count>   (must be equal)

PROMPT TO COMPRESS:
{PROMPT}
```

**Token control:** the KEPT-CONSTRAINT COUNT line is the self-check — unequal counts fail
programmatic validation and the compression is rejected. Always diff constraints before adopting
(`prompt_creation_chain.md` checkpoint), then benchmark compressed vs original.

---

## 2. Token-Budget Enforcer

Checks a proposed call against the budgets in `TOKEN_EFFICIENCY_RULES.md` §11 /
`schemas/token_budget_schema.json`, and names the fix when over.

```
Check this call against its token budget. Output JSON only:
{"within_budget":true|false,"prompt_est":0,"output_cap_set":true|false,
 "action":"none|compress_context|split_into_chain|batch_differently|escalate_review",
 "note":"≤15 words"}

BUDGETS (prompt tokens, excluding source material / output cap):
classify-route 150/80; extract 300/40% of source; rewrite 300/input-length;
draft 400/spec-cap; plan 350/450; analysis 500/700; synthesis 900/600; check 700/250.

RULES:
- prompt_est = rough token estimate of PROMPT below (words × 1.3).
- Over prompt budget >20% → action compress_context (or split_into_chain if it
  contains multiple tasks).
- No explicit output cap in the prompt → output_cap_set false, action escalate_review.
- Batchable repeated items sent one-per-call → batch_differently.

TASK CLASS: {CLASS}
PROMPT: {PROMPT}
```

**Token control:** enforcer itself ≈150 fixed tokens; run it only on new/changed templates and
sampled live calls, not every call — enforcement must not cost more than the waste it prevents.
Word-count × 1.3 is a crude estimate; calibrate against your real tokeniser when precision
matters.
