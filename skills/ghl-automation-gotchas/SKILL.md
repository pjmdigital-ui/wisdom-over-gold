---
name: ghl-automation-gotchas
description: Use before editing or publishing anything in GoHighLevel (GHL) through browser automation - workflow email actions, funnel/page-builder Custom Code blocks, media uploads, or logging in with 2FA. Lists the silent-failure traps and the verification routine that catches them.
---

# GoHighLevel browser automation: traps and routine

GHL has no usable API for this content, so edits go through Playwright scripts in `tools/ghl-automation/` (shared helpers in `wf_lib.js`). Nearly every failure was SILENT - the script said DONE and the live result was unchanged. Verify at the real destination every time.

## Login (2FA)
- Credentials come from process env vars `GHL_EMAIL` and `GHL_PASSWORD`; the scripts read `GHL_PW`, so map per call: `GHL_PW="$GHL_PASSWORD" node ...`. Never write credentials or screenshots of the login to disk/git (delete any `screenshots/` the login run creates in the repo root).
- Run `login_and_verify.js` in the background: it logs in, triggers the SMS, then polls `/tmp/ghl_otp_code.txt` for up to 5 minutes. Tell the user a code was just sent, ask them to paste it, write it to that file, wait for `STATE=verify_success`. Codes expire fast; ask only after the script reports `code_requested_waiting_for_user`.
- The session persists in `~/.ghl-profile` (survives until the container is rebuilt). **Only one script may use that profile at a time** - run jobs sequentially, never in parallel.
- Containers get rebuilt between sessions: expect to re-run `npm install` in `tools/ghl-automation` and to re-login. Long background batches can die mid-item when that happens - resume from the last `_DONE` item (edits are idempotent).

## Workflow "Send email" actions (editing an EXISTING action)
Sequence that works: open the action -> wait ~5s for the panel to finish loading -> Source-code icon -> click editor -> Ctrl+A, Delete, `keyboard.insertText(html)` -> modal Save -> **Save action** -> **top-level workflow Save** (top-right) -> **poll until the top bar reads "Saved"** (not a fixed sleep) -> only then close/move on.
- "Save action" alone does NOT persist an existing action; the top-level Save is required.
- Closing the browser while the save request is still in flight silently discards the edit. Large bodies (15-45KB) take longer than a flat 3s.
- Reading panel content/char-count before ~5-6s gives false "empty" or stale readings (loading spinner race).
- Pan the canvas with `mouse.wheel` to reach a node (nodes are virtualized; "END" and far nodes aren't in the DOM until near the viewport).
- Wrap each item in try/catch + one retry, log per item, continue on failure, print the failed list at the end.
- Verify in a FRESH browser context (new launch), waiting 6s after opening, comparing char count and a screenshot - not in the same session.
- GHL email rendering ignores CSS `margin` on `<p>`; see the `newsletter-email-style` skill.

## Page-builder Custom Code blocks (funnel/landing pages)
- Save and Publish are separate: the save icon only updates the draft; the public domain serves the last **published** version. After saving, wait for the "Last saved" badge text to change, THEN click Publish and wait for the "Page published successfully" toast. A premature Publish publishes a stale draft while the editor looks right.
- The code editor is CodeMirror: its backing `<textarea>` is hidden (wait for `attached`, not `visible`) and `inputValue()` returns empty - confirm the paste by screenshot, and always give locator reads explicit short timeouts (default 30s per call makes loops appear hung).
- The builder canvas only shows a "Custom HTML/Javascript" placeholder; the only proof is the live page.
- **Verify with curl against the real domain**, cache-busting query param, grepping for the new text AND the absence of the old text: `curl -sS "https://<domain>/<path>?cb=$(date +%s)"`. Cloudflare max-age is ~60s; wait ~20-30s after publish. Headless browser screenshots of the live page can hang on third-party scripts - the file is often still written; check it exists.

## Media uploads / linked files
Uploaded files get a permanent CDN URL; replacing a file means a NEW URL. Before replacing, grep the repo and GHL for every place the old URL is used (delivery emails, thank-you pages, workflows) and update all of them.

## Habits that save time
- Add a coordinate-free locator wherever possible; coordinates in `references/coordinates.md` are viewport-specific.
- Take screenshots at each step while debugging, strip them once the script works.
- Commit scripts as you go; test a new batch script on ONE item and verify in a fresh context before running the rest.
- If a result looks stale, check the cause (draft vs published, save in flight, CDN) before re-running.
