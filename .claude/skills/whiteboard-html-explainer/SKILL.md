---
name: whiteboard-html-explainer
description: Build a fully animated, whiteboard-style explainer as ONE self-contained HTML file (inline CSS and JavaScript, canvas) that plays in a browser like a film. Adapted from the Lemo-Opuscar "Whiteboard Explainer" style (lemomo-ai/lemo-opuscar) for repositories that allow only md, txt and html and cannot run render pipelines. Use when asked for a whiteboard, dry-erase, hand-drawn or RSA-Animate-style explainer page.
---

# Whiteboard explainer, as a self-contained HTML page

Adapted from the **Whiteboard Explainer** style of [Lemo-Opuscar](https://github.com/lemomo-ai/lemo-opuscar) by Lemomo (style docs CC BY-NC 4.0, engine code MIT). The original renders an MP4 with Node, ffmpeg, Python, voice models and music. This adaptation keeps the style's look, motion and camera grammar and turns it into a page that draws itself live in the browser. Nothing is rendered offline, and no tools beyond a browser are needed.

## 0. Hard rules for the dark-factory repository

- The repository holds **md, txt and html only**. Do not add .js, .py, .sh, font files, images or any other asset to the repository. Everything (CSS, JavaScript, font data) goes **inline inside the one HTML file**.
- The page must be **self-contained**: no CDN, no Google Fonts link, no external script, image or font. It must work opened from disk and offline.
- Work on a branch and open a pull request. Do not push to main. If you are retrying an existing open PR, push new commits to that PR's branch.
- Never call the design done or proven. Label proposed material as proposed. Mark illustrative figures as illustrative.
- Follow the content source you were given (for the agent factory: `agent-factory/DESIGN.md` as amended by PR 14). Do not invent rules, numbers or approvals.
- Plain, precise wording. No sales language.

## 1. What "whiteboard style, fully animated" means

The original style in one paragraph: *an explainer drawn live on one glossy dry-erase board: single-line handwriting that is actually written stroke by stroke, floating markers with no hand, magnets that can move, an eraser that can rewind, and a camera that travels across the board instead of cutting.*

A page qualifies only if all of these hold:

1. **One physical board.** The whole explanation lives on one large board (for example 6000 × 3400 world units). Each idea has its own region. Earlier drawings stay on the board.
2. **The camera travels, it does not cut.** Scenes are camera moves between regions (pan, push, pull back, ride a line, whip). Never swap one full-screen scene for another with `display:none`.
3. **Everything is drawn by a marker, in stroke order.** Lines, boxes, arrows **and every letter** appear stroke by stroke, as a pen would write them. Text must not fade in, slide in or pop in.
4. **A floating marker is visible** at the point being drawn, with a cast shadow that grows when it lifts between strokes. No hand, no arm, no cursor.
5. **Marker look**: slightly wobbly strokes, circles that overlap past closure, rectangles drawn as separate strokes with small corner overshoot, ink that darkens where strokes overlap, faint ghost marks of an older lesson, and a soft glossy sheen.
6. **At most three marker colours**, each with one meaning held for the whole page.
7. **The ending pulls back** to show the whole board as one picture.
8. **Continuous playback** with play/pause, a scrubber, and chapter jumps. Captions carry the narration as on-screen text.

What does **not** qualify (this is what PR 15 did): separate scenes that cut between each other; SVG outlines revealed with `stroke-dashoffset`; text in a handwriting-style font that fades in; no marker; no camera.

## 2. Deliverable

- One file, `agent-factory-explainer.html` (or the name the task gives), at the repository root, linked from `README.md`.
- A page header with the title and a link to the related mockup page, the board (16:9, scales to the window), a caption line under the board, and a control bar.
- Inline `<script>` that contains the engine, the stroke font data and the film (board layout, timeline, camera, captions).

## 3. Engine to implement (plain JavaScript, canvas 2D, no libraries)

Everything is a function of timeline time `t` (seconds). Seeking to any `t` must reproduce exactly the same frame, so use seeded randomness only.

### 3.1 Strokes
- Represent every drawn thing as a **stroke**: a polyline of points plus colour, width and a seed.
- Shape helpers that return strokes:
  - `line(x0,y0,x1,y1)`
  - `poly(points)`, `curve(points)` (smooth with one Chaikin pass)
  - `circle(cx,cy,r)`: starts at an angle (about -2.2 rad) and goes **past** closure by about 0.2 rad
  - `rect(x,y,w,h)`: four separate strokes, each overshooting its corner by a few units
  - `arrow(x0,y0,x1,y1)`: shaft plus two short head strokes
  - `dashed(points)`: one short stroke per dash
  - `check()`, `cross()`: tick and X marks
  - `text(str,x,y,{h,align,color})`: see 3.2
- **Hand character**: resample points every ~0.6 × width. Add low-frequency wobble along the normal (a few units, long wavelength) plus a finer tremor. Vary width slightly along the stroke (pressure ramp at the start, small taper at the end). Use round caps and joins.
- **Ink**: alpha about 0.94, drawn with `globalCompositeOperation = 'multiply'` on the ink layer so overlaps darken. Widths: drawing 6–11 units, lettering about 13 % of cap height.
- **Dry marker**: optional speckle/streak texture subtracted from the ink layer (`destination-out`), fixed to board space, faded out when the camera is wide.

### 3.2 Handwriting in stroke order (required)
Use the single-line font **EMS Tech** (SIL Open Font License 1.1), supplied next to this skill as `assets/EMSTech.compact.txt`. Paste it inline as a JavaScript object.

Format: `glyphs[ch] = { w, s }`, where `w` is the advance width and `s` is a list of strokes; each stroke is a flat list `[x0, y0, x1, y1, ...]`. Coordinates are font units, **y points up**, baseline at 0, cap height about 677.

For each character, in reading order, and for each of its strokes, in order:
1. Scale by `k = h / 677`.
2. Centre on the glyph: `px = (x - w/2) * k`, `py = -y * k` (flip y).
3. Apply small per-glyph jitter: rotation ±0.035 rad, baseline shift ±3.5 % of h, scale ±3 %.
4. Place at the glyph position on the baseline `y`.
5. A stroke with a single point becomes a dot (draw a short segment), so periods and the dots on i and j stay visible.

Missing symbols: draw them yourself as strokes: `→` (shaft and head), `✓`, `×`, `−`, `≈`, `μ`. If a character is missing, never silently drop it.

Lettering sizes (world units, at zoom 1 on a 1920 × 1080 view): titles cap height 120–200, region headings 60–90, labels 30–70. Keep labels legible at the camera zoom used while they are read.

### 3.3 Timeline
- `draw(pen, strokes, t0, { by })`: schedule a list of strokes for one pen, starting at `t0` and **finishing by `by`**. Solve the speed so the group fits its window.
- Speed within a stroke follows a slow-fast-slow curve: `ease(u) = u - sin(2πu) / 2π × 0.8`.
- Durations (sped-up lesson, but stroke order always readable): a label 0.3–0.8 s, a heading about 1–1.5 s, a title about 3 s, a simple shape 0.4–1 s.
- Between strokes the pen **hops**: it lifts, and its shadow slides away and blurs; lift grows with distance. If the gap to its next stroke is over ~0.75 s, the pen flies off to park outside the frame and returns ~0.4 s before its next stroke.
- `erase(path, t0, dur)`: a felt eraser moves along a path at constant speed and removes a wide band at about 90 % strength, leaving a faint ghost.
- `move(magnet, ...)`: magnets are the only drawn objects allowed to move on the board (drop with a shrinking shadow, slide, lift off).
- Two pens may draw at once for a comparison.

### 3.4 The marker prop
- Draw a dry-erase marker in screen space or board space at the current pen tip: white barrel, a colour band and cap in the ink colour, felt nib touching the tip, tilted about 35–50°.
- Cast shadow offset down-right, larger and softer while lifted.
- Hide it when parked.

### 3.5 Board
- Warm white background with a very light gradient, faint scuffs.
- A few dozen **ghost marks** (old words, circles, arrows) at 5–10 % opacity in grey or pale blue.
- A soft diagonal **window sheen** (white, 10–16 %) that moves at about 0.35 × the camera speed.
- Optional: the aluminium frame, pen tray and wall, visible only when the final pull-back goes past the board edge.

### 3.6 Camera
- State: centre `(x, y)`, `zoom`, optional small `roll`. Apply with `setTransform`: translate to view centre, rotate, scale, translate by −centre.
- Keyframes `[t, x, y, zoom, roll, ease]`. Interpolate zoom in `1/zoom` so pushes feel like dollies. Ease in-out by default.
- Motion blur on fast moves is optional.

Camera vocabulary:

| Move | Meaning |
|---|---|
| Hold still | the viewer must read |
| Ride the line the pen is drawing | one idea leads to the next |
| Pan or track along a long diagram | sequence, time, a pipeline or journey |
| Whip to a new region after a pause | a new idea, a "but" |
| Return to an earlier region | callback, comparison |
| Pull back from a small drawing | scale, context |
| Pull back to the whole board | summary, the ending |

Rules: hold still whenever text is being read; never leave a label half cut by the frame edge; keep the bottom ~12 % of the frame clear of important drawing if captions are drawn over the board.

### 3.7 Colour
Three markers at most. Suggested set for this repository: dark ink `#23262c` for things and structure, blue `#2a5cb3` for process, evidence and signals, and one accent, red `#c8363a` or orange `#d97757`, for blocks, gates, failures and the thing that matters. Ghost marks stay neutral.

### 3.8 Sound (optional)
Marker sounds can be synthesised with the Web Audio API (filtered noise following stroke speed). Keep sound **off by default**, with a toggle, because browsers block autoplay audio. Never depend on sound to convey meaning.

## 4. Playback and controls

- A single clock drives the film. **Play/pause**, **restart**, a **scrubber** showing time, and **chapter buttons or dots** that seek to the start of each region.
- Keyboard: Space play/pause, ← → previous/next chapter, Home restart. Swipe on touch.
- Chapter links `#scene-N` seek to that chapter (keeps PR 15's links working).
- Autoplay: start paused on the first frame, or start playing only if allowed; never trap the viewer.
- **Captions**: show the current caption in a line under the board (plain text, readable, `aria-live="polite"`). Captions change on cue times. Each caption is a sentence or two from the source document.
- **Reduced motion** (`prefers-reduced-motion: reduce`): show the finished board pulled back to the full-board view, with no drawing animation; chapter buttons still move the camera instantly.
- Responsive: the board keeps 16:9 and fits the width; controls are at least 44 px tall.
- The canvas is scaled for device pixel ratio so strokes stay crisp.

## 5. Workflow

1. Read the content source and list the ideas in order. For the agent factory explainer, the eleven beats of PR 15 are a good chapter list: title; persona; journey and tasks; policy clauses and controls; ground truth and the three sets; release ladder L0–L4; separation of evidence, approval and enforcement; dispatch-time check; journey replay with a late fraud flag; still to build; close.
2. **Plan the board as a map.** Sketch on paper-in-text where each chapter's region sits on the big board, and how regions connect (a drawn line the camera can ride). Place callbacks near earlier regions.
3. Write the captions, one or two sentences per beat, faithful to the source.
4. Build the engine (sections 3.1–3.7), then the film: for each chapter, schedule the drawing, the marker moves and the camera keyframes, and cue the caption.
5. End with a pull-back to the whole board and a closing line written on the board.
6. **Check by rendering.** Open the page in a headless browser, seek to several times inside every chapter and to the final frame, and save screenshots. Look at them. Fix: text that appears all at once, cuts, labels clipped by the frame, overlapping labels, unreadable sizes, a missing marker, a blank board, console errors.
7. Check the file: no external URLs loaded (`http`/`https` in `src`, `href` to fonts or scripts), no separate asset files, no console errors, works offline.
8. Open or update the pull request and describe what the page shows and how it was checked. Say it is proposed, not proven.

## 6. Acceptance checklist

- [ ] One HTML file, all CSS, JS and font data inline; no network requests.
- [ ] One continuous board; the camera travels between regions; no scene cuts.
- [ ] Every letter is written stroke by stroke in handwriting order.
- [ ] Lines, boxes, arrows, ticks and crosses are drawn by a visible floating marker.
- [ ] Marker look: wobble, overlapping circles, overshooting corners, multiply ink, ghosts, sheen.
- [ ] Three marker colours at most, each with a consistent meaning.
- [ ] Play/pause, scrubber, chapters, keyboard, `#scene-N`, captions, reduced-motion fallback.
- [ ] Ends on a full-board pull-back.
- [ ] Content matches the source document; illustrative figures marked; nothing called done or proven.
- [ ] Screenshots of each chapter checked by eye.
