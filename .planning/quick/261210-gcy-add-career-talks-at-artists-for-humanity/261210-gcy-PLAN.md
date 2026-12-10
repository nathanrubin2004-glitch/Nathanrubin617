---
phase: quick-261210-gcy
plan: 01
type: execute
wave: 1
depends_on: []
files_modified:
  - community-engagement.html
  - assets/images/afh-career-talks.jpg
  - assets/images/afh-career-talks-flyer.jpg
  - tests/events-regression.mjs
autonomous: true
requirements: [QUICK-261210-GCY]
must_haves:
  truths:
    - Career Talks at Artists for Humanity appears first under Completed Events.
    - The caption describes connecting with creative students, sharing Nathan's educational journey and how a children's book is made, and thanks Joe Bogle.
    - Supplied event imagery is displayed accessibly and responsively.
    - The published website serves the new event and its images.
  artifacts:
    - path: community-engagement.html
      provides: Career Talks completed event
    - path: assets/images/afh-career-talks.jpg
      provides: Optimized supplied event photograph
  key_links:
    - from: community-engagement.html
      to: assets/images/afh-career-talks.jpg
      via: img src
---

<objective>
Add Nathan's Career Talks appearance at Artists for Humanity to the existing completed events and publish through the established GitHub-to-Netlify deployment.
</objective>

<context>
@.planning/PROJECT.md
@.planning/STATE.md
@community-engagement.html
@tests/events-regression.mjs
@netlify.toml

User explicitly authorized publication. Use correct spelling “Career Talks” and venue name “Artists for Humanity,” as shown on the supplied flyer. The flyer states November 18 but no year; do not invent one. The supplied event photograph matches /Users/nathanrubin/Downloads/JBREWER_1B0A9205.jpg (7143 × 4762). Locate the supplied flyer through available attachment/local-file access; its local path is not yet known. Existing .DS_Store changes, deleted Levelground.webp, and untracked IMG_* images are unrelated and must remain unstaged.
</context>

<tasks>
<task type="auto">
  <name>Add the completed event with supplied imagery</name>
  <files>community-engagement.html, assets/images/afh-career-talks.jpg, assets/images/afh-career-talks-flyer.jpg, tests/events-regression.mjs</files>
  <action>Inspect and optimize the supplied photograph to a web-sized JPEG using available local image utilities without changing its content. Locate and include the supplied flyer if accessible; report any attachment-access limitation accurately rather than substituting or recreating it. Prepend a clearly delimited article with id afh-career-talks inside #completed-events > div. Match the existing gray rounded event cards, responsive stacked/mobile and two-column/desktop layout, with descriptive alt text, intrinsic image dimensions, lazy loading, and uncropped proportional images. Title it “Career Talks at Artists for Humanity” and show “November 18” without guessing a year. Use this caption: “I loved connecting with the creative students at Artists for Humanity and sharing my educational journey, along with a behind-the-scenes look at how a children’s book comes to life. Thank you for welcoming me and giving me the space to share my story. A big shoutout to Joe Bogle for making this possible!” Preserve all existing event content and lifecycle behavior. Adapt the archive hash check in tests/events-regression.mjs to exclude only the newly delimited event block, retaining the old baseline hash so unrelated archive changes remain detectable.</action>
  <verify><automated>node tests/events-regression.mjs; git diff --check</automated></verify>
  <done>The new card contains the requested title, caption, shoutout, and accessible imagery; existing archive baseline and upcoming-event lifecycle checks pass.</done>
</task>

<task type="auto">
  <name>Verify and publish the completed event</name>
  <files>community-engagement.html, assets/images/afh-career-talks.jpg, assets/images/afh-career-talks-flyer.jpg, tests/events-regression.mjs</files>
  <action>Check the new event at mobile and desktop widths using available browser tooling, confirming readable caption, proportional imagery, and no horizontal overflow. Run existing relevant regression checks. Review the exact diff and stage only this task's source/assets/test files. Commit atomically, then publish by pushing main to the established origin after checking remote state; never force-push or include unrelated working-tree changes. Confirm Netlify completes by fetching https://nathanrubin617.com/community-engagement.html and new image URLs and checking the new title and Joe Bogle caption in the live response. If credentials or attachment access block any part, report the specific remaining limitation without claiming it is complete.</action>
  <verify><automated>node tests/events-regression.mjs; curl --fail --silent https://nathanrubin617.com/community-engagement.html | rg 'afh-career-talks|Joe Bogle'</automated></verify>
  <done>The production page and included images respond successfully and contain the verified event. Record commit and verification evidence in the quick-task summary.</done>
</task>
</tasks>

<source_audit>
GOAL: User's completed-event update and publication → tasks 1–2.
REQ: QUICK-261210-GCY title, caption, educational journey, book creation, Joe Bogle, supplied imagery, publication → tasks 1–2.
RESEARCH: Not applicable; established static HTML/event patterns, no dependencies.
CONTEXT: User's request and supplied flyer/photo honored; unknown year not invented.
</source_audit>

<threat_model>
Static first-party content adds no new trust boundary or executable dependency. Mitigate accidental publication of unrelated files by explicit staging and diff review. Existing deployment authentication remains with the established Git/Netlify tooling.
</threat_model>

<success_criteria>
Requested event is live under Completed Events with the caption and Joe Bogle shoutout, responsive supplied imagery, and existing events preserved. Any inaccessible attachment is explicitly reported.
</success_criteria>

<output>
Create .planning/quick/261210-gcy-add-career-talks-at-artists-for-humanity/261210-gcy-SUMMARY.md with source commit, verification, deployment URL, and any unresolved attachment limitation. Orchestrator updates STATE.md and commits planning artifacts separately.
</output>
