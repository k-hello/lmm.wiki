# User flow

People can enter at three points. They do not have to follow a fixed order.

```mermaid
flowchart LR
  V[Video] --> P[Prepare: pick range, extract frames]
  P --> H[Paint by hand: print, paint, scan]
  H --> S[Scans or photos]
  S --> A
  subgraph A[Assemble]
    D[Detect and straighten] --> O[Order] --> T[Trim: video-style timeline] --> E[Export]
  end
  R[Ready frames] --> O
  E --> F[Numbered frames]
  E --> M[MP4, 1 to 25 fps]
  E -.-> K[8K, greyed out for now]
```

## Entry points

1. Video: Prepare picks the range and extracts frames to print.
2. Scans or photos: go straight to Assemble.
3. Ready frames: skip detection and start at Order.

## Rules every tool follows

- Cancel: Esc cancels any drag or operation in progress. A Back button returns to the previous view.
- Undo and redo (Ctrl+Z, Ctrl+Y) work in every view.
- Long operations show progress, a Cancel button, and the line "Processed on this computer. Nothing is uploaded."
- Before a long operation the app checks free disk space and warns before it starts (planned, v1.1).
- Projects autosave. There is no Save button. Updates never touch saved projects.

## Output sizes

Auto picks the smallest of 720, 1080, 1440 or 2160 that does not shrink the crops. 8K is shown but disabled until memory limits are checked.
