# Cotality Placement QA Figma Design System Plan

## Current MCP Status

Figma connector is active in Codex, but the supplied project URL is a Figma Make file:

`https://www.figma.com/make/iJ1qWzVwh49O5zSkOXZpBH/Cotality?t=gFbqbtyUnhBc4aVg-0`

Figma MCP rejected this file type for `use_figma` and library inspection. MCP writes require a supported Figma Design, FigJam, or Slides file. For this workflow, duplicate or export the Make work into a normal Figma Design file, then use that `/design/` URL as the editable source.

## Interview Story

Core message:

`I noticed concrete placement drift, turned the rules into a visible QA system, and built a practical handoff tool before my first interview.`

Workflow narrative:

1. Figma is the visual source of truth.
2. The Placement Bible explains the rules.
3. The AE template applies the fix.
4. The QA tool validates output.

## V1 Scope

Build these first:

1. Social format frames.
2. Guide overlays.
3. Color tokens.
4. Drift vs corrected examples.

Do not build a broad marketing page. This is a production review station and design-system scaffold.

## Format Frames

### Reel, 9:16

- Size: 1080 by 1920.
- Safe zone: top 220px, bottom 450px, sides 35px, from `MASTER_9x16`.
- Card box: x 35px, y 1115px, width 1010px, height 355px.
- Card anchor: AE rig lower third.
- Text alignment: centered by default. `ALIGN LEFT` is a deliberate series-level toggle.
- Card details: 28 percent chamfer, 40px padding, solid white triangle, 2px divider.

### Square Post, 1:1

- Size: 1080 by 1080.
- Safe zone: top 43px, bottom 65px, sides 35px, from `MASTER_1x1`.
- Card box: x 35px, y 815px, width 1010px, height 200px.
- Card anchor: AE rig lower third.
- Text alignment: centered by default. `ALIGN LEFT` is a deliberate series-level toggle.
- Card details: 28 percent chamfer, 40px padding, solid white triangle, 2px divider.

### Static Carousel, Out Of Scope

- Out of scope for this motion QA page.
- This belongs to the static social-card system, not the AE lower-third rig.

### Out Of Scope

- 16:9 YouTube or webinar video is a separate landscape video system, not a
  selectable format in this AE motion QA tool.

## Guide Overlay Tokens

Use these as Figma color variables and match the QA tool CSS names with WEB code syntax.

| Token | Value | Scope | Use |
| --- | --- | --- | --- |
| `qa/zone/safe` | `#3ddc84` | Stroke, shape fill | Safe zone outline |
| `qa/zone/card` | `#a805fb` | Stroke, shape fill | Approved card region |
| `qa/zone/detected` | `#f7b32b` | Stroke, shape fill | Detected or questionable card |
| `qa/zone/mark` | `#00d7ff` | Stroke, shape fill | Mark zone |
| `qa/zone/baseline` | `#ffd84d` | Stroke | Baseline |
| `qa/zone/centerline` | `#ede9df` | Stroke, text fill | Centerline and neutral guide text |
| `qa/zone/halo` | `rgba(0,0,0,0.72)` | Effect or shape fill | Label backing and guide halo |
| `qa/status/pass` | `#35d6a0` | Text fill, stroke | Pass state |
| `qa/status/warn` | `#f7b32b` | Text fill, stroke | Warn state |
| `qa/status/fail` | `#ff6f7d` | Text fill, stroke | Fail state |
| `qa/status/review` | `#ada593` | Text fill, stroke | Review state |

## Guide Styles

Each guide must survive without color alone.

| Guide | Color Token | Line Style | Label |
| --- | --- | --- | --- |
| Safe zone | `qa/zone/safe` | Dashed outline | `Safe zone` |
| Approved card region | `qa/zone/card` | Solid outline with low-opacity fill | `Card region` |
| Detected card | `qa/zone/detected` | Solid outline | `Detected card` |
| Mark zone | `qa/zone/mark` | Short dashed box | `Mark` |
| Baseline | `qa/zone/baseline` | Dotted horizontal line | `Baseline` |
| Centerline | `qa/zone/centerline` | Thin solid line | `Centerline` |

## Component Candidates

Create these as local Figma components after tokens exist:

1. `Format Frame`
   - Variants: `Format=Reel 9:16`, `Feed 3:4`, `Square 1:1`.
   - Expose booleans for safe zone, centerline, baseline, card region, mark zone, and detected card.

2. `Guide Label`
   - Variants: safe zone, card region, detected card, mark, baseline, centerline.
   - Includes label text, halo backing, and token-bound stroke.

3. `QA Status Chip`
   - Variants: pass, warn, fail, review.
   - Text label is always visible.

4. `Placement Example Pair`
   - Variants: drift, corrected.
   - Contains image slot, guide overlay, and a concise note.

## Drift Signals From Contact Sheet

The local contact sheet shows useful evidence for the first example set:

- Purple headline cards shift horizontally and vertically across similar 9:16 source frames.
- Dark caption cards use a different width and placement rhythm than headline cards.
- Some mark treatments appear inside card corners while others sit outside or read as floating.
- Text alignment and card padding are not visibly locked across the set.
- Similar source footage exposes the drift because the subject and background remain stable.

## Corrected Example Rules

Corrected examples should show:

- Card inside safe zone.
- Card width at or below the format maximum.
- Card anchored to the format rule.
- Left-aligned text with consistent padding.
- Mark inside the approved zone.
- Overlay labels visible on light, dark, teal, and violet imagery.

## Figma Page Plan

Create or update these pages in the Design file:

1. `Cover`
2. `Foundations`
3. `Social Formats`
4. `Guide Overlays`
5. `Placement Examples`
6. `QA Tool Mapping`

## Production Sync Notes

The production HTML handoff now supersedes the older Make plan for implementation behavior and accessibility language.

- HTML wins for `PRESETS`, `CHECKS`, corrected view scoring, mobile selection, and the read-only checklist.
- Figma wins for reusable visual language, overlay component naming, and token documentation.
- The safe zone token is green `#3ddc84`, not violet. This matches safe-area convention and avoids relying on brand violet for multiple guide meanings.
- WCAG and 508 language is part of the system: overlays use hue, line style, label, and halo, and status chips always include visible text.
- App-shell tokens now mirror the live page: `--bg`, `--header-bg`, `--panel`, `--panel-2`, `--line`, `--line-soft`, `--text`, `--muted`, `--dim`, `--violet`, `--violet-soft`, and `--focus`.
- Guide overlay controls in the live HTML now use a compact native disclosure with an active-count summary.

## First MCP Build Steps After A Design URL Exists

1. Inspect pages, variables, styles, and components.
2. Create `Cotality Placement QA` variable collection if none exists.
3. Add guide and status color variables with WEB code syntax matching the QA tool CSS variables.
4. Create guide label component.
5. Create 9:16 `Format Frame` first.
6. Build one drift vs corrected pair from the contact sheet.
7. Validate with metadata and screenshot before adding the other formats.

## Editable Design File

The editable Figma Design file is:

`https://www.figma.com/design/dQk9dpA8rZQTAGjnTUZceQ/Cotality-Codex`

The earlier Figma Make URL remains useful as reference only. MCP writes target the Design file.
