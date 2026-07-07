# Skill Chains — Index and Skill Graph

A **skill chain** is an ordered sequence of registry skills with a per-step model tier and at
least one quality checkpoint. Chains beat single huge prompts because each step is small,
checkable, and independently routable to the cheapest adequate tier.

## Chain index (10 chains, 8 files)

| Chain | File |
|---|---|
| 1. Academic assignment | `academic_assignment_chain.md` |
| 2. Business case analysis | `business_case_chain.md` |
| 3. Research report | `research_report_chain.md` |
| 4. Personal knowledge management | `research_report_chain.md` (second chain in file) |
| 5. Coding and debugging | `code_debugging_chain.md` |
| 6. Presentation deck planning | `slide_deck_chain.md` |
| 7. Daily productivity planning | `productivity_planning_chain.md` |
| 8. Long-term project planning | `productivity_planning_chain.md` (second chain in file) |
| 9. Prompt engineering | `prompt_creation_chain.md` |
| 10. Decision-making | `decision_making_chain.md` |

## Skill graph

Every chain starts at S01 (intake) → S29 (routing), and ends at S22 (quality gate). The graph
below shows the main content-flow edges (upstream → downstream, matching the registry entries).

```mermaid
graph TD
    S01[S01 Intake] --> S29[S29 Routing]
    S29 --> S02[S02 Context compression]

    %% Research branch
    S02 --> S03[S03 Research planning]
    S03 --> S04[S04 Source evaluation]
    S04 --> S05[S05 Evidence synthesis]
    S05 --> S06[S06 Academic writing]
    S05 --> S07[S07 Business analysis]
    S05 --> S26[S26 Exec summarisation]

    %% Business/decision branch
    S07 --> S24[S24 Stakeholder analysis]
    S07 --> S23[S23 Risk analysis]
    S24 --> S08[S08 Decision structuring]
    S23 --> S08
    S08 --> S25[S25 Recommendations]
    S25 --> S26

    %% Data branch
    S02 --> S11[S11 Data explanation]
    S11 --> S26
    S11 --> S14

    %% Presentation branch
    S26 --> S13[S13 Presentation planning]
    S13 --> S14[S14 Slide drafting]

    %% Writing branch
    S06 --> S15[S15 Writing improvement]
    S14 --> S15
    S20 --> S15
    S15 --> S16[S16 Tone transformation]
    S17[S17 Email drafting] --> S16
    S06 --> S21[S21 Rubric alignment]
    S20[S20 Reflection writing] --> S21

    %% Coding branch
    S02 --> S10[S10 Debugging diagnosis]
    S10 --> S09[S09 Coding]
    S09 --> S10

    %% Planning branch
    S01 --> S18[S18 Productivity planning]
    S01 --> S19[S19 Study planning]

    %% Admin branch
    S01 --> S17
    S01 --> S27[S27 Document structuring]
    S27 --> S28[S28 GitHub documentation]

    %% Everything gates through S22
    S15 --> S22[S22 Quality gate]
    S16 --> S22
    S21 --> S22
    S26 --> S22
    S18 --> S22
    S19 --> S22
    S28 --> S22
    S09 --> S22
    S22 -->|fail| REPAIR[Repair prompt or escalate tier]
    S22 -->|pass| OUT([Deliver])

    %% Meta skills
    S12[S12 Prompt engineering] -.designs prompts for.-> S29
    S30[S30 Evaluation] -.failure data.-> S12
    S22 -.results.-> S30
```

## Reading a chain file

Each chain specifies: **use case · step table (skill, tier, token-saving method) · Fable 5
(T1) steps marked · quality checkpoints · final output format**. Tiers are recommendations —
escalation triggers in `MODEL_ROUTING_MATRIX.md` always override.

## General chain rules

1. T1 appears at the **head** (plan/spec) and optionally the **tail** (final review); cheap tiers
   fill the middle.
2. Each step consumes the previous step's *output*, never the original raw context (that is what
   S02 is for) — this is the chains' main token saving.
3. A failed S22 check triggers one repair at the same tier, then escalation (QUALITY_RUBRIC.md
   thresholds).
4. Steps marked "repeatable" are where cheap-model savings compound — optimise those prompts
   first.
