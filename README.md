# Shatter

Neon arcade space-rock shooter built with Canvas 2D. Navigate a toroidal field, curve shots through a central gravity well, crack armored rocks, and use guided torpedoes.

## Run

`npm install` then `npm run dev` for development. Run `npm run build` to create the static production site in `dist/`; serve that folder with any static server.

## Controls

Arrow keys or WASD turn/thrust; Space fires; F fires a guided torpedo; P/Esc pauses; M mutes; backtick toggles the debug overlay. Menus use Up/Down and Enter/Space.

`window.__shatter` provides deterministic stepping, snapshots, injected input, and scenario setup for automation.
