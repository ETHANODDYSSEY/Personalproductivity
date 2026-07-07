# Skill Card — Personal Admin

**Covers registry skills:** S01 (Task intake and clarification), S17 (Email drafting),
S27 (File/document structuring), S28 (GitHub documentation).
**Used in chains:** S01 opens every chain; S17/S27/S28 in
`skill_chains/productivity_planning_chain.md` and ad hoc.

---

## S01 — Task intake and clarification (T3; T4 acceptable)

### Full prompt (T3)

```
Convert this request into a structured task spec. Do not do the task.

Output (schemas/task_schema.json fields):
- deliverable: what exactly is produced
- audience: who consumes it
- constraints: stated constraints only, verbatim
- deadline: stated or "unknown"
- stakes: low / medium / high + one-line reason
- ambiguity: low / medium / high + what is unclear
- missing_info: what you would need to ask (do not invent answers)

MUST: unknown fields = "unknown" — never guessed; no requirements added.

REQUEST:
{REQUEST}
```

### Compressed prompt (T4)

```
S01. Fill: deliverable/audience/constraints-verbatim/deadline/stakes+why/
ambiguity+what/missing_info. Unknowns="unknown", no additions. {REQUEST}
```

**Note:** intake asks the *user* for clarification only when genuinely blocked; otherwise it
records assumptions and proceeds (core design rule 13).

---

## S17 — Email drafting (T3/T4)

### Full prompt (T3)

```
Draft an email.

TO: {WHO} — relationship: {RELATIONSHIP}
PURPOSE: {PURPOSE}
KEY POINTS (all must appear): {POINTS}
DESIRED ACTION from recipient: {ACTION}
LENGTH: ≤{N} words. TONE: {TONE}. British English.

MUST: no invented specifics (dates, amounts, promises); the ask appears in the first
or last paragraph, unmissable; no filler openings.

Output: SUBJECT line + body.
```

### Compressed prompt (T4)

```
S17→{WHO} ({RELATIONSHIP}). {PURPOSE}. Points: {POINTS}. Ask: {ACTION}.
≤{N}w, {TONE}, UK. No invented specifics. SUBJECT+body.
```

---

## S27 — File/document structuring (T3/T4)

### Full prompt (T3)

```
Restructure the content below into {STRUCTURE} (e.g. outline / document with headings /
folder tree).

MUST:
1. Move and organise ONLY — do not add, drop, merge, or rewrite any item.
2. Every input item appears exactly once.
3. Naming/heading conventions: {CONVENTIONS}.
4. End with "UNPLACED:" for anything that fits nowhere (do not force it).

CONTENT:
{CONTENT}
```

### Compressed prompt (T4)

```
S27→{STRUCTURE}. Move only: no add/drop/merge/rewrite, all items once,
conventions {CONVENTIONS}, UNPLACED list for leftovers. {CONTENT}
```

---

## S28 — GitHub documentation (T2; T3 acceptable)

### Full prompt (T2)

```
Write a {DOCTYPE} (README section / CHANGELOG entry / doc page) for this repository.

MUST:
1. Use ONLY the verified facts below — never describe behaviour you cannot see stated.
2. Anything uncertain: write "TODO(verify): ..." rather than guessing.
3. Match the style sample's heading levels, tone, and formatting.
4. Code snippets only if they appear in the facts (no invented examples).

VERIFIED FACTS (what the project/change actually does):
{FACTS}

STYLE SAMPLE (existing doc excerpt):
{SAMPLE}
```

### Compressed prompt (T3)

```
S28 {DOCTYPE}. Verified facts only, TODO(verify) for gaps, match style sample,
no invented snippets. FACTS: {FACTS} /// STYLE: {SAMPLE}
```

**Failure watch:** documenting imagined features is the classic cheap-model failure here —
the facts list is the entire defence. Build it before prompting, not after.
