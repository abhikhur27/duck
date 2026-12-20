# duck

A 3D pond drawn entirely in ASCII: feed the mallard, move the frog, or skip a stone. [Play it at abhikhur.com/duck](https://abhikhur.com/duck).

![A mallard and a frog on the shore of the ASCII pond](./assets/pond-card.png)

## Run locally

From the repository root:

```sh
python -m http.server 8000
```

Open [localhost:8000](http://localhost:8000). No install, build step, or API key. To host your own copy, serve this directory as static files. On GitHub Pages, choose the root of `main` as the source. To run the simulation tests with Node.js 20+, use `npm test`.

## Controls

Click, tap, or press a key to enter. Press **M** at the opening screen to start silently.

| | Mouse or keyboard | Touch |
| --- | --- | --- |
| Duck and frog | Click either to hear it; drag to lift and release. **Space** quacks; **C** croaks. | Tap or drag either animal. |
| Food and water | Click shore to drop grain (**F** drops it near the duck). Click water for ripples; flick or press **P** to skip a stone. | Tap shore or water; swipe across water to skip. |
| Camera | Right-drag or use the arrow keys to orbit; scroll to zoom. | Drag with two fingers to orbit; pinch to zoom. |
| Weather and sky | **R** toggles rain; **S** cycles normal, fast, and paused sky. | Tap **[R]** or **[S]**. |
| Sound and display | **M** mutes all sound; **B** toggles music only. **V** switches glyph density; **H** opens help. | Use **[M]**, **[V]**, or **[H]** along the bottom edge. |

## How it works

- **Drawing:** [renderer.js](pond/renderer.js) casts one camera ray per character cell. Each cell keeps the closest surface, its object ID, and its glyph. A second pass compares neighbors to pick silhouette strokes, then draws characters from a cached monospace atlas onto a black canvas.
- **Animals:** [field.js](pond/field.js) blends ellipsoids into a signed distance field. Rays that miss the animal’s bounding box skip it; the rest march to its surface. The bill, eyes, feet, and wings can move independently. [brain.js](pond/brain.js) and [physics.js](pond/physics.js) run at a fixed 90 Hz, separate from drawing.
- **Light:** [sky.js](pond/sky.js) moves the sun and moon on opposite arcs. Their direction sets the highlights, shadows, and reflection across the pond; night brings stars and fireflies.
- **Sound:** [audio.js](pond/audio.js) uses Web Audio oscillators, filters, and noise to make the quacks, croaks, rain, and quiet chords. There are no audio files to fetch.

Released under the [MIT License](LICENSE).
