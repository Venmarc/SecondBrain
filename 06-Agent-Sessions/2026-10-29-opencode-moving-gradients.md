> **One-line Summary**: Built and verified a 20-preset moving-gradient engine (five independent techniques) plus an oracle-driven 1996 route page, after confirming gradient.sh is a parked domain with no archive capture.

**Date:** 2026-10-29
**Agent:** OpenCode
**Project:** none (Pastries sandbox: `Pastries/rep-gradient-sh-moving-gradients`)

## Goal
Extract how `gradient.sh` produced moving gradients, turn the knowledge into a tweakable 20-preset engine viewable in a browser, and build a second page that uses at least two presets under a binding oracle draw.

## Standing Directives Given This Session
None new. Existing rules applied: no code comments in project code; no package installs without need; nothing committed or pushed.

## User Prompts (Extracted, Not Compressed)
Session resumed from a compacted checkpoint, so the opening request is recorded here as the checkpoint carried it, not as a fresh quote.

- **Prompt:** "continue"
  **Overrode/Added:** Resumed the verification-and-documentation half of the task: Lighthouse on the route page, final screenshots, extraction doc, tests, vault notes.
- **Constraints carried from the brief:** source is `https://gradient.sh/`; use other open-source knowledge too; knowledge captured under `~/Pastries`; 20 presets viewable in a browser; second page built from `~/oracle/ORACLE.md` using at least two gradients; copy follows `~/oracle/COPY.md`; oracle draws are binding and must not be rerolled; no code comments.

## Reference Files / Media
- `~/oracle/ORACLE.md` — binding draw (job site, method 3, no fallback): 1996 personal homepage look, bus-route structure, running "minutes wasted" counter.
- `~/oracle/COPY.md` — copy rules used for the route page.
- `~/Documents/SecondBrain/03-Resources/Tools/Effects_Glossary.md` — status gates; entry added at `tried`.
- `/tmp/opencode/gradient-sh.html` — saved copy of the live parked page (58,107 bytes) used as evidence.

## Root Cause Log

| Symptom | Root Cause | Fix Applied | Confidence |
|---|---|---|---|
| "Edge softness" slider moved, preview did not change | `setTune` wrote `--tune-soft` on `:root`, but no rule or inline style read it; only speed, grain, and saturation were consumed | Blob falloff stop became `calc(${soft}% * var(--tune-soft, 1))`; static blur became `blur(calc(${px}px * var(--tune-soft, 1)))` | Confirmed (screenshot diff at 0.6 vs 1.25 differs) |
| Mobile CLS 0.117, Lighthouse performance 96 | Presets section existed as a rendered 0-height box, then JS appended 20 cards after first paint, so the section grew and shifted | Section ships `hidden`; `main.ts` reveals it after cards and chips are built | Confirmed (observer recorded one shift, then none; Lighthouse CLS 0) |
| Lighthouse a11y 98, `heading-order` failure | Cards used `h3` directly under the `h1`, with no `h2` in between | Card titles became `h2`; `.card h3` selector renamed | Confirmed (a11y 100) |
| Exported mesh CSS drifted from the preview | `code.ts` wrote an 18% blob core while `mount.ts` rendered 20% | Export set to 20% | Confirmed by reading both sources |
| Gallery grid appeared empty in the first screenshot pass | `mountGradient` replaced `host.className`, which exists to add `g g--family`; previews lost their `.g` styles in that pass | Host uses `classList.add` so existing classes survive | Confirmed |
| Playwright `connectOverCDP` timed out on the shared browser | Playwright 1.64 client against the running Chromium build on :9242 | Verification ran over raw CDP first; tests launch their own Chromium with `executablePath` | Confirmed |
| `npm run shoot` exited 1 with a 404 console error | Browser requested `/favicon.ico` and the preview server had none | Inline SVG data-URI icon on both pages | Confirmed |

## Research Conducted
- **Searched/Consulted:** live `gradient.sh` (parked sale page, `$45,000`), Wayback CDX (`[]` — no captures), `neat.firecms.co` / `neat.rebase.pro` bundle (WebGL FBM generator with uniform-driven shader), MDN `@property`, `conic-gradient`, `feDisplacementMap`, Inigo Quilez domain warping, Kevin Hufnagl's Stripe mesh breakdown, CSS-Tricks conic almanac.
- **Should have been consulted but wasn't:** no archived build exists, so no byte-level comparison was possible; stated plainly in `docs/EXTRACTION.md`.

## Subagent Snags
None; no subagents used.

## Decisions & Pivots
- Rejected animated GIF and video loops (banding, fixed output, no tuning). Rejected canvas-2D redraw (slower than four composited layers, no CSS export).
- Five engines chosen so each has a distinct cost profile: composited transforms, registered property, paint pan, CPU filter, GPU shader.
- Kept the "one animated gif max" oracle clause satisfied with zero GIFs; the only motion is two CSS gradients (fake webcam + bus wheel).
- Shader presets fall back to a mesh build when WebGL fails, rather than showing a black box.
- Lighthouse stayed the acceptance gate; 95+ on performance and best practices, a11y corrected to 100 rather than waived on the preview.

## Steps Taken / Actions
1. Confirmed the source domain is dead and unarchived; captured evidence.
2. Built the engine (types, 20 presets, mount, shader, grain, tuning, export) and the gallery shell.
3. Built the route page to the oracle draw, with cam and wheel gradients and a live wasted-minutes counter.
4. Tuned presets against full-page screenshots: larger softer blobs, `multiply` for light mode, duplicated flow ramps, higher-chroma conic, stronger paper-lantern palette.
5. Wrote `tests/effects.spec.mjs` (11 specs, one per engine plus shared controls, reduced motion, and the route page) with `node:test` + Playwright.
6. Wrote `scripts/shoot.mjs` with a scroll warm-up so lazy WebGL cards appear in full-page shots.
7. Fixed four defects found during verification (softness slider, CLS, heading order, export mismatch).
8. Wrote `docs/EXTRACTION.md` and `README.md`; appended the glossary entry and this log.

## Files Touched
- `~/Pastries/rep-gradient-sh-moving-gradients/src/engine/{presets,mount,code,types}.ts` — preset palettes, blob falloff, export parity. Related to Root Cause rows 1 and 4.
- `~/Pastries/rep-gradient-sh-moving-gradients/index.html` — `details` panel, `hidden` presets section, inline icon. Related to rows 2 and 7.
- `~/Pastries/rep-gradient-sh-moving-gradients/src/gallery/{main.ts,gallery.css}` — reveal after mount, panel summary styling, `h2` cards. Related to rows 2 and 3.
- `~/Pastries/rep-gradient-sh-moving-gradients/tests/{effects.spec.mjs,browser.mjs,serve.mjs}` — new suite.
- `~/Pastries/rep-gradient-sh-moving-gradients/scripts/shoot.mjs` — new screenshot harness.
- `~/Pastries/rep-gradient-sh-moving-gradients/{README.md,docs/EXTRACTION.md}` — new docs.
- `[[03-Resources/Tools/Effects_Glossary.md]]` — new entry `[Motion] Moving gradient background` plus a verified log block.

## Vault Updates This Session
- `[[ANTI_PATTERNS.md]]`: No changes — line count after edit: 129. Split triggered: No.
- Project `AGENTS.md`: No changes (sandbox repo has no project instructions file).
- `[[03-Resources/Tools/Effects_Glossary.md]]`: added one `tried` entry covering five engines and a matching verified log block.

## Extractions
- A UI control that writes a CSS variable is not wired until something reads it; verify sliders by rendered difference, not by variable value.
- JS-mounted lists above the fold cause layout shift; ship the container `hidden` and reveal it after mount.
- Lazy WebGL cards stay blank in full-page screenshots unless the capture scrolls the page first.

## Open Questions & Next Steps
- SEO 91 on both pages is the missing `robots.txt` on a preview server; add one only if the pages get hosted.
- `--ease-*` tokens were taken from the glossary playbook because `~/.agents/skills/_shared/MOTION-STANDARDS.md` is absent on disk; reconcile if that file returns.
- Nothing is committed; the directory is not a git repository and no remote push was authorised.

**Tags:** #agent-session
