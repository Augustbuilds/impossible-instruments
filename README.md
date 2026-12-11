# Impossible Instruments

A design by [innocrafted codes](https://codes.innocrafted.com) · [@Augustbuilds](https://x.com/Augustbuilds).

Draw interactive mechanical illustrations that look like plates from an engraved instrument catalogue.

## Features

- Five engraved plates from a catalogue of impossible machines: Moth Orrery, Tidal Press, Bell Orchard, Rain Loom and Night Courier.
- Each plate is a printed page that comes alive: two parts of its mechanism move at different speeds on an 8-second loop.
- Tap a plate and the machine answers at once with an extra spin, swing or flare.
- Each plate has its own four-note chime. Sound starts off and is one click away.
- A catalogue list switches plates, and each plate has its own link (`#moth-orrery`).
- One HTML file, sharp on any screen, and it works offline.

## How it's made

- **Canvas 2D** in a single file, [source/index.html](source/index.html), with no libraries.
- The plate background and its frame (rules and type) are drawn once into cached layers. Only the mechanism is redrawn each frame, then a seeded paper grain is laid over it.
- Every tone is directional hatching clipped to its shape. Dials are ticked chart rings, and skies are seeded star stipple.
- Sound is synthesised with WebAudio: soft sine strikes with an exponential fade.

## Assets and licences

| Part | Source | Licence |
|---|---|---|
| Plates and code | Original | MIT |
| Type | Baskerville, falling back to Georgia, from your own device. Nothing is downloaded | — |
| Images, sounds | None. Everything is drawn and synthesised | — |

## Controls

| Input | Action |
|---|---|
| Tap or click the plate | The machine responds, and chimes if sound is on |
| ‹ › buttons, or → / ← | Previous or next plate |
| Space | Play or pause |
| **Sound** | Turn the chime on or off |
| Catalogue list | Jump to any plate |
| `#<plate>` in the URL | Open a plate directly |

To render any example to a video on your own machine, use [innocrafted-render](https://github.com/Augustbuilds/innocrafted-render): `node render.mjs ../impossible-instruments --list`.

## Use the skill

Give your coding assistant [SKILL.md](SKILL.md) when starting a scene. To use the flavour in a chat, copy the [example JSON](examples/moth-orrery/moth-orrery.json) and replace the title and scene with your idea.

## Five interactive plates

Open [the Canvas gallery](source/index.html) locally, or [play it live](https://codes.innocrafted.com/play/impossible-instruments/), and tap the instrument. Select Moth Orrery, Tidal Press, Bell Orchard, Rain Loom or Night Courier. Each plate has its own JSON prompt: [Moth Orrery](examples/moth-orrery/moth-orrery.json), [Tidal Press](examples/tidal-press/tidal-press.json), [Bell Orchard](examples/bell-orchard/bell-orchard.json), [Rain Loom](examples/rain-loom/rain-loom.json) and [Night Courier](examples/night-courier/night-courier.json).

## Contribute

To suggest a variation, open an issue with the scene title and a reference frame. For an example contribution, include the branded JSON, a small preview and any editable source you created.

[MIT licence](LICENSE)
