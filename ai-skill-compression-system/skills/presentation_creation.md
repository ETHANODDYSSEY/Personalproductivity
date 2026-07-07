# Skill Card — Presentation Creation

**Covers registry skills:** S13 (Presentation planning), S14 (Slide content drafting).
**Used in chains:** `skill_chains/slide_deck_chain.md`.

## Global constraints

- One message per slide — a slide that says two things says nothing.
- Hard caps: ≤5 bullets per slide, ≤12 words per bullet, speaker notes ≤40 words.
- Content comes from the supplied digest only.

---

## S13 — Presentation planning (T2; T3 acceptable)

### Full prompt (T2)

```
Plan a slide deck.

DURATION: {N} minutes (assume 1–2 minutes per slide)
AUDIENCE: {AUDIENCE}
GOAL — what the audience should do afterwards: {ACTION}

Output table:
| # | Slide title | Single message (one sentence) | Evidence/visual note |

MUST:
1. Narrative arc: hook → context → evidence → implication → ask.
2. Exactly one message per slide.
3. Slide count fits the duration.
4. Final slide is the ask, stated plainly.
5. Titles are claims ("Costs fell 20% after automation"), not labels ("Costs").

CONTENT DIGEST:
{DIGEST}
```

### Compressed prompt (T3)

```
S13. {N}min / {AUDIENCE} / goal: {ACTION}. Table #/claim-title/one-message/visual.
Arc hook→context→evidence→implication→ask. Count fits time. {DIGEST}
```

---

## S14 — Slide content drafting (T3; T4 acceptable)

### Full prompt (T3) — batch of ~5 slides

```
Draft slides {RANGE} from the approved plan.

Per slide, output:
SLIDE {n}: {title from plan}
- up to 5 bullets, each ≤12 words, parallel grammar
NOTE: speaker note, ≤40 words, adds context not on the slide

MUST:
1. Content only from the digest below — nothing invented.
2. Bullets support that slide's single message from the plan; anything else is cut.
3. Numbers verbatim from the digest.

PLAN (relevant rows):
{PLAN_ROWS}

DIGEST:
{DIGEST}
```

### Compressed prompt (T4)

```
S14 slides {RANGE}. Per slide: title / ≤5 bullets ≤12w parallel / NOTE ≤40w.
Digest-only, numbers verbatim. {PLAN_ROWS} /// {DIGEST}
```

### Token notes
- Batch in groups of ~5 slides; give each batch only the plan rows and digest sections it needs.
- The caps (5 × 12 words) are quality *and* cost devices — they cut output tokens ~60% versus
  unconstrained slide text and force message discipline.

---

## Typical flow

S02 digest content (T2/T3) → [optional S26 if source is a long report] → S13 plan (T2) →
**human approves the plan** (cheapest possible quality gate — one minute of reading saves a
full redraft) → S14 draft in batches (T3/T4) → S15 polish titles (T4) → S22 gate.
