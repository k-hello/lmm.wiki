# Alignment research

Goal: after straightening, the printed frame should sit in the same place in every output frame, despite uneven cuts, a keystone (trapezoid) effect in the photo, fingers, and the cutting mat at the edges.

## What the photos look like

Portrait photos of a paper strip: the target frame is in the middle, with parts of the previous and next frames above and below. Some photos have fingers, hand-written numbers and white paint over the picture. The printed frame is landscape, shown rotated 90 degrees in the photo, about 16:9.

## Key decision: align the border, not the content

The footage pans and moves. Registering picture content frame to frame would cancel the motion the artist wants. So alignment uses the printed border (paper edge and print marks), with a smoothed reference path to avoid drift. Registering on content stays an optional mode for static shots only.

## First experiment (19 consecutive photos)

Method with OpenCV:
1. Flat-field and threshold the photo to find the non-paper region, pick the component nearest the centre.
2. Baseline: approximate the hull with a four-corner polygon.
3. Refined: fit a straight line to each side of the contour with a robust (Huber) line fit, ignore the outer 12 percent of each side near the corners, and intersect the four lines for sub-pixel corners.
4. Warp every photo to the same size and measure where the frame edges land (standard deviation across the 19 photos, in output pixels, at 720 px wide).

| Side | Polygon corners | Line-fit corners |
| --- | --- | --- |
| Left | 7.3 | 2.2 |
| Right | 8.7 | 0.6 |
| Top | 7.2 | 5.5 |
| Bottom | 5.1 | 0.4 |

Line fitting clearly helps on three sides. The top side is still noisy (about 5 px).

## Open problems

- Top and left edges are where fingers and the cutting mat touch the frame, so the mask is polluted there.
- The metric is a proxy: it measures the edges of the same kind of mask in the output, not a hand-labelled ground truth. A small hand-labelled set would be better.
- Only 19 photos from one session were tested.
- Neighbouring frames sometimes touch the target in the mask.

## Next steps

1. Reject mask pixels that look like skin or the mat colour before fitting.
2. Fit using only the sides with clean edges and infer the rest from the known aspect ratio.
3. Add an alignment strength knob (0 to 100 percent) so some natural wobble can stay.
4. Run OpenCV as WebAssembly in a worker and compare with the pure JavaScript pipeline for speed and size.
5. Move the prototype into the repo as a tested script.
