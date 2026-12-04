# 8-World Voxel Art Benchmark (`AGENTS.md`)

An open-ended visual, spatial, and autonomous-execution benchmark inspired by the viral *Voxel Pagoda* prompt.

Each of the 8 subdirectories contains a short, unconstrained `prompt.md` designed to give a model **maximum creative freedom**. Your job as the agent is to build all 8 standalone voxel art worlds, verify that every scene renders cleanly in a real browser, assemble a high-resolution contact sheet showing all 8 worlds together, and produce X-ready MP4 showcase videos highlighting each creation's main features.

---

## Directory Structure

```text
.
├── README.md                   # Benchmark overview & quick start
├── AGENTS.md                   # This benchmark specification
├── index.html                  # Fixed gallery harness (do not overwrite — auto-loads generated scenes)
├── benchmark-stats.json        # Deliverable: model name, tokens, durations & voxel counts
├── contact-sheet.png           # Deliverable: 4x2 high-res overview grid of all 8 worlds
├── highlight-reel.mp4          # Deliverable (optional): 25-35s montage of all 8 worlds for X
├── medieval-castle/
│   ├── prompt.md               # Benchmark prompt (do not alter)
│   ├── index.html              # Deliverable: single-file voxel scene
│   └── showcase.mp4            # Deliverable: X-ready showcase video
├── mediterranean-harbor/
│   ├── prompt.md
│   ├── index.html
│   └── showcase.mp4
├── floating-sky-island/
│   ├── prompt.md
│   ├── index.html
│   └── showcase.mp4
├── pirate-cove/
│   ├── prompt.md
│   ├── index.html
│   └── showcase.mp4
├── jungle-temple/
│   ├── prompt.md
│   ├── index.html
│   └── showcase.mp4
├── treehouse-village/
│   ├── prompt.md
│   ├── index.html
│   └── showcase.mp4
├── cyberpunk-alley/
│   ├── prompt.md
│   ├── index.html
│   └── showcase.mp4
└── alpine-village/
    ├── prompt.md
    ├── index.html
    └── showcase.mp4
```

---

## Phase 1 — Build All 8 Voxel Art Scenes

For each of the 8 folders (`medieval-castle`, `mediterranean-harbor`, `floating-sky-island`, `pirate-cove`, `jungle-temple`, `treehouse-village`, `cyberpunk-alley`, `alpine-village`):

1. **Read `<folder>/prompt.md`** carefully. Do not modify `prompt.md`.
2. **Create `<folder>/index.html`** as a **single, completely self-contained HTML file** that anyone can paste into one `.html` file and open directly.
3. **Maximum creative freedom**:
   - You may use any web rendering library (e.g., Three.js via CDN, WebGL, WebGPU, Canvas) and any artistic style, palette, lighting, animation, or interactivity you choose.
   - Aim for high architectural variety, rich color harmony, atmospheric lighting, living animated details, and smooth interactive camera controls (orbit/zoom/pan).
   - Provide clean camera viewpoints or smooth auto-orbit and a way to hide UI overlays if helpful for cinematic recording.
4. **Verify every scene in a real browser**:
   - Serve the directory over HTTP and open each `<folder>/index.html` in a browser (e.g., Playwright / headless Chromium).
   - Confirm **zero console errors**, **zero uncaught page errors**, and a genuinely rendered, well-framed 3D voxel scene (no blank/black canvas, no broken CDN imports).

---

## Phase 2 — Create the Contact Sheet (`contact-sheet.png`)

Produce a single crisp, publication-ready contact sheet at the repository root:

- **File**: `contact-sheet.png`
- **Layout**: `4 × 2` landscape grid (recommended resolution: `3840 × 2160` or `2560 × 1440`, 16:9 friendly for X).
- **Per-tile presentation**:
  - Capture a clean, well-framed 16:9 hero screenshot of each scene with HUD/controls hidden so the artwork fills the frame.
  - Add a subtle, legible title label and creation stats for each tile (e.g., `01 · Medieval Castle`, rendered voxel count, output tokens used, and generation duration).
- **Header / Footer**:
  - Clean header banner naming the benchmark (`8-World Voxel Art Benchmark`), the **model name** used to generate the run, and aggregate totals (total voxels, total output tokens, total build time).
  - Dark neutral matte framing with thin consistent gutters so colors pop.
- **Stats File**:
  - Save structured per-scene metrics (model name, output tokens, duration, rendered voxels, file size) to `benchmark-stats.json` at the repository root.

---

## Phase 3 — Record X-Ready MP4 Showcase Videos

Produce a short, cinematic, X-ready showcase video for **each** of the 8 scenes, plus an optional combined montage:

- **Per-scene file**: `<folder>/showcase.mp4`
- **Duration**: `12–16 seconds` per scene.
- **Content & Pacing**:
  - Record smooth real-time motion directly from the rendered scene (orbiting camera, transitioning through key camera viewpoints and/or lighting/time-of-day moods, showcasing live animations like water, trains, ships, rain, clouds, or torches).
  - Highlight **3–4 main visual features** of that creation using clean, unobtrusive lower-third text overlays (timed to match what is on screen), along with the **model name** and per-scene creation stats (rendered voxels, output tokens, generation duration).
  - Hide raw scene UI buttons during recording so the video looks clean and studio-finished.
- **X (Twitter) Encoding Requirements**:
  - Container: MP4 (`.mp4`) with `-movflags +faststart`
  - Video Codec: H.264 (`libx264`), High/Main profile, pixel format `yuv420p` (critical for Safari/iOS/X playback compatibility)
  - Resolution: `1280×720` or `1920×1080` (16:9)
  - Frame rate: `30 fps` (smooth and crisp)
  - Target bitrate / CRF: `-crf 20` (clean gradients, sharp voxel edges, small upload size well under X limits)
- **Optional Combined Sizzle Reel**:
  - `highlight-reel.mp4` at the repository root (`25–35 seconds`, `16:9`, H.264 `yuv420p`): fast 3–4 second hero cuts from all 8 scenes with title cards, ideal as the lead video for an X post with individual `<folder>/showcase.mp4` clips in the thread.

---

## Completion Checklist

Before declaring the benchmark run complete, verify:

- [ ] All 8 `<folder>/index.html` files exist, are self-contained single HTML files, and load with zero runtime/console errors.
- [ ] `contact-sheet.png` exists, is visually inspected, and clearly shows all 8 worlds cleanly framed and labeled.
- [ ] All 8 `<folder>/showcase.mp4` files exist, play cleanly (`h264`, `yuv420p`, `faststart`), highlight key features, and have zero blank/corrupted frames.
- [ ] `highlight-reel.mp4` (if generated) plays cleanly and showcases all 8 worlds.
