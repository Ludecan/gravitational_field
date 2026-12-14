# NEBULA — interactive gravitational particle sandbox 🪐

**Live demo:** https://ludecan.github.io/gravitational_field/

A self-contained interactive particle sandbox: hundreds of glowing dust particles orbit gravity
wells you place, stir, and destroy — all in **one HTML file**, zero dependencies, zero build step.
Open it and play.

![NEBULA](https://img.shields.io/badge/single--file-no_build-8b5cf6) ![no deps](https://img.shields.io/badge/dependencies-none-22c55e)

## What you can do

- **Stir the void** — the cursor is a movable gravity well. Drag to stir, hold for 2× force,
  click for an explosive burst.
- **Seven field types** — Attract · Repel · Vortex · Black hole · Pulsar (breathing push/pull) ·
  Freeze (time-dilation drag) · Ring (shepherds passing dust into a glowing band).
- **Place planets** — switch to planet mode and drop planets of any type: left-click places,
  drag moves, right-click on a planet destroys it. Attractors and rings capture nearby dust into
  orbits that slowly decay and accrete; repulsors push dust away.
- **Watch orbits form** — particles spawn in near-circular orbits; new planets *blend* into
  existing systems instead of wiping them out (transfer streams and all).
- **Make it yours** — 5 color themes (rainbow default), trail length, live particle count,
  a 1–100 time dial (slow-mo to fast), constellation lines, audio-reactive mic mode,
  autopilot drift, PNG export.

## Controls

| Key | Action |
|---|---|
| `space` | pause / resume |
| `h` | hide / show the control dock |
| `1`–`7` | pick field type (force-field or planet mode) |
| `p` | toggle planet mode |
| `t` | cycle color theme |
| `b` | black hole mode |
| `c` | constellation lines |
| `m` | audio-reactive mic mode |
| `s` | save PNG |

The bottom dock holds everything else: force sliders, particle/speed/trail sliders, themes,
and utilities. Hover any control for a tooltip.

## Run it locally

No server, no install — just open `index.html` in any modern browser:

```
# or serve it if you prefer
python -m http.server 8000
# → http://localhost:8000/index.html
```

## For developers

The whole app is `index.html` (inline CSS + JS, ~50 KB). Tuning constants, physics design notes,
and the full changelog live in [`AGENTS.md`](AGENTS.md) — it's the project's living memory,
including the empirical tests behind each physics decision.

## Deployment

GitHub Pages, served from branch `main` at the repo root:
**https://ludecan.github.io/gravitational_field/**

---

Built collaboratively with [OpenCode](https://opencode.ai) · started 2026-12-11