# Contributing — How to design a study session

This document defines the **structure every `revision-content-to-create.md` session must follow**. Use it when adding a new session, editing an existing one, or extending the repo to a new subject.

The design is based on cognitive-science evidence (Dunlosky 2013, Roediger & Karpicke) about what actually works for retention:
- **Retrieval practice beats re-reading.** So drill-content goes on flashcards that get tested repeatedly.
- **Volume matters less than focus.** A focused 8-card deck tested daily beats a 20-card deck tested once.
- **Write-once tasks are different from drill items.** Drawing a diagram is a one-off — it doesn't need to be on a flashcard.

---

## 📚 Spec file requirements (mandatory)

Each subject's `spec.md` must include:

- The official exam-board/specification name and code.
- A direct link to the official exam-board specification page (and any core source links used).
- Topic structure.
- For each topic being actively built into revision sessions: explicit **"students should be able to..."** bullets that are specific enough to generate cards/tasks without guessing.

**🚨 Source-of-truth rule (non-negotiable):**

- All "Students should be able to..." outcomes **must be fetched from the official exam-board specification** (AQA / Pearson Edexcel / OCR / etc. — depending on the subject).
- **Never** reconstruct these outcomes from general training knowledge, BBC Bitesize, PMT, or any other secondary source — these are useful for cross-checking, but the **primary source is always the exam board's published spec**.
- Where possible, lift AQA/Edexcel/OCR's own "Students should be able to..." statements **verbatim**. If paraphrased for brevity, the meaning must not drift.
- Each spec section that lists outcomes must cite the exact exam-board source URL (or PDF page) it was taken from.
- When in doubt, **re-fetch** the spec page rather than fill from memory.

Avoid spec files that are only heading lists; they are not sufficient for reliable revision-content generation.

---

## 📐 Session structure (mandatory)

Every session follows this exact 3-tier shape:

```markdown
## Session {SUBJECT-CODE}-S{N} · {Title}

**Spec:** {topic codes from spec.md}
**Target:** {N} core cards + {N} tasks + {N} stretch (optional)

### 🎯 Core cards (must-know — aim for 6–10, never more than 12)

A numbered list of questions. Each becomes a flashcard.

Mix:
- **Define cards** — precise mark-scheme wording for the most important technical terms (3–5)
- **Apply cards** — short questions requiring understanding (2–4)
- **Practical / calc cards** — variables, formulas, method highlights (1–3, if applicable)

### 📝 Tasks (do once, in the notebook — NOT flashcards)

A numbered list of things to write up, draw or practise once. Examples:
- Draw and label a diagram
- Write up the full required-practical method
- Do one specific worked calculation
- Annotate a passage / poem
- Plan a paragraph

### ⭐ Stretch (optional cards, only after Core is solid)

1–4 push-your-understanding cards. Any `(HT only)` content goes here.

### Session check

After making the cards, write 2–3 specific things from memory.

Mark in `spec.md`:   🟢 confident   🟡 shaky   🔴 don't get it
```

---

## 🧮 Volume targets (don't exceed)

| Item | Per session | Per subject (6 sessions) | Per pack (10 subjects) |
|---|---|---|---|
| Core cards | **6–10** | ~50 | **~500 cards total** |
| Tasks | 2–4 | ~18 | ~180 |
| Stretch cards | 1–4 | ~15 | ~150 |

A 16-year-old can sustainably test ~20–25 cards/day across all subjects (≈ 10 min). The numbers above keep us under that ceiling.

**If a session would have >12 core cards, move the lowest-priority ones to Stretch.** Do not bloat.

---

## ✍️ How to phrase a card

- ❌ "Osmosis" — that's a topic, not a question
- ❌ "Tell me everything about osmosis" — too big
- ✅ "Define osmosis using AQA wording" — define card
- ✅ "Why does water move INTO a plant cell in a dilute solution?" — apply card
- ✅ "RP2: name the IV, DV and 3 controls" — compact practical card

**Front of card = one specific question. Back = a focused answer under 3 lines.** If the back is longer, split into two cards.

For define cards: explicitly say **"use AQA wording"** — the mark scheme often demands verbatim wording, and the student should copy from the spec / textbook carefully rather than paraphrase.

---

## 🎓 Subject-specific shape

The 3-tier structure is fixed, but **what goes in each tier varies by subject**.

| Subject | Typical Core card mix | Typical Tasks |
|---|---|---|
| **Sciences** (Bio/Chem/Phys) | Definitions + apply + RP variables + formulas | Diagrams, RP method writeup, worked calc |
| **Maths (Higher)** | Formula recall + worked-method-per-technique | 3–5 practice problems with mark scheme |
| **English Literature** | Quote→analysis pairs, character/theme prompts | Annotation of a poem, PETAL paragraph, exemplar read |
| **English Language** | Technique definitions, structural conventions | Practice paragraph, Section B/C plan |
| **History** | Date+event, cause/consequence, source-eval terms | Practice essay paragraph, source-use frame |
| **Geography** | Case study facts, process steps, key terms | Sketch map, case study mind map, SEEP table |
| **D&T (RM)** | Material properties, process names, designer facts | Sketch a mechanism, annotated diagram, LCA mini-plan |
| **Languages** (Spanish) | Vocab (EN → target) + tense conjugations + connectives | Translation paragraph, listening transcript dictation |

When designing a session for a new subject, ask: **what's the testable drill content** (→ Core cards), **what's the one-off write-up** (→ Tasks), and **what's the harder stuff** (→ Stretch)?

---

## 🧭 Naming convention

- Sessions are named `{SUBJECT-CODE}-S{N}` where N matches the session number in `revision-topics.md`.
- Subject codes: `B` Biology, `C` Chemistry, `P` Physics, `M` Maths, `EngLang` English Language, `EngLit` English Literature, `Geo` Geography, `Hist` History, `DT` D&T, `Esp` Spanish.
- Example: `B-S2`, `C-S7`, `M-S11`, `Esp-S4`.

---

## 🟢🟡🔴 Confidence marking

Every session ends with `🟢 / 🟡 / 🔴`. The student marks this in `spec.md` next to the topic — this becomes their **weak-topic tracker** for the next revision pass.

---

## Worked example

See `subjects/biology/revision-content-to-create.md` — Sessions B-S1 and B-S2 are the canonical reference. Use them as a template when building any new session.
