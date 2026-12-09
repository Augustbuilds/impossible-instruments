---
name: impossible-instruments
description: Draw interactive 9:16 plates from an engraved catalogue of impossible machines — ruled frames, directional hatching, a tiny ink palette, two parts moving at different rates and a tap that makes the machine answer.
---

# Impossible Instruments

Each plate is a page from a catalogue of machines that cannot exist: a celestial orrery driven by a moth's wings, a press that prints the tide, an orchard of bells. It should look engraved and printed, then quietly come alive. Two parts of the mechanism move at different rates, and a tap makes the machine respond at once with a visible jolt and a chime.

## The look

- **A plate, not a poster.** A 540 × 960 canvas with a ruled frame: thin rules near the top, above the caption and at the foot. The series name sits top left in tracked monospace capitals (9 px, wide spacing) and the plate number top right in roman numerals. The plate title is set in Baskerville at about 56 px, with an italic subtitle under it and a small engraved emblem at the right.
- **Engraving.** Every tone is directional hatching clipped to its shape: parallel lines about 7 units apart at one angle per surface. Add stipple for skies, and ticked chart rings (a long tick every fifth) for dials and orbits. Use flat fills only for the darkest inks.
- **Paper.** A flat paper colour with a seeded grain overlay of black and white specks at very low alpha. Draw it over the artwork so the print sits in the paper.

## Palette

Four or five inks per plate, chosen as one family. The moth plate, for example, uses ink `#183b3b`, gold `#eecb8f`, cream `#f3e6b6` and coral `#ed8e67`. Each plate gets its own paper colour, and on dark plates the frame and type flip to the light ink. The page around the plates is a near-black green, `#141917`.

## Composition

Reserve the plate's middle for the instrument's full silhouette and its whole range of motion, so nothing clips at either extreme. The mechanism's pivot sits on the vertical centre line. Star fields, rings and rules fill the background evenly. Keep the bottom band clear for the caption.

## Motion

- One loop is 8 seconds. Drive everything from a phase `t` in [0, 1).
- **Two rates.** One part turns at the loop rate and another at twice or three times it, or on its own sine, so the machine never looks like a single rotating sprite.
- **Response.** A tap sets `response = 1`, which decays to zero over about 2.4 seconds. Feed it into the mechanism: extra spin, a swing, a flare of light.
- Paint at about 30 fps and stop drawing when the tab is hidden.

## Sound

Sound is off until the visitor turns it on. Each plate has a four-note chord. A tap plays it as soft sine strikes with exponential decay, staggered by about 90 ms. While playing, a quiet note sounds every 1.5 seconds.

## Build it

One self-contained HTML file: [source/index.html](source/index.html), built with Canvas 2D and no libraries.

- **Layers:** the static background and the front frame (rules and type) are each drawn once into cached canvases. Only the mechanism is redrawn each frame. Then the grain and the frame are composited on top.
- **Helpers:** `hatch(path, colour, step, angle)` clips to a Path2D and rules parallel lines. `chartRing` draws ticked dials and `skyStars` draws seeded stipple. `track` and `type` set the plate type.
- **Navigation:** a catalogue list of plates and a location hash per plate (`#moth-orrery`), so a link opens the right plate. Play/Pause and Sound buttons sit under the plate.
- **Resolution:** size the canvas backing store to the displayed size × devicePixelRatio, up to 1080 wide, in multiples of 9 so 9:16 stays exact.

## Before you ship

- Each plate works as a printed still before any motion.
- The full range of motion stays inside the frame.
- A tap answers within one frame, both visibly and audibly.
- No gradients stand in for hatching.
- Every plate opens directly from its link.

## Prompts

Deliver each plate as branded JSON with brand, author, flavour, title and prompt fields. Keep the flavour set to "Impossible Instruments" and give each new plate its own title. See [Moth Orrery](examples/moth-orrery/moth-orrery.json).
