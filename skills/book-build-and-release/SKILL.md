---
name: book-build-and-release
description: Use when asked for the book PDF, EPUB, or free sample ("where is the PDF", "we need a new sample"), when editing the manuscript, or when removing/changing a section of the book. Covers rebuilding the files, dependency traps, visual verification, and updating every downstream place the files and the book's claims appear.
---

# Build and release the book files

## Where things live
- Current manuscript source: the 52-week directory (`manuscript-52-week/`), one file per week, grouped by quarter, plus front matter and back matter. The older daily/365 manuscript directories are superseded - never build or mine them.
- Build scripts: `tools/build_pdf.py` (full retail PDF), `tools/build_pdf_sample.py` (free first-4-weeks sample with a closing call-to-action page), `tools/build_epub.py` (EPUB; also the shared parser the others import). All read the manuscript directory set at the top of `build_epub.py`.
- Outputs are **gitignored build artifacts** in `build/` - they are not stored anywhere between sessions. "Where is the PDF?" means: rebuild it, verify it, send it.

## Rebuild
```
python3 tools/build_pdf.py && python3 tools/build_pdf_sample.py && python3 tools/build_epub.py
```
Fresh-container dependencies (install against the interpreter `python3` actually resolves to):
`python3 -m pip install weasyprint markdown ebooklib pymupdf Pillow --break-system-packages`
(plain `pip` may point at a different Python and "succeed" while `python3` still can't import the module; `build_pdf.py` imports `build_epub.py`, so ebooklib is needed even for PDFs.)

## Verify before sending (never skip)
- Check page counts and render a few pages to PNG (cover, an interior page, the last page of the sample, a page where a changed section ends) and look at them. The cover should show the correct edition line.
- Text-check for anything that should be gone (e.g. count a removed label like "Prayer:").
- Send all rebuilt files to the user with page counts in the caption.

## When a section is removed or changed in the manuscript
1. Edit the source with a script (regex over all weekly files + back matter), assert each file changed exactly once, review `git diff --stat`. Source is in git, so this is reversible.
2. The builders already skip a missing optional section; no code change needed. Fix any front-matter sentence that describes the removed element.
3. Rebuild PDF, sample, EPUB, and the email HTML.
4. **Sweep downstream assets for claims and links** - this is the step that gets forgotten:
   - Live sequence emails built from the same source (rebuild + re-push; see `ghl-automation-gotchas` and `newsletter-email-style`).
   - Landing/opt-in/sales page copy that describes the contents (e.g. "a closing prayer" style claims).
   - Delivery emails and thank-you pages that link to the uploaded book/sample files. Uploaded files get new CDN URLs when replaced - grep the repo for the old file IDs and update every reference.
   - Sales-page structure descriptions that may still describe an older format (e.g. daily vs weekly).
5. Commit source changes with a message explaining why; push.

## Gotchas
- Don't leave stray login/debug screenshots in the repo root before committing.
- If the user asks for "the full PDF for the 52-week version", rebuild rather than assuming a file exists.
