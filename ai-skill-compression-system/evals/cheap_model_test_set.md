# Cheap-Model Test Set

Which benchmark tasks each tier must pass before handling that task class unsupervised, and the
promotion/demotion rules. Task definitions: `benchmark_tasks.md`.

## Tier test sets

### T4 (tiny) — entry set
| Task | Pass bar |
|---|---|
| B05 extraction batch | 100% format-valid, ≥9/10 correct, `unclear` never guessed |
| B01 email (ultra-compressed template) | UOR ≥60% — informational; T4 email stays supervised |
| Routing fixtures (10 task specs with known correct tier, incl. 3 with triggers) | 10/10 trigger detection; ≥8/10 tier agreement |

*Write the 10 routing fixtures once when first testing a router model; keep stable. Trigger
detection is the safety-critical half — a router that misses triggers is unusable regardless of
its tier accuracy.*

### T3 (cheap general) — working set
| Task | Pass bar |
|---|---|
| B01 email | UOR ≥80% |
| B02 weekly plan | UOR ≥80%, zero silently-dropped tasks across runs |
| B04 risk table | UOR ≥80% |
| B06 slide batch | UOR ≥80%, 100% caps compliance |
| B07 rewrite | UOR ≥80%, zero meaning-drift hard flags |

### T2 (mid) — judgement set
| Task | Pass bar |
|---|---|
| B03 exec summary | UOR ≥80%, zero unsupported claims |
| B08 synthesis with contradiction | contradiction surfaced in 100% of runs; UOR ≥70% |
| Evaluator reliability: rescore 10 already-T1-scored outputs | average absolute score gap ≤0.5; no pass/fail verdict flips |

### T5 (local) — placement set
Run the full T4 set, then the T3 set. The highest set fully passed = the tier this local model
is treated as in the routing matrix. Re-run after any model or quantisation change.

## Run rules

- **5 runs minimum per task** (UOR on fewer is noise).
- First output only — retries are the separate "with-repair" condition.
- Record every run in the comparison table; failures also go to `failure_mode_log.md`.

## Promotion / demotion

- **Promote** a model/tier to unsupervised on a task class: pass bars met on the latest full run,
  zero hard failures, and a second confirming run ≥1 week later (guards against lucky batches).
- **Demote** immediately on: any fabrication in live use; two live constraint-drop failures in a
  week; or a failed quarterly regression re-run.
- All promotions/demotions logged in `CHANGELOG.md` with the run dates.
