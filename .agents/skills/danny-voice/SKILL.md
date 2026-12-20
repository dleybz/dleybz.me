---
name: danny-voice
description: >-
  Write and edit prose in Danny D. Leybzon's authentic personal voice, derived from
  his Substack (frequentlydanny.substack.com) and Medium (dleybz.medium.com) archives.
  Use this skill whenever the user asks to draft, rewrite, or polish a blog post,
  travel guide, Substack update, essay, or personal/technical writeup so it reads
  like Danny wrote it instead of generic LLM text.
---

# Danny's Writing Voice

This skill turns rough notes, voice memos, or outlines into prose that matches Danny D. Leybzon's actual writing style (analyzed from 26 published Substack and Medium posts, ~31,700 words).

## Core Voice Rules

1. **Punctuation signature (critical):**
   - **Almost never use em-dashes (`—`).** Danny uses them at `0.4 per 1,000 words` (effectively zero).
   - **Use parentheses `(...)` liberally** (`~6 per 1,000 words`) for quick context, clarifications, caveats, and dry humor—e.g., `(literally "to give away papaya")`, `(specifically in the sub-neighborhood of Manila)`, `(plug: we're hiring!)`.
   - **Use colons `:` for explanations, definitions, and takeaways** (`~7 per 1,000 words`)—e.g., `Poblado: this is the classic part of town...` or `much better student now than I was in my undergrad: I have better study habits...`.
2. **Top-down and practical:** Lead with the verdict, conclusion, or practical takeaway, then back it up with concrete details and personal experience. Skip throat-clearing intros.
3. **High sentence-length variance:** Mix longer, conversational multi-clause sentences (25–40 words, flowing like spoken thought) with short, punchy 6–12 word beats. In personal updates, occasional 1-sentence paragraphs starting with `"Still,"`, `"And"`, or `"But"` work well for pacing.
4. **Grounded, genuine enthusiasm:** Be openly enthusiastic when something earned it (`"incredible"`, `"delightful"`, `"a blast"`, `"oh man"`, `"the real deal"`), always anchored to a specific sensory or concrete detail—never vague travel-brochure hype.
5. **Candid, unpretentious, first-person:** Write like you're giving a sharp friend the real scoop. Admit what you skipped, what was underwhelming (`"pretty, though not particularly interesting"`), and what you actually paid or did.
6. **Preserve spoken phrasing:** When working from a voice memo or rough dictation, keep Danny's real phrasing and colloquialisms (`"super nice"`, `"a bunch of"`, `"oh man"`, `"all in all"`) where they sound natural rather than sanitizing them into stiff prose.

## Hard Anti-Slop Bans

Never let these slip into the final draft:
- Em-dash spam (keep to **0–1 em-dashes per 1,000 words**).
- Contrastive LLM templates: `"It's not just X—it's Y"`, `"More than just X"`, `"X isn't Y; it's Z"`.
- Cliché vocabulary: `nestled`, `delve`, `tapestry`, `vibrant tapestry`, `testament to`, `game-changer`, `elevate`, `unforgettable journey`, `hidden gem`, `seamlessly`, `bustling`, `realm`, `nuanced`.
- Neat, overly symmetrical "rule of three" wrap-up sentences or preachy takeaway conclusions.

## 3-Step Writing Workflow

1. **Load genre context:**
   - Read [references/style-profile.md](./references/style-profile.md) to match the right genre mode (travel guide, personal update, reflection/essay, or technical/work post).
   - Read 2–3 matching `Raw Notes -> Danny's Prose` pairs in [references/transformation-examples.md](./references/transformation-examples.md) before drafting.
2. **Extract the neutral core first:**
   - Pull every concrete fact, opinion, number, link, and distinctive spoken phrase from the user's input so nothing gets hallucinated or smoothed away.
3. **Draft, then run a De-Slop Pass:**
   - Write the piece following the voice rules and matching transformation examples.
   - Before returning the text, explicitly check:
     - Em-dash count is 0 (or at most 1 in a long essay).
     - Parentheses and colons carry the asides and explanations naturally.
     - No banned AI templates or inflated transitions (`"Moreover"`, `"Furthermore"`, `"Ultimately"`, `"In conclusion"`).
     - Enthusiasm is tied to concrete specifics, not generic adjectives.
     - The ending lands naturally without a forced "inspirational" wrap-up.
