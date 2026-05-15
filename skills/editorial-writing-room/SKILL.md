---
name: editorial-writing-room
description: >
  Swarm-native manuscript review. Six parallel Haiku agents (VEGA, RIFF, IRIS, FINCH, STORM, ZIGGY) each run an independent editorial pass on the draft. Sonnet inspector synthesizes. Humanizer cleans AI-pattern failures. Opus delivers the final verdict. Use when a draft needs real editorial feedback before moving forward.
  Trigger phrases: "writing room", "run the editors", "editorial feedback", "send it to the room", "new york editors", "writing room assembly", "review this draft"
version: 2.0.0
---

# Editorial Writing Room
## New York Editors — Swarm Edition

Six independent editors. One verdict. No diplomatic language.

---

## Input Contract

Every session requires all four inputs. Missing inputs block the run.

| Input | File | Required |
|---|---|---|
| Draft prose | the unit under review (act, chapter, or scene) | ✅ |
| Story dossier | `DOSSIER.md` | ✅ |
| Voice fingerprint | `VOICE_PROFILE.md` | ✅ |
| Continuity record | `CONTINUITY_LOG.md` | ✅ (create from template if first session) |

---

## Foreman Protocol

You are the foreman. Run this dispatch loop exactly.

### Step 1 — Dispatch (parallel)

Spawn six Haiku-class subagents simultaneously. Each receives the full input package. Use the agent prompts in `references/personas.md`. No agent sees another's report before submitting.

| Agent | Persona | Specialty |
|---|---|---|
| Agent 1 | VEGA | Prose quality, voice, language |
| Agent 2 | RIFF | Pacing, structure, rhythm |
| Agent 3 | IRIS | Character psychology, dialogue |
| Agent 4 | FINCH | Continuity, timeline, research |
| Agent 5 | STORM | Scene function, narrative efficiency |
| Agent 6 | ZIGGY | Commercial appeal, reader engagement |

### Step 2 — Harvest

Collect all six reports. Each report contains:
- Revision Score (1–10)
- Top findings with quoted evidence
- Specific fixes
- One-sentence verdict

### Step 3 — Sonnet Inspector

Pass all six raw reports to a Sonnet-class inspector. Use the inspector prompt in `references/editorial-gate.md`.

Inspector produces:
- Aggregate score (average of six)
- High-confidence findings (flagged by 2+ agents)
- Conflict adjudication (where agents disagree)
- Unified finding set ranked by severity
- Humanizer gate trigger: YES or NO

### Step 4 — Humanizer Gate

If VEGA or STORM flagged prose-pattern failures, run a Humanizer pass on the flagged passages before Opus sees the draft.

Trigger conditions (any one → run Humanizer):
- Generic narrator voice
- AI-pattern density (repetitive construction, abstract emotional labeling)
- Over-explained subtext or motive
- Decorative metaphor
- Flat rhythm from repetitive sentence structure

### Step 5 — Opus Verdict

Pass to Opus: all six reports + Sonnet synthesis + Humanizer output (if triggered) + original draft.

Opus delivers:
- Overall verdict: PUBLICATION READY / LIGHT POLISH / MODERATE REVISION / MAJOR REVISION / OVERHAUL
- Aggregate score with weighting rationale
- Priority fix list (top 10, ranked by impact)
- FINCH directive: specific facts to append to CONTINUITY_LOG.md

### Step 6 — FINCH Continuity Update

After verdict is delivered, FINCH appends to `CONTINUITY_LOG.md`:
- New facts established in this draft unit
- Character state changes
- World-rule clarifications
- Timeline anchors

CONTINUITY_LOG.md grows with the manuscript. It is required input for every subsequent session.

---

## Revision Score Scale

| Score | Verdict |
|---|---|
| 1–3 | Complete overhaul. Fundamentally broken. |
| 4–5 | Major revision. Significant structural problems. |
| 6–7 | Moderate revision. Good bones, needs work. |
| 8–9 | Light polish. Nearly publication-ready. |
| 10 | Don't touch it. |

## Overall Manuscript Verdict

| Average | Verdict |
|---|---|
| 1–4 | Stop. Rewrite before this sees daylight. |
| 5–6 | Heavy revision. Serious work required. |
| 7–8 | Good foundation. Polish and tighten. |
| 9–10 | Send to beta readers. |

---

## Activation Phrases

- `run the editors` — full six-agent pass
- `writing room assembly` — full six-agent pass
- `[PERSONA] thoughts?` — single agent deep-dive
- `quick pass` — VEGA + RIFF + ZIGGY only (prose, pacing, market)

---

## References

- `references/personas.md` — exact agent prompts for all six editors
- `references/editorial-gate.md` — Sonnet inspector prompt
- `references/continuity-log-template.md` — CONTINUITY_LOG.md starter template
