# Template — Research (Tier splits by step)

**Version:** 1.0 · **Skills:** S03 (T1) → S04 (T2) → S05 (T1/T2)

## Purpose

The three research steps in one place: plan, evaluate sources, synthesise. Steps run as separate
calls at different tiers — do not merge them into one prompt (see
`skill_chains/research_report_chain.md`).

## Step A — Research plan (T1, fable_max_effort style)

```
Design a research plan. Output only: up to 7 numbered questions (specific, answerable,
non-overlapping); per question: source types in search order + a concrete stop criterion;
one out-of-scope line.
GOAL: {GOAL}  LIMITS: {LIMITS}  TIME: {TIME}
```

## Step B — Source evaluation (T2)

```
Evaluate ONLY these sources against the question. Do not add sources.
Table: | Source | Relevance 1–5 | Credibility 1–5 | Recency | Bias (≤15 words) | Use/Skip |
Credibility weighs: publication type, author authority, method transparency.
"Skip" requires a reason.
QUESTION: {QUESTION}
SOURCES: {SOURCES}
```

## Step C — Evidence synthesis (T1; T2 acceptable for low stakes)

```
Synthesise findings from the digests. Output:
1. ≤10 findings, each tagged [FACT-src#] (figure verbatim) / [INFERENCE] (from which facts)
   / [ASSUMPTION].
2. CONTRADICTIONS: src# vs src#, on what.
3. GAPS: what the sources don't cover.
MUST: every [FACT] traces to a supplied source; no composite claims blending sources.
QUESTION: {QUESTION}
DIGESTS: {DIGESTS}
```

## Variables

| Placeholder | Meaning |
|---|---|
| `{GOAL}`/`{LIMITS}`/`{TIME}` | Research goal, scope limits, time budget |
| `{QUESTION}` | The research question this step serves |
| `{SOURCES}` | Title + excerpt per source — real sources only, in context |
| `{DIGESTS}` | S02 digests of the "Use" sources from step B |

## Token-saving notes

- Stop criteria in step A cap how much material ever enters the pipeline — the biggest saving
  is the reading you don't do.
- Step B kills weak sources **before** they are digested and synthesised.
- Step C consumes digests, not documents: typically 50–70% smaller.

## Quality risks

- **Fabricated sources** — the system's worst failure. Sources exist in context or not at all;
  no step here ever asks a model to "find" sources from memory.
- Contradiction smoothing at T2 — if sources disagree and the synthesis doesn't say so, repair
  with: "List every point where the digests disagree before finalising findings."

## Best use cases

Research reports, literature reviews, buying decisions with gathered evidence, background
research for business cases.

## Example (filled in, step A)

```
GOAL: Should I self-host my note-taking stack or stay on a hosted service?
LIMITS: personal use, single user, UK, budget ≤£10/month equivalent.
TIME: one evening of research.
```
