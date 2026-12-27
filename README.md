# Paper Cranes of Sunset Lane

An original, playable Three.js anime town prototype built for Riyan Ghouri.

Golden hour on a cozy shopping street: toon-shaded shops with striped
awnings and glowing windows, cherry trees with falling petals, power lines,
a glowing vending machine, lantern strings, birds circling the clock tower
landmark at the end of the lane — and the townsfolk who live there.

## The townsfolk

Walk up to anyone to hear what they have to say:

- **Mina** — bakery shopkeeper; waves at you and hints where a crane drifted
- **Aoi** — strolls the sidewalk with her shopping bag
- **Grandpa Jo** — on his bench with his cane, watching the lane
- **Ren** — a kid chasing his ball around the crosswalk
- **Sora** — reading outside the stationery shop
- **Mochi** — the lane cat, patrolling near the tower

When the bell rings at dusk, everyone stops and turns to watch the lanterns.

## The mystery (3–5 minutes)

Three paper cranes have blown away from the clock tower. Find the glowing
cranes hidden around the street; when you have all three, the tower bell
rings, the lanterns light up with golden sparkles, the sky shifts to dusk,
the gate opens — walk to the gate to finish.

## Controls

- **Desktop:** drag mouse to look, `W A S D` / arrow keys to walk, `E` to take a crane
- **Phone:** left virtual joystick to walk, drag to look, `TAKE` button

## Tech

Single `index.html`, Three.js via CDN, procedural geometry only (no external
models, images, or audio files — chimes/bell are generated with WebAudio).
Toon shading with a gradient map, one shadow-casting sun, canvas-generated
ground/awning/sign textures, inverted-hull outlines on hero objects and
characters. Pixel ratio is capped for mobile performance.

All content is original. Inspired only by general game-design ideas
(landmark in the first frame, phone-readable silhouettes, one strange
interaction, a visible change on the return route).
