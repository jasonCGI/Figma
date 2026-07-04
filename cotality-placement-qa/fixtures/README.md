# Cotality Placement QA fixtures

Drop real, curated Cotality social/video frames here to power the tool's
"Sample frames" quick-load control. The control stays hidden until at least one
fixture is registered, so the tool works fully without them.

## Naming convention

`cotality-{channel}-{yyyy-mm-dd}-{format}.png`

Examples:

- `cotality-linkedin-2026-06-30-reel.png`
- `cotality-instagram-2026-06-30-square.png`
- `cotality-instagram-2026-06-30-carousel.png`
- `cotality-youtube-2026-06-30-lowerthird.png`

File names flow into the exported review summary, so keep them clean and dated.

## Expected set

At least one frame per format:

- 9:16 reel frame
- 1:1 feed post
- 4:5 carousel card
- 16:9 lower-third frame

Aim for one clearly compliant frame and one that fails a check, so the interview
walkthrough can show both a pass and a catch with one click each.

## Registering fixtures

Add each file to the `FIXTURES` array in `../index.html` (search for
`var FIXTURES = []`), for example:

```js
var FIXTURES = [
  { key: "reel",       file: "cotality-linkedin-2026-06-30-reel.png",       src: "fixtures/cotality-linkedin-2026-06-30-reel.png" },
  { key: "lowerthird", file: "cotality-youtube-2026-06-30-lowerthird.png",  src: "fixtures/cotality-youtube-2026-06-30-lowerthird.png" }
];
```

Do not commit fabricated placeholder Cotality content. Ship with the array empty
(sample control hidden) until real frames are available.
