# Uncross the Lines

Version 1.2.0 — an unofficial HTML5 adaptation of Planarity (2005), published with permission from original developer John Tantalo.

Move vertices until no edges cross. Each level generates a new planar graph; completion awards a time-dependent bonus.

Source code: https://github.com/evvadim/uncross-the-lines

## Run

Open `index.html` in a modern browser or serve it using any static web server. No build step, dependencies, or backend are required.

## Controls

- Drag a vertex to move it; drag an edge to move its two endpoints together.
- Hover to highlight connected vertices and edges. After releasing a vertex or edge, its connected vertices and edges stay highlighted while the pointer remains over it. When the pointer leaves, the highlight remains for one second, then fades over 250 ms. On touchscreens, the countdown starts on release. Returning before the fade ends resets the countdown. Hover remains immediate and takes precedence over the fading highlight.
- Drag a vertex or edge against the boundary for 500 ms to expand the canvas automatically. The view zooms out around a point opposite the pointer, opening space in the direction of movement.
- Press Z or select Fit to center and fit the entire graph in the playing area. Shuffle and new levels reset the canvas scale.
- Hold Space to temporarily magnify the view by 2.5× around the pointer; automatic expansion is disabled while Space is held. Press P to pause or resume.
- The game pauses when inactive for 30 seconds or when the window loses focus.
- Progress, local high scores and theme preferences are stored in the browser. Reset Progress clears level progress but preserves high scores.
- Choose Auto, Light or Dark theme. The SVG tab icon follows the selected theme in browsers that support it.

## Icons

The tab icons are embedded in `index.html`, so gameplay and the tab icon do not require external assets. The standalone SVG and ICO files and Apple touch icons are provided for static hosting. The 192 and 512 px PNG icons are available for future PWA support; no manifest or service worker is included.

## Credits and license

Original game: John Tantalo. Original concept: Mary Radcliffe. Original website: https://planarity.net/.

HTML5 adaptation using JavaScript and SVG, 2026. Adapted with permission from John Tantalo and released under the MIT License (see `LICENSE`). This license applies to the adaptation, not the original SWF. This project is not affiliated with the original authors.
