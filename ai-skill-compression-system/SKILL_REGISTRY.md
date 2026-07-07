# Skill Registry

All reusable skills, with stable IDs. Reference skills by ID in prompts (see
`TOKEN_EFFICIENCY_RULES.md`, rule 5). Detailed prompt cards live in `skills/`; orchestration
skills (S22, S29, S30) live in `automation/` and the root documents.

**Tiers:** T1 = Fable 5 Max Effort · T2 = strong mid-tier · T3 = cheap general ·
T4 = tiny/ultra-cheap · T5 = local/offline (treat as T3–T4 capability).
**Budgets** are planning estimates in tokens: `prompt / output`. Calibrate with your models.

## Summary table

| ID | Skill | Best tier | Min tier | Budget (in/out) | Card |
|----|-------|-----------|----------|-----------------|------|
| S01 | Task intake and clarification | T3 | T4 | 200/150 | skills/personal_admin.md |
| S02 | Context compression | T2 | T3 | varies/≤30% of input | skills/prompt_engineering.md |
| S03 | Research planning | T1 | T2 | 300/400 | skills/research_synthesis.md |
| S04 | Source evaluation | T2 | T3 | 400/250 | skills/research_synthesis.md |
| S05 | Evidence synthesis | T1 | T2 | 800/600 | skills/research_synthesis.md |
| S06 | Academic writing support | T2 | T3 | 500/800 | skills/academic_work.md |
| S07 | Business analysis | T1 | T2 | 500/700 | skills/business_strategy.md |
| S08 | Strategic decision-making | T1 | T2 | 400/600 | skills/decision_analysis.md |
| S09 | Coding support | T2 | T3 | 400/600 | skills/coding_support.md |
| S10 | Debugging support | T1 plan / T3 execute | T3 | 500/400 | skills/coding_support.md |
| S11 | Data analysis explanation | T2 | T3 | 400/500 | skills/data_analysis.md |
| S12 | Prompt engineering | T1 | T2 | 400/500 | skills/prompt_engineering.md |
| S13 | Presentation planning | T2 | T3 | 300/400 | skills/presentation_creation.md |
| S14 | Slide content drafting | T3 | T4 | 300/400 | skills/presentation_creation.md |
| S15 | Writing improvement | T3 | T4 | 400/≈input | skills/writing_and_editing.md |
| S16 | Tone transformation | T3 | T4 | 300/≈input | skills/writing_and_editing.md |
| S17 | Email drafting | T3 | T4 | 200/250 | skills/personal_admin.md |
| S18 | Productivity planning | T3 | T4 | 300/350 | skills/planning_and_productivity.md |
| S19 | Study planning | T3 | T4 | 300/400 | skills/learning_and_revision.md |
| S20 | Reflection writing | T3 | T3 | 300/400 | skills/learning_and_revision.md |
| S21 | Rubric alignment | T2 | T3 | 500/300 | skills/academic_work.md |
| S22 | Quality checking | T2 | T3 | 600/250 | automation/evaluator_prompt.md |
| S23 | Risk analysis | T2 | T3 | 300/400 | skills/decision_analysis.md |
| S24 | Stakeholder analysis | T3 | T3 | 300/350 | skills/business_strategy.md |
| S25 | Recommendation generation | T1 | T2 | 400/400 | skills/decision_analysis.md |
| S26 | Executive summarisation | T2 | T3 | 700/200 | skills/business_strategy.md |
| S27 | File/document structuring | T3 | T4 | 300/300 | skills/personal_admin.md |
| S28 | GitHub documentation | T2 | T3 | 400/600 | skills/personal_admin.md |
| S29 | Model-routing | T4 | T4 | 150/80 | automation/skill_router_prompt.md |
| S30 | Evaluation and benchmarking | T2 | T3 | 700/300 | EVALUATION_HARNESS.md |

---

## Detailed entries

Field key: **Purpose · Best/Min tier · Inputs · Output · Budget · Compression · Quality checks ·
Failure modes · Upstream · Downstream · Example prompt · Compressed prompt · Do not use when.**

### S01 — Task intake and clarification
- **Purpose:** Turn a raw request into a structured task spec (deliverable, audience, constraints, stakes, ambiguity level).
- **Best tier:** T3 · **Min tier:** T4.
- **Inputs:** Raw task text; optional deadline/context.
- **Output:** Filled `schemas/task_schema.json` object (or the markdown intake table).
- **Budget:** 200 in / 150 out.
- **Compression:** Fixed schema; no prose; unknown fields = `"unknown"` — never guessed.
- **Quality checks:** All schema fields present; ambiguity and stakes rated; no invented requirements.
- **Failure modes:** Inventing constraints; rating everything "medium"; paraphrasing instead of structuring.
- **Upstream:** none (entry point). **Downstream:** S29, S02, any chain.
- **Example prompt:** "Convert this request into the task schema. Mark unknown fields `unknown`. Do not add requirements the user did not state. Request: {TASK}"
- **Compressed:** "S01. Fill task_schema. Unknowns=`unknown`. No additions. {TASK}"
- **Do not use when:** Task is already a one-line unambiguous operation (route it directly).

### S02 — Context compression
- **Purpose:** Shrink source context to the task-relevant minimum before another skill consumes it.
- **Best tier:** T2 · **Min tier:** T3.
- **Inputs:** Source text + the downstream task statement.
- **Output:** Bullet digest ≤ 30% of input tokens; separate `MUST-KEEP CONSTRAINTS` list carried verbatim.
- **Budget:** varies in / ≤ 30% of input out.
- **Compression:** Extractive over abstractive; drop pleasantries, repetition, background the task doesn't need.
- **Quality checks:** Every downstream-relevant number, name, date, and constraint preserved verbatim; nothing added.
- **Failure modes:** Silently dropping a constraint; paraphrasing figures; summarising the wrong axis (topic vs task-relevance).
- **Upstream:** S01. **Downstream:** every content-producing skill.
- **Example prompt:** "Compress this context for the task below. Keep all names, numbers, dates and constraints verbatim in a MUST-KEEP list. Max {N} words. Task: {TASK}. Context: {CTX}"
- **Compressed:** "S02. Digest for task, ≤{N} words. Verbatim MUST-KEEP: names/numbers/dates/constraints. {TASK} /// {CTX}"
- **Do not use when:** Context is already under ~300 tokens (compression overhead exceeds saving).

### S03 — Research planning
- **Purpose:** Design a research plan: questions, sub-questions, source types, search order, stop criteria.
- **Best tier:** T1 · **Min tier:** T2.
- **Inputs:** Research goal, scope limits, time budget.
- **Output:** Numbered plan: 3–7 questions, source types per question, stop criteria.
- **Budget:** 300 in / 400 out.
- **Compression:** Ask for the plan only — no essay on methodology.
- **Quality checks:** Questions answerable and non-overlapping; stop criteria concrete.
- **Failure modes:** Vague questions ("explore X"); unbounded scope; missing stop criteria.
- **Upstream:** S01, S02. **Downstream:** S04, S05.
- **Example prompt:** "Design a research plan for: {GOAL}. Output: numbered questions (max 7), source types per question, stop criterion per question. No methodology essay."
- **Compressed:** "S03. Plan: ≤7 Qs + source types + stop criteria. Goal: {GOAL}"
- **Do not use when:** The answer is a single lookup.

### S04 — Source evaluation
- **Purpose:** Assess supplied sources for relevance, credibility, recency, and bias.
- **Best tier:** T2 · **Min tier:** T3.
- **Inputs:** Source list/excerpts + research question. Sources must be **in context** — the model must not invent sources.
- **Output:** Table: source | relevance 1–5 | credibility 1–5 | recency | bias note | use/skip.
- **Budget:** 400 in / 250 out.
- **Compression:** Table only; one bias note per source, ≤ 15 words.
- **Quality checks:** Every source in input appears; no sources added; scores justified by note.
- **Failure modes:** Inventing sources; scoring without reading; treating all sources as credible.
- **Upstream:** S03. **Downstream:** S05.
- **Example prompt:** "Evaluate ONLY these sources for the question below. Table: source, relevance 1–5, credibility 1–5, recency, bias (≤15 words), use/skip. Question: {Q}. Sources: {SRC}"
- **Compressed:** "S04. Table eval, listed sources only. Q: {Q} /// {SRC}"
- **Do not use when:** No actual sources are available (fabrication risk).

### S05 — Evidence synthesis
- **Purpose:** Combine evaluated evidence into findings, separating fact/assumption/inference.
- **Best tier:** T1 · **Min tier:** T2.
- **Inputs:** S04 output + source digests.
- **Output:** Findings list, each tagged `[FACT-src]`, `[INFERENCE]`, or `[ASSUMPTION]`; contradictions flagged.
- **Budget:** 800 in / 600 out.
- **Compression:** Feed digests, not full sources; cap findings at 10.
- **Quality checks:** Every `[FACT]` traces to a supplied source; contradictions surfaced, not smoothed over.
- **Failure modes:** Blending sources into unsupported claims; hiding disagreement; citation drift.
- **Upstream:** S04, S02. **Downstream:** S06, S07, S25, S26.
- **Example prompt:** "Synthesise findings from these evaluated sources. Tag each finding [FACT-source#], [INFERENCE] or [ASSUMPTION]. Flag contradictions. Max 10 findings. {DIGESTS}"
- **Compressed:** "S05. ≤10 tagged findings (FACT-src#/INFERENCE/ASSUMPTION), flag conflicts. {DIGESTS}"
- **Do not use when:** Only one source exists (summarise instead) or stakes require frontier judgement and only T3 is available.

### S06 — Academic writing support
- **Purpose:** Draft or improve academic prose from an outline and evidence pack.
- **Best tier:** T2 · **Min tier:** T3.
- **Inputs:** Outline, evidence/findings (from S05), word count, style guide, marking criteria if available.
- **Output:** Sectioned draft matching outline; claims tied to supplied evidence; `[NEEDS SOURCE]` where evidence is missing.
- **Budget:** 500 in / 800 out.
- **Compression:** Outline + findings only, never raw sources; per-section drafting for long pieces.
- **Quality checks:** No claims beyond the evidence pack; `[NEEDS SOURCE]` used honestly; British English; word count ±10%.
- **Failure modes:** Fabricated citations (critical); generic filler; ignoring marking criteria.
- **Upstream:** S05, S21. **Downstream:** S15, S22.
- **Example prompt:** "Draft section '{SECTION}' ({WORDS} words) using ONLY these findings. Mark unsupported points [NEEDS SOURCE]. British English, formal academic register. Findings: {F}"
- **Compressed:** "S06. Draft {SECTION}, {WORDS}w, findings only, [NEEDS SOURCE] gaps, UK academic. {F}"
- **Do not use when:** Academic-integrity rules of the institution prohibit AI drafting.

### S07 — Business analysis
- **Purpose:** Analyse a business situation with a named framework (SWOT, Porter, unit economics, etc.).
- **Best tier:** T1 · **Min tier:** T2.
- **Inputs:** Situation digest, framework choice, decision the analysis feeds.
- **Output:** Framework-structured analysis; each point tagged fact/assumption; "so what" line per section.
- **Budget:** 500 in / 700 out.
- **Compression:** Name the framework rather than describing it; cap points per quadrant/force.
- **Quality checks:** Points specific to the case (no generic strategy filler); assumptions labelled; ties back to the decision.
- **Failure modes:** Generic textbook points; fact/assumption blending; analysis with no implication.
- **Upstream:** S02, S05. **Downstream:** S23, S24, S25, S26.
- **Example prompt:** "SWOT for the decision '{DECISION}'. Max 4 points/quadrant, each tagged [F]act or [A]ssumption, each with a one-line implication. Case: {DIGEST}"
- **Compressed:** "S07 SWOT→{DECISION}. ≤4/quadrant, tag F/A, +implication line. {DIGEST}"
- **Do not use when:** No case-specific information is available (output will be generic).

### S08 — Strategic decision-making
- **Purpose:** Structure a decision: options, criteria, weighted comparison, sensitivity note.
- **Best tier:** T1 · **Min tier:** T2.
- **Inputs:** Decision statement, options (or request to generate), criteria + weights (or request to propose), constraints.
- **Output:** Options × criteria table with scores, weighted totals, sensitivity note, decision recommendation flagged as recommendation.
- **Budget:** 400 in / 600 out.
- **Compression:** Table-first; reasoning ≤ 2 lines per cell decision.
- **Quality checks:** Criteria mutually exclusive; scores justified; recommendation follows from the table; sensitivity note identifies the swing criterion.
- **Failure modes:** Post-hoc scoring to fit a preferred option; hidden criteria; false precision.
- **Upstream:** S07, S23, S24. **Downstream:** S25, S26.
- **Example prompt:** "Structure this decision. Propose ≤5 criteria with weights, score each option 1–5 with a one-line justification, compute weighted totals, add a sensitivity note. Decision: {D}. Options: {OPTS}"
- **Compressed:** "S08. Criteria+weights, score 1–5 +1-line why, totals, sensitivity. {D} /// {OPTS}"
- **Do not use when:** Decision is trivial or reversible at negligible cost (just decide).

### S09 — Coding support
- **Purpose:** Write or modify code against a clear spec.
- **Best tier:** T2 · **Min tier:** T3.
- **Inputs:** Spec, language/version, relevant existing code (compressed), constraints (deps, style).
- **Output:** Code block + ≤5-line note of assumptions and untested areas.
- **Budget:** 400 in / 600 out.
- **Compression:** Send only the functions/interfaces touched, not whole files; state constraints as a list.
- **Quality checks:** Compiles conceptually against stated version; matches spec I/O; assumptions listed, not hidden.
- **Failure modes:** Inventing APIs; ignoring stated versions; silent behaviour changes; unrequested refactors.
- **Upstream:** S01, S10 (plan). **Downstream:** S10, S22.
- **Example prompt:** "Write {LANG} code for this spec. Use only stdlib + {DEPS}. Match existing style. List assumptions after the code (≤5 lines). Spec: {SPEC}. Relevant code: {CODE}"
- **Compressed:** "S09 {LANG}. Stdlib+{DEPS} only. Code + ≤5-line assumptions. {SPEC} /// {CODE}"
- **Do not use when:** Task is architectural (multiple components, data-model choices) — that is T1 planning first.

### S10 — Debugging support
- **Purpose:** Diagnose a failure (T1 plans the diagnosis; T3 can execute defined test steps).
- **Best tier:** T1 for diagnosis plan · **Min tier:** T3 for executing steps.
- **Inputs:** Error output, expected vs actual behaviour, minimal reproducing code, what was already tried.
- **Output:** Ranked hypotheses with a discriminating test each; or (execution mode) result of a specified test step.
- **Budget:** 500 in / 400 out.
- **Compression:** Minimal repro, not the whole codebase; error text trimmed to the informative lines.
- **Quality checks:** Each hypothesis is testable; tests discriminate between hypotheses; no "try turning it off and on" filler.
- **Failure modes:** Anchoring on the first hypothesis; proposing fixes without diagnosis; hallucinating library behaviour.
- **Upstream:** S09. **Downstream:** S09 (fix), S22.
- **Example prompt:** "Rank ≤4 hypotheses for this bug, each with one discriminating test. Error: {ERR}. Expected: {EXP}. Repro: {CODE}. Tried: {TRIED}"
- **Compressed:** "S10. ≤4 ranked hypotheses + test each. {ERR}/{EXP}/{CODE}/{TRIED}"
- **Do not use when:** The error message already names the exact fix.

### S11 — Data analysis explanation
- **Purpose:** Explain supplied data/results in plain language: patterns, caveats, what it does and does not show.
- **Best tier:** T2 · **Min tier:** T3.
- **Inputs:** Data summary/table/results (in context), audience, question being answered.
- **Output:** Findings (≤5), each with the supporting figure; caveats section; "not shown by this data" section.
- **Budget:** 400 in / 500 out.
- **Compression:** Send aggregates, not raw rows; fixed three-section format.
- **Quality checks:** Every figure quoted matches input; correlation ≠ causation respected; caveats non-empty.
- **Failure modes:** Inventing numbers; causal overclaim; ignoring sample-size limits.
- **Upstream:** S02. **Downstream:** S26, S14.
- **Example prompt:** "Explain these results for {AUDIENCE}. Sections: Findings (≤5, quote figures), Caveats, Not shown by this data. Question: {Q}. Data: {DATA}"
- **Compressed:** "S11 for {AUDIENCE}. Findings≤5+figures / Caveats / Not-shown. {Q} /// {DATA}"
- **Do not use when:** Statistical inference (tests, modelling choices) is required — that needs T1/T2 and ideally a human check.

### S12 — Prompt engineering
- **Purpose:** Design or improve a prompt for a stated model tier and task.
- **Best tier:** T1 · **Min tier:** T2.
- **Inputs:** Task description, target model tier, failure examples if any, token budget.
- **Output:** Prompt (copy-ready) + variables list + 3-line rationale + known risks.
- **Budget:** 400 in / 500 out.
- **Compression:** Rationale capped at 3 lines; no prompt-engineering theory.
- **Quality checks:** Prompt fits token budget; includes output format + constraints; tier-appropriate (structure ↑ as tier ↓).
- **Failure modes:** Over-long prompts for tiny models; vague quality words ("be excellent"); missing output format.
- **Upstream:** S01, S30 (failure data). **Downstream:** all skills (produces their prompts).
- **Example prompt:** "Write a prompt for a {TIER} model to do: {TASK}. Budget {N} tokens. Must include output format and constraints. Output: prompt, variables, 3-line rationale, risks."
- **Compressed:** "S12 for {TIER}, ≤{N}tok. Prompt+vars+3-line rationale+risks. Task: {TASK}"
- **Do not use when:** An existing registry skill already covers the task — reuse it.

### S13 — Presentation planning
- **Purpose:** Plan a slide deck: narrative arc, slide list, one message per slide.
- **Best tier:** T2 · **Min tier:** T3.
- **Inputs:** Topic/content digest, audience, duration, desired action from audience.
- **Output:** Slide list: number, title, single message, evidence/visual note. No slide bodies.
- **Budget:** 300 in / 400 out.
- **Compression:** Plan only; bodies are S14's job.
- **Quality checks:** One message per slide; arc has setup→evidence→ask; slide count fits duration (~1–2 min/slide).
- **Failure modes:** Multi-message slides; missing audience ask; deck too long for the slot.
- **Upstream:** S02, S05, S26. **Downstream:** S14.
- **Example prompt:** "Plan a {N}-minute deck for {AUDIENCE} to achieve {ACTION}. Output table: slide#, title, one message, visual note. Content: {DIGEST}"
- **Compressed:** "S13. {N}min, {AUDIENCE}, goal {ACTION}. Table: #/title/message/visual. {DIGEST}"
- **Do not use when:** Deck is ≤3 slides — draft directly with S14.

### S14 — Slide content drafting
- **Purpose:** Draft slide content from an approved plan.
- **Best tier:** T3 · **Min tier:** T4.
- **Inputs:** S13 plan (or slide spec), content digest, style rules (max bullets, max words/bullet).
- **Output:** Per slide: title, ≤5 bullets (≤12 words each), speaker note ≤40 words.
- **Budget:** 300 in / 400 out per batch of ~5 slides.
- **Compression:** Batch slides; hard word caps in the prompt.
- **Quality checks:** Caps respected; content traceable to digest; parallel bullet grammar.
- **Failure modes:** Paragraph-bullets; content invention; inconsistent tense/voice.
- **Upstream:** S13. **Downstream:** S22.
- **Example prompt:** "Draft slides {RANGE} from this plan. Per slide: title, ≤5 bullets ≤12 words, speaker note ≤40 words. Use only the digest. Plan: {PLAN}. Digest: {DIGEST}"
- **Compressed:** "S14 slides {RANGE}. ≤5×≤12w bullets + ≤40w note. {PLAN} /// {DIGEST}"
- **Do not use when:** No approved plan exists (plan first, or the deck will ramble).

### S15 — Writing improvement
- **Purpose:** Improve clarity, flow, and concision of a draft without changing meaning.
- **Best tier:** T3 · **Min tier:** T4.
- **Inputs:** Draft, target register, what to preserve (terms, claims, length).
- **Output:** Revised text + ≤5-bullet change log.
- **Budget:** 400 in / ≈ input length out.
- **Compression:** Edit in place; change log capped; for long docs, edit section by section.
- **Quality checks:** No meaning drift; preserved items intact; length within stated bounds.
- **Failure modes:** Changing claims while "polishing"; register drift; deleting hedges that were load-bearing.
- **Upstream:** S06, S14, S17, S20. **Downstream:** S22.
- **Example prompt:** "Improve clarity and concision. Do NOT change meaning, claims, or these terms: {TERMS}. Target register: {REG}. Output revised text + ≤5 change bullets. Text: {TXT}"
- **Compressed:** "S15. Polish, same meaning, keep {TERMS}, register {REG}. +≤5 changes. {TXT}"
- **Do not use when:** The draft's problem is content, not prose (fix content first).

### S16 — Tone transformation
- **Purpose:** Rewrite text into a specified tone/register while preserving content.
- **Best tier:** T3 · **Min tier:** T4.
- **Inputs:** Text, target tone (named + one example line if unusual), length bound.
- **Output:** Rewritten text only.
- **Budget:** 300 in / ≈ input length out.
- **Compression:** Name the tone; one exemplar line beats three paragraphs of tone description.
- **Quality checks:** All content points survive; tone consistent throughout; length bound respected.
- **Failure modes:** Content loss during rewrite; caricatured tone; apologetic filler openings.
- **Upstream:** S15, S17. **Downstream:** S22.
- **Example prompt:** "Rewrite in a {TONE} tone, same content, ≤{N} words. Example of target tone: '{LINE}'. Text: {TXT}"
- **Compressed:** "S16→{TONE}, same content, ≤{N}w. {TXT}"
- **Do not use when:** Tone change would misrepresent the message's seriousness.

### S17 — Email drafting
- **Purpose:** Draft emails from purpose + key points.
- **Best tier:** T3 · **Min tier:** T4.
- **Inputs:** Recipient relationship, purpose, key points (bullets), desired action, length bound.
- **Output:** Subject line + body ≤ stated length.
- **Budget:** 200 in / 250 out.
- **Compression:** Points as bullets in, prose out; no context beyond relationship + purpose.
- **Quality checks:** All key points included; clear ask; length respected; no invented details (dates, promises).
- **Failure modes:** Inventing specifics; burying the ask; excessive pleasantries.
- **Upstream:** S01. **Downstream:** S16, S22.
- **Example prompt:** "Email to {WHO} ({RELATIONSHIP}). Purpose: {PURPOSE}. Include: {POINTS}. Ask: {ACTION}. ≤{N} words, British English. Output subject + body."
- **Compressed:** "S17→{WHO}/{RELATIONSHIP}. {PURPOSE}; points {POINTS}; ask {ACTION}; ≤{N}w."
- **Do not use when:** Legally or emotionally sensitive messages — human drafts, AI polishes at most.

### S18 — Productivity planning
- **Purpose:** Turn tasks + constraints into a realistic daily/weekly plan.
- **Best tier:** T3 · **Min tier:** T4.
- **Inputs:** Task list with estimates/deadlines, fixed commitments, energy pattern, planning horizon.
- **Output:** Time-blocked plan table + unscheduled-task list + one overload warning if applicable.
- **Budget:** 300 in / 350 out.
- **Compression:** Structured input list; fixed table output; no productivity philosophy.
- **Quality checks:** No double-booking; deadlines respected; buffer present; overload flagged rather than hidden.
- **Failure modes:** Fantasy schedules (no breaks/buffer); silently dropping tasks; ignoring stated energy pattern.
- **Upstream:** S01. **Downstream:** S22.
- **Example prompt:** "Plan {HORIZON}. Fixed: {FIXED}. Tasks (est, deadline): {TASKS}. Energy: {PATTERN}. Output: time-block table, unscheduled list, overload warning if >85% booked. Include buffers."
- **Compressed:** "S18 {HORIZON}. Fixed {FIXED} / tasks {TASKS} / energy {PATTERN}. Table+unscheduled+overload flag. Buffers in."
- **Do not use when:** Priorities themselves are contested — that is S08 first.

### S19 — Study planning
- **Purpose:** Build a study/revision schedule with spaced repetition and active recall.
- **Best tier:** T3 · **Min tier:** T4.
- **Inputs:** Topics + confidence per topic, exam/deadline date, available hours, session length preference.
- **Output:** Dated session table: topic, method (recall/practice/review), duration; weak topics weighted heavier and earlier.
- **Budget:** 300 in / 400 out.
- **Compression:** Topics as `name:confidence` pairs; fixed table output.
- **Quality checks:** All topics covered ≥2×; spacing increases over time; totals fit available hours.
- **Failure modes:** Front-loading everything; equal time regardless of confidence; ignoring the deadline.
- **Upstream:** S01. **Downstream:** S20, S22.
- **Example prompt:** "Study plan to {DATE}, {HOURS}h/week, sessions {LEN}min. Topics (confidence 1–5): {TOPICS}. Weight low-confidence earlier and heavier. Output dated table: topic, method, duration."
- **Compressed:** "S19→{DATE}, {HOURS}h/wk, {LEN}min. {TOPICS}. Low-conf first+heavier. Dated table."
- **Do not use when:** Only one topic and one session — just study.

### S20 — Reflection writing
- **Purpose:** Draft structured reflection (e.g. Gibbs, STAR-L) from event notes.
- **Best tier:** T3 · **Min tier:** T3.
- **Inputs:** Event notes, framework name, word count, assessment criteria if academic.
- **Output:** Framework-sectioned reflection using only supplied events; first person.
- **Budget:** 300 in / 400 out.
- **Failure modes:** Inventing events or feelings not in notes; generic "I learned a lot" filler.
- **Compression:** Notes as bullets; framework named, not explained.
- **Quality checks:** Every claim traceable to notes; each framework stage present; specific over generic.
- **Upstream:** S01. **Downstream:** S15, S21.
- **Example prompt:** "Write a {WORDS}-word {FRAMEWORK} reflection using ONLY these notes. First person, British English. Notes: {NOTES}"
- **Compressed:** "S20 {FRAMEWORK}, {WORDS}w, notes only, 1st person UK. {NOTES}"
- **Do not use when:** Notes are too thin to support the word count — gather notes first.

### S21 — Rubric alignment
- **Purpose:** Check a draft against marking criteria / a brief; list gaps and fixes.
- **Best tier:** T2 · **Min tier:** T3.
- **Inputs:** Draft (or digest), rubric/brief text.
- **Output:** Table: criterion | met? (Y/Partial/N) | evidence from draft | fix. No rewriting.
- **Budget:** 500 in / 300 out.
- **Compression:** Digest long drafts first (S02); table-only output.
- **Quality checks:** Every rubric criterion appears; "evidence" quotes/points to the draft; fixes actionable.
- **Failure modes:** Marking everything "met"; inventing criteria; vague fixes ("improve analysis").
- **Upstream:** S06, S20. **Downstream:** S06/S15 (apply fixes), S22.
- **Example prompt:** "Check the draft against each criterion. Table: criterion, Y/Partial/N, evidence (quote or location), specific fix. Do not rewrite. Rubric: {RUBRIC}. Draft: {DRAFT}"
- **Compressed:** "S21. Criterion/Y-P-N/evidence/fix table. No rewrite. {RUBRIC} /// {DRAFT}"
- **Do not use when:** No rubric or brief exists — use S22 general quality check instead.

### S22 — Quality checking
- **Purpose:** Score an output against `QUALITY_RUBRIC.md` and decide pass / repair / escalate.
- **Best tier:** T2 · **Min tier:** T3 (spot-check T3 scoring with T1 periodically).
- **Inputs:** Output, original task spec, rubric criteria subset relevant to the task.
- **Output:** Scores per criterion + verdict (`pass` / `repair:{failure_class}` / `escalate`) + one-line reason.
- **Budget:** 600 in / 250 out.
- **Compression:** Score only the relevant criteria subset; one-line reasons.
- **Quality checks:** Verdict follows thresholds mechanically; fabrication check performed against source context.
- **Failure modes:** Grade inflation; verdicts contradicting scores; missing fabrication.
- **Upstream:** any producing skill. **Downstream:** repair prompts (`automation/prompt_refiner_prompt.md`) or tier escalation.
- **Example prompt:** See `automation/evaluator_prompt.md` (copy-ready).
- **Compressed:** "S22. Score {CRITERIA} 1–5 + verdict pass/repair/escalate + 1-line why. Task: {SPEC} /// Output: {OUT}"
- **Do not use when:** Output is for throwaway internal use and stakes are nil.

### S23 — Risk analysis
- **Purpose:** Identify and rate risks for a plan/decision.
- **Best tier:** T2 · **Min tier:** T3.
- **Inputs:** Plan/decision digest, risk appetite, categories to cover (optional).
- **Output:** Table: risk | likelihood 1–5 | impact 1–5 | score | mitigation | early-warning sign.
- **Budget:** 300 in / 400 out.
- **Compression:** Cap at 8 risks; one mitigation each.
- **Quality checks:** Risks specific to the case; ratings differentiated (not all 3/3); each mitigation actionable.
- **Failure modes:** Generic risk lists; uniform scores; mitigations that restate the risk.
- **Upstream:** S07, S08, S18. **Downstream:** S25, S26.
- **Example prompt:** "≤8 risks for this plan. Table: risk, likelihood 1–5, impact 1–5, L×I, one mitigation, one early-warning sign. Plan: {DIGEST}"
- **Compressed:** "S23. ≤8 risks: L/I/score/mitigation/signal. {DIGEST}"
- **Do not use when:** The plan is trivially reversible.

### S24 — Stakeholder analysis
- **Purpose:** Map stakeholders by interest/influence and define engagement moves.
- **Best tier:** T3 · **Min tier:** T3.
- **Inputs:** Situation digest, stakeholder list (or request to enumerate from digest).
- **Output:** Table: stakeholder | interest | influence | stance | engagement action.
- **Budget:** 300 in / 350 out.
- **Compression:** Table only; one action per stakeholder.
- **Quality checks:** Stakeholders come from the digest (no inventions); stances justified; actions specific.
- **Failure modes:** Inventing stakeholders; "communicate more" non-actions.
- **Upstream:** S07. **Downstream:** S08, S25.
- **Example prompt:** "Map stakeholders from this case. Table: name/role, interest H/M/L, influence H/M/L, stance (support/neutral/oppose + why, ≤10 words), one engagement action. Case: {DIGEST}"
- **Compressed:** "S24 table: who/interest/influence/stance+why/action. {DIGEST}"
- **Do not use when:** Single-stakeholder situations.

### S25 — Recommendation generation
- **Purpose:** Convert analysis into justified, prioritised recommendations.
- **Best tier:** T1 · **Min tier:** T2.
- **Inputs:** Analysis outputs (S07/S08/S23/S24), constraints, decision-maker context.
- **Output:** ≤5 recommendations: action, rationale (points to analysis), effort, first step, tagged `[RECOMMENDATION]`.
- **Budget:** 400 in / 400 out.
- **Compression:** Consume analysis tables, not raw case; hard cap of 5.
- **Quality checks:** Each recommendation traces to a specific analysis point; first steps concrete; trade-offs acknowledged.
- **Failure modes:** Recommendations unmoored from analysis; everything "high priority"; hedged non-recommendations.
- **Upstream:** S05, S07, S08, S23, S24. **Downstream:** S26.
- **Example prompt:** "From this analysis, ≤5 prioritised recommendations. Each: action, rationale citing an analysis point, effort H/M/L, concrete first step. Constraints: {CONS}. Analysis: {A}"
- **Compressed:** "S25. ≤5 recs: action/rationale-cite/effort/first-step. {CONS} /// {A}"
- **Do not use when:** Analysis is incomplete — recommendations would be premature.

### S26 — Executive summarisation
- **Purpose:** Compress a document/analysis into a decision-ready executive summary.
- **Best tier:** T2 · **Min tier:** T3.
- **Inputs:** Full document or digest, audience, decision the summary supports, length cap.
- **Output:** Fixed shape: situation (2 lines) → key findings (≤4) → recommendation → risks (≤2) → ask.
- **Budget:** 700 in / 200 out.
- **Compression:** Fixed shape kills rambling; length cap in words.
- **Quality checks:** Nothing in summary absent from source; numbers verbatim; ask explicit.
- **Failure modes:** New claims appearing in summary; burying the recommendation; exceeding cap.
- **Upstream:** S05, S07, S25. **Downstream:** S13, S17.
- **Example prompt:** "Executive summary, ≤{N} words, for {AUDIENCE} deciding {DECISION}. Shape: situation (2 lines), findings (≤4 bullets), recommendation, risks (≤2), ask. Use only the source. Source: {SRC}"
- **Compressed:** "S26 ≤{N}w for {AUDIENCE}/{DECISION}. Situation/findings≤4/rec/risks≤2/ask. Source only. {SRC}"
- **Do not use when:** The audience needs the full detail (send the document).

### S27 — File/document structuring
- **Purpose:** Impose clean structure on unstructured content (notes → doc, dump → outline, folder naming).
- **Best tier:** T3 · **Min tier:** T4.
- **Inputs:** Raw content, target structure type (outline/doc/tree), naming conventions.
- **Output:** Structured version; nothing added or dropped — moved and headed only.
- **Budget:** 300 in / 300 out.
- **Compression:** State structure as a skeleton; content in, content out.
- **Quality checks:** All input content present exactly once; headings descriptive; conventions followed.
- **Failure modes:** Dropping items during restructure; duplicating; "improving" content uninvited.
- **Upstream:** S01. **Downstream:** S28, S15.
- **Example prompt:** "Restructure these notes into {STRUCTURE}. Move and organise only — do not add, drop, or rewrite content. Conventions: {CONV}. Notes: {NOTES}"
- **Compressed:** "S27→{STRUCTURE}. Move only, no add/drop/rewrite. {CONV}. {NOTES}"
- **Do not use when:** Content also needs rewriting — chain S27 → S15 instead.

### S28 — GitHub documentation
- **Purpose:** Write/maintain repo docs: README, CHANGELOG, contributing notes, doc pages.
- **Best tier:** T2 · **Min tier:** T3.
- **Inputs:** What the project/change actually is (verified facts only), doc type, existing doc style.
- **Output:** Markdown doc following repo conventions; unverified items marked `TODO(verify)`.
- **Budget:** 400 in / 600 out.
- **Compression:** Feed a feature/fact list, not the codebase; match existing headings.
- **Quality checks:** No claims about code behaviour not in the fact list; links valid-form; consistent heading levels.
- **Failure modes:** Documenting imagined features; stale examples; CHANGELOG entries for unmade changes.
- **Upstream:** S27. **Downstream:** S22.
- **Example prompt:** "Write a {DOCTYPE} for this repo from these verified facts only. Mark anything you'd need to verify as TODO(verify). Match this style sample. Facts: {FACTS}. Style: {SAMPLE}"
- **Compressed:** "S28 {DOCTYPE}. Verified facts only, TODO(verify) gaps, match style. {FACTS} /// {SAMPLE}"
- **Do not use when:** You cannot verify what the code does (facts first).

### S29 — Model-routing
- **Purpose:** Assign a task to a model tier and skill/chain using `MODEL_ROUTING_MATRIX.md`.
- **Best tier:** T4 (routing itself is cheap classification) · **Min tier:** T4.
- **Inputs:** Task spec (S01 output).
- **Output:** `{tier, skill_or_chain, escalation_triggers_present: []}` per `schemas/model_routing_schema.json`.
- **Budget:** 150 in / 80 out.
- **Compression:** Embed the routing table as a compact list in the router prompt; JSON out.
- **Quality checks:** Any present escalation trigger forces tier ≤ 2; output validates against schema.
- **Failure modes:** Ignoring triggers to save cost; routing ambiguous tasks cheap.
- **Upstream:** S01. **Downstream:** every skill.
- **Example prompt:** See `automation/skill_router_prompt.md` (copy-ready).
- **Compressed:** "S29. Route per matrix. JSON: tier/skill/triggers. {TASK_SPEC}"
- **Do not use when:** The user has explicitly chosen a model.

### S30 — Evaluation and benchmarking
- **Purpose:** Run benchmark comparisons of cheap-model outputs against frontier references; compute metrics.
- **Best tier:** T2 (scoring) · **Min tier:** T3 with T1 spot-checks.
- **Inputs:** Benchmark task, candidate output, reference output, rubric.
- **Output:** Filled row of `evals/comparison_table_template.md`: scores, quality-per-token, verdict.
- **Budget:** 700 in / 300 out.
- **Compression:** Score criteria subset relevant to task class; table row out.
- **Quality checks:** Same rubric applied to candidate and reference; token counts recorded; failure modes logged.
- **Failure modes:** Reference leakage into scoring bias; unrecorded token counts; cherry-picked tasks.
- **Upstream:** S22. **Downstream:** S12 (prompt fixes), failure log.
- **Example prompt:** See `EVALUATION_HARNESS.md` and `automation/evaluator_prompt.md`.
- **Compressed:** "S30. Score candidate vs reference per rubric, fill comparison row. {TASK}/{CAND}/{REF}"
- **Do not use when:** You have no reference output yet (create it first).
