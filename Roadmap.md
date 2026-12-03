# Roadmap

One GitHub milestone per release. Status here may lag behind the milestones and issues, which are the source of truth.

## v1.0.4 Controls, projects and trim

- Esc cancels drags, Back button, Ctrl+Z and Ctrl+Y everywhere.
- YouTube-style timeline shortcuts, select all with counter, reverse order, rotate selection or all.
- Output size picker with 8K greyed out.
- Projects with autosave, generated names, rename, delete.
- Trim as a video-editor panel.
- Smooth preview: buffer of lighter frames with a quality control (Auto, Full, 1/2, 1/3, 1/4). Export always uses full resolution.

## v1.0.5 Frame alignment (OpenCV)

Sub-pixel corner refinement and frame-border registration, with an alignment strength knob. See [[Alignment research]].

## v1.1 Safety and performance

- Cancel button and a "Processed on this computer" line on import, export and video encoding.
- Disk-space check before long operations, with a warning before it is too late.
- Hardware acceleration where available: GPU for warping through WebGL or WebGPU (works on Intel, AMD and NVIDIA), hardware video encoding (NVENC, AMF, Quick Sync) with CPU fallback, parallel workers for HEIC conversion and detection.
- A Performance panel showing the detected GPU, encoder and core count, with a speed test.
- Update check every 6 hours, not only at launch.

## v1.2 Feedback and usage stats

- Anonymous, minimal usage statistics and crash reports, with a first-run notice and an on/off switch.
- A feedback route that does not need a GitHub account.
- Privacy note on the site.

## Ideas not scheduled

- Archive detection (.zip, .rar, .7z) with an unzip prompt.
- Continuity checks between neighbouring frames.
- Context menu on frames.
- Remember the last folder, resume a session.
- Accessibility review of the whole app against WCAG 2.1 AA.
- Real Paint tool (rotoscopy).
- 8K export, once memory limits are known.
