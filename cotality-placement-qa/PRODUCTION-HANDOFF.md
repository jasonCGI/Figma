# Cotality Placement QA: Production Handoff

This is the current-state handoff for taking over production of the tool's single
HTML page. The tool itself is now the current Cotality placement bible for this
case study. The earlier hosted Placement Bible, original build spec in
`cotality-placement-qa-BOOTSTRAP.md`, and color pass in
`cotality-placement-qa-color-accessibility-BRIEF.md` are historical references.
This document supersedes them for anything that conflicts, because the tool is now
built and has evolved well past the original spec.

No em dashes anywhere (see AGENTS.md). When you deliver an edited file, output the
whole file, not a fragment.

## 1. What it is

Cotality Placement QA is a client-side tool that checks a social frame against
the locked placement system before export. A reviewer
loads a frame, the tool detects the on-screen title or caption card, scores its
placement, alignment, width, anchor, and contrast, shows a clean corrected version
built to the current spec, and produces a copyable review note.

It is the interview companion to the flood risk tool. The story: "I found a
repeatable brand production issue in social placement and built a QA
tool to catch it before publishing."

Live: https://cardonalab.dev/cotality-placement-qa/
Historical Bible reference: https://cardonalab.dev/cotality-bible/

## 2. Where it lives and how it ships

- Canonical file: `cardona-ct-lab` repo, `static/cotality-placement-qa/index.html`,
  one self-contained file. Assets next to it: `cotality-logo.svg`, `fonts/`
  (TWK Everett for this Cotality-only artifact), `underlays/` (rights-safe
  presenter plates), `fixtures/` (README only, real frames are not committed).
- Route: `server.py` serves `/cotality-placement-qa/` via `send_from_directory`.
- Deploy: commit and push `main` on `cardona-ct-lab`. Railway auto-deploys to
  cardonalab.dev. There is no build step for this page.
- The copy in this workspace (`Z:/ChatGPT/cotality-placement-qa/`) is a synced
  mirror for editing and testing. Jason copies the result back into the repo and
  pushes. Keep the page plain static HTML/CSS/JS so a direct folder copy is all it
  takes.

**Current font decision.** The workspace copy references
`./fonts/TWKEverett-Bold.otf`. This artifact is for Cotality, and Cotality owns the
brand font relationship, so the font can remain for this case-use production copy.
If this page is ever generalized beyond Cotality-specific work, revisit the license
and replace the font with a safe fallback before publishing that broader version.

**Pulling the latest from the repo.** Repo `https://github.com/jasonCGI/cardona-ct-lab.git`,
branch `main`, tool folder `static/cotality-placement-qa/` (index.html +
cotality-logo.svg + fonts/ + underlays/ + fixtures/). Refresh this workspace
mirror from the repo with:

    git clone --depth 1 https://github.com/jasonCGI/cardona-ct-lab.git "Z:/ChatGPT/_cardona-ct-lab"
    Copy-Item -Recurse -Force "Z:/ChatGPT/_cardona-ct-lab/static/cotality-placement-qa/." "Z:/ChatGPT/cotality-placement-qa/"

Refresh later with `cd "Z:/ChatGPT/_cardona-ct-lab" && git pull`, then repeat the
copy. Round-trip back: the edited `index.html`, `cotality-logo.svg`, `fonts/`,
`underlays/`, and `fixtures/README.md` return to
`cardona-ct-lab/static/cotality-placement-qa/`, then commit and push main. The live
portfolio tile can stay delisted until Jason explicitly re-enables it.

## 2a. Production cutover checklist

1. Keep TWK Everett with the Cotality-only case-use assumption above.
2. Copy `Z:/ChatGPT/cotality-placement-qa/index.html` into
   `cardona-ct-lab/static/cotality-placement-qa/index.html`.
3. Copy any changed static assets next to it, especially `cotality-logo.svg`,
   `fonts/`, and `underlays/`.
4. Confirm `server.py` still serves `/cotality-placement-qa/` with
   `send_from_directory`.
5. Run locally from the repo and open `/cotality-placement-qa/?nocache=prod`.
6. Test the three built-in samples: Reel 9:16, Feed video 3:4, Square post 1:1.
7. Test one real upload from `Z:/Job_Applications/_frames/`.
8. Check no console errors, no horizontal overflow at 360px, and keyboard access
   for the guide overlay swatches and disclosure.
9. Search for em dashes before commit.
10. Commit and push `main`; Railway deploys automatically.

## 3. Hard constraints (do not break)

- One self-contained HTML file. No frameworks, no build, no CDN imports, no
  external network references. Everything inline (CSS in one `<style>`, JS in one
  IIFE, favicon is an inline SVG data URI).
- No new dependencies. No backend for this page. No TypeScript, plain JS only.
- No localStorage or sessionStorage. State is in-memory only.
- No em dashes in code, comments, copy, or commits. En dashes only for numeric
  ranges.
- WCAG minded throughout: visible focus rings, aria-pressed on toggles, aria-live
  on status regions, prefers-reduced-motion respected, keyboard reachable controls.
- Real scraped Cotality frames (real faces) are never committed or published. The
  public samples are generated rights-safe avatar plates. TWK Everett is included
  only for this Cotality-specific artifact, not as a reusable public asset.

## 4. File anatomy

Order inside `index.html`:

1. `<head>`: meta, inline SVG favicon, one `<style>` block (tokens, then component
   CSS, then media queries).
2. `<body>`: skip link, `.topbar` (logo, stacked "Placement QA" plus proof text,
   compact Placement Bible link), `main.workspace` (left preview panel with local
   Format readout, right checklist panel, then reviewer note and summary panels).
3. One `<script>` IIFE with all logic.

The workspace is a two column grid that collapses to one column at 880px.

## 5. Data model

- `PRESETS` is the single source of truth for the three current placement masters:
  `reel` (9:16), `feed34` (3:4), and `square` (1:1). All three are generated
  from the AE rig constants, including per-side safe zones, exact card box,
  default centered headline, 28 percent chamfer, 40px padding, and the white
  triangle plus divider. The renderer also mirrors the JSX defaults for
  `TEXT GAP` (16px), `LINE WIDTH` (2px), `ALIGN LEFT` (off), and base headline
  size (`frame height * 0.045`). The small browser preview keeps the divider
  proportional to the rig, and a separate magnified detail crop proves the stroke
  is white without thickening the production frame.
  Each preset flows to the overlays, ratio check, scoring, and corrected render.
  `PRESET_ORDER` fixes their order. Do not hardcode format numbers elsewhere.
- `CHECKS` is the checklist, ten rows in order: `loaded`, `format`, `ratio`,
  `found`, `safe`, `maxw`, `anchor`, `contrast`, `align`, `mark`. Each row is
  `{ id, label }` plus optional `pending` (only `mark`, tagged "Optional").
  `STATE_LABEL` maps states to text: `idle` "Waiting", `pass`, `warn`, `fail`,
  `na` "N/A", `checking` "...".
- `state` holds `presetKey`, `imgLoaded`, natural dims, `detected` (the card box in
  percent), `alignResult`, `view` ("source" or "corrected"), `checks`, plate
  caches, and the manual `measure` box.

The checklist is fully tool driven. Every row is computed from the loaded image and
is read only. There are no manual pass or fail toggles. Do not reintroduce them.

## 6. Card detection (the critical input)

`detectCard()` returns the bounding box (in percent) of the on-screen card, which
is the single input every check measures against. It must be precise.

Approach: sample the frame to an offscreen canvas (W 320). For each brand color in
`CARD_COLORS` (`violet` matched by RGB distance, `dark` matched by any dark tone
`r<74 && g<70 && b<66`), compute per row the leftmost and rightmost matching pixel
and the match count. A "card row" is a wide, SOLID horizontal span (per row fill
ratio at or above 0.5), which separates the real card from scattered same tone
pixels like hair or shadow. The box is the LONGEST CONTIGUOUS BAND of card rows,
with robust percentile left and right edges (`pctl` at 0.15 and 0.85). Bands that
are too tall (over 50 percent of height) or too narrow are rejected. The widest
solid band wins.

History to avoid repeating: the earlier version counted any same tone pixel and set
edges from a global coverage threshold, so a dark lower third scrim would either
inflate the box with hair or, because of an over aggressive warm bias guard,
collapse to a small warm patch near the mark. Both are fixed. Do not add a warm
guard back.

`CARD_COLORS` entries keep an `rgb` field because `cardRgb()` uses it for the
contrast check.

If detection ever misses, the manual measurement overlay (`ov-drag`, drag and
resize, keyboard reachable) lets the reviewer place the box by hand, and
`evaluateMeasure()` scores it.

## 7. Scoring

- `scoreBox(box)` returns pass or warn for `safe` (inside the safe inset),
  `maxw` (within `cardMaxW`), and `anchor` (card center near `anchorPct`).
- `applyBoxScores(box)` is the single place that sets `found`, `safe`, `maxw`,
  `anchor`, and `contrast` from one box. `clearBoxScores()` sets them to warn or
  N/A when no card is found.
- Contrast is a real WCAG relative luminance ratio (`relLum`, `contrastRatio`)
  between the detected card color and white, so the "carries white text" row is a
  measured value, not a guess.

## 8. Headline alignment (Tier 2, geometric, no OCR)

`analyzeAlignment(box)` grades the `align` row from the headline's pixel geometry,
no character recognition. It samples the card region (with a vertical resolution
floor for short cards), thresholds near white glyph pixels, segments them into text
LINES (per line minimum left and maximum right edge, which is immune to per row
partial glyph noise), then classifies by margin VALUES, not variance alone, because
equal width centered lines also line up. Left aligned sits at the small padding,
centered has symmetric margins, right aligned hugs the right. A single line headline
falls back to a left versus right margin comparison. Low confidence returns `na`.

Known limitation: on a full width scrim with left text and a right side mark, the
mark's white pixels can skew the geometry to `warn`. Not yet handled. A future fix
would ignore an isolated right side white blob.

Tier 2b (reading the real headline words to retypeset the corrected panel) is not
built. It would need an OCR engine or a backend, which breaks the no dependency and
no backend constraints, so it is deferred pending Jason's call. The geometric
alignment audit does not need it.

## 9. Corrected render (always the current spec)

The "Corrected to spec" panel always renders the current standard card, regardless of
what the source frame did. It does not copy the source's colors or mark.

- `targetBox(box)` computes the on spec box for the current preset (width clamped to
  `cardMaxW`, centered horizontally, vertical center at `anchorPct`, clamped inside
  the safe inset).
- `renderCorrected(box)` paints the corrected plate and fills the "what changed"
  list from `whatChanged(box, targetBox(box))`.
- `paintPlate(canvasId, stageId, cardBox, headline, drawSafe)` draws a rights-safe
  presenter plate and composes the card with `drawCotalityCard`.
- `drawCotalityCard(ctx, boxPct, headline, CW, CH)` draws the violet chamfered card
  with a wrapped white headline and the spec mark (a thin divider line plus a small
  solid left flag). The brand mark dot is intentionally omitted, the system marks it
  optional.

The corrected view scores all placement rows as pass by construction, including
alignment (it is left aligned by construction).

## 10. Samples

`FIXTURES` holds one drift and one compliant entry per format, but the sample picker
shows one button per in-scope format: Reel 9:16, Feed video 3:4, and Square post
1:1. It loads that format's drift frame, because the drift versus compliant story
now lives in the two tiles, As uploaded shows the problem and Corrected to spec shows
the fix. `loadFixture` composes the card onto the format's avatar plate at the drift
box, so samples do not run `detectCard` (they set `state.detected` directly). The
loaded sample button shows a solid violet selected state, cleared on a real upload.

Samples are the reliable demo path. Real uploads run `detectCard` and are the "on
real content" proof.

## 11. Views and selection

Two views, `source` ("As uploaded") and `corrected` ("Corrected to spec"). Only two
distinct placements exist, so there are two states, not three panels.

- Each tile has a radio style select button, and the image tile itself is clickable
  (mouse affordance, the labeled button stays the keyboard control). The active
  button is solid violet fill. Selecting drives the checklist: source shows the
  detected drift scores, corrected re-scores against `targetBox` so every placement
  row goes green.
- `setView(view)` updates the selected tile, both per tile buttons, and the mobile
  switch buttons, then re-scores. `showViewSelectors(show)` toggles a `selectable`
  class on `.stage-wrap`. `clearView()` resets when no card.
- Mobile (at or below 880px): a segmented `.view-switch` at the top of the stage
  area shows, the per tile buttons hide, and only the selected stage renders (single
  preview). There are no landscape sample formats in the IG/FB QA scope.

## 12. Reveal animation and summary chip

- On each frame load, the checklist reveals row by row: every row shows a pulsing
  "..." (`checking`), then settles to its real state top to bottom at 110ms per row,
  about 1.1s total. `playReveal()` runs it, `cancelReveal()` settles instantly on a
  view toggle or a new load, and `prefers-reduced-motion` skips it. `setCheck` paints
  through `paintChip` so the reveal sequencer can own the chips while state stays
  correct.
- `updateStatusSummary()` renders a compact tally above the rows ("N Pass / N Warn /
  N N/A" with colored dots) and shows "Analyzing frame..." during the reveal.

## 13. Design tokens and overlay palette

- Current UI shell uses Cotality site tokens adapted for a dense internal QA
  surface: cream background `#f7efe2`, dark header `#1e1405`, light panels
  `#fffaf0` and `#f2eadf`, brand violet `#a805fb`, violet tint `#8805cb`, coral
  `#ff8e65`, sunray `#ffcd2e`, emerald `#339b62`, azure `#148def`, and magenta
  `#dd37d2`. Panels are squared, not clipped, because the clipped-corner stroke
  drew too much attention.
- Stroke tokens are explicit: chrome `1px`, corner `1px` if reintroduced, main
  overlays `2px`, secondary overlays `1.5px`, detected overlay `2.5px`, focus
  `2px`, status rail `4px`.
- Overlay guide palette, each guide is a distinct hue plus a distinct line style
  plus a dark halo plus a dark chip label (never color alone):
  - safe zone: emerald, dashed, on by default
  - card region: violet, solid with fill, on by default
  - detected card: sunray, solid, generated by detection
  - mark zone: azure, dashed, off by default
  - baseline: magenta, dotted, on by default
  - centerline: cream, thin solid, on by default
- Guide overlays live in a native disclosure. The header has six compact swatches
  that mirror the expanded toggle buttons without opening or closing the panel.
  Each swatch is keyboard reachable with `role="switch"` and synced
  `aria-checked`.
- Cotality brand facts: headline face is TWK Everett (included here only for this
  Cotality-specific artifact),
  eyebrow is IBM Plex Mono, brand violet `#a805fb`, ink `#1e1405`. White on violet
  holds AA at about 5.1 to 1, keep it fixed and do not route it through an adaptive
  token.

## 14. Responsive behavior

- Two column workspace, one column at or below 880px.
- Compact rhythm at or below 1400px (laptops): tighter gaps, panel padding, and
  checklist row height.
- After a frame loads, `body.loaded` preserves the top upload and checklist
  geometry to avoid visual jumps. The checklist summary row reserves space even
  before "Analyzing frame..." appears.
- Page body must never scroll sideways at 360px.

## 15. Verification

Serve the folder (any static server) and drive it with a browser. Playwright works.
Two gotchas learned the hard way:

- The browser caches this page hard. Append a changing query string
  (`?v=2`, `?nocache=1`) to force a fresh load, or you will test a stale build.
- To test real detection, upload a real frame. In this environment file uploads are
  sandboxed to the `Z:/Job_Applications` root, and the real frames are in
  `Z:/Job_Applications/_frames/`.

Before reporting done: confirm zero console errors, zero em dashes (grep for the
U+2014 character), no horizontal overflow at 360px, and that the three AE-master
samples plus a real upload behave.

## 16. Known limitations and backlog

- Alignment can read warn on a full width scrim with a right side mark (section 8).
- Tier 2b OCR for the real corrected headline is deferred (needs a dep or backend).
- Completed after the Codex space review: overlay toggles now live inside a
  compact native disclosure with an active-count summary. The compact swatches
  toggle overlays without opening or closing the disclosure. The controls remain
  keyboard reachable and the measurement hint appears only when that overlay is on.
- Completed after the Codex space review: the proof sentence moved into the top
  header under "Placement QA", the Bible link became a compact pill, and the Format
  readout moved into the Frame Preview panel.
- Real multi format frames for live upload: only 9:16 reels exist in `_frames`;
  3:4 feed and square would need a scrape or Jason to provide.
- YouTube and other 16:9 video examples show a separate landscape video system
  need: name plates, captions, exposure, and split-screen hierarchy need their own
  Bible and QA process. Do not mix those rules into this IG/FB page.

## 17. Figma reference

Jason is building a Figma Design file as a learning artifact, visual mirror, and
design-system reference:
`https://www.figma.com/design/dQk9dpA8rZQTAGjnTUZceQ/Cotality-Codex`. Treat it as
the visual reference for tokens, format frames, and guide overlays. Note the earlier
`figma-design-system-plan.md` flagged that a Figma Make URL is not writable by MCP;
this `/design/` URL is the correct editable file. Keep the tool's tokens and the
Figma in sync when either changes.

## 18. Do not break checklist

- Self-contained single file, no deps, no CDN, no backend, no storage, plain JS.
- Checklist stays tool driven and read only.
- `detectCard` stays a solid band detector, no warm guard.
- Corrected view stays the current spec, not a copy of the source.
- Overlays keep hue plus line style plus label plus halo, never color alone.
- Keep the Placement Bible pill, safe-zone green, Cotality light shell, overlay
  labels, line styles, and dark halos.
- No em dashes. Output the whole file when you deliver.
