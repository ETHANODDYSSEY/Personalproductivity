# Model Routing Matrix

Five tiers. Route with skill **S29** (`automation/skill_router_prompt.md`). Escalation triggers
**always override** cost savings.

## Tier definitions

### Tier 1 — Fable 5 Max Effort (frontier, maximum reasoning)

| Field | Value |
|---|---|
| **Best use cases** | Architecture and system design; failure diagnosis; research/decision planning; multi-document synthesis; final review of high-stakes outputs; anything with legal/medical/financial/safety relevance; prompt design for the other tiers |
| **Avoided use cases** | Formatting, extraction, classification, routine rewriting — capability wasted, cost 20–100× Tier 3 |
| **Max context recommendation** | Large (100k+); still compress — attention beats volume |
| **Prompt style** | Goal + constraints + full relevant context; can handle ambiguity and open-ended briefs |
| **Required output constraints** | Epistemic labels (fact/assumption/inference/recommendation); explicit uncertainty |
| **Quality-check requirement** | Human review for high-stakes outputs; otherwise self-check acceptable |
| **Escalation triggers** | Escalates to a human: unresolvable ambiguity, ethical/legal judgement calls, missing information only the user has |
| **Example tasks** | "Design the debugging plan for this intermittent failure"; "Synthesise these 6 papers into a position" |
| **Example prompt format** | `prompt_templates/fable_max_effort_template.md` |

### Tier 2 — Strong mid-tier model

| Field | Value |
|---|---|
| **Best use cases** | Most coding against a spec; evidence synthesis from digests; business analysis with a framework; executive summaries; quality checking Tier 3/4 outputs; rubric alignment |
| **Avoided use cases** | Novel architecture; high-stakes final judgement; tasks with active escalation triggers that name Tier 1 |
| **Max context recommendation** | ≤ 30k tokens; digest anything larger first (S02) |
| **Prompt style** | Structured: task, constraint list, output format; light examples if format unusual |
| **Required output constraints** | Output format stated; fact/assumption tags on analytical work |
| **Quality-check requirement** | S22 check for anything user-facing; self-check for internal steps |
| **Escalation triggers** | Any trigger from the list below → Tier 1 |
| **Example tasks** | "Implement this function per spec"; "SWOT from this case digest"; "Score this output against the rubric" |
| **Example prompt format** | `prompt_templates/cheap_model_standard_template.md` (fuller variant) |

### Tier 3 — Cheap general model

| Field | Value |
|---|---|
| **Best use cases** | First drafts from an outline; rewriting and tone changes; email drafting; slide content from a plan; routine planning (day/study); extraction; document restructuring; simple coding |
| **Avoided use cases** | Multi-source synthesis; anything needing citations; diagnosis; strategy; unreviewed user-facing high-stakes output |
| **Max context recommendation** | ≤ 8k tokens; ideally ≤ 4k. Less context, more structure |
| **Prompt style** | Tight template: MUST list (≤7), fixed output format, word caps; one example only if format is unusual |
| **Required output constraints** | Hard word/format caps; "use only supplied content"; unknowns marked, not guessed |
| **Quality-check requirement** | S22 on every user-facing output; sample-check 1-in-5 for internal bulk work |
| **Escalation triggers** | Any trigger below → Tier 2 (or Tier 1 if high-consequence) |
| **Example tasks** | "Draft slides 4–8 from this plan"; "Plan my week from these tasks"; "Rewrite formally" |
| **Example prompt format** | `prompt_templates/cheap_model_standard_template.md` |

### Tier 4 — Tiny/ultra-cheap model

| Field | Value |
|---|---|
| **Best use cases** | Classification; routing (S29); tagging; single-field extraction; format conversion; yes/no gates; template filling with supplied values |
| **Avoided use cases** | Any free-form generation longer than a short paragraph; anything requiring judgement; multi-step instructions |
| **Max context recommendation** | ≤ 2k tokens total |
| **Prompt style** | Ultra-compressed: one task, ≤5 constraints, exact output shape, no examples unless format fails without one |
| **Required output constraints** | Exact output shape (enum, JSON with named keys, single line); reject-option provided ("output `unclear` if unsure") |
| **Quality-check requirement** | Schema validation on every output (programmatic); periodic sampled S22 review |
| **Escalation triggers** | Schema validation failure ×2 → Tier 3; any judgement content detected → Tier 3+ |
| **Example tasks** | "Label each item work/personal/admin"; "Extract the deadline date, ISO format" |
| **Example prompt format** | `prompt_templates/cheap_model_ultra_compressed_template.md` |

### Tier 5 — Local/offline model

| Field | Value |
|---|---|
| **Best use cases** | Private/sensitive data that must not leave the machine; offline work; unlimited-volume low-stakes processing |
| **Avoided use cases** | Same as whichever cloud tier its capability matches — benchmark it once (see EVALUATION_HARNESS.md) and treat it as that tier |
| **Max context recommendation** | Model-dependent; assume ≤ 4k effective unless benchmarked higher |
| **Prompt style** | As Tier 3/4 per benchmarked capability; prefer ultra-compressed |
| **Required output constraints** | Same as matched tier; stricter schema validation (local models drift more) |
| **Quality-check requirement** | S22 on everything user-facing; local scoring is unreliable — spot-check with Tier 1/2 where privacy allows |
| **Escalation triggers** | Standard list; if privacy forbids escalation, flag output as "unverified — privacy-constrained" instead |
| **Example tasks** | "Tag these private journal entries by theme"; "Draft from this confidential outline" |
| **Example prompt format** | `prompt_templates/cheap_model_ultra_compressed_template.md` |

## Escalation triggers (mandatory — any one forces escalation)

| # | Trigger | Detect by | Escalate to |
|---|---|---|---|
| 1 | High ambiguity | Intake (S01) ambiguity ≥ high; contradictory or missing goal | T1 |
| 2 | High consequence | Money, grades, reputation, relationships, irreversibility | T1 |
| 3 | Complex reasoning | Multi-hop inference, novel problem, maths beyond arithmetic | T1–T2 |
| 4 | Legal / medical / financial / safety relevance | Keyword + intake flag | T1 + human review |
| 5 | Need for citations | Task requires verifiable references | T1, or T2 with sources in context |
| 6 | Multi-document synthesis | >2 sources must be reconciled | T1–T2 |
| 7 | Coding architecture decisions | New components, data models, API design | T1 |
| 8 | User dissatisfaction / repeated failure | 2 failed attempts at current tier | +1 tier minimum |
| 9 | Contradictory requirements | Constraints conflict | T1 (to surface the conflict, not silently pick) |
| 10 | Missing context | Model would have to guess key facts | back to user via S01, or T1 to enumerate the gaps |

## Routing decision procedure (used by S29)

1. Intake spec exists? If not, run S01.
2. Any escalation trigger present? → assigned tier per table above. Done.
3. Match task to a registry skill; take that skill's **Best tier**.
4. If budget-constrained and no triggers: drop to the skill's **Min tier**, add mandatory S22 check.
5. Repeated task with a proven template (usable output rate ≥ 80% on the benchmark)? One tier
   cheaper is permitted, S22 still on.

## De-escalation (saving money safely)

A task class may move down a tier only when, on the benchmark set: usable output rate ≥ 80%,
zero fabrication/safety failures, and format compliance ≥ 95%. Log the move in `CHANGELOG.md`;
revert on the first hard failure.
