---
name: newsletter-email-style
description: Use when writing or building HTML emails for a CRM/newsletter sequence (welcome email, weekly devotional emails) - paragraph spacing that survives the sender, inline-styled web-safe markup, and the copy rules the author corrected (no AI-sounding words, no book plug in the welcome email, no unsubscribe talk).
---

# Newsletter email HTML and copy rules

## Markup rules (learned from real delivered tests)
- **Do not rely on CSS `margin` between `<p>` tags.** The sending pipeline ignored `margin-bottom` on `<p>` in a real delivered email (paragraphs collapsed together) while `margin` on `<li>` worked. Separate every paragraph/block with an explicit spacer paragraph instead:
  `<p style="margin:0; font-size:16px; line-height:1.7;">&nbsp;</p>`
  (match the font-size/line-height of the text around it; use the 15px/1.6 variant inside callout boxes).
- Everything inline-styled (clients strip `<style>`); web-safe serif stack (`Georgia, 'Times New Roman', serif`); max-width ~600px wrapper; no external fonts or images needed.
- Merge field for the first name: `{{contact.first_name}}` in the greeting.
- Callout boxes (This Week action) use a left border + tinted background `<div>` with spacer paragraphs inside; scripture reference line is small caps/uppercase, centered, citation only (never the verse text).
- Footer: brand name + domain only. No book title in the footer if the author asked to keep the book out of the email.
- Build emails from the manuscript with the repo scripts (`tools/build_newsletter_emails.py`, `tools/build_welcome_email.py`); output goes to `build/newsletter-emails/` (gitignored). Rebuild after ANY manuscript change, then re-push to the CRM (see `ghl-automation-gotchas`). Local preview: render HTML to PDF/PNG and look at it before pushing.
- The ONLY real test of spacing is a delivered email: send a test through the CRM and have the user screenshot it. Local previews do not reproduce the margin problem.

## Copy rules the author corrected
- Welcome email: confirm the signup and say when the first email arrives (day/time). Tell the author's own short story in their voice (cleaned-up from dictation) rather than describing or plugging the book. Don't mention the book at all.
- Don't mention unsubscribing in the welcome email (keep that to the page fine print / footer compliance).
- Avoid AI-sounding words. The author flagged "quiet" explicitly; also avoid filler like "journey", "navigate", "unlock", "dive in". Plain, direct, concrete.
- One thought per paragraph and visible space between every line/paragraph; if the author asks for a sentence to start on its own line (e.g. one beginning "But..."), make it its own paragraph.
- Keep claims in sync with the product: if a section is removed from the content (e.g. a closing prayer), remove it from the email builder output AND any email/page copy that promises it.
- Never name AI tools in subscriber-facing text.

## Test-send checklist
1. Rebuild HTML from source. 2. Push to the CRM action (fresh-context verify). 3. Use the action's "Send test mail". 4. If "I didn't get it": check the contact's conversation > message details (From/To/status). "Delivered" means it landed (likely spam/promotions), not a sending failure. 5. Ask for a screenshot of the delivered email and iterate.

See `references/spacer-snippet.md` for exact markup.
