# Skill Card — Learning and Revision

**Covers registry skills:** S19 (Study planning), S20 (Reflection writing).
**Used in chains:** `skill_chains/productivity_planning_chain.md` (study variant),
`skill_chains/academic_assignment_chain.md` (reflection components).

## Global constraints

- Study plans follow spaced repetition and active recall — testing over re-reading.
- Reflections use only supplied notes; no invented events or feelings.
- British English.

---

## S19 — Study planning (T3; T4 acceptable)

### Full prompt (T3)

```
Build a study plan.

DEADLINE/EXAM: {DATE}
AVAILABLE: {HOURS} hours/week, preferred session length {LEN} minutes
TOPICS (name: confidence 1–5):
{TOPICS}

MUST:
1. Low-confidence topics get more sessions AND earlier first sessions.
2. Every topic revisited ≥2 times, with increasing gaps between visits.
3. Methods rotate: active recall / practice questions / review — recall-heavy.
4. Final week before {DATE} is consolidation only (no new material).
5. Totals fit within {HOURS} hours/week.

Output table: | Date | Topic | Method | Minutes |
Then one line: total hours vs available.
```

### Compressed prompt (T4)

```
S19→{DATE}. {HOURS}h/wk, {LEN}min sessions. Topics: {TOPICS}.
Low-conf first+heavier, ≥2 visits each, gaps widen, recall>review,
final week consolidation. Table date/topic/method/min + totals line.
```

### Notes
- The `topic: confidence` input format is the compression device — it carries prioritisation in
  ~3 tokens per topic.
- Re-run weekly with updated confidence scores rather than regenerating from scratch: send only
  changed topics ("update plan: stats now 4/5, drop Tuesday session").

---

## S20 — Reflection writing (T3 minimum — needs some nuance)

### Full prompt (T3)

```
Write a {WORDS}-word reflective piece using the {FRAMEWORK} framework
(e.g. Gibbs: description → feelings → evaluation → analysis → conclusion → action plan).

MUST:
1. Use ONLY the events and observations in the notes — no invented details or feelings.
2. Every framework stage present as its own paragraph.
3. First person, British English, honest register (no "this was an invaluable journey").
4. The action plan must contain ≥1 specific, dated intention.
5. If assessment criteria are supplied, address them: {CRITERIA}

NOTES:
{NOTES}
```

### Compressed prompt (T3)

```
S20 {FRAMEWORK}, {WORDS}w, notes-only, all stages, 1st person UK, no clichés,
action plan with dated intention. Criteria: {CRITERIA}. NOTES: {NOTES}
```

### Failure watch
- Generic filler ("I learned so much") — every sentence should survive the question "could this
  have been written without the notes?" If yes, it's `generic_output` (see QUALITY_RUBRIC.md).
- Thin notes cannot support a long word count — gather more notes rather than letting the model
  pad.

---

## Typical flow

**Revision:** S01 (if vague) → S19 plan (T3) → weekly updates (T4) → S22 spot-check.
**Reflection:** notes gathered (human) → S20 draft (T3) → S15 polish (T3) →
S21 criteria check if assessed (T2) → S22 gate.
