# 📚 Revision Helper

A self-directed revision workspace for **4th Form Mocks** (UK Year 10 GCSE / IGCSE).

The whole thing is built around one belief:

> **Writing it down is what makes it stick.**
> If a fact is already written out for you, your brain skips past it. If you have to go and find the answer in your class notes, a textbook, or a YouTube video — and then write it on a flashcard in your own words — that's when you actually learn it.

So nothing in this repo gives you the answers. It tells you **what to find out**.

---

## How this repo is organised

```
revision-helper/
├── README.md                    ← you are here
├── revision-topics.md           ← the 30-minute session planner (use this for scheduling)
├── revisionguide.pdf            ← the school's revision guide
├── prompts/
│   ├── how-to-revise-from-cards.md   ← the daily 10-min flashcard routine
│   └── how-to-ask-ai.md              ← copy-paste prompts for using AI as a study buddy
└── subjects/
    ├── biology/
    │   ├── spec.md              ← exam-board spec + source links + what must be known
    │   └── revision-content-to-create.md   ← per-session prompts to turn into flashcards
    ├── chemistry/
    ├── physics/
    ├── maths/
    ├── english-language/
    ├── english-literature/
    ├── geography/
    ├── history/
    ├── design-technology/
    └── spanish/
```

For each subject you get **two files**:

| File | What it is | What you do with it |
|---|---|---|
| `spec.md` | Exam-board specification structure, source links, and explicit “students should be able to…” requirements. | Use it as your coverage map and source-of-truth for what must be learned and tested. Mark topics 🟢 / 🟡 / 🔴. |
| `revision-content-to-create.md` | For every session: a list of **prompts/questions** that should be turned into flashcards and notes. **No answers.** | Write each question on the front of a card, find the answer in your class notes / Bitesize / video, write it in your own words on the back. |

---

## The two-stage revision loop

The whole approach has **two stages**. You need both — making cards is not enough on its own.

### 🧱 Stage 1 — Make the cards (one 30-min session per topic)

1. **Pick a session** from `revision-topics.md` (the planner).
2. Open the matching `subjects/{subject}/revision-content-to-create.md`.
3. For each numbered question:
   - Write the question on the **front** of a flashcard.
   - Find the answer in your **class notes / Bitesize / video** — never an AI, never a friend's notes.
   - Write the answer on the **back**, **in your own words**, no longer than 2–3 lines.
4. Draw any diagrams listed on a separate sheet.
5. Mark the topic in `spec.md` with 🟢 / 🟡 / 🔴.

### 🧠 Stage 2 — Test yourself daily (10 min per topic)

**Every day** until the exam, spend ~10 min per topic shuffling the deck and testing yourself:
- Cover the back. Read the question. Try to answer from memory.
- Flip. Right → 🟢 pile. Unsure → 🟡 pile. Wrong → 🔴 pile.
- Cards in 🔴 come back tomorrow. Cards in 🟢 sink to the bottom.

**Full instructions:** [`prompts/how-to-revise-from-cards.md`](prompts/how-to-revise-from-cards.md).

> The single biggest mistake students make is **only doing Stage 1**. Making the cards feels like work and looks like work, but the actual learning happens in Stage 2 — when you sit there, struggle to recall the answer, and that struggle wires the memory into your brain.

---

## Using AI as a study buddy

AI can be a great revision tool — but **only if you use it properly**.

❌ **Bad:** "Write me a flashcard on osmosis."
✅ **Good:** "I've written this definition of osmosis: [paste your own]. Quiz me on it with three short questions, then tell me what I'm missing — but don't just give me the answer."

See [`prompts/how-to-ask-ai.md`](prompts/how-to-ask-ai.md) for copy-paste prompts that turn AI into a tutor instead of a cheat sheet.

---

## Subjects & exam boards

| Subject | Exam board | Spec |
|---|---|---|
| English Language | Pearson Edexcel IGCSE | 4EA1 |
| English Literature | Pearson Edexcel IGCSE | 4ET1 |
| Maths (Higher) | Pearson Edexcel IGCSE | 4MA1 |
| Combined Science — Biology | AQA GCSE Combined Science: Trilogy | 8464 |
| Combined Science — Chemistry | AQA GCSE Combined Science: Trilogy | 8464 |
| Combined Science — Physics | AQA GCSE Combined Science: Trilogy | 8464 |
| Geography | Pearson Edexcel IGCSE | 4GE1 |
| History | AQA GCSE | 8145 |
| Design & Technology (Resistant Materials) | Pearson Edexcel IGCSE | 4DT0 |
| Spanish | Pearson Edexcel | _(confirm tier — IGCSE 4SP1 or GCSE 1SP0)_ |
| 3D Art | _(not in school guide)_ | — |

---

## Tips that actually work

- **Little and often beats one big cram.** Six 30-minute sessions across the week beats one three-hour Sunday slog.
- **Active beats passive.** Re-reading notes feels like revision but isn't. Writing, drawing, explaining out loud — those are revision.
- **Test before you think you're ready.** If you wait until you feel confident, you'll over-revise easy stuff and under-revise hard stuff.
- **Track weak topics.** When you get something wrong, add a star next to it in `spec.md` so you come back to it.

---

## For contributors

If you're adding a new session or extending the pack to a new subject, read [`CONTRIBUTING.md`](CONTRIBUTING.md) — it defines the **3-tier session structure** (🎯 Core cards · 📝 Tasks · ⭐ Stretch), card-phrasing rules, and per-subject conventions that keep every session consistent and the total card volume sustainable.
