# Air-Draw Canvas

A single-file, zero-build webcam air-drawing web app powered by **MediaPipe Hands** and HTML5 Canvas.

## Features

- **Full-screen mirrored webcam feed** with a transparent drawing canvas layered on top.
- **Hand tracking (`maxNumHands: 1`)** with exponential smoothing on the index fingertip and palm center.
- **Floating dark-mode toolbar**:
  - Color swatches (Yellow, Cyan, Magenta, Green, Red, White) — click or hover your index finger to select.
  - Brush size slider (`2`–`28`).
  - Hand-skeleton overlay toggle (`ON` / `OFF`).
  - `Clear` and `Save PNG` buttons.
  - Live mode badge (`DRAW`, `ERASE`, `HOVER`, `SIZE`, `NO HAND`).

## Hand Gestures

| Gesture | Mode | Action |
|---|---|---|
| **Index finger UP only** | `DRAW` | Draw smooth continuous lines |
| **Closed fist** (all fingers curled) | `ERASE` | Erase with a palm-centered circular cursor |
| **2+ fingers UP** | `HOVER` | Move cursor without drawing (hover over colors to pick) |
| **OK / Pinch** (thumb & index pinching, other 3 fingers UP) | `SIZE` | Pinch closer to shrink, spread apart to enlarge pen size |

## Run Locally

Webcam access requires `localhost` or `HTTPS`:

```bash
python -m http.server 8000
```

Then open **http://localhost:8000** in your browser and allow camera access.

## Tech Stack

- Vanilla HTML, CSS, and JavaScript (`index.html`)
- [`@mediapipe/hands@0.4`](https://cdn.jsdelivr.net/npm/@mediapipe/hands@0.4/hands.js) via jsDelivr CDN
- Browser `getUserMedia` & Canvas 2D APIs
