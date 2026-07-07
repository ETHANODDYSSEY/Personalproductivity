# Template — Fable 5 Max Effort (Tier 1)

**Version:** 1.0 · **Target tier:** T1 (frontier, maximum reasoning)

## Purpose

Complex architecture, high-quality synthesis, difficult reasoning, diagnosis, or final review —
the steps where frontier capability is actually needed. Even at T1, the mandatory token rule
applies: context that doesn't serve the task is cut.

## Copy-ready prompt

```
ROLE: You are operating at maximum effort on a task where quality matters more than speed.

TASK:
{TASK}

CONTEXT (compressed — everything here is relevant):
{CONTEXT}

CONSTRAINTS:
{CONSTRAINTS}

EPISTEMIC RULES:
- Separate and label: confirmed facts, assumptions, inferences, recommendations.
- State uncertainty explicitly; never fabricate facts, sources, or figures.
- If requirements conflict, surface the conflict — do not silently resolve it.
- If key information is missing, state your assumption and proceed (or say what blocks you).

OUTPUT:
{OUTPUT_FORMAT}

QUALITY BAR: {QUALITY_STANDARD}
(e.g. "decision-ready for a sceptical reader; every claim survives a 'how do you know?' challenge")
```

## Variables

| Placeholder | Meaning |
|---|---|
| `{TASK}` | The goal, one paragraph max |
| `{CONTEXT}` | S02-compressed context; full documents only if genuinely needed |
| `{CONSTRAINTS}` | Numbered list — length, scope, tone, deadline-driven trade-offs |
| `{OUTPUT_FORMAT}` | Structure of the deliverable |
| `{QUALITY_STANDARD}` | One line defining "good" for this task |

## Token-saving notes

- Frontier models don't need step-by-step hand-holding — give the goal and constraints, not a
  procedure. Over-specified procedure *reduces* T1 quality.
- Still compress context (S02): attention beats volume even at 100k windows.
- Skip examples; T1 rarely needs them and they anchor the style.

## Quality risks

- Over-delegation: bundling five tasks into one T1 call produces shallow coverage of each —
  chain instead.
- Vague quality bar → the model optimises for the wrong "good".

## Best use cases

Research plans (S03), evidence synthesis (S05), decision structuring (S08), debugging diagnosis
(S10), prompt design (S12), recommendations (S25), final review of high-stakes outputs.

## Example (filled in)

```
ROLE: You are operating at maximum effort on a task where quality matters more than speed.

TASK: Design the debugging plan for an intermittent test failure in our payment-webhook handler.

CONTEXT (compressed — everything here is relevant):
- Failure: test_webhook_retry fails ~1 in 7 runs, only in CI, never locally.
- CI runs tests in parallel (4 workers); local runs are serial.
- Handler writes to a shared SQLite test fixture.
- Tried: increasing timeout (no effect), re-recording the mock (no effect).

CONSTRAINTS:
1. Diagnosis plan only — no fixes yet.
2. Each hypothesis needs one discriminating test executable by a junior dev.

EPISTEMIC RULES: [as above]

OUTPUT: Up to 4 ranked hypotheses; per hypothesis: why it fits, one discriminating test.

QUALITY BAR: The test list, executed in order, must be capable of isolating the cause without
guesswork.
```
