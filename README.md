# content-repurposer-skill
Claude skill that turns one article or transcript into hooks, social posts, and a carousel.
# Content Repurposer & Hook Generator (Claude)

Turn one article, webinar, or video transcript into opening hooks, a LinkedIn post, an X thread, and a slide-by-slide carousel.

## What you get
- **10 opening hooks** across 5 angles (contrarian, how-to, mistake, result, question).
- **LinkedIn post** — 120–180 words, closes on the rule, no engagement bait.
- **X thread** — 5–6 posts, one idea per post, no links in posts 1–5.
- **Carousel** — 7 slides with headline and body limits per slide.
- **Consistent voice** — reads `context/brand-voice.md` and `context/audience.md` so every asset sounds like you.
- **Source trace** — every claim maps to a line in the source; no invented stats.

## Requirements
- Claude.ai (web/desktop) with Projects, **or** Claude Code / Cowork.
- No API keys or dependencies.
- A filled-in brand voice and audience file (templates included).

## Easiest setup (no coding, ~2 minutes)

1. In Claude, go to **Projects** -> **New project** -> name it `Content Repurposer`.
2. Open `.claude/skills/content-repurposer/SKILL.md`, click **Copy raw file**, and paste it into **Project instructions** (skip the `---` front matter block at the top).
3. Upload these files to **Project knowledge**:
   - `context/brand-voice.md`
   - `context/audience.md`
   - All 4 files inside `.claude/skills/content-repurposer/templates/`
4. Start a chat in that project and paste an article or transcript (or test with `inputs/example-transcript.md`).

On a free plan? Paste `SKILL.md` + your source text into a normal chat.

## Claude Code / Cowork setup

1. Clone this repo:
   ```bash
   git clone https://github.com/[your-org]/content-repurposer-skill.git
   cd content-repurposer-skill
