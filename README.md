# 8-World Voxel Art Benchmark

An open-ended visual, spatial, and autonomous-execution benchmark for AI coding agents — inspired by the viral *Voxel Pagoda* prompt.

## Why This Benchmark?

Single-prompt voxel tests immediately reveal dramatic differences in spatial reasoning, architectural proportion, color harmony, lighting, and first-shot code reliability. This repository scales that idea into a **repeatable 8-world autonomous benchmark**:

- **Maximum creative freedom:** Each of the 8 folders contains only a short, unconstrained 3-sentence `prompt.md`. No rigid tech specs, no asset packs, no hand-holding.
- **8 distinct creative challenges:** Tests architecture, terraced coastal terrain, true 3D suspended geometry, ships/caves, organic foliage vs. ruins, gnarled trees, neon emissives/reflections, and dusk atmosphere/animation.
- **End-to-end autonomous delivery:** Instructs the agent via [`AGENTS.md`](./AGENTS.md) to build all 8 single-file HTML worlds, verify zero runtime/console errors in a real browser, log creation metrics to `benchmark-stats.json`, generate a 4K `contact-sheet.png`, and record X-ready H.264 `showcase.mp4` videos.
- **Fixed viewer harness:** The root [`index.html`](./index.html) stays fixed as a ready-to-use interactive gallery that automatically loads every generated `<folder>/index.html`, displays stats from `benchmark-stats.json`, and links to the contact sheet and showcase clips.

---

## Quick Start — Run It With Any Coding Agent

1. Clone the repository:
   ```bash
   git clone <repo-url>
   cd <repo-dir>
   ```
2. Point your coding agent (Antigravity, Claude Code, Codex, Cursor, Windsurf, etc.) at [`AGENTS.md`](./AGENTS.md):
   ```text
   Read AGENTS.md and execute the full 8-World Voxel Art Benchmark from start to finish. Do not modify any prompt.md file or the root index.html harness.
   ```
3. Preview the generated worlds locally in the fixed gallery viewer:
   ```bash
   python3 -m http.server 8000
   # Open http://localhost:8000 in your browser
   ```

---

## The 8 Benchmark Worlds

| # | Folder | World | Primary Visual & Spatial Test | Prompt |
|---|---|---|---|---|
| 01 | `medieval-castle/` | **Medieval Castle** | Multi-tier stone architecture, moat, drawbridge & banners | [`prompt.md`](./medieval-castle/prompt.md) |
| 02 | `mediterranean-harbor/` | **Mediterranean Harbor** | Color harmony, dense cliffside packing, sea & lighthouse | [`prompt.md`](./mediterranean-harbor/prompt.md) |
| 03 | `floating-sky-island/` | **Floating Sky Island** | True 3D composition (underside roots/crystals), waterfalls & airship | [`prompt.md`](./floating-sky-island/prompt.md) |
| 04 | `pirate-cove/` | **Pirate Cove** | Organic island/beach + detailed moored galleon & hidden cave | [`prompt.md`](./pirate-cove/prompt.md) |
| 05 | `jungle-temple/` | **Jungle Temple** | Stepped pyramid geometry colliding with lush organic overgrowth | [`prompt.md`](./jungle-temple/prompt.md) |
| 06 | `treehouse-village/` | **Treehouse Village** | Non-boxy gnarled trees, catenary rope bridges & glowing flora | [`prompt.md`](./treehouse-village/prompt.md) |
| 07 | `cyberpunk-alley/` | **Cyberpunk Alley** | Emissive neon signage, rain, wet reflections & vertical density | [`prompt.md`](./cyberpunk-alley/prompt.md) |
| 08 | `alpine-village/` | **Alpine Village** | Warm-vs-cool dusk lighting, snow peaks & animated viaduct train | [`prompt.md`](./alpine-village/prompt.md) |

---

## Repository Layout

```text
.
├── README.md                   # Benchmark overview & quick start
├── AGENTS.md                   # Autonomous agent instructions & deliverables spec
├── index.html                  # Fixed interactive gallery viewer (do not alter)
├── benchmark-stats.json        # Generated: model name, voxels, tokens & timings
├── contact-sheet.png           # Generated: 4×2 4K overview grid
├── highlight-reel.mp4          # Generated (optional): combined montage for X
└── <world-name>/
    ├── prompt.md               # Fixed 3-sentence benchmark prompt (do not alter)
    ├── index.html              # Generated: standalone single-file voxel world
    └── showcase.mp4            # Generated: 12–16s X-ready feature showcase
```
