# Template — Cheap Model Router (Tier 4)

**Version:** 1.0 · **Target tier:** T4 (routing is cheap classification) · **Skill:** S29

## Purpose

Assign an incoming task to a model tier and registry skill/chain, applying the escalation
triggers mechanically. Runs before every non-trivial task. See also
`automation/skill_router_prompt.md` for the fuller automation variant.

## Copy-ready prompt

```
Route this task. Output JSON only:
{"tier":"T1|T2|T3|T4","skill":"S01-S30 or chain name","triggers":[]}

Escalation triggers (if ANY apply, add to "triggers" and set tier as shown):
ambiguity-high→T1; high-consequence→T1; complex-reasoning→T1;
legal-medical-financial-safety→T1; citations-needed→T1; multi-doc-synthesis→T1;
code-architecture→T1; repeated-failure→up-1-tier; contradictory-requirements→T1;
missing-context→T1.

No triggers → cheapest tier adequate for the skill:
extract/classify/format/route→T4; draft-from-outline/rewrite/email/plan/tables→T3;
code-per-spec/analysis/summary/scoring→T2.

Unknown or does not fit→{"tier":"T1","skill":"S01","triggers":["unclear"]}.

TASK: {TASK_SPEC}
```

## Variables

| Placeholder | Meaning |
|---|---|
| `{TASK_SPEC}` | S01 intake output, or the raw one-line request for simple tasks |

## Token-saving notes

- ~170 prompt tokens buys correct placement of a task that might otherwise burn thousands at the
  wrong tier — the highest-leverage 170 tokens in the system.
- JSON-only output: ~40 tokens, machine-checkable.
- The trigger list is deliberately keyword-compressed; the full definitions live in
  `MODEL_ROUTING_MATRIX.md` and do not need to travel with every call.

## Quality risks

- Under-escalation is the dangerous failure (cheap tier gets a high-stakes task). The
  unknown→T1/S01 fallback and the mandatory S22 gate downstream are the safety net.
- A T4 router cannot detect subtle ambiguity — that's fine; S01 and S22 catch what it misses.
  The router only needs to beat "always use the default model".

## Best use cases

Every task that isn't a one-line obvious operation. Skip routing when the user has explicitly
chosen a model or the task is already mid-chain.

## Example (filled in)

```
TASK: {"deliverable":"comparison of 4 laptop options for uni, with recommendation",
"stakes":"medium - £800 of my own money","ambiguity":"low","constraints":["budget £800"],
"missing_info":"none"}
```

Expected output:

```json
{"tier":"T1","skill":"decision_making_chain","triggers":["high-consequence"]}
```

(£800 of personal money crosses the consequence threshold; the chain still runs its cheap steps
at T3 — escalation applies to the judgement steps, not every step.)
