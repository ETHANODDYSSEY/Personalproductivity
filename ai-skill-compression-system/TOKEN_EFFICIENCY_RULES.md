# Token-Efficiency Rules

Token efficiency is **mandatory, not optional** in this system.

## The Mandatory Rule

> **Every prompt must contain only: (1) the context needed for the task, (2) the output format,
> (3) the quality standard, and (4) the constraints. Remove everything else unless it measurably
> improves output quality.**

"Measurably" means: you tested with and without it on a benchmark task and the rubric score rose.
If you haven't measured, cut it.

## 1. Shortening prompts without reducing quality

- Delete politeness, apologies, and meta-commentary ("I would like you to please…").
- Delete role-play padding that doesn't change behaviour ("You are a world-class expert with 20
  years of experience" → usually zero effect on small models; a concrete constraint beats it).
- Replace explanation of *why* with the *rule itself*: "Keep numbers verbatim" not "Because
  accuracy matters, it's important that numbers are…".
- Convert prose instructions to a numbered constraint list — cheaper and better followed.
- One instruction per constraint. Compound sentences get half-followed.

## 2. Compressing context (skill S02)

- **Extract, don't abstract**, when facts matter: pull the relevant lines rather than summarising.
- Compress **for the task**, not for the topic: the question decides what survives.
- Carry a verbatim `MUST-KEEP` list: names, numbers, dates, quoted constraints.
- Target ≤ 30% of original tokens; below ~300 tokens, don't bother compressing.

## 3. Removing redundant instructions

- If the output format already implies it, don't also state it ("output a table" implies "don't
  write an essay").
- Never repeat a constraint in different words — small models treat variants as separate rules
  and can satisfy one while breaking the other.
- Global defaults (British English, no fabrication) live in the skill card; restate them only in
  standalone prompts that won't travel with the card.

## 4. Using structured templates

- Templates in `prompt_templates/` fix the skeleton so per-task text is just the variables.
- A stable skeleton also improves cache hits on providers with prompt caching — keep the fixed
  part first, variables last.

## 5. Reusing skill IDs instead of full instructions

- In any tooling/workflow where the skill card is available, reference `S##` and restate only the
  3–5 critical constraints: `"S15. Polish, same meaning, keep {TERMS}."`
- **Caveat:** a bare model API call has no memory of this repo. Skill IDs only save tokens when
  the orchestrating layer injects the card (or you're in a session where it was already sent).
  Otherwise use the compressed prompt from the registry, which is self-contained.

## 6. Batching similar tasks

- One call, N items: "Classify each of the following 20 items…" — the instruction cost is paid
  once instead of 20 times.
- Batch ceiling: stop before output quality degrades (typically 10–25 items for T4, more for T3).
  Watch for late-batch quality droop; if item 18 is worse than item 2, shrink the batch.

## 7–8. Examples: when to skip, when to pay

**Skip examples when:** the output format is a table/JSON schema (the schema *is* the example);
the task is a common operation (summarise, classify, rewrite); the model already nailed it
zero-shot on your benchmark.

**Pay for examples when:** the format is unusual; tone/voice must be matched (one exemplar line);
the model failed the task zero-shot; edge-case handling matters (one example *of the edge case*).
Rule of thumb: **one excellent example, never three mediocre ones.** An example costs its tokens
on *every* call — 400 tokens × daily use is a real bill.

## 9. Bullets vs prose

- **Bullets:** instructions, constraints, input facts, anything the model must *comply with*.
- **Prose:** only where prose is the deliverable, or where nuance genuinely spans sentences.
- Never send the model prose it must first parse back into facts — pre-bullet it.

## 10. When to use JSON/YAML schemas

- Use a schema when output feeds another step (chains, tooling) or has >3 fields.
- Use markdown tables when a human is the consumer.
- Don't schema single-string outputs ("rewrite this") — wrapper tokens are pure waste.
- Keep schemas flat where possible; nesting multiplies small-model format errors.

## 11. Token budgets by task type

| Task type | Prompt budget | Output budget |
|---|---|---|
| Classification/routing | ≤150 | ≤80 |
| Extraction | ≤300 + source | ≤40% of source |
| Rewriting/tone | ≤300 + text | ≈ input length |
| Drafting (email, slide, section) | ≤400 | per spec cap |
| Planning (day/study/deck) | ≤350 | ≤450 |
| Analysis (SWOT, risks, decision) | ≤500 | ≤700 |
| Synthesis (multi-source) | ≤900 | ≤600 |
| Quality checking | ≤700 | ≤250 |

Budgets are planning estimates — calibrate against your actual tokeniser. Enforce output budgets
in the prompt ("≤{N} words") *and* via the API `max_tokens` as a hard stop.

## 12. Summarising past context safely

- Summarise **decisions and constraints**, not conversation flow: "Agreed: X. Constraint: Y.
  Open: Z."
- Re-verify the summary against the original once (frontier or human) before it becomes the new
  ground truth — a corrupted summary poisons every later step.
- Never let a cheap model summarise context that a cheap model will then consume *for a
  high-stakes task*; that compounds two error rates.

## 13. Preserving critical constraints

- Critical constraints travel **verbatim**, top of prompt, under a fixed header (`MUST:`).
- Cap the MUST list at ~7 items; beyond that, small models start dropping randomly. If you have
  more than 7, the task is too big — chain it.

## 14. Avoiding over-prompting cheap models

- Symptoms of over-prompting: instructions echoed back in the output, half-followed compound
  rules, format collapse near the end.
- Cures: fewer rules, shorter context, one example instead of explanation, split into chain steps.
- A T4 model with 5 constraints beats a T4 model with 15.

## 15. Minimum viable reasoning

- Ask for the **artefact of reasoning**, not the reasoning: "one-line justification per score",
  not "think step by step at length".
- Where intermediate steps genuinely help (maths, multi-hop), cap them: "show ≤3 working steps".
- Long visible reasoning from a small model is mostly confabulated anyway — pay for the check
  (S22), not the monologue.

## Compression patterns quick reference

| Pattern | Saves | Example |
|---|---|---|
| Constraint list, not prose | 30–60% of instruction tokens | "MUST: UK English; ≤200w; keep figures" |
| Schema as example | the whole example block | JSON schema in, no sample output needed |
| Skill-ID + critical constraints | 60–80% on repeat calls (see §5 caveat) | "S15. Same meaning, keep {TERMS}." |
| Digest-then-work (S02 first) | 50–70% of context tokens | 3,000-token brief → 400-token spec |
| Batching | (N−1) × instruction cost | 20 classifications, one prompt |
| Output cap + max_tokens | unbounded output waste | "≤150 words" + hard stop |
| Fixed skeleton first, variables last | cache-eligible prefix | template + `{VARS}` at the end |
