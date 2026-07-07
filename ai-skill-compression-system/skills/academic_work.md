# Skill Card — Academic Work

**Covers registry skills:** S06 (Academic writing support), S21 (Rubric alignment).
**Used in chains:** `skill_chains/academic_assignment_chain.md`.

## Global constraints (apply to every prompt on this card)

- British English, formal academic register.
- Use **only** supplied findings/evidence; mark gaps `[NEEDS SOURCE]`. Never invent citations.
- Respect the institution's academic-integrity policy — this card supports drafting and checking,
  not misrepresentation of authorship.

---

## S06 — Academic writing support

### Full prompt (T2)

```
Draft the section "{SECTION}" of an academic {DOCTYPE}.

MUST:
1. {WORDS} words ±10%.
2. Use ONLY the findings below; mark any unsupported point [NEEDS SOURCE].
3. Follow this outline point order: {OUTLINE_POINTS}
4. British English, formal academic register, no rhetorical questions.
5. Topic sentence first in every paragraph.
6. Address these marking criteria: {CRITERIA}

FINDINGS:
{FINDINGS}

Output: the section text only, then a one-line list of any [NEEDS SOURCE] items.
```

### Compressed prompt (T3)

```
S06. Draft "{SECTION}", {WORDS}w ±10%, findings only, [NEEDS SOURCE] gaps,
UK academic register, topic-sentence-first. Order: {OUTLINE_POINTS}.
FINDINGS: {FINDINGS}
```

### Notes
- Draft **section by section** for anything over ~800 words — quality collapses on long
  single-shot drafts at T3.
- Feed S05 findings, never raw sources (token waste + citation-drift risk).
- Downstream: S15 polish → S21 rubric check → S22.

---

## S21 — Rubric alignment

### Full prompt (T2)

```
Check the draft against each marking criterion. Do NOT rewrite anything.

Output a table with exactly these columns:
| Criterion | Met (Y/Partial/N) | Evidence (quote or section ref) | Specific fix |

MUST:
1. Every criterion from the rubric appears as a row.
2. "Evidence" must quote or point to the draft — no general impressions.
3. Fixes must be actionable ("add a counter-argument in §3"), not vague ("improve analysis").
4. If a criterion cannot be assessed from the draft, write "N — not present".

RUBRIC:
{RUBRIC}

DRAFT:
{DRAFT}
```

### Compressed prompt (T3)

```
S21. Table: criterion / Y-Partial-N / evidence-quote / actionable fix. All criteria.
No rewriting. RUBRIC: {RUBRIC} /// DRAFT: {DRAFT}
```

### Notes
- For long drafts, run S02 first and check the digest + spot-check quotes against the full text.
- Failure to watch: marking everything "Y" (see `grade_inflation` repair in QUALITY_RUBRIC.md).

---

## Typical flow

S01 intake → S03/S05 research+synthesis (T1/T2) → outline (T1, part of S03 output) →
S06 draft per section (T2/T3) → S15 polish (T3) → S21 rubric check (T2) → S22 gate →
fixes back through S06.
