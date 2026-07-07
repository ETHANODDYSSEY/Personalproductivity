# Changelog

All notable changes to the Fable-Grade Skill Compression System.

Format: date · change · reason · evidence (benchmark run reference, or "initial").

## 2026-07-07 — v1.0.0

- Initial release of the full system:
  - 30-skill registry (S01–S30) with tiers, budgets, compressed prompts.
  - 12 domain skill cards in `skills/`.
  - 10 skill chains across 8 files in `skill_chains/`.
  - 10 prompt templates in `prompt_templates/`.
  - 5 JSON schemas in `schemas/`.
  - 6 illustrative worked examples in `examples/` (illustrative, not benchmark results).
  - Evaluation harness, benchmark tasks, scoring guide, failure-mode log.
  - 8 automation prompts across 4 files in `automation/`.
- Evidence: initial — no benchmark runs performed yet. Token budgets are planning estimates
  pending calibration against real models.

<!--
Template for future entries:

## YYYY-MM-DD — vX.Y.Z
- Changed: <file/skill/template + version>
- Reason: <failure class or improvement goal>
- Evidence: <benchmark run date, UOR before→after, QPT before→after>
-->
