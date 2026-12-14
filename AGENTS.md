# agents.md — Project instructions & living notes

> **STANDING INSTRUCTION FOR AI AGENTS:** This file is the project's living memory across sessions.
> Whenever you add a feature, change behavior, or fix something, update this file in the same change.
> Remove or rewrite notes that are no longer true — never leave stale information behind.
> Keep it concise: current facts and decisions, not a diary. Read it before doing anything else in this project.

## Project overview

`index.html` — a self-contained interactive particle sandbox ("NEBULA"). Single HTML file, no
dependencies, no build step. Built collaboratively with the user in OpenCode, started 2026-12-11.
The user enjoys flashy, playful visuals; iterate on cool-factor and physics feel.

- **Repo:** `github.com/Ludecan/gravitational_field` (SSH remote, branch `main`)
- **Visibility:** PUBLIC since 2026-12-13 — GitHub Pages on the free plan only serves public
  repos, and the whole point of the demo link is shareability.
- **Live (GitHub Pages):** https://ludecan.github.io/gravitational_field/
- **Local home:** `C:\workspace\ludecan\gravitational_field` — moved here 2026-12-13 from the
  OneDrive "Proyecto predeterminado" folder. The app file was `nebula.html` until v15; renamed to
  `index.html` so the GitHub Pages root URL serves it. The sibling QUASAR language app lives in
  the old folder (`app-idiomas/`) with its own notes.

## How to run & test

- Open in the OpenCode in-app browser: `tools.browser.tabs.open({ path: "index.html" })`
  (session cwd = repo folder), or open `index.html` in any browser — no server needed.
- Verify changes: check `tools.browser.console({ level: "error" })` is empty, and read
  `document.getElementById('stats').textContent` (FPS / particles / planets).
- Automated interaction tests: dispatch synthetic `PointerEvent`s on `#c` (bubbles: true).
  NOTE: clicking ON an existing planet = drag intent, not placement — by design.
- Debug hook: `window.NEBULA` exposes `planets`, `particles`, `state`, `addPlanet`, `clearPlanets`, `setTheme`.

## Current features (index.html)

- **Particles**: rainbow-by-default theme; hue follows velocity direction + time drift.
  Themes: rainbow (default), aurora, fire, matrix, ice (`t` cycles). Twinkle, trails, speed-based glow.
- **Mouse gravity well**: attract / repel / vortex / black hole modes. Hold mouse = 2× force. Click = burst.
- **Planets (gravity wells)**: planet mode (`p`) — **left-click** empty space places the selected
  type, drag moves, right-click ON an existing planet destroys. 🧹 button clears all.
  2 seeded attractors on init/reset.
- **Orbital physics** (see tuning below): particles spawn in orbit, placing a planet captures nearby
  particles, orbits slowly decay, surface contact = accretion + respawn at edge.
- **Extras**: ✨ constellation lines (spatial-grid, key `c`), 🎤 audio-reactive mic mode (key `m`,
  bass→shockwaves/force boost, mids→hue shift, treble→size, spectrum bars), 🛰 autopilot (**off by
  default** so orbits stay calm; when enabled, idle well drifts on a Lissajous path), 📸 PNG export
  (key `s`), ✦ burst, reset, toasts, FPS stats.
- **Seven field types** (shared by cursor well AND planets, keys 1-7 in the active mode): Attract,
  Repel, Vortex, Black hole, **Pulsar** (radial `sin(t·0.004+phase)` push/pull), **Freeze** (velocity
  drag `-v·0.12·ff·pForce` inside `r·4`), **Ring** (shepherd, see tuning below).
- **Bottom dock (v10, restacked v13)**: full-width fixed-height bar in THREE rows: (1) context toggle
  [🪐 Planets | 🌀 Mouse mode] — planet mode is the DEFAULT since v16 — + the matching type-button
  row (keys 1-7 badges as corner keycaps);
  (2) ALL five sliders — Field force, **Planet gravity** (the `pForce` multiplier on every planet
  field incl. orbital velocities; always visible, was hidden in planet mode until v13), Particles,
  Speed, Trails; (3) utils + theme dots. Rows flex-wrap as a safety valve on narrow windows and the
  dock/canvas height adapts automatically. ☰ button (and `h`) hides the dock; **canvas/physics
  height excludes the dock** (`H = innerHeight - dockH`), so particles never enter the control area.
- **Planet mode (default since v16)**: left-click places the selected type, drag moves, right-click
  ON a planet destroys. The old "Force field" mode was renamed **Mouse mode** in v16 (same cursor
  well, same seven types). Themes moved off the number keys → `t` cycles them.
- **Control hints (v9)**: every button, slider row, and theme dot carries a `data-tip` attribute;
  CSS `[data-tip]:hover::after` renders a tooltip to the right of the control. 21 hints total.
  The keyboard cheat-sheet lives INSIDE the dock as its own row (v17, 2 lines) — it used to be a
  floating top-right overlay that ate screen space.
- **Sliders (v9 semantics)**: Particles is a LIVE population control (raising spawns orbiting dust
  immediately, lowering trims the tail — not just a spawn cap). Speed/force unchanged. **Trails is
  persistence, not fade**: `fade = max((1 - trail)·0.5, 0.004)`, default 0.76 (matches old fade 0.12
  look) so higher = longer tails, matching the label.
- **Keys**: space pause · h menu · 1–7 field/planet type in the ACTIVE mode · t theme cycle ·
  b black hole · c lines · m mic · s save · p toggle planet ↔ mouse mode.

## Physics tuning (current values — keep in sync with code)

**Force model:** planets apply an acceleration field `a = PG·m·pForce/(d² + r²·1.2)` toward (or, for
repulsors, away from) the planet — inverse-square with softening, shaped per type by `typeForce()`
(attract/repel/vortex/blackhole/pulsar/freeze/ring). Particles are unit-mass test
particles (mass cancels in gravitational acceleration; only planet mass matters). Fields SUPERPOSE
linearly as vectors: the loop sums every planet's independent contribution, so N attractors + M
repulsors give the exact vector sum (verified empirically in v8).

- Planet gravity constant `PG = 2600`; mass `m = r / 18` (ALL types now, positive — direction comes
  from the type shape, not a signed mass). The **Planet gravity** slider (id `pforce`, 0–3, default 1)
  multiplies every planet field AND the circular-velocity formulas — it IS the live gravity dial.
  Mass history: r/13 → r/16 → r/18 (user felt attractors grabbed dust too hard); circular velocities
  derive from the same m, so orbits stay circular automatically. If orbits still feel grabby, the
  next knob is damping (0.9995), not PG or mass.
- Circular velocity is computed under the SOFTENED law incl. pForce: `v = sqrt(PG·m·pForce·d/(d² + r²·1.2))`
  — used by spawn, capture, and assist, so spawned orbits are exactly circular under the actual field.
- Spawn: near-circular tangential velocity `v_circ × (0.92–1.08)` (±0.08 noise) around the nearest
  ORBIT-CAPABLE planet (`attract` or `ring`), no distance cap. Other types never capture.
- **Ring shepherd (v10)**: a force term can't collapse angular momentum onto the ring radius, so the
  shepherd works in POSITION space: project the particle onto its personal shell radius
  `Rt = r·2.6·p.ro` (p.ro = 0.82–1.18 per-particle jitter → band not hairline; gate reach `R·4`),
  at 20%/frame, AND cancel its radial velocity (leftover radial drift from a previous orbit around
  another planet would fight the projection and stall the shell at an offset — that exact bug cost
  hours in v10 development), plus tangential circularization `vc = sqrt(s·d)` at 5%/frame.
  The cursor's Ring mode uses the same nudge+cancel at R=150.
- **Pulsar**: radial accel `s·sin(t·0.004 + phase)` (alternates push/pull); planets get random phase.
- **Freeze**: velocity drag `-v·0.12·ff·pForce`, `ff = max(0, 1 − d/(r·4))` — stalls orbits inside
  the field; verified inert at pForce 0, near-zero speed inside at 1.
- `addPlanet` capture: radius 300 px, velocity **BLENDED** with the particle's existing velocity —
  quadratic falloff `(1 − d/300)²` from surface (≈full capture) to capture edge (≈untouched) — so
  orbits around OTHER planets survive a mid-screen placement (v14; before v14 the velocity was FULLY
  replaced, which wiped the existing system whenever a planet landed mid-screen). Controlled test:
  clean-orbit ratio around the original planet stays ≥ baseline after placement, and the new planet
  gets its own clean ring (0.87 clean within 120px).
- **Orbital assist field**: unbound particles (`v² > 2·vc²`) within `ASSIST_R = 300` px get blended
  toward circular orbit velocity at constant rate `ASSIST_K = 0.06`/frame, keeping their spin
  direction. (The rate is constant, not ramped — a `(1 − d/R)` ramp vanished at the zone edge and
  let fast flybys punch through.) Bound orbits are untouched → slow decay + accretion still work.
- Damping: `0.9995` when planets exist (orbits last ~30–60 s before accretion), `0.985` without.
- Surface contact (`d < r + 2`) = accretion: particle respawns at a random screen edge WITH orbital
  velocity (so recycled particles join the rings). No bouncing.
- **Screen containment**: soft ramp repulsion inside `EDGE_MARGIN = 90` px (`EDGE_K = 0.2`, grows
  outside the border) as the approach decelerator, PLUS **hard walls**: position clamped to the
  viewport and outward velocity component zeroed (particles slide along walls, never leave).
  `respawnEdge` places particles 2px INSIDE the border (frame order: clamp runs before accretion,
  so spawning outside would leak one frame). ±400px failsafe is vestigial. Bursts at edges bounce back.
- Speed cap 14 px/frame (sim-velocity units). Mouse well default force 0.5 (slider −3…3). Seed planets:
  r=28 @(0.32W, 0.42H) hue 195, r=18 @(0.70W, 0.60H) hue 320.
- **Speed slider = true time multiplier (v7+)**: forces and assist blend scale by `s`, damping uses
  `k^s`, displacement is `v·s`. Orbital velocities (spawn/capture/assist target) are s-independent, so
  circular orbits work at ANY speed setting. History: v1–v6 scaled only displacement — at low settings
  (user's preferred 0.1) particles had 1/√s of the required orbital velocity and plunged straight in
  ("no circular orbits" complaint). If you touch integration, keep the s-scaling consistent.
- **Speed dial rescale (v11)**: slider shows integers 1–100 = sim speed × 200 (100 = 0.5× max,
  20 = 0.1× favorite, 1 = 0.005× near-frozen). `state.speed` stays in SIM units — only the slider
  layer converts (`speed = value/200`). Default 20 (0.1×).
- Design note: the black-hole MODE looks good to the user because its swirl term keeps injecting
  tangential velocity. Planets achieve circling via orbital velocities + the assist field — don't add
  continuous swirl to planets, it would fight the "orbits slowly collapse" requirement.

## Known gotchas

- Seeded planets are positioned from viewport size at load time; after large resizes they can look
  mispositioned (Reset re-seeds). The in-app browser viewport may differ momentarily during load.
- `spawn()` is called for bursts too — keep burst velocities explosive; only non-burst spawns get orbits.
- Theme object shape: `{ a, b, bg, rainbow? }` — rainbow themes need special-casing for links/shockwaves.
- In planet mode, right-click within 40px of an existing planet destroys it; right-click on empty
  space does nothing. `window.NEBULA.addPlanet` signature: `(x, y, r?, hue?, type?)` where type is one
  of the 7 TYPES ids (default = current planet type).
- **file:// caching**: the in-app browser serves stale inline scripts after edits — ALWAYS reload with
  `ignoreCache: true` when verifying physics changes, or you'll debug ghost behavior from old code.
- Background tabs throttle rAF to ~1 FPS: any measurement taken with the tab unfocused (FPS, motion
  traces) is garbage. Focus the tab (`tools.browser.tabs.focus`) before physics tests.
- The dock occupies the bottom `dock.offsetHeight` px: `H = innerHeight − dockH` feeds EVERYTHING
  (walls, edges, spawns, autopilot Lissajous, spectrum bars). If you change dock layout, resize()
  handles it automatically — don't hardcode heights.
- Git identity is set REPO-LOCAL only (`Pablo Alfaro` / noreply email) — don't touch global git config.
- Pages is served from branch `main`, folder `/` (index.html at repo root). If you rename the entry
  file, the Pages URL breaks.

## Changelog

- 2026-12-11 v1: particle sandbox (canvas, themes, trails, force modes, autopilot).
- 2026-12-11 v2: black hole mode, audio-reactive mic, constellation lines, PNG export, shockwaves.
- 2026-12-11 v3: rainbow default theme; planets as gravity wells (place/drag/destroy, orbit physics,
  surface bounce); `window.NEBULA` debug hook.
- 2026-12-11 v4: orbital retune per user feedback — weaker planet gravity, orbital spawn/capture
  velocities, slow orbit decay (damping 0.999), surface accretion instead of bounce, softer mouse
  default force, autopilot off by default. agents.md created.
- 2026-12-12 v5: physics rebalance — PG 700→2600, mouse default force 1.0→0.5 (mouse well was
  dominating orbits), near-circular orbit distribution 0.92–1.08, orbital velocity with no range cap.
  Repulsor planets: right-click places a repelling planet (red, rotating dashed ring, m = -(r/8));
  right-click on a planet still destroys it. Seed planets enlarged (28/18).
- 2026-12-12 v6: orbital assist field (live diagnostics showed flyby debris at ~5× vc never orbiting:
  unbound particles within 300px now circularize); softened circular-velocity formula everywhere
  (spawn/capture/assist) for exactly-circular orbits; capture widened to 300px with full velocity
  replacement; edge-respawned particles get orbital velocity; damping 0.999→0.9995; toroidal wrap
  replaced by soft screen-edge repulsion (90px margin, failsafe beyond ±400px).
- 2026-12-12 v7: speed slider is now a true time multiplier (forces·s, damping k^s, assist blend·s).
  Fixes the user's core complaint: at their preferred speed 0.1 particles previously had √10× too
  little orbital velocity and plunged; now circular orbits are correct at every speed setting.
- 2026-12-12 v8: hard viewport walls (clamp position + zero outward velocity; soft edge zone kept as
  the approach decelerator, ±400px failsafe now vestigial). Gravity superposition verified
  empirically: attractor+repulsor net acceleration ≈ 47% of attractor alone, matching the analytic
  vector sum (0.4748 expected).
- 2026-12-12 v9: control audit + hints. Particles slider now spawns/trims live (was a dead cap).
  Trails slider un-inverted (was fade alpha, so "higher" meant shorter tails; now persistence with
  default 0.76 ≡ old fade 0.12). `data-tip` hover tooltips added to all 21 controls. Verified:
  count 1500→400 live, trail direction correct, 145 FPS, zero console errors.
- 2026-12-12 v10: big UI/physics overhaul. Bottom dock (fixed height, full width) with context
  toggle [Force field | Planets], 7 field types (added Pulsar/Freeze/Ring) shared by cursor well and
  planets with per-context force sliders (Field force / Planet force pForce), keys 1-7 pick type in
  active mode, themes moved to `t`, ☰/h hides dock and canvas expands to full height (world excludes
  dock). Planet mode: click places selected type, drag moves, R-click destroys. Ring shepherd
  position-projection + radial-velocity cancel forms crisp dust bands. Verified: ring band ~640
  particles at shell, freeze inert at pForce 0, pulsar radial sign flips, place/drag/destroy, dock
  resize 678↔766px, 165 FPS, zero console errors.
- 2026-12-12 v11: speed slider rescaled to a 1–100 dial (shown number = sim speed × 200;
  100 = 0.5× max, 20 = 0.1×, 1 = 0.005×). Default moved to 20 (0.1×) to match the user's
  preferred slow-mo. state.speed still in sim units; only the slider layer converts.
- 2026-12-12 v12: planet mass lightened twice (r/13 → r/16 → r/18) after the user felt attractors
  grabbed dust too hard; circular velocities derive from m so orbits stay circular. "Planet force"
  slider relabeled **Planet gravity** and re-tipped as the live gravity dial.
- 2026-12-12 v13: dock restacked into 3 rows (types / sliders / utils) after the user's window
  shrank to 912px and the one-row layout clipped the Planet gravity slider off-screen; both force
  sliders now always visible (gravity was hidden behind planet mode). Type-button key hints became
  corner keycap stickers. Verified: all rows fit at 912px, dock 110px, canvas 656px.
- 2026-12-12 v14: placement capture BLENDED instead of replaced — user reported that dropping a
  planet mid-screen destroyed the orbits of the existing planets (the old code fully overwrote the
  velocity of every particle within 300px). Now the new orbital velocity is mixed in with weight
  (1−d/300)², so local dust joins the new planet while distant orbits persist. Verified with a
  treatment/control experiment (fresh reloads, identical waits): original planet's clean-orbit
  ratio 0.77/0.62 → 0.90/0.91 after placement (control drifts to 0.73/0.49), new planet's own
  neighborhood 0.87 clean. Side note: consecutive addPlanet calls within 300px of each other still
  interfere (B's capture blends A's fresh dust) — harmless in normal use since init seeds planets
  BEFORE spawning particles, but keep it in mind when scripting tests.
- 2026-12-13 v15: project moved out of the OneDrive "Proyecto predeterminado" folder into its own
  git repo at `C:\workspace\ludecan\gravitational_field` (remote
  `git@github.com:Ludecan/gravitational_field.git`, branch `main`), deployed via GitHub Pages at
  https://ludecan.github.io/gravitational_field/ (URL also in README.md). `nebula.html` renamed to
  `index.html` so the Pages root serves the app; this file moved into the repo as AGENTS.md.
  QUASAR (language app, `app-idiomas/`) stays in the old folder with its own notes. Repo made
  PUBLIC the same day so GitHub Pages (free plan) can serve it; git identity is repo-local only
  and `core.sshCommand` points at Windows OpenSSH because the passphrase-protected key lives in
  the Windows ssh-agent, which Git's bundled MSYS ssh cannot reach.
- 2026-12-14 v16: context toggle reordered + renamed — **🪐 Planets** is the first button AND the
  default on load (was: force field first, mouse context default), and "Force field" was renamed
  **Mouse mode** everywhere (button label, tooltip, toast, on-screen hints). `setContext()` gained
  a `silent` flag so boot can sync the default context (cursor, rows) without firing a toast.
  GitHub Pages verified LIVE 2026-12-13 at https://ludecan.github.io/gravitational_field/
  (user made the repo public + enabled Pages from main/root).
- 2026-12-14 v17: rebrand pass — header "Nebula" → **Gravity Field** (also `<title>`), subtitle →
  "Particle gravity field simulation" (single line, "built live in OpenCode" dropped); keyboard
  cheat-sheet moved from the floating top-right `.hint` overlay INTO the dock as a fourth row
  (2 lines; dock grows ~30px and `dockH()` feeds the new height to the canvas automatically);
  autopilot button is now synced from `state.autopilot` EVERY FRAME (lockstep) — the user saw the
  AUTOPILOT badge with the button off, which a direct `state.autopilot` write (tests/console)
  can desync; per-frame toggle makes badge/button divergence impossible.
- 2026-12-14 v18: removed the AUTOPILOT pill beside the title (the button's active state is enough
  feedback) — span, its `.badge` CSS, and all three JS references (step-loop toggle, setAuto hide,
  lockstep comment) deleted together so nothing null-throws; the per-frame button lockstep stays.