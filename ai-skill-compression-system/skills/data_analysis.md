# Skill Card — Data Analysis

**Covers registry skills:** S11 (Data analysis explanation).
**Used in chains:** `skill_chains/research_report_chain.md`,
`skill_chains/business_case_chain.md` (findings steps).

## Global constraints

- Every figure quoted must match the supplied data exactly — no rounding drift, no invention.
- Correlation is never described as causation unless the source explicitly established it.
- Limits of the data are part of the deliverable, not an afterthought.
- Statistical **inference** (test selection, model choice, significance judgement) is not this
  skill — that is T1/T2 work with human review (escalation triggers 3 and 4 may apply).

---

## S11 — Data analysis explanation (T2 best; T3 minimum)

### Full prompt (T2)

```
Explain these results for {AUDIENCE}, answering: {QUESTION}

Output, exactly three sections:

FINDINGS (≤5 bullets):
- Each bullet states one pattern and quotes the supporting figure(s) verbatim.

CAVEATS (≥2 bullets):
- Sample size, time window, missing groups, measurement issues — whatever applies.

NOT SHOWN BY THIS DATA:
- ≤3 bullets: conclusions a reader might jump to that the data does not support.

MUST:
1. Figures verbatim from the data below.
2. "Associated with", not "causes", unless causation is stated in the source.
3. Plain language for the stated audience; define any unavoidable technical term in ≤6 words.

DATA (aggregates/tables, not raw rows):
{DATA}
```

### Compressed prompt (T3)

```
S11 for {AUDIENCE}. Q: {QUESTION}. Sections: FINDINGS≤5 (verbatim figures) /
CAVEATS≥2 / NOT-SHOWN≤3. Association not causation. {DATA}
```

### Token notes
- **Aggregate before prompting**: send summary tables, group means, counts — never raw rows.
  This is usually a 90%+ context saving and removes arithmetic (which cheap models get wrong).
- If arithmetic is unavoidable, compute it outside the model (spreadsheet/script) and supply the
  result.

### Failure watch
- `content_invention` on figures — check every number against the input (S22 does this).
- Causal overclaim — grep the output for "causes", "leads to", "because of".
- Empty caveats — the prompt requires ≥2; an output with none is a `constraint_drop`.

---

## Typical flow

Data collected/aggregated (outside the model) → S11 explanation (T2/T3) → feeds S26 exec
summary, S14 slide content, or S06 results section → S22 gate with figure-check.
