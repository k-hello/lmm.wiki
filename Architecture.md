# Architecture

## Build

The app is a single HTML file built from `src/` by `scripts/build.js` in three modes: `web`, `desktop` and `site` (landing page). Output goes to `dist/`.

- `src/template.html`: page shell, CSS and markup.
- `src/core.js`: FrameCore, the detection pipeline (flat-field correction, Otsu threshold, morphology, connected components, convex hull, quad fit, homography warp). `warpQuad` supports negative inset (trim outward) and fills areas outside the photo with paper colour.
- `src/app.js`: Assemble: import, timeline, selection, undo and redo, knobs, preview, export. The code runs inside one IIFE, so tests drive it through the DOM.
- `src/prep.js`: views (`setView`), Prepare, Paint preview, the star hub animation.
- `src/projects.js`: projects and autosave (desktop files, IndexedDB on the web build), generated project names.
- `src/desktop.js`: desktop-only code: update footer, feedback buttons.
- `brand.json`: name, tagline and links, injected into the templates.

## Desktop shell

Electron 33 with a custom `lmm://app/` protocol and a preload script exposing `window.lmmDesktop`. The window is frameless (`titleBarStyle: hidden` with a 36 px title-bar overlay). The page scrolls inside the window, not the window itself. Zoom scales between 1 and 1.6 with the window size.

Saved projects live in the user-data folder, so installing an update never touches them.

## Release

1. Change `version` in `package.json`.
2. Tag `vX.Y.Z` and push the tag. `release.yml` builds the NSIS installer with electron-builder and attaches it to the GitHub Release.
3. Installed apps find the release through electron-updater, download in the background and install when the app closes.
4. `pages.yml` publishes `site/` to GitHub Pages on every push to `main` that touches `site/**`.

## Testing

No test runner is committed yet. Tests so far are Playwright scripts that load the built web file with synthetic frames, and an Electron run under xvfb for screenshots and the projects folder. Moving these into the repo is on the roadmap.

## Known gaps

- The installer, updater restart and title-bar buttons have not been tested on a real Windows machine.
- MP4 export is not covered by automated tests.
- HEIC conversion runs on the CPU in one thread.
