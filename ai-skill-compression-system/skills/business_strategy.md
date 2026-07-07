# Skill Card — Business Strategy

**Covers registry skills:** S07 (Business analysis), S24 (Stakeholder analysis),
S26 (Executive summarisation).
**Used in chains:** `skill_chains/business_case_chain.md`, `skill_chains/decision_making_chain.md`.

## Global constraints

- Every analytical point tagged `[F]` fact (from the case material) or `[A]` assumption.
- No generic textbook strategy — every point must cite a specific detail of the case.
- British English.

---

## S07 — Business analysis

### Full prompt (T2; T1 for high-stakes)

```
Analyse the case below using {FRAMEWORK} to inform this decision: {DECISION}.

MUST:
1. Max {N} points per framework section.
2. Tag every point [F] (stated in case) or [A] (assumption).
3. End each section with one "So what:" implication line tied to the decision.
4. No point without a specific case detail behind it.

CASE DIGEST:
{DIGEST}

Output: framework sections with tagged points, each section ending "So what: ...".
```

### Compressed prompt (T3)

```
S07 {FRAMEWORK}→{DECISION}. ≤{N}/section, tag F/A, "So what:" line each,
case-specific only. {DIGEST}
```

---

## S24 — Stakeholder analysis

### Full prompt (T3)

```
Map the stakeholders in this case.

Output table: | Stakeholder | Interest (H/M/L) | Influence (H/M/L) | Stance + why (≤10 words) | One engagement action |

MUST:
1. Only stakeholders mentioned or clearly implied by the case.
2. Actions must be specific (who does what), not "communicate more".

CASE DIGEST:
{DIGEST}
```

### Compressed prompt (T3/T4)

```
S24 table: who / interest H-M-L / influence H-M-L / stance+why≤10w / specific action.
Case-mentioned only. {DIGEST}
```

---

## S26 — Executive summarisation

### Full prompt (T2)

```
Write an executive summary, ≤{N} words, for {AUDIENCE} who must decide: {DECISION}.

Fixed shape (use these headings):
1. Situation — 2 lines.
2. Key findings — ≤4 bullets, figures verbatim from source.
3. Recommendation — 1–2 lines, unambiguous.
4. Risks — ≤2 bullets.
5. Ask — what you need from the reader, 1 line.

MUST: nothing may appear that is not in the source; numbers verbatim.

SOURCE:
{SOURCE}
```

### Compressed prompt (T3)

```
S26 ≤{N}w for {AUDIENCE}/{DECISION}. Shape: Situation(2 lines)/Findings≤4/Rec/Risks≤2/Ask.
Source-only, numbers verbatim. {SOURCE}
```

### Notes
- The fixed five-part shape is the compression device: it eliminates preamble and rambling.
- If the recommendation isn't in the source material, stop — run S25 first; S26 must not invent one.

---

## Typical flow

S01 intake → S02 case digest (T2) → S07 framework analysis (T2) → S24 stakeholders (T3) →
S23 risks (T2/T3) → S08 decision structure (T1/T2) → S25 recommendations (T1) →
S26 exec summary (T2) → S22 gate.
