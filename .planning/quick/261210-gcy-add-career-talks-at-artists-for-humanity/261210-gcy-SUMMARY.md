---
phase: quick-261210-gcy
plan: 01
status: complete
subsystem: website-content
tags: [events, content, netlify]
completed: 2026-12-10
key-files:
  created: [assets/images/afh-career-talks.jpg]
  modified: [community-engagement.html, tests/events-regression.mjs]
---

# Career Talks completed event

Published the Artists for Humanity Career Talks entry first in Completed Events, with Nathan’s supplied talk photograph, educational journey and book-making caption, and Joe Bogle shoutout.

## Tasks and commit

- Added responsive event card and optimized the supplied 7143 × 4762 photo to 1600 × 1066 JPEG without cropping.
- Retained November 18 without inventing a year.
- Preserved the previous archive hash by excluding only the explicitly delimited new event from the regression baseline.
- Commit: `23987ce` — `feat(quick-261210-gcy): add Artists for Humanity Career Talks event`.
- Pushed `main` to the established GitHub origin; Netlify published successfully.
- Live URL: https://nathanrubin617.com/community-engagement.html#afh-career-talks

## Verification

- `node tests/events-regression.mjs`: PASS, including exact old archive preservation and upcoming-event lifecycle checks.
- `git diff --check`: PASS.
- Production HTML contains the new title, caption, and image reference; Netlify serves transformed HTML, so whole-file bytes differ.
- Production photo responds HTTP 200 and exactly matches the local JPEG.
- Inspected optimized photograph; supplied event photo matches.
- Commit contains only three intended files and no deletions. Unrelated user changes remain untouched.

## Limitations and deferred issues

- Supplied flyer’s local file could not be located in bounded searches of Downloads, Desktop, and Codex attachments; published the accessible talk photograph only. No recreated or substitute flyer was used.
- Browser visual verification was unavailable: the browser access host returned unavailable. Responsive classes follow the existing event pattern, but mobile/desktop screenshots were not verified.
- Existing `tests/site-regression.mjs` fails because it still expects removed `basketball.html`.
- Existing `tests/content-regression.mjs` has an obsolete completed-events hash (`8b253e...`); the pre-change archive already hashes to `4a3c6d...`, as verified from the parent commit. These pre-existing broad-test issues were left outside this content update.

## Self-Check: PASSED

Source files and commit exist; live event content is present and the image matches the committed asset. Orchestrator handles STATE.md and planning artifact commit.
