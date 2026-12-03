# Lara's Mixed Media - Frame Cropper Animation

Windows app (Electron, with a web build kept for tests) powered by digni.to. Branding lives in `brand.json` and is not final.

## What it does

A mixed-media stop-motion technique: video frames are printed on paper, painted by hand, then photographed or scanned. The app turns those photos into straightened, numbered frames, or an MP4 at about 8 fps (1 to 25 fps adjustable).

All processing happens on the user's computer. Photos are never uploaded.

## Pages

- [[User flow]] - how people move through the tools
- [[Tools and shortcuts]] - what each tool does and the keyboard shortcuts
- [[Architecture]] - how the code is organised, build and release
- [[Roadmap]] - milestones and what is not built yet
- [[Alignment research]] - notes from tests on real photos

## Design principles

- Young, Gen Z look: yellow accent, bento grid, cutting-mat background.
- Mostly icons, no numbered steps. Explanations live in the "?" help popover.
- Tools are independent: a user may arrive with scans, a video, or frames already straightened. The home screen is a seven-point star hub, not a wizard.
- Assemble is the main tool.
- Every operation can be cancelled, undone and backed out of.

## Where things live

- Issues: bugs and ideas from users (issue forms in `.github/ISSUE_TEMPLATE`).
- Milestones: one per release.
- Releases: installers, auto-updated through electron-updater.
- Landing page: https://k-hello.github.io/lmm/
