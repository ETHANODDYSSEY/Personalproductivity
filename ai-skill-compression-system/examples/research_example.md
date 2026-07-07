# Worked Example — Research Report

> **Illustrative only.** Output sketches describe compliant outputs; they are not real model
> runs. No real sources are cited here — source handling is the point being demonstrated.

## The task

"Should I self-host my note-taking stack or stay on a hosted service? Personal use, UK, budget
≤£10/month. One evening. I want a short written comparison I can re-read later."

## Chain run (`skill_chains/research_report_chain.md`)

### Step 2 — Research plan (T1)
Using the research template step A. **Output sketch:** 5 questions — total cost of ownership
both ways; data-loss risk profiles; maintenance hours/month realistic estimate; export/lock-in
paths; sync quality on mobile. Each with source types (official pricing pages, self-hosting
community threads, documentation) and stop criteria ("stop at 3 independent estimates of
maintenance time"). Out of scope: multi-user features.

The stop criteria are the evening's budget protection — they cap reading before it starts.

### Steps 3–5 — Gather, digest, evaluate (human + T3/T2)
Human gathers ~7 real sources into text. S02 digests each (T3, repeatable — the volume step).
S04 table kills two: an outdated pricing post (recency) and a vendor comparison page (bias:
"vendor's own comparison — skip"). Five digests proceed.

### Step 6 — Synthesis (T2 here; T1 if it were high-stakes)
**Output sketch:** ~8 tagged findings, e.g. "[FACT-src2] hosted plan £8/month at current
pricing"; "[INFERENCE from src3,src5] realistic maintenance ≈1–3 h/month for a beginner";
"[ASSUMPTION] my data volume stays under the hosted free-tier cap". CONTRADICTIONS: "src3 claims
near-zero maintenance; src5's incident threads suggest otherwise — src3 is an enthusiast blog."
GAPS: "no source covers UK-specific backup-restore costs."

The contradiction and the epistemic tags are what make this a report rather than a vibe.

### Steps 8–11 — Draft, polish, summary, gate (T3/T2)
S06-style short report from findings only. S26 summary on top (the re-readable artefact).
S22 gate: every [FACT] spot-checked to its digest; **a citation to anything not in the source
set = hard fail** — no repair, escalate.

## PKM follow-on (chain 2, same file)

The five digests become atomic notes (S27, move-only), tagged in one T4 batch call against a
controlled vocabulary. Cost: a few hundred T4 tokens for a permanently searchable record.

## The honest limit this example shows

The models never "found" sources — a human gathered them; the system evaluated, compressed, and
synthesised. Asking any tier, cheap or frontier, to cite sources from memory is how fake
references happen, and it is banned system-wide (core design rule 12).
