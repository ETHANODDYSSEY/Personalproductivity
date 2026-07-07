# Automation — Skill Router + Skill-Chain Selector

Two copy-ready, cheap-model-friendly prompts. Both run at **T4** and output JSON only.

---

## 1. Skill Router (S29)

Assigns a single task to a tier + skill, applying escalation triggers mechanically.
Output validates against `schemas/model_routing_schema.json`.

```
Route this task. Output JSON only, no commentary:
{"tier":"T1|T2|T3|T4","skill":"S01-S30 or chain name","triggers":[],"quality_check_required":true|false}

TRIGGERS — if ANY apply, list it and set the tier shown:
high_ambiguity→T1; high_consequence→T1; complex_reasoning→T1;
legal_medical_financial_safety→T1; citations_needed→T1; multi_document_synthesis→T1;
coding_architecture→T1; repeated_failure→one tier up; contradictory_requirements→T1;
missing_context→T1.

NO TRIGGERS — cheapest adequate tier:
classify/extract/format/convert/route → T4
draft-from-outline/rewrite/email/day-plan/study-plan/tables/restructure → T3
code-per-spec/framework-analysis/summary/scoring/source-eval → T2
plan-research/synthesise-multi-source/structure-decision/diagnose-bug/design-prompt/recommend → T1

quality_check_required = true when tier is T3/T4 and output is user-facing,
or when routing below the skill's best tier.

Cannot classify → {"tier":"T1","skill":"S01","triggers":["unclear"],"quality_check_required":true}

TASK: {TASK_SPEC}
```

**Token control:** prompt ≈170 tokens fixed; output ≤50 tokens; JSON validated programmatically,
2 validation failures → run the router at T3.

---

## 2. Skill-Chain Selector

Decides whether a task needs a full chain (multi-step) or a single skill, and which.

```
Select execution mode for this task. Output JSON only:
{"mode":"single_skill|chain","selection":"skill ID or chain name","steps_to_skip":[],"why":"≤15 words"}

CHAINS and when they fit:
academic_assignment_chain: assessed academic writing with criteria
business_case_chain: business situation → recommendation pack
research_report_chain: multi-source question → report
pkm (in research_report_chain): content capture → linked notes
code_debugging_chain: bug or spec'd code change
slide_deck_chain: content → presentation
productivity_planning_chain: day/week plan, or long-term project
decision_making_chain: consequential choice between options
prompt_creation_chain: new reusable prompt needed

RULES:
- Single deliverable achievable in one call with material in hand → single_skill.
- Multiple transformations (research→draft→polish) or any T1 judgement step feeding
  cheap steps → chain.
- Chains may skip steps whose inputs already exist (e.g. sources already gathered →
  skip S03). List skipped steps.
- No fit → {"mode":"single_skill","selection":"S01","steps_to_skip":[],"why":"needs intake"}

TASK: {TASK_SPEC}
```

**Token control:** ≈200 tokens fixed; the chain list is name + one clause each — full chain
definitions never travel with the call.

---

### Integration note

Run the router first; if it returns a chain name, run the selector to trim skippable steps.
For obvious one-liners ("fix this typo") skip both — orchestration must never cost more than
it saves.
