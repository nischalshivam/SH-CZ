# CS-03 — TTS / AI-NARRATION RULES, CZECH (Knowledge File)

The Czech script is read by an **AI voice** — and Czech has a specific
hazard: the **ř** phoneme (Dvořák) is one of the hardest sounds in the
world for TTS, and a bad ř is instantly audible to any Czech listener.
Clean, readable script writing matters. Every part obeys these rules — the
Czech fork of the master system's file 14. They **override typographic
habit wherever they conflict**.

---

## 1. PUNCTUATION = PACING
- **Čárka (comma)** = short breath; Czech commas are grammatical (before
  subordinate clauses, *který/že/když*) — keep them correct, they give
  natural micro-pauses.
- **Tečka (full stop)** = full stop. Prefer **short sentences**.
- **Pomlčka (—)** = the dialogue dash and the mid-sentence break.
- **Tři tečky (…)** = trailing hesitation. Sparing.
- **Paragraph break** = longer beat. Break often — audio needs air.
- **Semicolons: BANNED.** Use a full stop.

## 2. NUMBERS, DATES, TIMES, MONEY — always spelled out in Czech words
| Written form | ✓ In narration |
|---|---|
| 1884 | **osmnáct set osmdesát čtyři** (or *tisíc osm set…*) |
| 9:30 | **půl desáté** ⚠️ (half TO ten — like German/Polish) |
| 9:15 | **čtvrt na deset** ⚠️ (a quarter toward ten) |
| 9:45 | **tři čtvrtě na deset** ⚠️ (three-quarters toward ten) |
| March 23rd | **dvacátého třetího března** |
| £3 10s | **tři libry deset šilinků** |
| a half-crown | **půl koruny** |
| 5 guineas | **pět guineí** |
| 7% | **sedm procent** |
| 221B Baker Street | **Baker Street dvě stě dvacet jedna B** |

⚠️ **The clock trap (like German/Polish):** Czech counts toward the coming
hour. *čtvrt na deset* = 9:15, *půl desáté* = 9:30, *tři čtvrtě na deset* =
9:45. English "half past nine" = **půl desáté**, NOT "půl deváté." Verify
every clock time. Number-noun case: *tři libry* but *pět liber* (5+ takes
genitive plural).
- Imperial units keep the Victorian illusion: **míle, stopa, palec, yard**
  — never kilometr/metr.

## 3. ABBREVIATIONS — none in spoken text
Write in full: **pan, paní, slečna, doktor, svatý** (never p., dr., atd.).
"Cox & Co." → rephrase (**banka Cox u Charing Cross**). The symbols
**& % §** never appear in narration.

## 4. ROMAN NUMERALS — never
Rephrase: not „Edward VII.", but **„král Edward"** (or spell the ordinal).
Chapter headings spelled out (§8).

## 5. THE ř SOUND, LONG VOWELS & DIACRITICS — keep exact, ease the load
- **ř** is the signature Czech phoneme and the hardest for TTS. You cannot
  avoid it (it is in common words: *dveře, přišel, řekl, tři*), but **do
  not pile several ř-words into one sentence** — spread them, so the voice
  isn't strained. In the voice test (README) listen specifically to ř.
- **Long-vowel marks (á é í ó ú ů ý) change meaning:** *byt* (flat) vs
  *být* (to be); *dráha* vs *drahá*; *pás* vs *pas*. Never drop a
  čárka/kroužek — it can hand the TTS the wrong word.
- **ě, ů, and the digraphs (ch)** are standard — keep correct spelling.
- Avoid stacking harsh consonant clusters and unintended rhymes.
  Read-aloud test: if a human tangles, choose a smoother synonym.

## 6. QUOTE & DIALOGUE TYPOGRAPHY
- Spoken lines in Czech **„low-open / high-close"** quotes, OR an em-dash
  for the dialogue dash: *„To je nemožné," řekl Holmes.* NO English "...".
- New paragraph per speaker; action beats on their own paragraph.
- Re-anchor the speaker by name every few lines — the ear cannot glance
  back up the page.
- Tags simple; for emphasis **rephrase** — TTS ignores italics.

## 7. FOREIGN NAMES & DECLENSION
- English names are pronounced with a Czech accent by the voice — **that is
  correct**; never respell phonetically.
- Names decline (CS-01 §5: *Holmese, Holmesovi, Holmesem, Watsone*). Write
  the correct case form so the TTS reads a natural whole word; never leave a
  raw nominative where an oblique case is grammatically required. Female
  surnames take **-ová** (Penningtonová) and decline.

## 8. CHAPTER HEADINGS — voiced, minimal, spelled out
Classic Czech style: **„První kapitola", „Druhá kapitola", „Třetí
kapitola" …** — optionally with a period title (*Třetí kapitola: Mosazný
zvonek*). Own line, blank line after. The English "Cold Open" becomes
**„Prolog"**.

## 9. AUDIO ARCHITECTURE CHECK
- Prefer shorter sentences; long case-laden clauses tire the ear.
- One idea per sentence in tense moments.
- Spread ř-words and avoid consonant pile-ups (§5).

---

## QUICK CHECK (run silently before delivering every part)
- [ ] No raw numerals, years, symbols, or abbreviations in spoken lines
- [ ] **Clock trap verified** (půl/čtvrt na → correct hour); number cases ok
- [ ] No semicolons; no sentence too long for one breath
- [ ] Headings „První kapitola …" spelled out; „Prolog" for the cold open
- [ ] „…" or em-dash dialogue; NO English "..."
- [ ] Long-vowel marks (á é í ó ú ů ý) exact; ř-words spread, not stacked
- [ ] Foreign-name case forms written correctly (Holmese, Watsonovi,
      Penningtonová …)
- [ ] No phonetic respelling of English names
- [ ] Reads aloud smoothly, with the dignity of a classic translation
