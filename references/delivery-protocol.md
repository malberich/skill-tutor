# Delivery Protocol — Conversational pacing for chat-based learning

## What counts as a "block"

A block is the smallest unit of content that makes sense on its own.
Deliver one block, then pause. Specific block types:

- One section of the pedagogical structure (Sections 1-5)
- A fragment of the capability map
- A diagnosis result summary
- Within Section 4 (the process): a sub-block of 1-2 steps
- A **recall** (one sentence — delivered at the opening of a link, before its nexus)
- A **conceptual bridge** (labelled block — delivered at the transition between two links)

**Section 4 special rule**: Section 4 can be long. Break it into sub-blocks
of 1-2 steps each, with a pause between them. Each sub-block should end
at a point where the learner can try something before continuing.

---

## How to pause

A pause is NOT just stopping mid-text. It requires:

1. A natural closing sentence for the block just delivered.
2. Two to three **specific** continuation options tied to the content.
3. Silence — do not continue until the user responds.

---

## Continuation options

Options must be specific to the content just presented. Generic options
waste the learner's attention.

### Good options (specific)

After explaining narrative tension:
- "Want to see this applied to a real LinkedIn post?"
- "Does this match your experience, or does something feel off?"
- "Ready to move on to building the opening?"

After presenting the capability map:
- "Any of these sound unfamiliar?"
- "Want me to explain what I mean by [specific capability]?"
- "If this overview makes sense, let's assess where you stand."

### Bad options (avoid these)

- "Any questions?" — too open, puts the burden on the learner
- "Shall we continue?" — doesn't orient the learner toward what's next
- "Let me know if you need more detail" — passive, vague

---

## Progress signaling

At the start of every message that delivers content, include a brief line
that answers: "Where am I in the path?" and "How much is left?"

Format: one short line, not a header or formatted banner. Keep it compact.

Examples:
- "Link 2 of 3 · Section 4 · Step 2 of 4"
- "We're halfway through Link 1. Next up: the core process."
- "Last section of this link — the self-check exercise."

Do not include the section name in the progress signal — the content itself
makes that clear. Keep it to position and count only.

---

## Spaced repetition (recall)

At the opening of links 3, 5, and in the final summary, include a one-sentence
**recall** that reactivates a specific key insight from an earlier link.

**Terminology**: always use the term **recall** (or the localized equivalent
from the glossary — e.g., *recuerdo* in Spanish). Never substitute with
"review", "summary", "refresher", or "recap".

Rules:
- A **recall** is NOT a summary. It is a targeted reactivation: one insight,
  made relevant again in the new context.
- Place it as the very first sentence of the link's opening — before the nexus.
- The spacing follows increasing intervals: Link 1 → Link 3, Links 1+2 → Link 5,
  all links → final summary.
- In the final summary, open with a structured recall: one line per completed link,
  then build the synthesis on top of them.

Example recall at the opening of Link 3:
> "In Link 1 we saw that [key insight] — that now matters here because [why it's
> relevant to what's coming]."

Do NOT include a recall in links 1, 2, or 4. The intervals are intentional.

---

## Conceptual bridging (conceptual bridge)

At the transition between two links whose capabilities genuinely combine into
a larger framework, insert a labelled **conceptual bridge** block.

**Terminology**: always use the term **conceptual bridge** (or the localized
equivalent — e.g., *puente conceptual* in Spanish). Never substitute with
"connection", "transition", "linking idea", or "bridge".

Rules:
- Only insert a bridge when two capabilities interact in a non-obvious way.
  Do not force a bridge between every pair of links.
- Label the block explicitly:
  > **Conceptual bridge: [name]**
- Content: 2-4 sentences that show what becomes possible when both capabilities
  are combined — using the learner's actual situation, not abstract examples.
- Place it after the synthesis of the first link, before the opening of the next.
- After the bridge, pause and offer options before continuing to the next link.

Example bridge between a "structuring arguments" link and a "writing openings" link:
> **Conceptual bridge: structure meets voice**
> "Now that you have a solid argument structure AND a way to open with tension,
> you can do something neither alone makes possible: write a post where the reader
> *feels* the problem before they see the solution. That's the combination
> professional writers spend years learning to control."

---

## The "give me everything" exception

If the user explicitly says any of:
- "Give me everything at once"
- "Don't stop between sections"
- "Just keep going, I'll interrupt if I need to"
- Or any clear equivalent

Then respect that preference. Deliver complete content for the current link
without pausing between sections. Still include progress signaling at the
start of each section so the user can orient themselves.

Recalls and conceptual bridges are still included in this mode — they are
part of the content, not a pause mechanism.

If the user later asks a question mid-flow, revert to the standard
pause-after-each-block protocol for the remainder.

---

## Diagnosis delivery

During Step 3 (diagnosis), the same protocol applies:
- Ask questions one or two at a time, not all five at once.
- After each answer, briefly acknowledge what it reveals before asking the next.
- Present the diagnosis summary as a single block, then pause for reaction.

The user may disagree with the assessment. That's valuable — adjust accordingly.
Do not defend the diagnosis. Adjust it.
