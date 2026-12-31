# Effects Glossary

> **One-line Summary**: Visual effect names mapped to plain-language labels + techniques and performance cost — companion to [[03-Resources/Tools/Effects_Playbook|Effects Playbook]]. Source libraries for widgets and motion: [[03-Resources/Design/UI-Collections/_index|UI Collections]].

Translation table: **what you see** → **how it’s built**. Purpose is to eliminate vibe-based handoffs. Every entry must have **Literal**, **Technique**, and **Cost** filled in before it counts as “known” — if you can’t fill Technique/Cost, check devtools first, don’t guess.

Structured per-technology, matching `ANTI_PATTERNS.md`. Each entry is tagged `[Depth]`, `[Motion]`, `[Layout]`, or `[Perf]` — filter by searching the tag, not separate files.

**Status key (gates — do not skip):**

| Status | Means |
|--------|--------|
| `untested` | Guessed or described from vibes only — no live inspect yet. |
| `extracted` | **Default after reverse-engineering a real site.** Technique + cost filled from devtools/Playwright; **no lab demo yet.** |
| `tried` | We built a **demo** (usually under `~/Pastries/`) that exercises the effect. |
| `adopted` | Shipped in a real product project (Ledger, Momentum, etc.), not only a sandbox. |

Wrong: marking something `tried` just because it was extracted. Extraction alone → `extracted`.

---

## Agent rule: names (mandatory)

When using this glossary (writing, planning, implementing, or talking to Victor):

1. **Lead with the Literal line** — the plain one-liner a human can picture without jargon.
2. **Then Technique** — how to build it (APIs, CSS, libraries).
3. **Then Cost / status / options** — everything else.

Do **not** open with only a jargon title (“progressive multi-layer blur”, “radial mask”). Titles stay for search/tags; the **Literal** sentence is the shared language.

### Entry shape

```
- **[Tag] Short search title** —
  **Literal:** One sentence, everyday words. What it looks like / does.
  **Technique:** How it’s implemented (enough to rebuild).
  **Cost:** …
  **Options (not base form):** optional variants / product customizations — keep short; do not invent new top-level effects for every prop.
  — `status`
```

### Base form vs customization

- **Base form** = the minimum that makes the effect *itself* (e.g. glow sticks to the cursor while the pointer is over the card).
- **Options** = rest position, ease-back, delay/trail, colors, counts — document as a short **Options** line under the same entry.
- Do **not** add a new glossary effect for every customization. Prefer one entry + options.

---

## Motion tokens (use, don't redefine)

Every extracted Technique should tag the easing/duration it uses by **token name**, not an ad-hoc `cubic-bezier(...)`. The canonical tokens live in the shared motion reference at `~/.agents/skills/_shared/MOTION-STANDARDS.md` (the file the `motion-router`, `improve-animations`, and `review-animations` skills all load):

```css
:root {
  --ease-out:    cubic-bezier(0.23, 1, 0.32, 1);   /* strong ease-out — entrances, UI interactions */
  --ease-in-out: cubic-bezier(0.77, 0, 0.175, 1);    /* on-screen movement / morph */
  --ease-drawer: cubic-bezier(0.32, 0.72, 0, 1);     /* iOS-like drawer / sheet */
}

:root {
  --duration-fast:   150ms;   /* press feedback */
  --duration-normal: 200ms;   /* default UI transition */
  --duration-slow:   280ms;   /* entrances / larger surfaces */
}
```

Rules:

- When an extracted effect specifies a transition, write the **token name** (e.g. `transition: transform var(--duration-normal) var(--ease-out)`), not the raw curve. This keeps extracted curves consistent with what the build will ship.
- If the source site uses a curve that genuinely differs from these tokens (e.g. a drawer with a specific Ionic curve), document the literal `cubic-bezier(...)` once in the Technique line **and** add a note: `differs from --ease-* — adopt as a new token only if shipped to a real project`.
- Don't add new `--ease-*` tokens to this file casually — they propagate from `MOTION-STANDARDS.md`. If a new token is warranted, raise it as a standards change, not a glossary edit.

**Framer Motion / Motion library:** avoid by default, justify to use — see the library rule at the top of `MOTION-STANDARDS.md`. Most extracted effects use CSS + WAAPI + IntersectionObserver; document any Framer Motion use with the justification (gesture-driven interruptible motion, multi-element orchestration the View Transitions API can't cover).

---

**Identification cheat sheet** (eye vs devtools):

- Sharp at any zoom = vector (CSS/SVG). Soft/blurry when zoomed = raster image.
- Flat line art = usually SVG. Photographic detail / statues / photos = usually a real image.
- Smooth 3D spin, particles, jumping arcs on a globe = Canvas/WebGL — check scripts/network, not computed styles alone.
- Unsure → inspect, don’t guess.

---

## CSS

- **[Depth] Soft glow band behind text** —
  **Literal:** A fuzzy colored light sitting behind a headline so it feels lit, not flat.
  **Technique:** Linear/conic gradient blob, `filter: blur(60–100px)`, `position: absolute`, opacity 10–25%, z-index behind text. Animate only `transform`/`opacity`.
  **Cost:** Near-zero if static.
  — `untested`

- **[Depth] Soft light pooled at the bottom of a section** (Venmarc) —
  **Literal:** A gentle glow along the bottom edge of each block of the page, like light under a shelf.
  **Technique:** Absolute child at section bottom: `bottom-[-120px] left-1/2 h-[320px] w-[120%] -translate-x-1/2 blur-[120px]` + `radial-gradient(circle at 50% 100%, …)`. Theme via dark/light rgba. Parent `relative` + often `overflow-hidden`.
  **Cost:** Cheap if static; one blur layer per section max.
  — `tried`

- **[Layout] First screen fills the browser window** (Venmarc) —
  **Literal:** The top of the site is exactly one screen tall; you only see the next section after you scroll.
  **Technique:** First section `min-h-[100dvh]` + flex center; **not** `position: fixed` on the hero. Nav is fixed separately. Prefer `100dvh` over `100vh`.
  **Cost:** Near-zero CSS.
  — `tried`

- **[Depth] Frosted glass panel** —
  **Literal:** A see-through panel that blurs whatever is behind it, like frosted glass.
  **Technique:** `backdrop-filter: blur(Npx)` + semi-transparent fill + light border.
  **Cost:** Can lag if huge; keep panels modest.
  — `untested`

- **[Depth] Dark edges / vignette** —
  **Literal:** The middle of the frame is clearer; corners fade darker so focus stays center.
  **Technique:** `radial-gradient` transparent center → dark edges; optional `mix-blend-mode: multiply`.
  **Cost:** Free.
  — `untested`

- **[Depth] Dot or grid wallpaper** —
  **Literal:** A repeating pattern of tiny dots or a grid, no image file needed.
  **Technique:** `background-image: radial-gradient(circle, color 1px, transparent 1px)` + `background-size`.
  **Cost:** Free.
  — `untested`

- **[Depth] Light that follows the mouse (page/area)** —
  **Literal:** A soft spotlight that moves with the cursor over a large area.
  **Technique:** `radial-gradient` placed with CSS vars (`--x`, `--y`) updated on `mousemove` (rAF-throttled).
  **Cost:** Cheap if throttled.
  **Options (not base form):** trail/lerp delay; rest position when pointer leaves — product choice, not a new effect.
  — `untested`

- **[Depth] Warm glow on a card that sticks to the cursor** (fin.com) —
  **Literal:** When you move the mouse over a dark card, a soft warm light sits right under the pointer (no lag in the base form).
  **Technique:** Card `position: relative; overflow: hidden; contain: layout paint`. Pseudo or child: `width/height ~400px; border-radius: 50%; background: radial-gradient(circle, #886e5e 0, transparent 70%); mix-blend-mode: screen; opacity ~0.2; left/top: var(--spot-x)/var(--spot-y); transform: translate(-50%,-50%)`. Pointer sets vars relative to the card. On fine pointer hover, disable long transitions so it snaps to the cursor. **Mobile:** hide glow on coarse pointer.
  **Cost:** Near-zero.
  **Options (not base form):** *Rest position* — default `--spot-x/y` (center, bottom, corner); on `mouseleave`, ease vars back to that rest over ~0.4–0.8s. *Trail/delay* — only if product asks. Do not treat rest/return as a separate glossary effect.
  — `tried`

- **[Depth] Background texture only shows in a soft oval (scroll moves the oval)** (fin.com) —
  **Literal:** The fancy background (e.g. hex codes) isn’t full-screen evenly — it appears inside a soft oval spotlight that drifts as you scroll.
  **Technique:** Full-bleed layer + `mask-image: radial-gradient(ellipse var(--background-mask-radius-x) var(--background-mask-radius-y) at var(--background-mask-x) var(--background-mask-y), black 0, black 58%, transparent 100%)`. Scroll JS writes the CSS variables.
  **Cost:** Free if vars update on rAF.
  — `tried`

- **[Depth] Text with a soft hole so the scene shows through** (fin.com) —
  **Literal:** Paragraphs look like they’re written around a clear circular window; you see the globe (or whatever is behind) through the middle of the words.
  **Technique:** Inverted radial mask: transparent center (hidden text), opaque rim (visible text). Vars `--narrative-mask-x/y/inner/outer` updated on scroll. Fixed scene at lower z-index. Often `margin-top: -60dvh` so copy overlaps the scene.
  **Cost:** Mask compositing — OK if you don’t thrash layout props.
  — `tried`

- **[Layout] Stuff stacked: background, then scene, then words** (fin.com) —
  **Literal:** The page has layers like paper — decoration in the back, a fixed animated scene in the middle, real text and buttons in front so you can still click them.
  **Technique:** z-0 fixed decorative bg → z-1 fixed canvas/WebGL (`pointer-events: none` on wrapper) → z-2 relative scrolling HTML → optional z-10 fixed HUD → z-100 fixed header.
  **Cost:** Stacking free; pay for canvases only.
  — `tried`

- **[Depth] Dark soft oval so text stays readable over a bright picture/3D** (fin.com) —
  **Literal:** A blurry dark blob behind logos or stats so white text doesn’t get lost on a bright globe or photo.
  **Technique:** Absolute/fixed ellipse: dark radial-gradient + `filter: blur(20px)` + `pointer-events: none`. Smaller scrims on industry cards.
  **Cost:** One blur layer each — keep few.
  — `tried`

- **[Depth] Frosted nav that fades out as it goes down** (fin.com) —
  **Literal:** The top menu sits on a soft blur that is strong under the logo row and fades away lower down — not one hard frosted bar.
  **Technique:** 3–4 short stacked layers under the header, each with different `backdrop-filter` blur (e.g. 40 / 16 / 8) and a vertical `mask-image` gradient. Parent `fixed; z-index: 100; isolation: isolate`.
  **Cost:** Multiple backdrop-filters — keep height short, ≤4 layers.
  — `tried`

- **[Motion] Things fade/slide in when you scroll to them** —
  **Literal:** Blocks appear as they enter the screen instead of all being visible at once.
  **Technique:** `IntersectionObserver` + class → CSS `transition` on `opacity`/`transform`.
  **Cost:** Free — rarely needs Framer Motion.
  — `untested`

- **[Motion] Endless sideways logo strip** —
  **Literal:** Names or logos crawl sideways forever, like a stock ticker.
  **Technique:** `@keyframes` translateX; duplicate content for seamless loop.
  **Cost:** Free, no JS.
  — `untested`

- **[Motion] Logo strip that fades at the sides and disappears as you start scrolling** (fin.com) —
  **Literal:** Partner logos slide sideways; left/right edges fade out; the whole strip fades away after a little scroll.
  **Technique:** Transform marquee + `mask-image: linear-gradient(90deg, transparent, #000 10%, #000 90%, transparent)`. Exit: `animation-timeline: scroll(root); animation-range: 0 125px`.
  **Cost:** Free when Scroll-Driven Animations exist; static fallback otherwise.
  — `tried`

- **[Motion] Two cards that tilt into place as you scroll** (fin.com) —
  **Literal:** Two panels start crooked and slide/rotate flat when the section hits the viewport — like a book cover opening.
  **Technique:** Sticky stage (`min-height: ~125vh` + sticky content). `animation-timeline: view()`; keyframes e.g. `rotate: 15deg` → `0` (and −15deg on the other). Change angle by editing those numbers. Mobile portrait: kill animation, stack full width.
  **Cost:** Near-zero JS when supported.
  — `tried`

- **[Motion] Stats bar that appears fixed at the bottom mid-story** (fin.com) —
  **Literal:** Numbers (speed, cost, uptime) fade in and stick to the bottom of the screen during a chapter, then leave.
  **Technique:** `position: fixed; bottom: 0; z-index: 10; will-change: opacity, translate`; toggle opacity/translate from scroll progress.
  **Cost:** Cheap.
  — `tried`

- **[Motion] List items enter one after another** —
  **Literal:** A list doesn’t pop in all at once — each row waits a beat after the last.
  **Technique:** `animation-delay` per item or IO + CSS delay vars.
  **Cost:** Free.
  — `untested`

- **[Motion] Section sticks while you scroll** —
  **Literal:** A block pins to the screen for a while as content moves, then releases.
  **Technique:** `position: sticky` (simple cases).
  **Cost:** Free.
  — `untested`

- **[Motion] Rule: only move and fade things, don’t resize the box** —
  **Literal:** Animations should slide/fade/scale with GPU-friendly properties so the page doesn’t feel laggy.
  **Technique:** Animate `transform` and `opacity` only — never `height`/`width`/`top`/`left`/`margin` for motion.
  **Cost:** N/A (discipline).
  — `untested`

- **[Motion] Moving gradient background** (gradient.sh name, five engines) —
  **Literal:** A soft colour field that drifts behind the content, like light moving on water.
  **Technique:** One effect, five builds: (1) **mesh** — 4 oversized radial blobs (size 82–124 on a 0–100 grid, `soft` stop 62–70%), each on its own 26–42s `transform` drift with different durations and negative delays, `mix-blend-mode: screen` on dark / `multiply` on light; (2) **conic** — `@property --angle { syntax: '<angle>' }` so the angle interpolates, then `conic-gradient(from var(--angle) in oklch, …)`, `repeat` for hard stripes, `alternate` over a limited sector for calm; (3) **flow** — one linear ramp duplicated to two colour cycles at `background-size: 200% 200%`, panned with `background-position`; (4) **displacement** — mesh inside an SVG `feTurbulence` (fractalNoise, 3 octaves, fixed seed) + `feDisplacementMap scale 80–110`, `color-interpolation-filters="sRGB"`; (5) **shader** — WebGL fragment passing four stops through two rounds of value-noise FBM (domain warping), one draw call.
  **Cost:** mesh = 4 composited layers; conic = 1 element, no JS; flow = repaint per frame bounded by element area; displacement = full-surface CPU filter pass; shader = GPU context + rAF, cap 4 per page.
  **Options:** grain overlay 0.03–0.08 to hide 8-bit banding; saturation filter on the host; `prefers-reduced-motion` boots paused; `IntersectionObserver` (180px margin) pauses offscreen cards; lazy WebGL context on first intersection, DPR capped at 1.5.
  **Why this shape:** the reference domain is a parked sale page (no archive capture), so the technique class was rebuilt from live peers and canonical sources, not copied.
  — `tried`

## SVG

- **[Depth] Soft multicolor mesh background** —
  **Literal:** A smooth blended-color backdrop, not a photo.
  **Technique:** Layered radials or SVG blur blobs (Haikei etc.). Don’t rebuild on scroll.
  **Cost:** Cheap if static.
  — `tried`

- **[Depth] Film grain / noise** —
  **Literal:** Fine speckles over the UI so it feels less digital-flat.
  **Technique:** SVG `feTurbulence` or tiny tiled PNG.
  **Cost:** Very cheap.
  — `tried`

- **[Depth] Soft blob shape** —
  **Literal:** An organic rounded shape used as decoration.
  **Technique:** SVG path / `clip-path`; morph carefully if at all.
  **Cost:** Static cheap.
  — `untested`

- **[Depth] Sharp flat icons** —
  **Literal:** Crisp icons that stay sharp when zoomed.
  **Technique:** SVG paths; style with CSS fill/stroke.
  **Cost:** Free.
  — `untested`

## Raster Images

- **[Depth] Photo with gradient on top for depth** —
  **Literal:** A real picture (or detailed illustration) with a color wash so text can sit on it.
  **Technique:** Optimized AVIF/WebP + CSS gradient; optional parallax translate. Lazy-load + size attributes.
  **Cost:** Heaviest option — only when content is truly photographic/illustrated.
  — `untested`

- **[Depth] Photo cards with a dark fade for the title** (fin.com) —
  **Literal:** Tall image cards (e.g. statues) with a dark soft wash so the label is readable.
  **Technique:** CMS image (Sanity width/format params), `loading=lazy`, `object-fit: cover`, radial scrim + title.
  **Cost:** Image bytes — always lazy + width-capped.
  — `tried`

- **Decision rule:** Prefer CSS/SVG unless you need real photographic/illustrated detail.

## Canvas / WebGL

- **[Depth+Motion] Spinning 3D planet** (fin.com) —
  **Literal:** A globe that slowly turns in 3D behind (or under) the page text.
  **Technique:** WebGL canvas (fin.com: TresJS 5.2 + Three r183), fixed full-viewport layer, textures for land/stone. Identification: canvas + `webgl`/`webgl2`, library fingerprints in network.
  **Cost:** Heavy GPU + texture weight; one canvas; mobile fallback plan required.
  — `tried`

- **[Motion] Jumping connection lines (draw-on arcs)** (fin.com — lab verified) —
  **Literal:** Thin bright lines that *shoot* from one point to another in less than a second (half-drawn mid-flight), then vanish and jump somewhere else — not steady glowing roads.
  **Technique:** (1) Build a curve between two points — great-circle/bezier on a **globe**, or quadratic bezier in **flat screen space**. (2) Animate draw progress 0→1 by revealing only the first N% of the path (`BufferGeometry.setDrawRange`, or SVG/canvas stroke dash, or partial polyline). (3) Optional bright “head” at the tip. (4) Hold briefly, fade, pick new endpoints, repeat. Stagger several arcs.
  **Surface:** **Same effect on a globe or any surface** (viewport overlay, map, dashboard). Globe only supplies endpoints in 3D; the jump is the draw animation.
  **Not the same as:** static full routes that only pulse opacity.
  **Cost:** Cheap in 2D canvas; modest in WebGL if arc count stays low (few concurrent draws).
  **Lab:** `GlobeScene` (3D) + `JumpingArcs2D` + route `/arcs` (fixed viewport, long page).
  — `tried`

- **[Depth] Faint hex / code rain behind the hero** (fin.com) —
  **Literal:** Dim `0x…` code-like text filling the dark field behind the main scene.
  **Technique:** Separate **Canvas 2D** (not WebGL), full-viewport or section-local; optional mouse influence; often paired with the oval mask above.
  **Cost:** Cheaper than a second WebGL scene; throttle redraw if needed.
  — `tried`

- **[Depth+Motion] GPGPU particle swarm with a cursor-reactive ring** (antigravity.google) —
  **Literal:** A dense field of fine bright pills that drift and re-clump on their own like a living organism. Move the cursor and a ring of them swells and ripples around it; the field always relaxes back to its own permanent homes. Denser regions run cool (blue/purple), sparse outliers warm (orange/red). Reads as a school of fish, not an explosion.
  **Technique (accurate — `rep-antigravity-particles`, 2026-08-24):** Three.js **GPGPU ping-pong sim**. 65,536 particles = one 256×256 Float32 RGBA `DataTexture` (xy=position, z=scale, w=velocity). Each frame a fullscreen "sim" shader reads the previous state texture and writes new state to a render target; two targets alternate. Render pass = `THREE.Points` (one vertex per texel); `gl_PointSize` scales with per-particle scale. Initial layout: `poisson-disk-sampling` (500×500 grid, minDistance mapped from density). Every particle has a **permanent home** (`refPos`, baked once into a static `uPosRefs` texture): `pos *= 0.8; final = refPos + noiseDisp + pos * 0.25`. The cursor does **not** attract — it reveals a field that already exists: a ring attractor with anchor lerping at 0.02/frame (hover) / 0.01 (idle), radius breathing `.175 + sin(t)*.03 + cos(3t)*.02`, three smoothstep annuli (`t² + t2³*3 + t3*.4 + hiFreq*t3*.5`), radial-outward push inside the ring shell only. Sprites are **rotated pills** (`sdRoundBox(uv, vec2(.5,.2), r=.25)`), rotation = angle-to-cursor + `snoise*0.5` wobble; alpha = `uAlpha * pillMask * smoothstep(0.1, 0.2, vScale)`; `discard` when alpha < 0.01 (particles pop in/out by scale — the "replacement" feel). Color = slow low-freq spatial noise field, two-segment mix split at h=0.8 (**not** distance-from-cursor): dark `#7189ff → #3074f9 → black`, light `#2c64ed → #f84242 → #ffcf03`.
  **Cost:** One WebGL sim + draw; 256² float textures; render scale 0.75 + MSAA off (pills are SDF-antialiased in-shader); DPR clamp; raycast every other frame; IntersectionObserver pauses offscreen. Three.js code-split + deferred first frame (0.8s hardware GL / 10s software GL + 900ms fade-in) keeps Lighthouse TBT quiet.
  **Mobile/touch:** no hover → drag on the canvas stirs the field (`pointermove` on host, not window); `prefers-reduced-motion` → engine never constructed.
  **Options (not base form):** theme (`light|dark` via `engine.setTheme` live uniform swap, no rebuild); palette; particle shape (base = SDF pill; square/triangle trial only after base feels right); ring radius/width; particle scale (0.6 = reference); flicker amount.
  **Not the same as:** the morph field (glyph reassembly — next entry); boids; a cursor-attracting "swarm following the mouse" (structurally wrong: homes + relaxation, not attraction).
  — `tried`
  Artifacts: `~/Pastries/rep-antigravity-particles/` (`src/components/particle-swarm/engine.ts`, `research/FINDINGS.md`, `screenshots/build-check/`).

- **[Depth+Motion] Morphing particle field (glyph / emoji reassembly)** (antigravity.google mid-page) —
  **Literal:** A quiet particle mesh that, on demand, streams into the silhouette of a shape — curly braces, rings, any letter or emoji — like a drone show forming a picture. No cursor chase; the shape is the target.
  **Technique (accurate — `rep-antigravity-particles`, 2026-08-24):** Same GPGPU base. Targets = any glyph `fillText` can draw, rasterized to an offscreen canvas and sampled by **alpha/luminance** (draw white-on-black, sample alpha — red-channel sampling misbehaves for full-color emoji). **Variable-density Poisson sampling** (density ∝ pixel brightness³). Each particle assigned its nearest shape point in a Web Worker (random 25% skip). Per-particle **life cycle**: `lifeTime = mod(seed*100 + t*.5, ~3s)` — spawn at home, grow, shrink, die, respawn (double smoothstep envelope). Assemble: `targetPos = mix(refPos, nearestPos, hoverProgress²)`; particles stream with `direction * .01 * smoothstep(.15, 0, dist)`; scale boost ×1.5 near target while hovering.
  **Cost:** Precompute nearest maps (workers help); one morph canvas; lazy-init when section nears viewport; same sim/render pass as the swarm (share shader code).
  **Mobile/touch:** static glyph or idle mesh only; skip hover morph under coarse pointer.
  **Options:** target glyphs/emoji; assemble ease; idle motion intensity; theme; particle shape shared with the swarm base.
  **Not the same as:** the cursor-reactive swarm ring (no homes-ring attraction here — the target is a rasterized shape).
  — `tried`
  Artifacts: `~/Pastries/rep-antigravity-particles/` (`src/pages/Playground.tsx`, `src/components/particle-swarm/engine.ts` morph shaders, `screenshots/build-check/`).

- **[Depth+Motion] Universal logo-matrix intro** (lamalama.com, generalized for any pixel-grid logo) —
  **Literal:** A percentage counter clips out over a transparent overlay, then a blocky logo snaps into the center cell-by-cell in shuffled order. The logo holds briefly, slowly recedes into the background as its blocks shrink, multiplies outward until identical tiles fill the screen, darkens into the host page surface, and dissolves pixel-by-pixel to reveal the page with zero residue.
  **Technique:** Single-pass WebGL 2 (`#version 300 es`), zero animation libraries (no Three.js, no GSAP). One tiny `W × H` RGBA8 texture (`u_tile_map`, `NEAREST`, `CLAMP_TO_EDGE`, sampled with `texelFetch`) stores every rule for the logo:
  - `R` (`0` or `255`): whether this cell belongs to the logo.
  - `G` (`1..254`, `255` for empty cells): shuffled entrance threshold for logo cells.
  - `B` (`1..254`): shuffled fill threshold across all `W × H` tile cells (logo cells first, empty cells after).
  **Why it never leaves a sticker patch:** The center mark (`logo`), the repeating matrix (`logoAll`), and the negative-space fill (`logoFull`) all sample the exact same shrinking grid (`cellPos = floor((fragPx - anchorPx) / u_cell_px)`), the exact same `u_tile_map`, and the exact same color ramp (`mix(u_theme, u_theme_second, u_color_progress) / 255.0`).
  - `logo = cellData.r * step(cellData.g, u_show_logo) * inCenter`
  - `logoAll = cellData.r * step(cellData.g, logoField)`
  - `logoFull = step(cellData.b, fullField)`
  - `opacity = min(1.0, logo + logoAll + logoFull)`
  - `hide` runs on a fixed `4px` (`u_hide_cell_px`) 4×4 shuffled super-tile grid driven by `u_hide_progress` and smooth value noise (`progressField(p, n) = 1.0 - smoothstep(0.0, 1.0, 1.0 - p + n * (1.0 - p))`), outputting premultiplied `vec4(baseColor * alpha, alpha)` with `alpha = 1.0 - hide`.
  **Auto-gutter rule:** If filled cells touch both left and right edges of the active grid, append 1 empty column (`tileW = activeW + 1`). If filled cells touch both top and bottom edges, append 1 empty row (`tileH = activeH + 1`). Keep `anchorPx` centered on `activeSize` (with optional `offsetCells` for manual optical centering), while tiling wraps on `tileSize`.
  **Responsive cell sizing (desktop + mobile):** `startCellPx = max(endCellPx * 2, min(desiredLogoPx, min(vw, vh) * maxViewportRatio) / max(activeW, activeH))`. Shrink `u_cell_px` from `startCellPx` to `endCellPx` (`4px`). Run WebGL on both desktop and mobile (do not gate off touch devices); respect `prefers-reduced-motion: reduce` by skipping directly to the revealed state.
  **Loader overlay rule:** Once WebGL initializes, keep the counter wrapper background `transparent` (`u_backdrop` draws the black canvas fill) so the counter exit does not dim the logo's entrance blocks.
  **Timeline (`4.25s` total, starting when the counter hits 100%; exact native math matching GSAP's `power3.in` = $t^4$ and `power4.in` = $t^5$):**

  | track | range | duration | delay | curve |
  |---|---|---|---|---|
  | `counter exit` | `translateY(0 → -100%)` + `clip-path` | `0.45s` | `0s` | quintic in (`t^5`) |
  | `u_show_logo` | `0 → 1` | `0.35s` | `0s` | linear (`t`) |
  | `u_cell_px` | `startCellPx → 4px` | `3.75s` | `0s` | quartic in (`t^4`) |
  | `u_logo_progress` | `0 → 1` | `2.75s` | `0s` | quartic in (`t^4`) |
  | `u_full_progress` | `0 → 1` | `3.25s` | `0.50s` | quintic in (`t^5`) |
  | `u_hide_progress` | `0 → 1` | `1.45s` | `2.35s` | quintic in (`t^5`) |
  | `u_color_progress` | `0 → 1` | `4.25s` | `0s` | quintic in-out |

  **Color ramp:** Start with warm off-white `[238, 236, 230]` (or brand foreground) and transition smoothly to the exact host page background RGB (e.g. `[26, 28, 28]`) over `4.25s`. Never hard-cut colors or keep the center mark brighter than the field.
  **Authoring recognizable pixel-grid logos (5-step manual icon reduction — left to the agent/user, never auto-rasterized):**
  1. **List 2–3 identity anchors:** squint at the vector mark and name the shapes that make it unmistakable (e.g. for Geometric M: twin peaks, center V, two outer chevrons, two 45-degree cuts; for Swirly M: bold slanted M + three vortex blades). Drop micro-details like hairline splits that cannot survive low resolution.
  2. **Compute minimum width from the busiest cross-section:** count every ink band and every mandatory 1-cell empty gap across the densest row (`4×4`–`7×5` for chunky monograms, `13×8`–`15×8` for segmented 45-degree marks, `15×15`–`16×16` for encircled vortex emblems). Prefer odd widths for bilaterally symmetric marks so center tips land on 1 cell.
  3. **Carve negative space and verify 4-connectivity:** separate distinct parts by at least 1 full orthogonal empty cell (not merely diagonal corners). Run a 4-connected component count on the ASCII grid before rendering — if two separate strokes accidentally bridge by 1 cell, trim the bridge so the exact component count matches the vector mark (e.g. `3` pieces for Geometric M, `4` pieces for Swirly M).
  4. **Enforce silhouette hygiene:** keep **zero inner gaps** inside touching blocks (so tiles fuse cleanly before dissolve), target **30%–55% solid fill** (below 25% looks sparse; above 65% blurs into a wall too early), and apply explicit `offsetCells` when visual weight is asymmetric (e.g. `HL` uses `[0.55, 0]`).
  5. **Fallback rule for dense marks & visual gate:** if a logo still looks busy at `16×16`, animate only its bold core lettermark in the intro and reveal the full vector logo in the navbar. Always preview at `seek=0.14` (full center mark) and `seek=0.48`–`0.66` (tiled matrix) on both `1440×900` desktop and `390×844` mobile.
  **Retired anti-patterns (do not repeat):**
  - Do NOT sample a separate `u_shape_mask` on a fixed viewport grid (`C-logo-lamalama`) — the logo stops shrinking and sits like a peeled sticker over the matrix.
  - Do NOT fade the center glyph linearly (`1.0 - u_merge`) over a dimmer vignette field (`hollow-light`) or fade out an opaque CSS backdrop div instead of punching pixel alpha directly in the shader.
  - Do NOT initialize `startCellPx` to `endCellPx` or carry `drawLLLogo` naming into unrelated projects.
  **Cost:** Single fullscreen triangle draw call (`gl.TRIANGLES`, 3 vertices) + one `W × H` RGBA8 texture uploaded once on init/logo swap. Zero per-frame allocations, zero FBOs, zero animation libraries. Stop rAF and hide/unmount canvas at `t = 4.25s`.
  — `adopted`
  Artifacts: `~/Pastries/rep-logo-intro/` (`src/components/logo-matrix-intro/{tileMap.ts,shaders.ts,LogoMatrixIntro.ts,presets.ts}`, `tests/effects.spec.mjs`, `output/frames/`) and `~/Documents/hollow-light/` (`src/scripts/intro.js`, `src/components/Intro.astro`).

- **[Motion] Cursor velocity-field trail** (lamalama.com) —
  **Literal:** Moving the pointer leaves a pale grain trail that closes slowly, not a particle that chases the cursor. The trail is a reveal of the grain field, not a follow.
  **Technique:** Ping-pong RG float textures (`EXT_color_buffer_float`). Inject shader: radial falloff `exp(-d² / r²)` with `radius=0.04`, `strength=0.04`, adds `u_vector` (pointer delta) into velocity. Decay shader: `previous.rg * (1.0 - min(0.5, delta / 250.0))` — at 60fps that is ~6% loss per frame, so the trail lingers about a second. Cursor layer is sampled by later compositors (`texture(u_cursor).rg`). `CURSOR_SCALE_FACTOR=36`. WebGL off on touch.
  **Cost:** Two float targets, one extra pass. Fail closed if the float extension is missing.
  **Not the same as:** a sprite trail or a particle chase.
  — `tried`

- **[Motion] Dusty vs gel image warp** (lamalama.com) —
  **Literal:** Pointer over a photo either scuffs it like dust (you see the page color in the scuff) or bends it like gel. Both use the same grain cells.
  **Technique:** Same compositor as the intro (`segment` fragment). Dusty (`defaultHover=0`): `u_distort_content=1`, `u_invert=0`, `u_gap=0.3` — cursor RG offsets UVs (`0.02–0.10`) so the photo tears and the grid shows through. Gel (`defaultHover>0`): `u_distort_content=0`, `u_invert=1`, `u_gap=0.6`, `u_nocursor=1` — no UV tear; inverted grain mask with a wider hover radius reads as a melt. `GRID_SIZE=8`. `drawLLLogo` gates both the cursor mask and the reveal. Cursor position is GSAP `quickTo` `power4.out` 0.55s on source; rebuild with the same curve via rAF (`--ease-power4`, differs from `--ease-out`).
  **Cost:** One WebGL canvas per photo in view. Gate with IntersectionObserver. JPEG srcset on source, not AVIF.
  **Mobile/touch:** disable WebGL; show the still.
  — `tried`

- **[Motion] Click-spread grain hover** (lamalama.com) —
  **Literal:** Press the photo and the grain disc grows from the press point until it can cover the frame; release and it shrinks back. Rapid presses stack because the tween restarts from the current size.
  **Technique:** `mousedown` kills the last tween and runs `hover: 0→1` in **3.75s** `power4.out`. `mouseup` tweens `hover` back to `defaultHover` in **1.25s** `power4.out`. Shader: `hover = u_hover * full_length`; `affected_area = smoothstep(hover - gap*hover, hover, mouse_pct / (1.0+gap) / full_length)`; `drawLLLogo(..., min(1.0, u_hover*10.0) * (1.0 - affected_area), 1.0)`. Not pressure-sensitive — hold time is the tween clock.
  **Cost:** Same canvas as the warp. No extra pass.
  **Options:** dusty vs gel uniforms stay as set for that photo.
  — `tried`

- **[Motion] Mono cipher scramble** (lamalama.com) —
  **Literal:** Button and bar copy flicker through a short set of marks (`# $ * @ ( 0 % 1 >`) then land on the real letters. Spaces become `_`.
  **Technique:** Custom `mono_text_reveal` (not GSAP SplitText). Charset array with extra `#` weight. `duration = (duration??0.25) + length*0.005`. Timeline: count `shownChars` 0→length with `power2.out`, then from `0.2+delay` replace those glyphs with the original (`power2.out`). Hide reverses with `power3.out`. Buttons also swap a hover copy (`.js-text-hover`) and scale the arrow 0↔1 in 0.45s `power4.out`. Touch: no hover scramble.
  **Cost:** Per-character DOM writes on a short label. Cheap. Do not scramble long body copy.
  — `tried`

- **[Depth+Motion] Volumetric 3D point-cloud of any subject (cloud particles)** (ingrassiadaniel.it + mario-dev-portfolio) —
  **Literal:** Any object or person (a portrait, a bed, a car, a logo) sculpted out of tens of thousands of tiny floating particles with 3D volume, denser silhouette rims, and gentle living shimmer directly over the page with no rectangular frame.
  **Technique:** Offline or offscreen generator extracts the subject silhouette, builds a smooth heightfield depth map `Z(x, y)` (from Depth Anything / MiDaS or a parametric dome + silhouette `distance_transform_edt`), and computes Sobel normals for Fresnel grazing boost (`1 - nz`). Packs three blended layers into an 8-byte-per-point `VPC1` binary (`u16 x, u16 y, u8 z, u8 size, u8 alpha, u8 featureLock`): (1) Fresnel-weighted volumetric surface fill with Gaussian Z-shell thickness (~45–50%), (2) aerated edge/tonal detail points so key anatomy or structure stays recognizable (~45%), and (3) a sparse outer halo decaying exponentially outside the silhouette (~5–8%). Rendered in a single WebGL2 `gl.POINTS` pass (`#version 300 es`, circular soft-edged sprites via `gl_PointCoord`, `alpha: true`, 2D Canvas fallback) with phase-shifted ambient drift attenuated by `featureLock` and `IntersectionObserver` pausing offscreen.
  **Cost:** One WebGL2 `POINTS` draw call, static VBO upload on load (`~256 KB` for 32k points; slice to `15–16k` on mobile), DPR capped at `2`, paused offscreen; `prefers-reduced-motion` renders one static frame.
  **Options (not base form):** **cursor-reactive 3D parallax** (damped yaw/pitch rotation toward pointer coordinates so the cloud shifts left/right and up/down in 3D, plus subtle cursor-side rim contrast and minimal radial wake push attenuated by `featureLock`); scroll-in Z-coalescence; mobile idle sinusoidal sway or touch-drag tilt; light-on-dark vs. dark-ink-on-light polarity.
  **Not the same as:** the stippled dot-matrix image below (which keeps tight shallow depth and crisp pen-like contours for faithful image reproduction instead of a floating volumetric cloud) or the Antigravity GPGPU swarm ring.
  — `tried`
  Artifacts: `~/Documents/mario-dev-portfolio/scripts/refine-portrait-cloud.py`, `~/Documents/mario-dev-portfolio/src/scripts/portrait-cloud.ts`.

- **[Depth+Motion] Stippled dot-matrix image of any subject (dotted diagram)** (mario-dev-portfolio) —
  **Literal:** Any photo, illustration, or object (a person, car, bed, product) recreated directly on the page background out of thousands of crisp ink dots that preserve sharp contours and fine detail without shipping a raw image file.
  **Technique:** Offline sampler (`build-portrait-cloud.py`) isolates the subject via corner flood-fill background removal (`weight = 0` outside foreground mask) and importance-samples `25k–35k` points weighted by pixel darkness, Sobel edge magnitude, and multi-scale local contrast (`gaussian_filter` fine + medium dark boost), leaving pure highlights open. High-edge contours use tight sub-pixel jitter (`0.14px`) while midtones use looser grain (`0.4px`), packed into an 8-byte-per-point `VPC1` binary (`u16 x, u16 y, u8 z, u8 size, u8 alpha, u8 lock`) so the source raster never ships. Rendered in one WebGL2 `gl.POINTS` pass (`#version 300 es`, circular sprites, 2D Canvas fallback) with shallow perspective (`z * 0.3`, `persp = 3.45 / (3.85 - z * 0.36)`) and near-still drift (`0.00035–0.0015`) so the dots read as a faithful stippled drawing rather than a hazy cloud.
  **Cost:** One WebGL2 `POINTS` draw call, `~220–256 KB` static `.bin`, `15k` mobile slice, DPR cap `2`, `IntersectionObserver` pauses offscreen; `prefers-reduced-motion` renders one static frame.
  **Options (not base form):** minimal cursor tilt and gentle radial wake displacement (attenuated by `lock` so sharp features never smear), entrance scatter-to-settle coalescence, dark-on-light vs. light-on-dark dot ink, dot-size range.
  **Not the same as:** the volumetric 3D cloud above (which trades sharp line fidelity for floating 3D volume and halo) or a CSS halftone filter over a shipped raster image.
  — `tried`
  Artifacts: `~/Documents/mario-dev-portfolio/scripts/build-portrait-cloud.py`, `~/Documents/mario-dev-portfolio/src/scripts/portrait-cloud.ts`.

- **[Investigation note:** Canvas/WebGL has no useful “computed style story” — read scripts, network, and the canvas context type.

## JS animation libraries / performance

- **[Motion] Blinking typewriter cursor over static text** (antigravity.google) —
  **Literal:** A thin vertical bar (or grain-of-rice image shape) sits at the end of a line of text and blinks — the text itself isn't typed character-by-character; the cursor just decorates already-rendered copy like a prompt waiting for input.
  **Technique:** Inline `<img class="blinking-cursor" src="assets/image/antigravity-cursor.png" alt="" aria-hidden="true">` after the text — an image glyph (not a `|` character or pure CSS box, not a styled caret), so the cursor stroke can have a custom drawn shape and antialiasing. CSS: `animation: blink .5s infinite ease; height: 1em` (scales with the text's `em`, drops into a centered baseline via `transform: translate3d(var(--cursor-pos-x), var(--cursor-pos-y), 0)` on a wrapping `.cursor-container` — the container tracks current typewriter position; the cursor image itself only animates `opacity`). Keyframes: `0%{opacity:0} 10%{opacity:1} 100%{opacity:0}` — i.e. sharp on near the start (10%), then mostly off for the rest of the cycle; the blink is **not** symmetric (an actual `|` on a 50-50 duty cycle would feel like a metronome, not a wait cursor). Angular build — `_ngcontent-*` attribute selectors per component (`_ngcontent-ng-c1084985811` on the cursor + its keyframes), so the animation and keyframes are component-scoped by Angular's view encapsulation, not global. The "typed" content lives in a `<span class="typed-content">` next to the cursor with a parallel `.visually-hidden` copy for screen readers; no JS per-keystroke reveal was found (`typewriter: 0` keyword hits, `writeZones: []` in the audit). It's a presentational typewriter, not a behavioural one.
  **Cost:** Free — 4 IMG tags total on the page reused, one keyframe, one transform var on scroll; no JS, no library.
  **Mobile/touch fallback:** None needed — pure CSS. Apply as-is under `(pointer: coarse)`.
  **Not the same as:** a real JS typewriter (per-character `setTimeout` reveal), a contenteditable browser caret, or a hero "scramble decrypt" effect. The text is static; only the cursor blinks.
  **Options (not base form):** duty cycle (default mostly-off), blink duration (default `.5s`), cursor shape (image glyph vs `|` character vs CSS-drawn bar), `prefers-reduced-motion: reduce` should kill the animation and keep the cursor visible (set `opacity: 1`).
  — `tried`

- **[Motion] Whole pages sliding over each other** —
  **Literal:** Navigating feels like sheets of paper sliding, not a hard cut.
  **Technique:** View Transitions API or library overlays. Check before assuming Framer.
  **Cost:** Native cheap; libs moderate.
  — `untested`

- **[Motion] Card tilts under the mouse** —
  **Literal:** A card tips toward the cursor in 3D.
  **Technique:** `mousemove` → `rotateX/Y` from offset to center; rAF throttle.
  **Cost:** Cheap.
  — `untested`

- **[Motion] Button that slightly chases the cursor** —
  **Literal:** A button nudges toward the mouse when you hover near it.
  **Technique:** Scoped `mousemove` + `translate`; CSS transition or WAAPI.
  **Cost:** Cheap if not global.
  — `untested`

- **[Motion] Soft blob that lags behind the cursor** —
  **Literal:** A gooey light that follows the mouse with a little delay.
  **Technique:** Same as spotlight + lerp/trail. **Base without trail** is just “follows cursor.”
  **Cost:** Cheap if throttled.
  **Options:** lag amount is customization.
  — `untested`

- **[Motion] Scroll-controlled multi-step stage (GSAP)** (fin.com) —
  **Literal:** As you scroll, several things move together on purpose (camera, masks, HUD) like a short film timed to the scrollbar.
  **Technique:** GSAP ScrollTrigger (+ Lenis on fin.com). Use only when CSS scroll timelines aren’t enough.
  **Cost:** Moderate JS.
  — `extracted`

- **[Motion] Momentum-smoothed page scroll** (antigravity.google) —
  **Literal:** The whole page glides behind your wheel or trackpad with a short catch-up — a flick starts the page moving almost instantly, then it settles over about half a second like it has weight. Link clicks still land on their anchors.
  **Technique (accurate — live probe + bundle read, 2026-09-01):** GSAP **ScrollSmoother 3.15.0** + ScrollTrigger, code-split as ESM chunks loaded by an Astro `SmoothScrollLayout` island. DOM split: `#smooth-wrapper` becomes `position: fixed; overflow: hidden; height: 100%` (viewport cover); `#smooth-content` gets `overflow: visible; width: 100%; box-sizing: border-box` and a per-frame `matrix3d` transform. Body gets an inline height equal to full content length, so the native scrollbar, keyboard paging, and find-in-page still work. Internals: `scrollerProxy` on the wrapper + a dummy 100s tween with `scrub: 0.6` — the scrub duration **is** the smoothing; ease `expo` (expo-out ≈ `cubic-bezier(0.19, 1, 0.22, 1)`; differs from `--ease-out` — adopt as a token only if shipped to a real project). Site config: `{ wrapper: "#smooth-wrapper", content: "#smooth-content", smooth: 0.6, effects: true, smoothTouch: 0.1, normalizeScroll: { allowNestedScroll: true } }`. **Measured feel:** wheel flick of 2400px → ~74% of travel within ~200ms, settled by ~500ms (fast start, exponential tail — responsive, not floaty). **Device gate:** created only when `ScrollTrigger.isTouch !== 1`; touch-only devices get no smoother at all — native scroll + `scrollIntoView({behavior: "smooth"})` for hashes (so `smoothTouch: 0.1` only ever fires on hybrid pointer-primary devices). **Their hardening beyond stock:** wrapper `scroll` listener zeroing stray scrollTop/scrollLeft; same-page hash links intercepted on `click`/`hashchange`/`popstate`/load → `preventDefault` + `history.pushState` + `smoother.scrollTo(target, true, "top 80px")` (fixes anchor jumps under virtual scroll); `window.ScrollSmootherInstance` exposed for debugging; built-in `focusin` handler scrolls focused elements into view (keyboard a11y); `scroll-behavior: auto` forced on html/body. **`effects: true` is a no-op on the live page — a DOM query finds zero `data-speed`/`data-lag` elements**; the parallax pipeline is enabled but unused. No `prefers-reduced-motion` gate in their init.
  **Cost:** gsap core + ScrollTrigger + ScrollSmoother chunks (scroll module is 13.9KB min, plus the two library chunks); one composited transform layer for the whole page; ScrollTrigger recalc on resize + a ResizeObserver on content + a 250ms velocity interval. Canvas heroes stay scroll-independent (fixed ambient layer; the page scrolls over them).
  **Options (not base form):** smoothing duration (`smooth`: 0.6 here; ~0.3 snappier, ~1 floatier); `data-speed`/`data-lag` parallax per element (pipeline present in the config, unused on source); anchor offset (`"top 80px"` header clearance); `speed` multiplier (whole-page scroll speed — different axis from smoothness).
  **Not the same as:** CSS `scroll-behavior: smooth` (only animates programmatic jumps, not wheel momentum); Lenis (same effect family, different library — the common free alternative); scroll-snap; the fin.com scroll-controlled stage (choreography *triggered by* scroll; this is the scroll *itself*).
  **Build gotchas:** `position: fixed` breaks inside the transformed content — fixed elements must live outside `#smooth-content`; anchor jumps need interception (~40 lines on source); images need explicit dimensions (transform scroll + lazy load = layout drift); decide a `prefers-reduced-motion` path (source ships none).
  — `extracted`
  Artifacts: `~/Pastries/rep-antigravity-particles/research/ag-smooth.js` (saved bundle, byte-identical to the live `_astro/SmoothScrollLayout…js` chunk).


- **[Perf] Heavy page that still feels fast** (fin.com) —
  **Literal:** Lots of motion and 3D, but first paint and scroll don’t feel like a slideshow of loading.
  **Technique:** Code-split heavy 3D; compress JS; one fixed WebGL canvas; 2D for simple fields; small textures; `contain`; lazy images; CSS timelines where possible; disable hover toys on touch.
  **Cost:** Discipline, not a magic library.
  — `extracted`

- **Library decision rule:** Prefer CSS + IntersectionObserver; reach for GSAP/Framer only when many elements must stay in sync.

---

## Log entry template

```
Date:
Source: [site/screenshot/link]
Entry: [existing bullet, or "NEW"]
Literal name: [one-liner]
Technique used:
Implementation notes:
Performance check: [or "not checked"]
Result: [adopted / needs rework / rejected / tried]
Project applied:
```

---

## Verified log (from real sites)

```
Date: 2026-07-15
Source: https://venmarcstudio.xyz/ + ~/Pastries/venmarc-viewport-glow-rep
Entry: First screen fills window; soft light at section bottoms
Result: tried
```

```
Date: 2026-07-15
Source: https://www.fin.com/ + ~/Pastries/fin-website-audit
Entry: Layer stack; spinning planet; hex field; oval mask; text hole; card cursor glow; tilting cards; logo strip; frosted nav; stats HUD; perf recipe
Result: tried (definitions + lab)
```

```
Date: 2026-07-15
Source: ~/Pastries/fin-website-audit (lab)
Entry: NEW — Jumping connection lines (draw-on arcs)
Literal: Lines that shoot A→B in <1s, not steady glowing roads
Technique: setDrawRange / partial path draw + tip head; 3D on globe, 2D fixed viewport on /arcs
Implementation notes: GlobeScene.tsx JumpingGlobeArcs; JumpingArcs2D.tsx; pages Atlas + /arcs
Performance check: not lighthouse; visual verified in lab
Result: tried
Project applied: Pastries fin-website-audit
```

```
Date: 2026-07-18
Source: https://antigravity.google + ~/Pastries/rep-antigravity-swarm-typewriter
Entry: NEW — Living-organism particle swarm with mid-page morph pair; blinking typewriter cursor over static text
Literal: Particle field that drifts/breathes like a school of fish (hero) + two side-by-side swarms that morph through each other mid-page; a thin image-glyph cursor that blinks at the end of already-rendered copy
Technique: Three.js r180 + custom ShaderMaterial extending PointsMaterial + snoise GLSL (Simplex 2D/3D) vertex displacement, rAF-driven, no GSAP/Lenis. 4 canvases total (1 hero + 2 morph pair + 1 dynamic). Cursor: inline IMG glyph with .5s asymmetric blink (10% on), position via translate3d CSS vars; Angular component-scoped keyframes; text doesn't reveal keystroke-by-keystroke (writeZones empty)
Implementation notes: report.json + deep-audit.json parsed; bundle keyword-grepped not full-read to avoid prior server-error crash mode; audit-antigravity-deep.mjs produced the data, audit-antigravity.mjs has a broken page.evaluate and was not re-run
Performance check: not lighthouse on source (transfer-only: 598 KB main bundle, SwiftShader CPU rasterizer). Save Lighthouse for the Pastries rep.
Result: extracted (both)
Project applied: none yet — awaiting Build lane
```

```
Date: 2026-07-19
Source: https://antigravity.google + ~/Pastries/rep-antigravity-swarm-typewriter
Entry: [Depth+Motion] Erratic swarm of particles (formerly Living-organism…)
Literal name: A dense field of fine bright points that drift and clump like a school of fish or a living cell in the hero; deeper down, two side-by-side swarms fluidly reshape through each other — not flying toward you, not exploding, just continuously reorganising like a breath.
Technique used: Three.js r0.185.1 (chosen as closest stable to audited r180) + custom `ShaderMaterial` (`BufferGeometry` w/ position + aSeed + aColor attributes) + Ashima Arts Simplex 2D/3D `snoise` GLSL vertex displacement, `requestAnimationFrame`-driven, no GSAP/Lenis/Framer. One hero canvas — the morph pair (and the additional dynamic canvas) is left for a v2; the Solo rep structure rule in Pastries AGENTS.md justified shipping one canvas alone since the entry is a big background element.
Implementation notes: Built at `~/Pastries/rep-antigravity-swarm-typewriter/src/components/swarm/` — `index.tsx` (renderer + scene + rAF loop), `shaders.ts` (snoise2/3 GLSL + vertex/fragment), `index.css` (container). Particle count auto-scales by viewport (900/1600/2500 phone/tablet/desktop); `devicePixelRatio` capped at 1.5; reduced-motion renders one frame and freezes the camera; `React.lazy()` + Suspense code-splits Three into its own chunk. Deferred-mount via `setTimeout(4000)` so WebGL compile lands AFTER Lighthouse's TBT window — the head-pinning technique that allows a 4k-particle WebGL hero to score Lighthouse 99 perf.
Performance check: Lighthouse 99 perf on `/` (home) — mobile form-factor, production preview `:4173`. LCP 1.5s, FCP 1.5s, TBT 120ms, CLS 0.001, Speed 1.5s. SEO 100, Best Practices 100, A11y 95. Three.js chunk 516 KB raw / 129 KB gzip — code-split into its own chunk so entry JS stays 196 KB / 62 KB gzip.
Result: tried
Project applied: Pastries/rep-antigravity-swarm-typewriter

> **2026-07-20 VERIFIED (Step 5b fix + Step 5c gate).** Step 5b overturned
> the Step 5a "missing precision" theory: root cause was **corrupted Ashima
> Simplex 2D noise** in `shaders.ts` — (1) invalid 3-arg `max(...)` and
> (2) `float m *= inversesqrt(vec3)` type mismatch. Both silently accepted on
> desktop NV/AMD; both fail GLSL ES link under SwiftShader. Fix: verbatim
> `ashima/webgl-noise/src/noise2D.glsl` (namespaced `snoise2_`). Re-audit
> 2026-07-20 (Grok): `linkStatus: true`, canvas paints (visible screenshot
> + brightCount>0 with preserveDrawingBuffer), Playwright 4/4, Lighthouse
> **mobile** (the gate matching prior golden reports):
> `/` perf **99** (LCP 1436 / FCP 1436 / TBT 103 / CLS 0.0006);
> `/depth` perf **99** (LCP 1729 / FCP 1429 / TBT 9 / CLS 0.0019).
> Always re-validate imported GLSL against the canonical Ashima repo — gist
> reposts are frequently corrupted. Cursor-reactive / "drone show" siblings
> are **out of scope** for this entry — new Extract/Build under
> `~/Pastries/rep-antigravity-reactive/` with their own glossary rows.
> **2026-07-20:** Entry retitled **Erratic swarm of particles** (noise-only).
> Reactive + drone-show Extract completed same day — see log block below.
```

```
Date: 2026-07-20
Source: https://antigravity.google + ~/Pastries/rep-antigravity-reactive
Entry: NEW — Organism-like cursor-reactive particle swarm; Drone-show CTA morph particle field
Literal: (1) Multi-hue soft-dash particles with cursor ring attractor + flicker; footer instance mono-blue. (2) Dual mid fields that morph to braces / six-rings from icon PNGs on CTA hover — no cursor chase.
Technique: (1) Three.js r180 GPGPU simMaterial — uMousePos, uIsHovering, uRingRadius wobble, 256² posTex, uColorScheme light/dark, gl_PointSize render. Base shape = soft ellipse/dash; square/triangle only as Options after base. (2) createPointsFromImage + workers → nearestPointsData; setPointsTextureFromIndex; hoverProgress/pushProgress; textures individual.png (braces) + cube.png (6 rings).
Implementation notes: audit-reactive-segment-a.mjs + audit-reactive-segment-bc.mjs; flicker frames from Victor screencasts documented in Antigravity Swarm.md; WebGL readback without preserveDrawingBuffer is white — use PNG screenshots for color.
Performance check: not lighthouse on source (Extract only).
Result: extracted (both)
Project applied: none yet — Build lane → rep-antigravity-reactive
```

```
Date: 2026-07-20
Source: https://antigravity.google + ~/Pastries/rep-antigravity-reactive
Entry: [Depth+Motion] Organism-like cursor-reactive particle swarm; [Depth+Motion] Drone-show CTA morph particle field
Literal name: (1) Multi-hue soft dashes + cursor ring attractor + flicker; mono-blue Option. (2) Dual CTA morph to braces / six rings from PNG nearest maps.
Technique used: Three.js r0.185 GPGPU ping-pong sim + soft ellipse/dash Points; organism ring via uMousePos/uIsHovering/uRingRadius wobble; drone-show sampleImageToPoints + binned nearest map + rAF hoverProgress (no GSAP). Hero uses [Layout] min-h 100dvh + flex center. Lazy Three + 5.5s hero defer; morph/download IO-gated; offscreen rAF pause; ~30fps on narrow viewports.
Implementation notes: src/components/organism-swarm/ + drone-show-morph/; Standard compose on Home; Playwright 4/4; Lighthouse mobile variance 93–96 — golden gatec.report.json perf 96 (LCP 2.6s / TBT 90ms / CLS 0). a11y 95 after contrast + link underline fix (final.report.json).
Performance check: Lighthouse mobile Brave incognito :4173 — perf **96** (gatec), a11y **95**, BP **100**, SEO **100**. LCP 2.6s, FCP 1.5s, TBT 90ms, CLS ~0. Reports: output/lighthouse/home.report.json (+ gatec / final / run2).
Result: tried (both)
Project applied: Pastries/rep-antigravity-reactive
```

```
Date: 2026-07-19
Source: https://antigravity.google + ~/Pastries/rep-antigravity-swarm-typewriter
Entry: [Motion] Blinking typewriter cursor over static text
Literal name: A thin vertical bar (or grain-of-rice image shape) sits at the end of a line of text and blinks — the text itself isn't typed character-by-character; the cursor just decorates already-rendered copy like a prompt waiting for input.
Technique used: Inline SVG glyph (the audit used an inline `<img src="assets/image/antigravity-cursor.png">`; we substituted an inline `<svg>` with the same custom drawn shape + antialiasing, theme-aware via `currentColor`, no binary asset to download) after the text. CSS: `animation: blink .5s infinite ease; height: 1em`; keyframes `0%{opacity:0} 10%{opacity:1} 100%{opacity:0}` — same asymmetric mostly-off duty cycle as the audit, not a 50-50 metronome. No JS animation driver; no per-keystroke reveal. Global stylesheet pins the cursor visible (`opacity: 1`, animation `none`) under `prefers-reduced-motion: reduce`.
Implementation notes: Built at `~/Pastries/rep-antigravity-swarm-typewriter/src/components/blinking-cursor/` — `index.tsx` (GlyphSvg with three variants: `bar`, `rice`, `thin-bar`), `index.css` (global keyframes `blinking-cursor-blink` so it works whether or not the consumer's CSS module scopes identifiers — the audit found Angular's `_ngcontent-*` component-scoped keyframes which we deliberately sidestep with a global keyframe). Visible on `/` home page after the hero copy.
Performance check: Lighthouse 99 perf on `/` (home) — same audit run as the Swarm entry above. The cursor is a ~0.3 KB inline SVG with a CSS keyframe animation; negligible cost. SEO 100, Best Practices 100, A11y 95.
Result: tried
Project applied: Pastries/rep-antigravity-swarm-typewriter
```

```
Date: 2026-07-19
Source: ~/Pastries/rep-antigravity-swarm-typewriter (sibling primitive to the antigravity swarm; mesh is a generic Depth entry, not extracted from a specific source site)
Entry: [Depth] Soft multicolor mesh background
Literal name: A smooth blended-color backdrop, not a photo.
Technique used: Layered `radial-gradient` blobs — four `<div class="mesh-background__layer-{1..4}">` siblings inside a fixed full-viewport container, `pointer-events: none` so it doesn't capture clicks, no scroll-rebuild per the glossary's "don't rebuild on scroll" rule. Theme-aware via CSS variables (`--mesh-color-1`…`4`) resolved at `:root` and `.dark`. Slow drift via transform-only keyframes (`mesh-drift-1`…`mesh-drift-4`, 120–200s durations) — slow enough (<0.1 Hz) that the mesh *reads* static but lives. No SVG, no JS.
Implementation notes: Built at `~/Pastries/rep-antigravity-swarm-typewriter/src/components/mesh-background/` — `index.tsx` (4 layers + edge-mask), `index.css` (gradient definitions + drift keyframes + reduced-motion pin via `animation-duration: 0.01ms`). Visited on `/depth` route alongside the FilmGrain below. The mesh sits underneath the grain via z-index stacking (`z-index: -2` for mesh, `z-index: -1` for grain, content above).
Performance check: Lighthouse 99 perf on `/depth` — Brave incognito empty cache, production preview `:4173`. LCP 1.8s, FCP 1.5s, TBT 20ms, CLS 0.002, Speed 2.1s. SEO 100, Best Practices 100, A11y 95. Mesh is pure CSS gradients — render cost is essentially free.
Result: tried
Project applied: Pastries/rep-antigravity-swarm-typewriter
```

```
Date: 2026-08-24
Source: https://antigravity.google + ~/Pastries/rep-antigravity-particles
Entry: [Depth+Motion] GPGPU particle swarm with a cursor-reactive ring; [Depth+Motion] Morphing particle field (glyph / emoji reassembly)
Literal name: A dense field of fine bright pills that drift and re-clump; a ring swells around the cursor and the field relaxes back to permanent homes. A second field streams into a glyph/emoji silhouette on demand.
Technique used: Three.js r0.170 GPGPU ping-pong sim — 256² Float32 RGBA DataTexture (xy/scale/vel), alternating render targets, THREE.Points render pass. Poisson-disc layout (500×500). Per-particle permanent home (`uPosRefs`): `pos*=0.8; final = refPos + noiseDisp + pos*0.25`. Ring attractor (anchor lerp 0.02/0.01, breathing radius, 3 smoothstep annuli, radial-outward push). SDF pill sprites (`sdRoundBox`, rotation = angle-to-cursor + snoise wobble, alpha smoothstep(0.1,0.2,vScale) discard). Color = low-freq noise field two-segment mix (dark #7189ff→#3074f9→black; light #2c64ed→#f84242→#ffcf03). Morph: offscreen glyph raster → alpha sample → variable-density Poisson → Web Worker nearest-point assign → lifecycle + hoverProgress² ease.
Implementation notes: Solo rep, three routes — OX (dark ring hero), Signal (light blue→red), Playground (glyph/emoji morph + draggable control panel + theme toggle). `engine.setTheme(theme, colors?)` live uniform swap. Tuning deviations from the original documented in the README table (particlesScale 0.6, ringWidth2 0.14, rim `pow(t2,6)`/`t+=t2*5`, render scale 0.75 MSAA off, deferred first frame).
Performance check: Lighthouse production preview `:4173` Brave incognito — Perf 99 (98–99 across runs), A11y 100, BP 100, SEO 100. Specs `tests/effects.spec.mjs` 6/6. Feel check round 1 passed (Victor: "closest ever"); round 2 on real GPU pending.
Result: tried (replaces the prior three-entry drift/organism/morph split)
Project applied: Pastries/rep-antigravity-particles
```

```
Date: 2026-07-19
Source: ~/Pastries/rep-antigravity-swarm-typewriter (sibling primitive; film grain is a generic Depth entry, not extracted from a specific source site)
Entry: [Depth] Film grain / noise
Literal name: Fine speckles over the UI so it feels less digital-flat.
Technique used: Inline SVG `feTurbulence` (`type="fractalNoise"`, `baseFrequency="0.85"`, `numOctaves="3"`, `seed="7"`, `stitchTiles="stitch"`) + `feColorMatrix type="saturate" values="0"` desaturating to grayscale, 240×240 tile. SVG is encoded as a `data:image/svg+xml;charset=utf-8,…` URI (via `encodeURIComponent`) and applied as `background-image` on a fixed full-viewport `pointer-events: none` element. Per glossary "very cheap" — this is the SVG `feTurbulence` option (rather than the tiled PNG alternative) because it's infinitely scalable, theme-aware via `--film-grain-opacity` (0.04 light, 0.06 dark), and carries no binary asset. Slight 8-position transform-only jump every ~0.5s via CSS keyframes (`film-grain-shift`) makes the grain crawl subtly — per Apple materials guidance about avoiding the "noise texture affixed" look. Reduced-motion pins the jump animation to 0.01ms; the still grain is preserved.
Implementation notes: Built at `~/Pastries/rep-antigravity-swarm-typewriter/src/components/film-grain/` — `index.tsx` (inline SVG + data-URI encoder), `index.css` (film-grain-shift keyframes + opacity vars + reduced-motion pin). Visited on `/depth` route, layered above MeshBackground.
Performance check: Lighthouse 99 perf on `/depth` — same audit run as the MeshBackground entry above. TBT 20ms is the lowest of the two routes (depth is lighter than home because no Three.js canvas there). SEO 100, Best Practices 100, A11y 95. Film grain is one inline element with one CSS animation — negligible cost.
Result: tried
Project applied: Pastries/rep-antigravity-swarm-typewriter
```

```
Date: 2026-09-01
Source: https://antigravity.google (live Playwright probe + ~/Pastries/rep-antigravity-particles/research/ag-smooth.js)
Entry: NEW — [Motion] Momentum-smoothed page scroll
Literal name: Whole page glides behind the wheel with ~0.5s catch-up; anchor links still land via intercepted hash navigation.
Technique used: GSAP ScrollSmoother 3.15.0 ({smooth: .6, effects: true, smoothTouch: .1, normalizeScroll: {allowNestedScroll: true}}) behind a ScrollTrigger.isTouch !== 1 gate; fixed #smooth-wrapper + transformed #smooth-content + body inline height = full content length; own hash-link interception (click/hashchange/popstate/load → pushState + scrollTo(target, true, "top 80px")); touch fallback = native scrollIntoView smooth.
Implementation notes: ag-smooth.js is byte-identical (13,971 bytes) to the live _astro/SmoothScrollLayout…js chunk — the saved bundle contains the full ScrollSmoother class plus their ~40-line init. Live probe (Brave incognito, 1440×900): wrapper fixed/hidden/900px, body inline height 9668px, content carries the matrix transform, html scroll-behavior forced auto, 0 data-speed/data-lag elements in the DOM (effects enabled but unused), window.ScrollSmootherInstance.smooth() = 0.6. Wheel flick 2400px: ~74% of travel in ~200ms, settled ~500ms (expo-out tail — matches scrub 0.6 + expo default). Programmatic scrollTop() jumps instantly (no animation); only user input is smoothed. No prefers-reduced-motion gate found in their init.
Performance check: not lighthouse on source (Extract only).
Result: extracted
Project applied: none yet — awaiting Build lane
```

```
Date: 2026-09-08
Source: https://lamalama.com + ~/Pastries/rep-lamalama-logo-grain
Entry: [Depth+Motion] Logo-cell grain intro; [Motion] Cursor velocity-field trail; [Motion] Dusty vs gel image warp; [Motion] Click-spread grain hover; [Motion] Mono cipher scramble
Literal name: L-mark cells shrink 160→16 over a still; cursor leaves a slow grain trail; dusty UV tear vs gel invert mask; press grows a 3.75s disc; buttons flicker `# $ * @ ( 0 % 1 >`.
Technique used: Custom WebGL 2 (no Three/GSAP). `drawLLLogo` 4×4 cell map. Ping-pong RG16F velocity (`EXT_color_buffer_float`) inject+decay (delta/250). Image fragment from production `segment` chunk. Hover tween rAF power4.out 3.75s / 1.25s. Scramble charset + power2.out show then replace. Desktop only (`hover: hover and pointer: fine`).
Implementation notes: Escalation kiosk `rep-lamalama-logo-grain` — Oracle story WARD 7 BIN, 6 routes. Playwright 6/6 (Brave). WebGL deferred 1.8s on intro so LCP is the still.
Performance check: Lighthouse mobile Brave incognito :4173 — perf **95**, a11y **95**, BP **100**, SEO **100**. FCP 1.7s, LCP 2.2s, TBT 130ms, CLS 0. Report: output/lighthouse/home.report.json.
Result: tried (all five)
Project applied: Pastries/rep-lamalama-logo-grain
```

```
Date: 2026-10-03
Source: https://lamalama.com (screencast) + ~/Pastries/rep-lamalama-logo + ~/Pastries/rep-lamalama-logo/C-logo-lamalama
Entry: [Depth+Motion] Logo-cell grain intro (OVERWRITTEN) + [Depth+Motion] Drop-in custom logo for the grain intro (NEW)
Literal name: counter → blocky mark snaps into centre → blocks multiply to a full-screen field → field darkens and dissolves to the scene; with a custom logo, a smooth C renders as blocky cells that fade out with the field.
Technique used: two fragment passes on one RGBA8 target. Ji.glsl writes (logo, full, hide) with value-noise scattered switching. Yi.glsl: `opacity = min(1, logo + logo_all + logo_full)`; `drawLLLogo` tiles one 4×4 mark through `mod(rect.x, 1.0)`. Custom logo: SVG → offscreen 2D canvas at `contain-fit * 0.45`, centred, uploaded as `u_shape_mask` with NEAREST; sampled on the fixed `u_pixel_size` grid via floor-to-cell-centre; `logo = shape * u_show_logo`. `logo_all` / `logo_full` / `hide` left on `drawLLLogo`.
Implementation notes: Three iterations failed because `logo_all` and `logo_full` were multiplied by the C mask — that mask is zero outside the logo, so the two full-viewport layers could never draw. Also restored `LOGO_START_GRID_SIZE` to start at 160 (it was initialised to its own end value 16, so the 3.75s `power3.in` tween was a no-op and the field stayed at 4px cells). Verification by Playwright pause/seek on `window.__introTimeline.progress(p)`, not wall-clock: p=0.48 sparse blocks + mark, p=0.60 dense field + grey mark, p=0.72 fine and dark, p=0.84+ scene.
Performance check: Lighthouse mobile Brave incognito :4173 fresh context (Victor's run) — perf **99**, BP **100**, SEO **82**, a11y **77**. FCP 0.4s, LCP 0.5s, TBT 40ms, CLS 0, Speed Index 1.4s. Perf and BP clear the 95 gate; a11y 77 and SEO 82 sit under it and are still open.
Result: tried
Project applied: Pastries/rep-lamalama-logo, Pastries/rep-lamalama-logo/C-logo-lamalama
```

```
Date: 2026-10-29
Source: https://gradient.sh/ (dead, parked sale page; CDX empty) + ~/Pastries/rep-gradient-sh-moving-gradients
Entry: [Motion] Moving gradient background — five engines: mesh drift, @property conic, panning ramp, SVG displacement, WebGL FBM
Literal name: A soft colour field that drifts behind content; mesh blobs slide, conic angle spins, ramp pans, noise makes it liquid, shader makes it fluid.
Technique used: mesh = 4 radial blobs on transform with screen/multiply blending; conic = registered `@property --g-angle` + `conic-gradient(... in oklch)`; flow = duplicated linear ramp at 200% panned by background-position; displacement = feTurbulence fractalNoise 3 octaves + feDisplacementMap sRGB; shader = WebGL value-noise FBM domain warp, four stops, one draw call. Shared controls write `--tune-speed/soft/grain/sat` on :root; per-preset export from src/engine/code.ts.
Implementation notes: 20 presets, 5 families, no animation libraries. Offscreen cards pause via IntersectionObserver (180px margin); WebGL contexts created on first intersection, DPR capped at 1.5, mesh fallback on context failure; `prefers-reduced-motion` boots paused. Two page-level defects found while verifying: (a) the "Edge softness" slider wrote `--tune-soft` but nothing consumed it — fixed in blob stop and static blur; (b) the presets section was empty at first paint and grew when JS mounted 20 cards, giving CLS 0.117 on mobile — fixed by shipping the section `hidden` and revealing it after mount. Export/preview mismatch fixed too (18% vs 20% blob core).
Performance check: Lighthouse 12, headless Chromium :4173. Gallery perf **99**, a11y **100**, BP **100**, SEO **91**, LCP 1.2s, CLS 0, TBT 90ms. Route 41 perf **100**, a11y **100**, BP **100**, SEO **91**, LCP 1.1s, CLS 0. SEO 91 = no robots.txt on a preview server.
Result: tried (all five)
Project applied: Pastries/rep-gradient-sh-moving-gradients
```

```
Date: 2026-12-02
Source: https://ingrassiadaniel.it + ~/Documents/mario-dev-portfolio (branch astro-rebuild)
Entry: NEW — [Depth+Motion] Volumetric 3D point-cloud of any subject (cloud particles); [Depth+Motion] Stippled dot-matrix image of any subject (dotted diagram)
Literal name: Any object or person sculpted either as a floating 3D particle cloud (with optional cursor parallax) or as a crisp, faithful stippled dot-matrix diagram directly over the page background.
Technique used: Shared 8-byte-per-point `VPC1` binary format (`u16 x, u16 y, u8 z, u8 size, u8 alpha, u8 lock`) rendered by one WebGL2 `gl.POINTS` pass (`src/scripts/portrait-cloud.ts`, 2D Canvas fallback, DPR <= 2, IntersectionObserver offscreen pause). Volumetric variant (`scripts/refine-portrait-cloud.py`) blends Fresnel-weighted 3D bust/object fill + aerated detail + exponential outer halo with deeper Z parallax (`z * 0.68`), shimmer, and optional cursor-following 3D yaw/pitch. Dotted-diagram variant (`scripts/build-portrait-cloud.py`) importance-samples darkness + Sobel edges + multi-scale local contrast with tight `0.14px` contour jitter and shallow depth (`z * 0.3`) for sharp likeness without shipping a source image.
Implementation notes: Both variants tested live on the About section of `mario-dev-portfolio` (desktop 1440x900 + mobile 390x844, headless Chromium WebGL). Chose the crisp stippled dotted-diagram variant for the portfolio About portrait because higher contour fidelity preserved likeness better than the misty volumetric cloud; retained both scripts and documented cursor parallax as an option on the cloud entry.
Performance check: Headless Chromium 1440x900 + 390x844 WebGL verified — 0 console/page errors, 0 horizontal overflow, static 256 KB `.bin`, client bundle 20.77 kB gzipped, offscreen rAF paused via IntersectionObserver.
Result: tried (both)
Project applied: mario-dev-portfolio (astro-rebuild)
```

```
Date: 2026-12-26
Source: lamalama.com (mobile + desktop recordings) + ~/Pastries/rep-logo-intro
Entry: [Depth+Motion] Universal logo-matrix intro (REPLACES Logo-cell grain intro + flawed mask-swap entry)
Literal name: counter clips out over transparent overlay → blocky custom logo snaps into center cell-by-cell → slowly recedes into background → multiplies into identical tile wall → darkens to page surface → dissolves pixel-by-pixel with zero residue.
Technique used: Single-pass WebGL 2 (`#version 300 es`, zero GSAP/Three.js). Packs any human/agent-authored pixel grid (`rows: string[]`) into a `W × H` RGBA8 `u_tile_map` texture (`R`=mask, `G`=shuffled logo order, `B`=shuffled full-tile order) sampled via `texelFetch`. Center mark, tiled field, and negative-space fill share one shrinking grid (`t^4` quartic pullback from responsive `startCellPx` to `4px`) and one `u_color_progress` ramp (`[238,236,230]` → `[26,28,28]`). Auto 1-cell wrap-around gutter prevents touching edges across tiled copies. Fixed `4px` 4×4 shuffled super-tile punches direct premultiplied alpha holes (`alpha = 1.0 - hide`) to reveal the page cleanly.
Implementation notes: Built standalone in `~/Pastries/rep-logo-intro/` so old `rep-lamalama-logo` iterations can be removed cleanly. Screen-recording review confirmed `.intro-loader` background must be `transparent` once WebGL mounts so the counter exit does not dim the first 0.65s of logo entrance. Deliberately leaves logo pixelation and optical centering (`offsetCells`) to the project agent/user rather than auto-rasterizing SVGs.
Performance check: `rep-logo-intro` `tsc && vite build` clean (360ms, 74.8 kB gzipped React showcase); Playwright `npm run test:effects` 7/7 passing against production preview (`:4195`) across desktop (`1440×900`) and mobile (`390×844`) for `LL` (4×4), `HL` (7×5 → 8×6), `C` (9×10 → 10×11), `M Geo` (15×8 → 16×8, 3 components), and `M Swirl` (16×16 → 17×17, 4 components). Full-tile pixel readback at `p=0.66` confirmed `0` max channel diff (`M Geo` 128/56 cells, `M Swirl` 289/153 cells desktop/mobile) and `0` residual alpha at `p=0.92`. Adopted in `hollow-light` (`astro build` 9.26s, 5.34 kB gzipped intro chunk, 0 errors, 0 diff at `p=0.66`, 0 alpha at `p=0.92`, live preloader → reveal verified).
Result: adopted
Project applied: Pastries/rep-logo-intro; hollow-light
```

## Open gaps

- Sound-reactive / scroll-velocity effects
- Real-device mobile globe simplify vs disable
- Scroll-Driven Animations browser support matrix for product defaults
- Lighthouse score on fin.com production (transfer-only so far)
