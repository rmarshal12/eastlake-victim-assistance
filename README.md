# Eastlake Police Victim Assistance Program — site

Static site for the Eastlake Police Victim Assistance Program (Eastlake, Ohio).
Founded 1989 — the first police-based victim assistance program in the State of Ohio.

## Pages

| File | Page |
|---|---|
| `index.html` | Home |
| `services.html` | What the program does |
| `court.html` | Court advocacy + protection orders |
| `rights.html` | Know your rights |
| `victim-contact-form.html` | Victim Contact Information form (fills in-browser, saves to PDF/print) |

Pages link to `about.html`, `group.html`, `events.html`, `forms.html`, `faq.html`,
`contact.html` and `safety.html`, which are not in this repo yet.

## Status

**`assets/site.css` was rebuilt from the screenshots**, not recovered. The original
stylesheet was lost — only the HTML and the rendered PNGs in this folder survived.
The CSS was reconstructed by measuring the screenshots pixel by pixel (colors sampled
from flat regions, type sizes and leading derived from text line bands, column widths
from element edges) and then verified by re-rendering each page headless at 1400px and
diffing against its reference. Page heights land within 0.1%–4.7% of the originals.

Two things in the rebuilt sheet deliberately differ from the screenshots, because the
screenshots show bugs:

- `.btn-solid` on the dark band rendered its label in the same gold as its fill, so the
  button read as an empty orange block. It now uses a dark label.
- `.btn-quiet` was white-on-white anywhere outside the dark band. It now has a
  light-background variant, with the dark band re-skinning it.

One layout fix: `.crumbs` sits outside any `.wrap` in the markup and rendered flush
against the viewport edge. It is now aligned to the content column.

**`assets/site.js` is still missing.** The pages reference it and it currently 404s.
It handled the mobile menu toggle, the "Leave" quick-exit button, the scroll reveal on
the court-advocacy stages, and the form's save/print/clear actions. The CSS covers for
its absence where it can: it un-hides `<html>` (the pages hide themselves in an inline
`<style>` until the script runs), keeps `.reveal` content visible, and drives the mobile
menu off `aria-expanded` so restoring the script is enough to make it work.

## Content still to verify

Marked in the markup with `class="verify"` (renders as a cream highlight):

- the street address
- the advocate's email address
- which courts the program covers

## Local preview

```bash
python -m http.server 8765
```

Then open <http://localhost:8765/index.html>.

## Notes

- Fonts are Frank Ruhl Libre (serif) and Public Sans (sans), loaded from Google Fonts.
- The form-only `<style>` block in `victim-contact-form.html` still names `Karla` and
  `Newsreader`, which are not loaded; those rules fall back to the generic families.
- Every page sets a CSP meta tag and `referrer: no-referrer`.
- Descriptions of Ohio law in these pages are plain-language summaries, not legal advice.
