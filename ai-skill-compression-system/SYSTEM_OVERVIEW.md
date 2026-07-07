# System Overview — Fable-Grade Skill Compression System

## Purpose

Make cheaper models behave more intelligently by replacing raw capability with **structure**:
task-specific skills, chained steps, tight schemas, rubrics, and routing. Frontier capability is
reserved for the steps that genuinely need it.

## Core architecture

```
            ┌─────────────────────────────┐
 Task in ──▶│ 1. INTAKE (S01)             │  classify: deliverable, stakes, ambiguity
            └──────────────┬──────────────┘
                           ▼
            ┌─────────────────────────────┐
            │ 2. ROUTER (S29)             │  MODEL_ROUTING_MATRIX.md → tier + skill/chain
            └──────────────┬──────────────┘
                           ▼
            ┌─────────────────────────────┐
            │ 3. COMPRESSION (S02)        │  strip context to task-relevant minimum
            └──────────────┬──────────────┘
                           ▼
            ┌─────────────────────────────┐
            │ 4. EXECUTION                │  skill or skill chain, per-step model tier
            │    (skills/ + skill_chains/)│  cheap steps run cheap; frontier steps run frontier
            └──────────────┬──────────────┘
                           ▼
            ┌─────────────────────────────┐
            │ 5. QUALITY GATE (S22)       │  QUALITY_RUBRIC.md pass/fail
            └──────┬───────────────┬──────┘
                   ▼ pass          ▼ fail
              Deliver         Repair prompt → retry once → escalate tier
```

## Design principles (mandatory)

1. **Token efficiency is mandatory, not optional.** Every prompt contains only: task context,
   output format, quality standard, constraints. Everything else is removed unless it measurably
   improves output.
2. **Cheap models get less context but more structure.** Small models drown in long context and
   thrive on tight schemas.
3. **Expensive models do architecture, diagnosis, planning, high-stakes synthesis.** Cheap models
   do formatting, first drafts, extraction, classification, rewriting, simple coding, routine
   planning, repeated operations.
4. **Chain, don't cram.** A sequence of small, checkable steps beats one huge prompt.
5. **Schemas over prose.** A JSON/YAML output schema removes ambiguity that a cheap model cannot
   resolve on its own.
6. **Rubrics and examples raise quality.** One well-chosen example is worth 500 tokens; two
   redundant ones are not.
7. **Routing rules decide the model; escalation triggers override cost savings.**
8. **British English by default.**
9. **Epistemic separation.** Outputs label confirmed facts, assumptions, inferences, and
   recommendations separately wherever they mix.
10. **No fabrication.** No invented facts, citations, repository contents, or test results — ever.

## Key concepts

### Skill
A reusable, self-contained unit of AI work with a stable ID (S01–S30), defined inputs, a fixed
output format, a token budget, and known failure modes. Registry: `SKILL_REGISTRY.md`.

### Skill chain
An ordered sequence of skills with a per-step model tier and a quality checkpoint. The frontier
model typically appears at the **start** (plan/spec) and **end** (review); cheap models fill the
middle. Chains: `skill_chains/`.

### Compression pattern
A repeatable transformation that shrinks a prompt or context without losing task-critical
information. Catalogue: `TOKEN_EFFICIENCY_RULES.md`.

### Skill ID referencing
Once a skill's rules live in this repo, prompts reference the ID and restate only the 3–5 critical
constraints, instead of repeating full instructions. This is the single biggest recurring token
saving for repeated workflows.

### Quality gate
Every cheap-model output passes the rubric (`QUALITY_RUBRIC.md`). Pass ≥ 3 on every core criterion
and ≥ 4 average, or it gets one repair attempt, then escalates.

## Model tiers (summary — full detail in MODEL_ROUTING_MATRIX.md)

| Tier | Name | Role |
|---|---|---|
| 1 | Fable 5 Max Effort (frontier, max reasoning) | Architecture, diagnosis, final review, high-stakes synthesis |
| 2 | Strong mid-tier | Solid drafting, moderate reasoning, most coding |
| 3 | Cheap general | Structured drafting, rewriting, extraction, routine planning |
| 4 | Tiny/ultra-cheap | Classification, formatting, single-step transforms |
| 5 | Local/offline | Private data, offline work; capability varies — treat as Tier 3–4 |

## What "closer to Fable 5 quality" means operationally

Measured, not asserted. The evaluation harness defines:

- **Rubric score**: 14 criteria, 1–5 each (`QUALITY_RUBRIC.md`).
- **Quality per token** = rubric score ÷ estimated total tokens used (prompt + output).
- **Usable output rate** = outputs scoring ≥ 4 average ÷ total outputs tested.

The system succeeds when, for a given task class, the cheap-model pipeline's usable output rate
rises and its quality-per-token beats the frontier baseline — while hard failures (fabrication,
format violation) stay at zero.

## Known limitations (stated honestly)

- Gains are largest on structured, repeatable tasks; smallest on open-ended reasoning.
- Rubric scoring by a cheap model is itself noisy; spot-check scores with a frontier model.
- Token budgets in this repo are planning estimates, not measurements; calibrate with your
  actual tokeniser and models.
- Skill chaining adds orchestration overhead (multiple calls); for one-off trivial tasks a single
  direct prompt is cheaper.
