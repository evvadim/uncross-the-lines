# Uncross the Lines

Version 1.0.0 — an unofficial HTML5 adaptation of Planarity (2005), published with permission from original developer John Tantalo.

Move vertices until no edges cross. Each level generates a new planar graph; completion awards a time-dependent bonus.

Source code: https://github.com/evvadim/uncross-the-lines

## Run

Open `index.html` in a modern browser or serve it using any static web server. No build step, dependencies, or backend are required.

## Controls

- Drag a vertex to move it; drag an edge to move its two endpoints together.
- Hover to highlight connected vertices and edges. After release, the connected vertices and edges remain highlighted for one second, then fade over 250 ms. Hover remains immediate and takes precedence over the fading highlight.
- Hold Space to zoom around the pointer; press P to pause or resume.
- The game pauses when inactive for 30 seconds or when the window loses focus.
- Progress, local high scores and theme preferences are stored in the browser. Reset Progress clears level progress but preserves high scores.
- Choose Auto, Light or Dark theme.

## Credits and license

Original game: John Tantalo. Original concept: Mary Radcliffe. Original website: https://planarity.net/.

HTML5 adaptation using JavaScript and SVG, 2026. Adapted with permission from John Tantalo and released under the MIT License (see `LICENSE`). This license applies to the adaptation, not the original SWF. This project is not affiliated with the original authors.
