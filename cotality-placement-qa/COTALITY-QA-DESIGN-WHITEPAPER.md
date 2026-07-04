# Cotality Placement QA Design Whitepaper

## Executive Summary

Cotality Placement QA is a practical production review tool for social placement
frames. It grew from a visual audit: similar Cotality social assets showed card
placement drift, inconsistent alignment, and guide ambiguity before export. The
tool turns that observation into a repeatable QA workflow.

The current HTML tool is the operational placement bible for this case study.
Figma is the visual mirror and design-system record. The AE rig provides the
original motion geometry. The live page validates exported frames and shows the
corrected result.

Core story:

`I noticed concrete placement drift, turned the rules into a visible QA system,
and built a practical handoff tool before my first interview.`

## System Purpose

The design system exists to answer one production question:

`Is this social placement frame ready to export?`

The answer is not left to taste. The tool checks a frame against locked placement
rules, detects the visible card, compares it with format-specific geometry, and
renders a corrected version using the current standard.

The system reduces three common risks:

1. Layout drift across similar social assets.
2. Accessibility gaps in overlays, status states, and contrast language.
3. Ambiguous handoff between design, After Effects, and final web QA.

## Source Of Truth Model

The workflow is intentionally layered:

1. HTML QA tool: current operational spec and live validation surface.
2. Figma Design file: visual mirror, token map, reusable guide components, and
   example documentation.
3. AE rig: original motion geometry and template defaults.
4. Historical Placement Bible: reference context for how the system began.

This is important because the tool has evolved beyond the earlier static Bible.
The current spec now lives in the HTML implementation and should be mirrored back
to Figma when tokens, overlays, format geometry, or checklist language change.

## Formats In Scope

The QA system covers exactly three IG and FB social formats:

| Format | Ratio | Master Size | Purpose |
| --- | --- | --- | --- |
| Reel | 9:16 | 1080 by 1920 | Vertical social video |
| Feed video | 3:4 | 1080 by 1440 | Feed social video |
| Square post | 1:1 | 1080 by 1080 | Square social post |

Static carousel layouts and YouTube or webinar landscape video are separate
systems. They should not be added as selectable formats in this tool without a
separate placement bible and process pass.

## Placement Geometry

Each format has a locked placement system:

- A format frame with a known ratio.
- A safe zone that constrains the card and optional mark.
- A card region anchored near the lower third.
- A maximum card width.
- A chamfered violet card with a white divider and left flag.
- Headline text with consistent padding and alignment rules.

The corrected view always renders the current standard. It does not preserve the
source frame's drift, color errors, or incidental mark placement. This makes the
tool useful in review: the left side shows what came in, and the right side shows
what should ship.

## Figma Design System Capture

The Figma side should document the production system as reusable parts rather
than a one-off screenshot.

Recommended pages:

1. `Cover`
2. `Foundations`
3. `Social Formats`
4. `Guide Overlays`
5. `Placement Examples`
6. `QA Tool Mapping`

Recommended components:

| Component | Variants | Purpose |
| --- | --- | --- |
| `Format Frame` | Reel 9:16, Feed 3:4, Square 1:1 | Shows the locked frame, card region, and guide overlays |
| `Guide Label` | Safe zone, card region, detected card, mark, baseline, centerline | Gives every overlay a readable label and dark halo |
| `QA Status Chip` | Pass, warn, fail, review, N/A | Mirrors the live checklist language |
| `Placement Example Pair` | Drift, corrected | Shows before and after placement evidence |
| `Overlay Toggle` | On, off, hover, focus | Mirrors the guide control behavior in the live tool |

The goal is parity: a designer should be able to look at Figma and understand
the exact same system that the HTML tool validates.

## Captured Figma Inventory

The current Figma package has reached `phase4` in `figma-state.json`.

Built pages:

| Page | Node |
| --- | --- |
| Cover | `0:1` |
| Foundations | `4:2` |
| Social Formats | `4:3` |
| Guide Overlays | `4:4` |
| Placement Examples | `4:5` |
| QA Tool Mapping | `4:6` |

Tracked frames:

| Frame | Node |
| --- | --- |
| Cover | `4:7` |
| Foundations | `5:2` |
| Placement Examples | `8:2` |
| QA Tool Mapping | `9:2` |
| Live HTML Refinement | `21:2` |
| AE Rig Scope Sync | `24:2` |

Component sets:

| Component Set | Node |
| --- | --- |
| Guide Label | `6:17` |
| Format Frame | `7:49` |
| QA Status Chip | `11:13` |
| Guide Overlay | `12:97` |

Validation snapshot:

| Item | Count |
| --- | ---: |
| Variables | 31 |
| Text styles | 5 |
| Effect styles | 1 |
| Component sets | 4 |
| Missing scopes | 0 |
| Missing WEB syntax entries | 0 |

Completed build phases include token foundations, guide labels, format frames,
status chips, guide overlays, placement examples, QA mapping, production token
sync, accessibility notes, overlay disclosure sync, and AE rig social-scope sync.

## Figma Captures

These captures were exported from the editable Figma Design file and stored in
`whitepaper-assets/` so the whitepaper remains readable outside Figma.

![Figma Foundations](whitepaper-assets/figma-foundations.png)

Foundations captures the token, type, component, and accessibility basis for the
tool.

![Figma Placement Examples](whitepaper-assets/figma-placement-examples.png)

Placement Examples documents the drift versus corrected story that makes the
tool easy to explain.

![Figma QA Tool Mapping](whitepaper-assets/figma-qa-tool-mapping.png)

QA Tool Mapping connects Figma concepts to the live implementation.

![Figma Live HTML Refinement](whitepaper-assets/figma-live-html-refinement.png)

Live HTML Refinement records the small production adjustments made after the
browser polish pass.

## Token System

The visual palette comes from Cotality's public brand language and the QA
overlay needs of the tool.

Core shell tokens:

| Token | Value | Use |
| --- | --- | --- |
| `brand/ink` | `#1e1405` | Header, primary text, dark UI surfaces |
| `brand/cream` | `#f7efe2` | Page background |
| `brand/panel` | `#fffaf0` | Main panels |
| `brand/panelAlt` | `#f2eadf` | Secondary panels and control wells |
| `brand/violet` | `#a805fb` | Primary action, card color, selected states |
| `brand/violetTint` | `#8805cb` | Hover or active violet |
| `brand/coral` | `#ff8e65` | Brand accent |
| `brand/sunray` | `#ffcd2e` | Warning and detected-card language |
| `brand/emerald` | `#339b62` | Pass and safe zone |
| `brand/azure` | `#148def` | Mark zone |
| `brand/magenta` | `#dd37d2` | Baseline and supporting guide color |

Overlay tokens:

| Token | Value | Use |
| --- | --- | --- |
| `qa/zone/safe` | `#339b62` | Safe zone outline |
| `qa/zone/card` | `#a805fb` | Approved card region |
| `qa/zone/detected` | `#ffcd2e` | Detected or measured card |
| `qa/zone/mark` | `#148def` | Optional mark zone |
| `qa/zone/baseline` | `#dd37d2` | Text baseline |
| `qa/zone/centerline` | `#f7efe2` | Centerline |
| `qa/zone/halo` | `rgba(30,20,5,0.86)` | Label backing and guide halo |

Status tokens:

| Token | Value | Use |
| --- | --- | --- |
| `qa/status/pass` | `#339b62` | Passing checklist state |
| `qa/status/warn` | `#8a6500` | Warning checklist state on light surfaces |
| `qa/status/fail` | `#b4233a` | Failing checklist state |
| `qa/status/review` | `#817564` | Waiting, optional, or neutral state |

## Overlay Language

The overlays must never rely on color alone. Each overlay uses a distinct
combination of hue, line style, label, and halo.

| Overlay | Visual Treatment | Default |
| --- | --- | --- |
| Safe zone | Green dashed outline with label | On |
| Card region | Violet solid outline with low-opacity fill | On |
| Centerline | Thin cream vertical line | On |
| Baseline | Magenta dotted line | On |
| Mark zone | Blue dashed box | Off |
| Measurement overlay | Violet interactive box | Off |

The compact swatches in the guide disclosure are not decorative. They are
controls. Each swatch mirrors an expanded toggle, exposes its selected state,
and toggles without opening or closing the disclosure.

## Checklist Model

The checklist is read only and tool driven. There are no manual pass or fail
toggles.

Rows:

1. Image loaded
2. Format detected from ratio
3. Matches the format ratio
4. Placement card detected
5. Card stays inside the safe zone
6. Card size matches the preset
7. Card anchor matches the preset
8. Card color carries white text
9. Headline alignment follows the preset
10. Mark sits in the approved zone

The optional mark row can be N/A. The rest of the checklist should explain the
state of the loaded frame and the selected view. When the corrected view is
selected, placement rows pass by construction because the tool renders the
current spec.

## Accessibility And 508 Capture

The design system treats accessibility as part of the visual language, not a
late pass.

Requirements:

- Visible focus rings on all interactive controls.
- Status chips include text, not color alone.
- Overlays include hue, line style, label, and halo.
- Controls expose selected state through button state or switch state.
- The guide disclosure works by keyboard.
- Compact swatches are keyboard reachable.
- Contrast language is measured against white text, not guessed.
- Motion respects reduced-motion preferences.
- Layout avoids horizontal overflow at 360px.

The white divider and triangle on the violet placement card should stay true to
the AE rig. If a browser preview makes the divider read pink because of
subpixel blending, document the magnified detail crop rather than thickening the
production stroke.

## Drift Evidence

The audit found useful evidence patterns:

- Similar 9:16 source footage made horizontal and vertical card drift visible.
- Dark caption cards had a different width and placement rhythm from headline
  cards.
- Some mark treatments appeared inside card corners, while others floated
  outside the approved zone.
- Text alignment and padding were not locked across visually related assets.
- YouTube examples exposed a separate process gap for landscape video, but that
  system is intentionally out of scope for this social QA tool.

This evidence matters in the interview story because it shows practical noticing:
the issue was not theoretical, it was visible in real production material.

## Live Tool Mapping

The whitepaper should stay tied to implementation.

| Figma Concept | HTML Implementation |
| --- | --- |
| Format frames | `PRESETS` and `PRESET_ORDER` |
| Guide overlays | Overlay toggles, swatches, and canvas drawing helpers |
| Corrected example | `targetBox`, `renderCorrected`, and `drawCotalityCard` |
| Checklist rows | `CHECKS`, `STATE_LABEL`, and scoring functions |
| Status chips | Checklist row states and summary counts |
| Accessibility behavior | ARIA labels, focus styles, reduced-motion branch |

When the HTML changes, update this mapping. When Figma changes, confirm the HTML
still matches before calling it production guidance.

## Production Handoff Rules

- Keep the tool static: one HTML file, local assets, no framework, no backend.
- Do not publish real scraped frames with faces.
- Keep TWK Everett only for this Cotality-specific artifact.
- Keep the three-format social scope unless a separate system is created.
- Keep the checklist read only.
- Keep overlays accessible without color alone.
- Keep Figma and the live HTML synchronized.

## Recommended Additional Whitepaper Assets

The current package already includes Figma captures for Foundations, Placement
Examples, QA Tool Mapping, and Live HTML Refinement. To make this fully
portfolio-ready, add:

1. One screenshot of the three format frames.
2. One screenshot of the guide overlay components.
3. One live tool screenshot with the checklist in a mixed pass and warn state.
4. One close crop of the placement card divider and flag to document the AE spec.

These can become the basis for a public `cotality-placement-qa-whitepaper.html`
page if the project needs a more editorial presentation later.

## Current Links

- Live QA tool: `https://cardonalab.dev/cotality-placement-qa/`
- Historical Bible reference: `https://cardonalab.dev/cotality-bible/`
- Figma Design file: `https://www.figma.com/design/dQk9dpA8rZQTAGjnTUZceQ/Cotality-Codex`
- Production repo path: `cardona-ct-lab/static/cotality-placement-qa/`
