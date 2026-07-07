# Chain — Presentation Deck

**Use case:** Turn content (report, analysis, findings) into a presentation deck.
**Final output format:** Slide plan table + per-slide content (title, ≤5×≤12-word bullets,
≤40-word speaker note).

## Step sequence

| # | Step | Skill | Tier | Token-saving method |
|---|---|---|---|---|
| 1 | Structure the ask (audience, duration, goal) | S01 | T3 | Schema output |
| 2 | Digest source content | S02 (or S26 for long reports) | T2 | ≤30%; figures verbatim |
| 3 | **Deck plan** | S13 | T2 (**T1** for high-stakes audiences) | Plan only — no slide bodies yet |
| 4 | **Human approves plan** | — | — | 1 minute of reading prevents a full redraft |
| 5 | Draft slide content in batches | S14 | T3–T4 (repeatable) | ~5 slides/batch; only relevant plan rows + digest sections per batch |
| 6 | Polish titles for parallelism | S15 | T4 | Titles only, not bodies |
| 7 | Quality gate | S22 | T2 | Caps compliance + figure check + one-message audit |

## Fable 5 (T1) steps and why

Step 3 only, and only when stakes are high (investor pitch, assessed presentation — trigger 2):
the narrative arc is the deck's success factor. For routine decks, T2 planning is fine.

## Delegated cheap steps

Step 5 is the volume step and runs at T4 comfortably **because the plan constrains it**: single
message per slide is already decided, caps are hard, content is digest-only. Step 6 is a
one-line-in, one-line-out T4 task.

## Quality control checkpoints

- Step 4 (human): is there one message per slide? Does the arc land on a clear ask?
- Step 7 (S22): every number on a slide matches the digest; every bullet within caps; each
  slide's bullets support its planned message and nothing else.

## Token notes

- The plan/draft split means the expensive narrative thinking happens once over a small digest,
  and the bulky output generation happens cheap.
- Hard caps (≤5 bullets × ≤12 words + ≤40-word note) cut output tokens ~60% versus
  unconstrained slide prose — and make better slides.
