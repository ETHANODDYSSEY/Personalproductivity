# Fable-Grade Skill Compression System

A modular skill library and orchestration framework that helps cheaper/smaller AI models produce
outputs closer to Fable 5 maximum-effort quality, while using fewer tokens.

## What this system is

A repository of reusable AI **skills**, **skill chains**, **prompt templates**, **routing rules**,
**token-efficiency rules**, **quality rubrics**, and an **evaluation harness**. It treats prompt
engineering as an engineering discipline: structured inputs, defined outputs, measurable quality.

## Honest scope statement

Cheaper models **cannot fully equal** Fable 5 (or any frontier model at maximum effort) on complex
reasoning, novel synthesis, ambiguous problems, or high-stakes judgement. What this system does is
close the gap on the large fraction of everyday tasks where quality depends more on **structure,
constraints, and examples** than on raw model capability: formatting, drafting, extraction,
classification, rewriting, routine planning, simple coding, and repeated operations. Escalation
paths to a frontier model are built in for everything else.

## Why it exists

1. Frontier-model tokens are expensive; most productivity tasks do not need them.
2. Cheap models fail predictably — and predictable failures can be prevented with structure.
3. A reusable skill library beats rewriting prompts from scratch every time.
4. Measured quality (rubrics, benchmarks) beats vibes.

## Folder structure

```
ai-skill-compression-system/
├── README.md                    ← you are here
├── SYSTEM_OVERVIEW.md           ← architecture and design principles
├── SKILL_REGISTRY.md            ← all 30 skills, with IDs (S01–S30)
├── TOKEN_EFFICIENCY_RULES.md    ← mandatory token rules
├── MODEL_ROUTING_MATRIX.md      ← 5 model tiers, routing + escalation
├── QUALITY_RUBRIC.md            ← 14-criterion 1–5 scoring rubric
├── EVALUATION_HARNESS.md        ← benchmark + metrics system
├── CHANGELOG.md
├── skills/                      ← 12 domain skill cards (full prompts)
├── skill_chains/                ← 10 chains across 8 files
├── prompt_templates/            ← copy-ready templates by model tier
├── schemas/                     ← JSON schemas for skills, tasks, routing
├── examples/                    ← illustrative worked examples
├── evals/                       ← benchmark tasks, scoring, failure log
└── automation/                  ← router, compressor, evaluator, refiner prompts
```

## How to use it

### Quick start (single task)

1. **Classify the task.** Run the intake step (`prompt_templates/task_intake_template.md`) or just
   answer: what is the deliverable, how consequential is it, how ambiguous is it?
2. **Route it.** Use `MODEL_ROUTING_MATRIX.md` to pick a tier. Default cheap; escalate on triggers.
3. **Pick the skill.** Find it in `SKILL_REGISTRY.md`, open its card in `skills/`.
4. **Fill the template.** Use the compressed prompt for cheap models; the full prompt for frontier.
5. **Check the output.** Apply the pass/fail checks in `QUALITY_RUBRIC.md`. Score < 3 on any core
   criterion → repair prompt or escalate.

### Recommended workflow (recurring work)

1. Route new task types through a **skill chain** (`skill_chains/`) rather than one big prompt.
2. Let the frontier model do the *plan/spec* step once; let cheap models execute it repeatedly.
3. Log failures in `evals/failure_mode_log.md`; fix the prompt, not just the output.
4. Run the weekly loop in `EVALUATION_HARNESS.md` to confirm prompts are actually improving.

## How to choose model tiers

Short version (full matrix in `MODEL_ROUTING_MATRIX.md`):

| Use frontier (Tier 1) for | Use cheap (Tiers 3–4) for |
|---|---|
| Architecture, diagnosis, planning | Formatting, extraction, classification |
| High-stakes synthesis and review | First drafts from a provided outline |
| Ambiguous or contradictory briefs | Rewriting with clear instructions |
| Multi-document synthesis, citations | Simple coding against a spec |
| Legal/medical/financial/safety relevance | Routine planning, repeated operations |

**Default rule: start one tier cheaper than instinct suggests, with a strong template. Escalate on
any trigger in the routing matrix.**

## How to run evaluations

See `EVALUATION_HARNESS.md`. In brief: pick 3–5 tasks from `evals/benchmark_tasks.md`, produce a
frontier reference output once, run the cheap model with your current template, score both against
`QUALITY_RUBRIC.md`, and record quality-per-token and usable-output-rate in the comparison table.

## How to improve skills over time

1. Every real-world failure goes into `evals/failure_mode_log.md` with the failing prompt.
2. Diagnose the failure class (missing constraint? ambiguity? overload?).
3. Patch the skill card or template — one change at a time.
4. Re-run the relevant benchmark tasks (regression test) before adopting the change.
5. Record the change in `CHANGELOG.md`.

## How to add a new skill

1. Copy the field list from `schemas/skill_schema.json` (15 required fields).
2. Assign the next free ID (S31, …) and register it in `SKILL_REGISTRY.md`.
3. Add or extend a card in `skills/` — every skill must connect to at least one chain.
4. Write one benchmark task for it in `evals/benchmark_tasks.md`.

## Safety and accuracy limits

- Cheap models hallucinate more. Never let them produce **citations, statistics, legal, medical or
  financial claims** without frontier verification or a source document in context.
- Rubric criterion 9 (Safety and integrity) is a **hard gate**: fabrication = automatic fail.
- Outputs in `examples/` are **illustrative**, not real benchmark results. Real results only exist
  once you run the harness with actual models.
- This system reduces cost and raises the floor; it does not raise the ceiling of a small model.

## Example use cases

- Draft a weekly plan with a tiny model from a fixed schema, at ~15% of frontier cost.
- Have a frontier model design a debugging plan once, then a cheap model execute test cycles.
- Compress a 3,000-token brief into a 400-token structured task spec before drafting.
- Score every cheap-model output against the rubric and auto-escalate anything below 3.
