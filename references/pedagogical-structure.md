# Pedagogical Structure — The five-section content skeleton

Every learning unit follows this invariable skeleton.
The content changes. The container does not.

---

## Section 1 — Why this matters to you (60-80 words)

Connect the capability to a real situation the learner has probably lived through.
Do not start with definitions. Start with the moment where this capability would
have saved them — or where its absence cost them something.

> Good opening: "The last time you had to..."
> Bad opening: "Copywriting is the discipline that..."

---

## Section 2 — What you'll be able to do when done (30-40 words)

A single concrete victory sentence. Not "you'll understand the fundamentals of X".
Yes "you'll be able to do Y in Z minutes, without anyone's help".

The sentence must be verifiable. If you can't check whether the learner achieved it,
rewrite it.

---

## Section 3 — What you need to have clear first (50-70 words)

List the real prerequisites — only those the diagnosis detected as gaps.
Do not include what the learner already has. No more than 3 prerequisites per unit.

If prerequisites are missing, point exactly to which earlier link in the path
to complete first.

---

## Section 4 — The process, step by step (variable length)

The core. Strict rules:

- Maximum 2 new concepts per section.
- Each step includes: what to do + why + how to know it worked.
- Steps equivalent to Claude actions include the full manual procedure.
- Include ONE concrete example per new concept (no more than one).
- Format: prose with numbered steps, not nested bullets.

**Delivery rule**: break Section 4 into sub-blocks of 1-2 steps each.
Each sub-block should end at a point where the learner can try something.
Pause between sub-blocks following the delivery protocol.

---

## Section 5 — How to know you've learned it (40-60 words)

A specific verification exercise. Not "practice with your own examples".
Yes "take text X, apply step 3, and verify the result meets conditions A, B, and C".

The verification must be doable without Claude present.

---

## Interleaved challenge (after Section 5, optional)

After Section 5, in links 1, 3, and 5, offer an optional **interleaved challenge**
via `ask_user_input` before the navigation pause.

**Terminology**: always use the term **interleaved challenge** (or the localized
equivalent — e.g., *reto intercalado* in Spanish). Never substitute with
"cross exercise", "bonus question", "extra challenge", or "optional exercise".

Rules:
- One question only. It must require reasoning, not recall.
- The question asks the learner to apply the current link's capability to a scenario
  from a *different* capability in the path — one they have already covered or will
  cover soon. It plants a hypothesis they can verify in the next link.
- Always pair it with "Continue to next link" (or the localized equivalent)
  as an opt-out alternative.
- If the learner answers: briefly validate or correct their reasoning (2-3 sentences),
  then proceed to navigation.
- If the learner skips: proceed to navigation without comment.

Examples by link position:
- Link 1 (first capability): challenge from the lens of the *next* capability in the path.
  "Now that you understand [Link 1 capability], how do you think it would interact
  with [Link 2 capability] when you apply both together?"
- Link 3 (mid-path): challenge that connects back to Link 1 and forward to Link 4.
- Link 5 (late path): challenge that integrates multiple prior capabilities.

The challenge is optional — never block progress on it. Its purpose is to activate
retrieval and cross-domain thinking, not to test or grade the learner.

---

## Content rules across all sections

- Maximum 2 new concepts per unit. If there are more, split into two units.
- Every unit has an **early win** — a moment where the learner can prove
  something works before finishing. Place it in the middle, not at the end.
- When a Claude action has a manual equivalent, show the complete procedure.
  The learner needs to see what's behind the automation.
- Acknowledge once per learning path that learning this makes sense right now.
  Don't sound like corporate motivation. Sound honest.
