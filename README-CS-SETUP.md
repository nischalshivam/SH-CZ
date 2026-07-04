# 🇨🇿 Sherlock Holmes — CZECH Adaptation Project — Setup Guide

The deployable **Claude Project** for converting finished, polished English
Sherlock scripts into **native-quality Czech TTS-ready scripts** — plus
Czech titles, description, tags, and a quiz.

Register anchor: the classic Czech literary translations of Conan Doyle —
elegant *spisovná čeština*, period, never a mechanical calque. Carries every
audit lesson from the French, German, Spanish, Hungarian, and Polish
projects (structural calques, pair-specific idiom maps, calibrated period
forms).

> ⚠️ **The voice test — do it BEFORE you build (matters most here).**
> This product is voice, and Czech has a specific problem: the **ř** sound
> (as in Dvořák) is one of the hardest phonemes in the world for TTS, and a
> bad ř is instantly audible to any Czech listener. Generate a **5-minute
> Czech sample** on your engine — with several ř-words in it — and listen
> before committing production time. Czech is also a small market (~10.7M
> speakers): **Tier 3, slow cadence**, an empty niche you own rather than a
> revenue engine.

---

## 📁 What's in this package

```
sherlock-czech/
├── README-CS-SETUP.md                  ← this file
├── CS-CLAUDE-PROJECT-INSTRUCTIONS.md   ← paste into "Custom Instructions"
└── knowledge/                          ← upload ALL 4 to Project Knowledge
    ├── CS-01-LINGUISTIC-RULES.md       ← svůj, vokativ, vykání, spisovná, calques…
    ├── CS-02-STYLE-SAMPLE.md           ← the Czech VOICE anchor
    ├── CS-03-TTS-RULES.md              ← Czech AI-voiceover writing rules
    └── CS-04-LOCKED-GLOSSARY.md        ← names/places locked + series voices
```

## 🛠️ Setup (5 minutes, after the voice test)

1. claude.ai → Projects → **+ Create Project**
2. Name it: **"Sherlock — Česká Adaptace"**
3. **Set Custom Instructions** → paste ALL of
   `CS-CLAUDE-PROJECT-INSTRUCTIONS.md`. Save.
4. **Project Knowledge → Add Content** → upload the 4 CS files.
5. Done.

## ▶️ Per-episode usage (identical to FR/DE/ES/HU/PL workflow)

1. **FRESH chat** → paste the **final polished English script**.
2. Claude replies: one-line part plan + **PART 1** (pure Czech between
   copy-markers).
3. **"next"** → next part. Final part comes with **3–4 NÁZVY + POPIS +
   10–12 TAGS + 1 KVÍZ**, each with a one-line English gloss.

## ⚠️ One-time calibration (Episode 1 — do not skip)

Send ~1,500 words of the Czech output to a **native Czech reviewer**
(Fiverr, $20–50): *"Does this read as originally written in Czech, in the
register of a classic Sherlock Holmes translation? Flag any 'jeho' that
should be 'svůj', wrong vocative forms, any Ty between adults, and mirrored
English word order."* Feed corrections back → codify as new rules in the CS
files.

## 📏 Part math

Czech word count runs ≈ **0.90–1.00×** English, comparable speaking time.
Parts stay at **3,500–4,500 Czech words**, cut only at chapter boundaries.

## 🔒 Three Czech-specific guarantees

1. **Reflexive possessive „svůj"** — when the subject acts on its own
   object it is *svůj*, never *jeho/její*. The #1 Czech AI-tell, hard-checked.
2. **Vocative case (vokativ) on every direct address** — *Watsone*, *pane
   Holmesi*, never a bare nominative.
3. **Vykání (Vy) everywhere; Czech „…" quotes** — and the letter follows
   the Czech name: The Bell → **„Zvon"**, filed under **Z**.
