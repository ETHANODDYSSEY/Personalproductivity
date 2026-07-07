# Template — Task Intake (Tier 3–4)

**Version:** 1.0 · **Target tier:** T3 (T4 for simple requests) · **Skill:** S01

## Purpose

Convert a raw request into a structured task spec that the router (S29) and every downstream
skill can consume. The spec is the single source of truth for the task.

## Copy-ready prompt

```
Convert this request into a task spec. Do NOT do the task. Output JSON only:

{
 "deliverable": "",        // what exactly is produced
 "audience": "",           // who consumes it
 "constraints": [],        // stated constraints only, verbatim
 "deadline": "",           // stated or "unknown"
 "stakes": "low|medium|high",
 "stakes_reason": "",      // one line
 "ambiguity": "low|medium|high",
 "ambiguity_what": "",     // what exactly is unclear, or ""
 "missing_info": [],       // questions you'd need answered — do not invent answers
 "assumptions": []         // reasonable assumptions to proceed on, stated explicitly
}

Rules: unknown fields = "unknown"; never add requirements the user did not state;
if reasonable assumptions unblock the task, record them in "assumptions" rather than
listing them as blocking "missing_info".

REQUEST: {REQUEST}
```

## Variables

| Placeholder | Meaning |
|---|---|
| `{REQUEST}` | The user's raw request, verbatim |

## Token-saving notes

- The JSON skeleton with inline comments **is** the instruction set — no separate explanation
  needed (~150 prompt tokens total).
- The assumptions/missing_info split enforces core design rule 13: proceed on stated assumptions;
  only genuinely blocking gaps go to the user.
- Skip intake entirely for one-line unambiguous operations ("fix this typo").

## Quality risks

- Constraint invention — the model "helpfully" adds requirements. Rule 2 plus S22's
  `content_invention` check covers it.
- Everything rated "medium" — if stakes/ambiguity ratings are uniform across tasks, add one
  calibration example to the prompt.

## Best use cases

Head of every chain; any request longer than a sentence or vaguer than an operation.

## Example (filled in)

```
REQUEST: Can you help me sort out my dissertation lit review? It's a mess and my supervisor
meeting is Thursday.
```

Expected output:

```json
{
 "deliverable": "reorganised literature review draft",
 "audience": "dissertation supervisor",
 "constraints": [],
 "deadline": "Thursday (before supervisor meeting)",
 "stakes": "high",
 "stakes_reason": "dissertation component, supervisor-facing",
 "ambiguity": "high",
 "ambiguity_what": "what 'a mess' means: structure, coverage, or writing quality; current draft not provided",
 "missing_info": ["the current draft", "the review's required scope/length"],
 "assumptions": ["'sort out' means restructure and identify gaps, not rewrite from scratch"]
}
```
