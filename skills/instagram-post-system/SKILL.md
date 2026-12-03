---
name: instagram-post-system
description: Use when asked for "the next Instagram post", a quote card, or a caption for the book's branded black-and-gold Instagram account. Covers choosing source content from the current book, the two card formats (testimony paragraph and big-type quote card), the line-selection tests, rendering, verifying, and the caption.
---

# Branded Instagram post system

Repeatable workflow for a book-promotion Instagram account with a black/gold look. Full style history lives in `tools/content/README.md` in the repo; this skill is the working checklist.

## 1. Pick the source (get this right first)
- Source every post from the **current** edition of the book (the weekly 52-entry manuscript directory), in entry order, skipping entries already used. Check `tools/content/captions.md` for what has shipped.
- Do NOT mine the superseded daily/365-entry manuscript or its citation-only copy. Defaulting to the bare `manuscript/` folder was a real mistake that got reverted. Confirm which directory the build scripts point at before choosing.
- Never quote Scripture text on a card. Paraphrase it, or cite only the reference (book chapter:verse).
- Never name AI tools in anything client-facing (cards, captions).

## 2. Choose the format
**Default: "testimony" paragraph (~50-60 words)** - template in the repo (`tools/content/instagram-post-template.html`), example in `references/testimony-post-example.html`.
- One flowing paragraph. Opening claim highlighted in gold. Last word is a bold "Amen."
- Structure: "You think X." then "But God ..." - the thesis names what the reader assumes or feels; the very next sentence turns on what God actually does. Keep God the active subject.
- Concrete BEHAVIOR (checking your phone first thing, running the numbers at 2am), not a narrow SCENARIO (one man's mortgage).
- Thesis span: at most ~4 wrapped lines.

**When the user asks for "less text, bigger font": quote card** - `references/quote-card-template.html`.
- One line quoted verbatim from the book's own prose (quoting our own book is fine), ~10.5cqw bold gold, centered, in quotation marks, with a citation-only reference below (e.g. `Proverbs 16:9`). No "Amen" on the card. Keep it ~12-16 words max.

## 3. The two-part test for a quote-card line (both must pass)
1. **Self-contained**: read it with zero surrounding context. Every pronoun ("it", "that", "the order") must resolve INSIDE the quote.
2. **Resonant**: an average man must feel what it names immediately. Abstract or academic vocabulary ("sovereignty") fails even when the grammar is clear.
Corrections that taught this, in order: "ambiguous" -> "I don't know what the point is... it needs to be a clear statement that easily resonates" -> "Better" on a plain cause-and-effect line about gripping outcomes too tight. Pick lines with a plain, universal pattern, not doctrine-speak.

## 4. Render and verify
```
cd tools/content && node render_instagram_png.js <post>.html sf_ig_<slug>.png
```
- Output: 3240x4050 PNG in `build/instagram/` (gitignored).
- **Always open the PNG.** Exit code 0 is not proof: long copy silently clips the footer handle or triggers a screenshot glitch. Fix by cutting copy, never by shrinking the font.
- Fresh container setup: `npm install` (plain, not `npm install playwright-core`, which bumps the pinned version - `git diff` and revert), and install Pillow against the SAME interpreter that `python3` resolves to: `python3 -m pip install Pillow --break-system-packages` (plain `pip` may target a different Python and still report success).

## 5. Caption and bookkeeping
- Caption goes in `tools/content/captions.md` (not on the image): 3-5 sentences expanding the card, then the standard CTA line verbatim: `Comment "Amen" if this hit home, and send it to a man who needs to hear it today.`
- Add the new file to the README's file index. If a post is rejected, revert/replace it and document the lesson in the README so it isn't repeated.
- Deliver the PNG to the user, plus the caption text in the reply.
- Commit and push (build output is gitignored; only source HTML, captions and README are tracked).
