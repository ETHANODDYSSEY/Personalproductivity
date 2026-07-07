# Worked Example — Prompt Engineering

> **Illustrative only.** The "benchmark" numbers below are invented to demonstrate the
> workflow's bookkeeping — they are labelled fictitious and must never be copied into real
> comparison tables.

## The task

"I summarise 3–5 saved articles every week into my notes. Make me a reusable prompt that runs
cheap." A recurring task with real volume → worth the prompt-creation chain.

## Chain run (`skill_chains/prompt_creation_chain.md`)

### Step 2 — Registry check first
S02 (context compression) is close but tuned for downstream tasks, not standing notes. Decision:
new template derived from S02's pattern, target tier T3.

### Step 3 — Design (T1)
S12 with: task, tier T3, budget 120 prompt tokens, no known failures yet. **Output sketch:**

```
Summarise this article for permanent notes.
MUST: ≤180 words; open with "CLAIM:" — the article's core claim in one line;
then "SUPPORT:" ≤4 bullets (evidence/argument, figures verbatim);
then "MY-USE:" one line left as "MY-USE: —" for me to fill;
no praise/criticism of the article; unknown facts → omit, never guess.
ARTICLE: {TEXT}
```

Rationale (3 lines, as the S12 format requires): fixed three-part shape prevents rambling; the
verbatim-figures rule targets T3's number-drift; the human MY-USE line keeps the note *mine*.

### Step 4 — Compress (T2)
The compression prompt returns a ~70-token variant. KEPT-CONSTRAINT COUNT: 6 → 6. Both versions
go to benchmark.

### Step 5 — Benchmark (T2 scoring, fictitious numbers for illustration)
Five articles, both variants, first-output-only. *Fictitious illustration of the bookkeeping:*
full version UOR 5/5, compressed 4/5 — the compressed variant once merged two bullets and lost a
figure. Real numbers would come from your actual runs recorded in
`evals/comparison_table_template.md`.

### Step 6 — Refine (one change)
Failure class: `constraint_drop` (figures). Refiner adds five tokens to the compressed variant:
"figures verbatim, one per bullet". Re-run the affected tasks only.

### Step 7 — Version and store
Header: `article-notes v1.1 · target T3 · benchmarked YYYY-MM-DD · UOR x/5`. Stored with the
other templates; CHANGELOG entry written.

## What this example demonstrates

- **T1 designs once; T3 runs forever** — the economics of the whole system in miniature.
- The one-change iteration rule keeps cause and effect attributable.
- Even a 50-token saving matters at weekly × years volume — but only *after* the benchmark shows
  the compression didn't cost a constraint. Compression that drops quality is not compression;
  it's a slower way to fail.
