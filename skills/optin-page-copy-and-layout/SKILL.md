---
name: optin-page-copy-and-layout
description: Use when writing or revising copy and layout for a newsletter/lead-magnet opt-in page - outcome-first headline, where the checklist and form go, what not to offer on the page, and the preview-publish-verify routine.
---

# Opt-in page copy and layout rules

## Copy rules (from author corrections)
- **Lead with the outcome in the headline.** Mechanics (day/time, format) describe how; they belong in the subhead. The original headline ("Every Sunday at 8PM, Get Set Up for the Week Ahead") buried the benefit; the fix named the pain and the result ("Stop Dreading Monday. Start Every Week With God First.").
- Subhead = how it works in one or two sentences, still outcome-flavored ("so you start the week clear on what matters...").
- Checklist bullets are outcomes the reader gets (feel steady instead of anxious; know the one thing God is asking this week), with one reassurance bullet (one short item a week, not a daily inbox obligation). Don't pad with feature bullets.
- Form box title promises the first delivery ("Start This Sunday - It's Free") and the line under it says when the first item arrives.
- Plain words a stranger feels instantly. No abstract or doctrinal vocabulary in hooks.
- Only promise what the product contains. When content changes (a section removed), search the page for claims about it and edit them.
- Do not offer or link the paid book on the newsletter opt-in page, and don't name the book title in bullets there; the page is about the free weekly devotional.
- No AI-sounding words; never name AI tools in page copy.

## Layout rules
- Single centered column (max ~640px): eyebrow pill (centered), headline (centered), subhead paragraph LEFT-aligned, then the form card. No side column.
- The checklist sits INSIDE the form card, between the card title/line and the embedded form, so the reassurance is where people are about to type.
- Keep the "How It Works" three-step strip below; align its step text with the new promise.
- The embedded form's own button text ("Submit") is edited inside the CRM form, not on the page - mention it as an option.

## Routine
1. Edit the page source file in the repo (`tools/funnel/newsletter.html`).
2. Preview locally at desktop (1440) and mobile (390) widths with Playwright (block the form iframe host so it doesn't hang); check headline wrap and spacing.
3. Publish via the page-builder updater script; follow `ghl-automation-gotchas` (wait for save badge, then Publish).
4. Verify with curl against the live domain: new headline present, old headline absent, form id still embedded, no leftover claims. 
5. Commit and push with a message that says what changed and why.

Reference wording that shipped: `references/optin-copy-example.md`.
