# GlyphDrift

A text + physics library for the browser — lets you do freeflow, physics-driven things with text (not just static typography), plus a small test project built on top of it.

## Inspiration

Inspired by a demo seen on an Awwwards/Codrops-style showcase: a boat sailing on a body of water made of text, where the "water" is actually text characters. Dragging the mouse stirs the text-water into waves, and the boat has physics that let it interact with those waves the way a real boat would react to real water.

The exact source demo hasn't been pinned down yet (searched Awwwards, Codrops, CodePen, GitHub without a match) — will update this section with the real link and its libraries once found.

## Likely building blocks (placeholder, pending the real reference)

- A 2D physics engine for the buoyancy/wave interaction (e.g. **Matter.js**).
- Canvas/WebGL for rendering large numbers of text glyphs as the "fluid" (e.g. plain Canvas2D, or **Three.js** / **OGL** if going the WebGL route).

## Status

Early concept — no code yet.
