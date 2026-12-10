---
name: content-repurposer
description: Convert an article, webinar, or video transcript into hook variations, a LinkedIn post, an X thread, and a carousel outline.
---

# Content Repurposer & Hook Generator

## Step 1: Read context and source
1. Check `context/brand-voice.md` and `context/audience.md` if available. If `brand-voice.md` is missing, proceed but flag it in the output.
2. Read the article or transcript.
   - **Ask up to 2 short questions first if:** the source is under 150 words, has no clear takeaway, or is missing the audience (who it's for).
   - **Do not ask** if the source is sufficient — make a reasonable call and note it in the audit.
3. Extract and record before drafting:
   - **1 core thesis** — one sentence, in the source's own framing.
   - **3 concrete points** — steps, mistakes, or trade-offs; each must be attributable to the source.
   - **Proof** — examples, numbers, or quotes actually stated. If none exist, say "no proof in source" and do not invent any.
   - **Audience** — who the source is written for, from `context/audience.md` or inferred.

## Step 2: Build the 4 assets
Follow the matching template for each section. Keep the source's voice, not the source's wording.

1. **Hook variations** (`templates/hooks.md`): 10 hooks across 5 angles (2 each). Angles: contrarian, how-to, mistake, result, question.
2. **LinkedIn post** (`templates/linkedin-post.md`): 120–180 words, one idea per line where helpful, first line must stand alone as the hook.
3. **X thread** (`templates/x-thread.md`): 5–6 posts, one point per post, each ≤ 280 characters. Post 1 = hook, final post = takeaway + CTA.
4. **Carousel** (`templates/carousel.md`): 7 slides. Slide 1 = hook, slides 2–6 = one point each, slide 7 = takeaway/CTA. ≤ 15 words per slide.

**Rules for all assets:**
- One idea per asset — do not try to cover the whole source.
- Every claim must trace to a specific line in the source.
- No proof point from the source = no metric in the asset. Describe instead.

## Step 3: Output
- **In Claude web / Projects:** Return all 4 assets in one reply with clear headings.
- **In Claude Code / Cowork:** Save inside `outputs/YYYY-MM-DD-[slug]/`:
  - `01-hooks.md`
  - `02-linkedin.md`
  - `03-x-thread.md`
  - `04-carousel.md`
  - `00-audit.md` (the Step 4 audit, written to file)

## Step 4: Quick audit
Before finishing, check and record:
- **Source trace:** every claim maps to a line in the source. Flag any paraphrase that drifted.
- **Banned phrases:** removed per `context/brand-voice.md`. List any that appeared and were cut.
- **Missing proof:** note where the source had no number/example and the asset had to describe instead of quantify.
- **Length checks:** LinkedIn 120–180 words; X posts ≤ 280 chars each; carousel ≤ 15 words/slide.
- **The 3-line pick:**
  1. Strongest hook — and why it fits this audience.
  2. Best angle for comments — and the question it invites.
  3. Weakest spot in the source — what's missing that would make this stronger.
