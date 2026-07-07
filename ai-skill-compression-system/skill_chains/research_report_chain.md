# Chain — Research Report (+ Personal Knowledge Management)

This file contains two chains: the **research report chain** and the lighter
**personal knowledge management (PKM) chain** built from the same skills.

---

## Chain 1 — Research Report

**Use case:** Investigate a question across multiple sources and produce a structured report.
**Final output format:** Report — question, method note, tagged findings, discussion,
limitations, references (supplied sources only).

### Step sequence

| # | Step | Skill | Tier | Token-saving method |
|---|---|---|---|---|
| 1 | Structure the question | S01 | T3 | Schema output |
| 2 | **Research plan** | S03 | **T1** | ≤7 questions + stop criteria (prevents unbounded reading) |
| 3 | Gather sources | human/tooling | — | Stop criteria from step 2 cap the volume |
| 4 | Digest each source | S02 | T3 (repeatable) | ≤30% each; MUST-KEEP verbatim |
| 5 | Evaluate sources | S04 | T2 | Table; skip weak sources early (saves later tokens) |
| 6 | **Synthesise** | S05 | **T1** (T2 acceptable) | Digests only; ≤10 tagged findings |
| 7 | Explain any data | S11 | T2–T3 | Aggregates only |
| 8 | Draft report sections | S06 | T3 | Findings in; per-section calls |
| 9 | Polish | S15 | T3 | Section-wise |
| 10 | Executive summary | S26 | T2 | Fixed shape |
| 11 | Quality gate | S22 | T2 | Criterion 8 (evidence) emphasised |

### T1 steps and why
Step 2 (scope control is leverage) and step 6 (multi-source reconciliation — trigger 6; this is
where cheap models blend sources into unsupported claims).

### Cheap steps
Step 4 is the volume win: N sources × digest at T3. Steps 8–9 draft from compact findings.

### Quality checkpoints
- After step 6: human skim of findings + contradictions (the report's foundation).
- Step 11: every [FACT] spot-checked to its source; fabricated reference = hard fail.

---

## Chain 2 — Personal Knowledge Management

**Use case:** Turn consumed content (articles, videos, meetings, ideas) into a searchable,
connected note system.
**Final output format:** Atomic notes — title-as-claim, ≤150-word body, source, links to
related notes, tags.

### Step sequence

| # | Step | Skill | Tier | Token-saving method |
|---|---|---|---|---|
| 1 | Digest the content | S02 | T3 (repeatable) | ≤30%; task = "extract claims worth keeping" |
| 2 | Split into atomic notes | S27 | T3 | Move-only rule; one claim per note |
| 3 | Tag + link suggestions | S27/T4 classify | T4 (repeatable) | Batch: 20 notes per call; controlled tag vocabulary |
| 4 | Weekly synthesis review | S05 (light) | T2 | Only the week's notes; ≤5 emerging themes |
| 5 | Spot gate | S22 | T3 | Sample 1-in-5 notes |

### T1 steps and why
None routinely — PKM is the showcase all-cheap chain. Escalate only the occasional deep
synthesis (monthly "what am I learning" reviews) to T1/T2.

### Quality checkpoints
- Controlled tag vocabulary (a fixed list in the prompt) keeps T4 classification honest.
- Weekly step 4 catches drift: notes that are summaries-of-summaries with no claim.

### Token notes
Batching is everything here: tags and links for 20 notes in one call pays the instruction cost
once. Volume × tiny model = the system's best quality-per-token ratio.
