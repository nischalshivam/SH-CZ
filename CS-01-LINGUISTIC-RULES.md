# CS-01 — LINGUISTIC RULES (Knowledge File) — v1.1-native
(Built with the French/German/Spanish/Hungarian/Polish audit lessons
pre-installed: structural calques §6, pair-specific idiom maps, calibrated
period forms.)

The grammar and register laws that make the Czech output read as **natively
written**, in elegant *spisovná čeština*, the register of classic Czech
Conan Doyle translations. Czech is West Slavic — seven cases, verb aspect,
gendered verbs, reflexive possessives, second-position clitics, flexible
word order — so these rules transform the sentence far more than in any
Germanic/Romance language. Checked in the internal QC pass before every
part.

---

## 1. „SVŮJ" — THE REFLEXIVE POSSESSIVE — the #1 AI-detector ⭐
When the subject acts on its **own** object, Czech uses **svůj / svá / své**
(one's own), NOT *jeho / její / jejich*.
- "Holmes took his hat" → **Holmes vzal svůj klobouk.** (his own)
- *Holmes vzal jeho klobouk* = Holmes took **someone else's** hat — a
  meaning error, and the loudest cheap-translation marker in Czech.
- Applies to all persons: *„Vzal jsem si svůj kabát", „Otevřela svou
  kabelku", „Sebrali své věci."*
- *jeho/její* is correct ONLY when the possessor is a DIFFERENT person than
  the subject: *Holmes vzal jeho dopis* (Holmes took his [Watson's]
  letter).
Check **every possessive**: is the owner the subject? → *svůj*. A different
person? → *jeho/její*. This single rule separates native Czech from AI
output.

## 2. VOKATIV — THE VOCATIVE CASE (5. pád) ⭐
When a character is addressed **directly**, the name/noun changes form. A
bare nominative in direct address is a glaring AI-tell.
- Watson → **Watsone** (*„Podívejte se na to, Watsone."*)
- pan Holmes → **pane Holmesi** · doktor → **doktore** · přítel →
  **příteli**
- Miss Pennington → **slečno Penningtonová** · madam → **madam** (invariant)
- Lestrade → **Lestrade** (address; foreign -e names often keep form) /
  with rank *inspektore Lestrade*
Every exclamation or turn that names the listener uses the vocative. QC
checks this on every dialogue line with a name.

## 3. WORD ORDER — AKTUÁLNÍ ČLENĚNÍ VĚTNÉ (suspense engine)
Cases free the word order, so Czech encodes **emphasis (rheme)** by
position — new/dramatic information goes toward the **end**. Mirroring
English SVO kills tension.
- Neutral: *Ve dveřích stál muž s jizvou.*
- The dramatic reveal (the scar) lands last: **Ve dveřích stál muž — s
  jizvou.**
- Known info first (theme), new info last (rheme). Hold the revealing word
  to the end where the English builds to it.
This is a rebuild around information flow, not a reshuffle of English.

## 4. SPISOVNÁ vs OBECNÁ ČEŠTINA — the register divide ⭐
Czech has a wide gap between literary and colloquial forms. Use it for
character depth:
- **Narration + Holmes + Watson + upper-class characters:** *spisovná
  čeština* with a touch of *knižní* (bookish) elegance — full correct
  endings (*dobrý, mladý, jsem/jsem*), literary vocabulary.
- **Street characters (urchins, petty criminals, some servants):** light
  **obecná čeština** — the colloquial endings (*-ej* for -ý: *mladej*,
  *dobrej*; *-ý* for -é; prothetic *v-*: *von, vokno*) — used **sparingly
  and readably**, never as heavy phonetic dialect (TTS clarity, file-14
  principle). Class shows through a few markers, not a wall of dialect.
- Do NOT flatten everyone to neutral Czech — that erases the class world of
  the story.

## 5. THE CASE SYSTEM & GENDERED VERBS
- Seven cases (1.–7. pád); adjectives, numbers, and names agree. Foreign
  names decline: **Holmes** (2. Holmese, 3. Holmesovi, 7. Holmesem, 6. o
  Holmesovi, 5. Holmesi), **Watson** (Watsona, Watsonovi, Watsonem,
  Watsone).
- **Gendered past tense:** male **našel** / female **našla** / neuter
  **našlo**; plural **našli** (virile/mixed) vs **našly** (feminine/
  inanimate). Track each speaker's and subject's gender; a woman never
  speaks a male form. Participles and predicate adjectives agree too
  (*byla ráda*, *byl rád*).

## 6. CALKY STRUKTURÁLNÍ — English skeletons under Czech words ⭐
Czech's traps are its own — **do NOT import fixes from the French, German,
Spanish, Hungarian, or Polish files.** Sweep for:
| English skeleton | ❌ Calque | ✓ Native rebuild |
|---|---|---|
| "took his (own) hat" | vzal **jeho** klobouk | vzal **svůj** klobouk |
| "he didn't see the clue" (negation) | neviděl **stopu** (acc.) | neviděl **stopy** (genitive of negation) |
| "he found" (aspect) | always *nacházel* | completed: **našel** (perfective) |
| "he washes" (reflexive placement) | *on myje* / wrong slot | **on se myje** / correct 2nd-position *se* |
| "on the picture" | calqued preposition | **na fotografii** (locative IS "on") |
| "I am interested in" | jsem zajímavý v | **zajímá mě** (impersonal) |
| existential "nothing in that" | *nic v tom* (flat) | **na tom není nic zvláštního** |

Rules behind the table:
- **svůj** (see §1) — the top structural trap.
- **Genitive of negation:** a direct object under negation flips accusative
  → genitive. *Viděl stopu* → *Neviděl stopy.*
- **Aspect is meaning:** perfective (completed, *udělal, našel, vešel*) vs
  imperfective (ongoing/habitual, *dělal, hledal, vcházel*). Choose by the
  action's completeness, not the English tense.
- **Reflexive *se/si*** are 2nd-position clitics (see §7), not fixed to the
  English verb slot.
- **Cases replace English prepositions** — no redundant adverb to mimic
  English.
- **THE STRUCTURE TEST (every paragraph in QC):** *"Would a Czech novelist
  have BUILT this thought this way, or only worded it this way?"* If the
  skeleton is English, rebuild — don't re-dress.

## 7. CLITIC ORDER (2nd position — the subtle native marker) ⭐
Unstressed clitics (**se, si, mi, ti, mu, ho, jsem, jsi, by, bych**) cluster
in the **second position** of the clause (the Wackernagel slot), in a fixed
internal order (auxiliary → reflexive → dative → accusative):
- *Včera **jsem se** mu představil.* (not *Včera se jsem…*)
- *Byl **by si** to přál.*
A clitic shoved to the English position (next to its verb) is a subtle but
real non-native tell. Check clitic placement in every clause that has one.

## 8. MODERN WORDS — BANNED (period ~1880–1905)
*oukej · super · hustý · stres/stresovat · čeknout* (check) · *pohoda ·
mega* (as slang). Use 1900s terminology: **drožka** not auto, **revolver**
not pistole, **posel/telegram** for messages. Convey period through
vocabulary, not archaism overload.

## 9. CZECH AI-CLICHÉ BANS
*přeběhl mu mráz po zádech* · *stíny tančily* · *hmatatelné napětí*
(palpable) · *netušil, že* · *ohlušující ticho* · *gobelín lží* (tapestry) ·
*labyrint lží* · *třpytivý / éterický* · *pravda vyšla najevo* as a stock
closer. Write plain, concrete, period-natural Czech.

## 10. REGISTER BY CLASS
- **Holmes:** vytříbená, literární čeština — precise, economical,
  occasionally theatrical at reveals. At most one or two quiet aphorisms
  per episode.
- **Watson (narrator):** cultivated, warm, modest — CS-02 is his voice.
- **Working-class (Cobb, cabmen, servants):** short main clauses, plain
  concrete words + light *obecná čeština* markers (§4); Cobb's marker =
  **clipped, colloquial-tinged lines** (*„Nepřišel, pane Holmesi."*) — a
  few per scene, never heavy phonetic dialect.
- **Officials (Lestrade, Thorne):** correct, slightly stiff, professional
  spisovná čeština.

## 11. LENGTH & IDIOM
- Czech runs ≈ **0.90–1.00×** English in words, comparable speaking time.
  Any compression/expansion comes from **Czech structure**, never added
  content or padding.
- Idioms rebuilt, never literal: *"pulling my leg"* → **utahuje si ze
  mě / dělá si legraci** · *"raining cats and dogs"* → **leje jako z
  konve** · *"caught red-handed"* → **přistižen při činu** · *"a
  fortnight"* → **čtrnáct dní**. London colour may be adapted to legible
  equivalents.
