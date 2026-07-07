# Skill Card — Research Synthesis

**Covers registry skills:** S03 (Research planning), S04 (Source evaluation),
S05 (Evidence synthesis).
**Used in chains:** `skill_chains/research_report_chain.md`,
`skill_chains/academic_assignment_chain.md`.

## Global constraints

- **No invented sources, quotes, or figures — ever.** Sources must be supplied in context.
- Findings carry epistemic tags: `[FACT-src#]`, `[INFERENCE]`, `[ASSUMPTION]`.
- Contradictions between sources are surfaced, never smoothed over.

---

## S03 — Research planning (T1 best)

### Full prompt (T1)

```
Design a research plan.

GOAL: {GOAL}
SCOPE LIMITS: {LIMITS}
TIME BUDGET: {TIME}

Output:
1. Up to 7 numbered research questions (specific, answerable, non-overlapping).
2. For each: source types to consult, in search order.
3. For each: a concrete stop criterion ("stop when 3 independent sources agree or 5 checked").
4. One line: what is explicitly out of scope.

No methodology essay — the plan only.
```

### Compressed prompt (T2)

```
S03. ≤7 Qs + source types + stop criteria + out-of-scope line. No essay.
GOAL: {GOAL} / LIMITS: {LIMITS} / TIME: {TIME}
```

---

## S04 — Source evaluation (T2)

### Full prompt

```
Evaluate ONLY the sources listed below against the research question. Do not add sources.

Output table: | Source | Relevance 1–5 | Credibility 1–5 | Recency | Bias note (≤15 words) | Use/Skip |

MUST:
1. Every listed source appears exactly once.
2. Credibility considers: publication type, author authority, method transparency.
3. "Skip" requires a reason in the bias note.

QUESTION: {QUESTION}

SOURCES (title + excerpt each):
{SOURCES}
```

### Compressed prompt (T3)

```
S04. Table: source/rel 1-5/cred 1-5/recency/bias≤15w/use-skip. Listed sources only.
Q: {QUESTION} /// {SOURCES}
```

---

## S05 — Evidence synthesis (T1 best; T2 minimum)

### Full prompt (T1/T2)

```
Synthesise findings from the evaluated sources below.

Output:
1. Up to 10 findings. Each tagged:
   [FACT-src#] — directly stated in source # (quote the figure verbatim)
   [INFERENCE] — reasonably follows from tagged facts (name which)
   [ASSUMPTION] — needed but unevidenced
2. CONTRADICTIONS: list any source disagreements explicitly (src# vs src#, on what).
3. GAPS: what the sources do not cover relative to the question.

MUST: every [FACT] traces to a supplied source; no blending sources into
unsupported composite claims.

QUESTION: {QUESTION}

SOURCE DIGESTS (from S02/S04):
{DIGESTS}
```

### Compressed prompt (T2)

```
S05. ≤10 findings tagged FACT-src#/INFERENCE/ASSUMPTION + CONTRADICTIONS + GAPS.
No composite claims. Q: {QUESTION} /// {DIGESTS}
```

### Token notes
- Feed **digests** (S02 output), never full sources — typically a 50–70% context saving.
- Cap of 10 findings prevents the "everything is a finding" sprawl that doubles output cost.

---

## Typical flow

S01 intake → S03 plan (T1) → gather sources (human/tooling) → S02 digest each (T2/T3) →
S04 evaluate (T2) → S05 synthesise (T1/T2) → downstream: S06 academic draft, or S07 business
analysis, or S26 summary → S22 gate.
