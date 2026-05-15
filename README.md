# New York Editors

Swarm-native editorial suite for fiction manuscripts. Six independent editorial agents run parallel passes on your draft. A Sonnet inspector synthesizes. Opus delivers the verdict.

Built on the [swarm-dispatch](https://github.com/FuFicFac/swarm-dispatch) pattern.

---

## The Editors

| Editor | Role | Hunts For |
|---|---|---|
| **VEGA** | Prose Surgeon | Purple prose, AI-speak, filter words, flat rhythm |
| **RIFF** | Rhythm Detective | Structural sag, pacing failures, momentum loss |
| **IRIS** | Character Interrogator | Cardboard behavior, fake dialogue, motivation gaps |
| **FINCH** | Continuity Officer | Timeline contradictions, consistency errors, research gaps |
| **STORM** | Scene Surgeon | Scenes without function, redundant beats, plot fat |
| **ZIGGY** | Market Pulse | Broken genre promises, low-hook openings, reader dropout |

---

## How It Works

```
Draft + DOSSIER.md + VOICE_PROFILE.md + CONTINUITY_LOG.md
                          ↓
     ┌──────┬──────┬──────┬──────┬──────┐
   VEGA   RIFF   IRIS  FINCH  STORM  ZIGGY
  (Haiku)(Haiku)(Haiku)(Haiku)(Haiku)(Haiku)
     └──────┴──────┴──────┴──────┴──────┘
                          ↓
               Sonnet Inspector
          (synthesizes, adjudicates)
                          ↓
            Humanizer Gate (if triggered)
                          ↓
                  Opus Verdict
```

Six agents run in parallel. None sees the others' reports before submitting. Sonnet synthesizes. Opus delivers one verdict. FINCH updates the continuity log after every session.

---

## Required Inputs

Every session needs all four:

- **Draft prose** — the unit under review (act, chapter, or scene)
- **DOSSIER.md** — your story bible
- **VOICE_PROFILE.md** — your voice fingerprint
- **CONTINUITY_LOG.md** — running continuity record (template in `skills/editorial-writing-room/references/`)

---

## Skills

- [`editorial-writing-room`](skills/editorial-writing-room/) — full six-agent parallel editorial pass

More skills coming: Book Brain Builder, Dossier Evaluation Squad, Auto Book Builder, 30 to Glory — all rebuilt swarm-native.

---

## Related

- [swarm-dispatch](https://github.com/FuFicFac/swarm-dispatch) — the orchestration pattern this is built on

Built by [FuFicFac](https://github.com/FuFicFac).
