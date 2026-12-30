---
name: motion-authoring
description: Use when a converted project (build_project --authored) needs its motion authored — turning motion.manifest.json + inert skeletons into real per-section/page motion with parity proof. Covers topology choice (one master scrub vs independent triggers), intent mapping (loader, journey, cursor, canvas, audio, ruler), per-target surfaces (Next hooks/globals vs Vite/Astro modules), reduced-motion, and the verification gate.
---

# Motion authoring — from measured manifest to real motion

Runs only when the user chose a converted project **and** authored motion.
The generator gives you structure, inert skeleton mounts, and
`motion.manifest.json` (measured triggers, `pageTriggers`, initial-hidden
hints). Authoring is the step where those mounts become real motion and
the build is proven against the reference. This is the N2 dogfood recipe
(nesil: one 31.21 s master scrub, exact 25,650 px parity).

> **Profile note:** this skill's tools are `analyze_page_structure`,
> `analyze_scroll_map`, `build_motion_manifest` and retained `build_project` /
> `verify_build`. Examples below use 1.x names (default `full`). On
> `AWWWARDS_MCP_PROFILE=v2`, use
> `inspect_page {request:{kind:"structure", url}}`,
> `analyze_motion {request:{kind:"scroll", url, compact:false}}` (also forwards
> `observedMotion`/`motionEvidence`) and
> `build_motion {request:{kind:"manifest", bands, scrollCensus, evidence?}}`;
> `build_project` and `verify_build` stay flat. The census must be
> `compact:false` — a compact census has no `anims[]` and cannot feed
> `build_motion`; `compact:true` also drops `observed`/`evidence` with notes.
> Full mapping: [v2-routing.md](v2-routing.md).

## 0. Read the reference, not just the census

The census tells you **what** moves and roughly **when**; its selectors are
structural paths, not your ids/classes. Read the site's own motion script
when available and treat the census as corroboration: real trigger count,
pins, scrub ratio, duration, easing vocabulary, stagger delays, which
animations are CSS keyframes vs GSAP vs native scroll timelines.
Use `anims[]` to verify coverage — never to derive timelines.
When captured with `observedMotion:true` and/or `motionEvidence:true`, read
`observed` tracks/keyframes and the `evidence` graph (channels, timing/easing,
pin/snap, interactions, variants, `provenance`, `confidence`, `gaps`) as the
measured starting point - gaps and `null` fields are explicit missing evidence,
not a license to invent values. `analyze_hover_census` with
`interactions:true` supplies measured micro-interaction states (it performs real
input; use it only on URLs you are authorized to inspect).

## 0a. v1.25 authoring flow (data first, then gaps)

1. Capture with the instrument-first sequence: `analyze_scroll_map {
   compact:false, observedMotion:true, motionEvidence:true }` and
   `analyze_hover_census { interactions:true, actions:[...] }` (authorized URLs
   only); add `probe_page`/`dump_computed`/`capture_webgl_program` for exact
   computed values or shader evidence.
2. Emit `build_project --motion <census.json> --authored` (or the MCP
   `build_project` tool with `motion` + `authored`), passing the measured
   `evidence` graph to `build_motion_manifest` when present.
3. Treat the generated output as the baseline: observed keyframe triggers
   already synthesize GSAP timelines; captured `manifest.evidence.interactions`
   already emit `motion.initial.css` and `motion.interactions.js`/`.ts`;
   inner-scroller roots use a guarded runtime `querySelector` with window
   fallback; Next rebuilds remap structural selectors and roots into `<main>`.
4. Author only what remains: census-only triggers (`start:null`, or fewer than
   2 observed keyframes), page-level `pageTriggers`, evidence gaps, and any
   authored refinements. Never duplicate a generated timeline; keep scaffolded
   rows `measured:false` and record authored code separately.
5. Verify with `verify_build { fidelity:true, motionFidelity:true }` (real
   input on authorized URLs; `inconclusive` is unverified). Keep the synthesized
   reduced-motion block and timeline guards, and re-run after each authored
   section.

## 1. Decide the topology before writing code

One question: **one master timeline or independent section triggers?**

- **One master scrub** (tall spacer, fixed stage, single scrubbed trigger) →
  author a page-level `journey` module with one labelled timeline; section
  modules become thin slice builders that add to it. Do NOT split into seven
  independent ScrollTriggers — overlap and hand-offs change.
- **Independent section triggers** → one timeline per section module keyed by
  the manifest's `triggers[]`; the skeletons already have the shape
  (`gsap.context`, measured constants, refresh).

Rows with `start: null` are CSS keyframes or unowned rows — provenance, not an
instruction to build a timeline each.

## 2. Manifest contract

`motion.manifest.json` is **evidence, not an authoring file**:

- consume as generated; never add hand rows or flip `measured`
- record counts verbatim (`sections`, `sectionTriggers`, `pageTriggers`)
- record authored code separately (files + before/after) and keep the delivered
  manifest hash equal to a fresh generation; if you must add rows, mark them
  authored and say so — never `measured: true`
- `pageTriggers` belong to the page-level module, not to a section
- No build yet? `build_motion_manifest({ bands, scrollCensus, evidence?, sections? })`
  scaffolds this manifest shape straight from `analyze_page_structure` +
  `analyze_scroll_map` (+ optional `{label, selector?}` overrides). Its
  envelope is `measured: false` and DOM initial-state hints are empty (no
  markup), so author from the census triggers and record authored code as
  below — never flip the scaffold to `measured: true` by hand.
- Optional measured `evidence` (the `analyze_scroll_map` `motionEvidence:true`
  graph, accepted at top-level `evidence` or `scrollCensus.evidence`) is
  normalized leniently and mapped to `manifest.evidence`, `manifest.variants`
  and trigger `channels`, compact `keyframes`, `snap`, `easeEvidence`,
  `provenance`, `confidence`, `gaps`; legacy manifest output without evidence is
  unchanged. Pass it when you have it — it carries the evidence seams you must
  not invent over.
- `build_project --motion <census.json> --authored` (the MCP `build_project`
  tool exposes the same `motion`/`authored` options) emits
  `motion.manifest.json` plus skeletons and wires them: triggers with ≥2
  observed keyframes synthesize real GSAP ScrollTrigger timelines in Next hooks
  and Vite/Astro modules (scrub/enter; inner-scroller roots use a guarded
  runtime `querySelector` lookup with window fallback, and Next rebuild
  selectors/roots remap to its `<main>` wrapper), while captured manifest
  `evidence.interactions` synthesize into `motion.initial.css` (one deduped
  reduced-motion block) plus `motion.interactions.js`/`.ts`. Census-only
  triggers keep inert TODO placeholders. Author the gaps and verify the result;
  do not hand-flip the delivered manifest.

## 3. Intent map (what to port, what to skip)

| Intent | Port | Skip |
|---|---|---|
| Loader intro | hero sequence from the site's timeline (name, cursor travel, lid, kicker, role, face) | analytics, spinners |
| Master journey | one scrubbed timeline, section `set` times, `--bg` tweens, labelled sections | unrelated scripts |
| Canvas/dust | canvas sized to stage, DPR clamp, bounded count, velocity push, cleanup | unused particle/WebGL libs |
| Cursor | idle tween, intro hand-off, end-state handover | OS cursor replacement |
| Audio | loop element, volume ramp, toggle, `visibilitychange` pause | autoplay assertions |
| Ruler/progress | one control per label, head position = progress | custom scrollbar |
| Copy/forms | clipboard + fallback, status reset | server-side behavior absent from the page |
| Reduced motion | head boot + CSS class; authored code returns before GSAP | "lite" variants nobody asked for |

## 4. Target surfaces (do not double-load GSAP)

| Target | Surface | Rule |
|---|---|---|
| Next | vendor globals via `SiteScripts` (before `MotionRoot`), authored hooks/modules | no `import gsap` in authored code; bounded wait for `window.gsap`/`ScrollTrigger` |
| Vite | `window.gsap`/`ScrollTrigger`/`Lenis` from kept classic tags copied to `dist/src/scripts` | no `import gsap` |
| Astro | same globals, `is:inline` vendor tags; page script first, then sections | no `import gsap` |

Generated skeletons import npm `gsap`; replacing that with the kept global
avoids two copies. An unused `gsap` dependency may remain — harmless, do not
import it.

## 5. Authoring order

Page-level first (loader → journey → cursor → audio → ruler), then sections
that own independent triggers. Keep the same lock discipline as the section
loop: author a section, re-run its section gate (captured geometry +
screenshots + explicit checks), lock it, next. `verify_build` is aggregate
whole-page evidence, not a per-section score; use `verify_flow` for a section's
interactive states and `verify_build { fidelity:true, motionFidelity:true }`
at the end (fix named deltas and re-run; never count `inconclusive` as a pass).

## 6. Verification gate (all must pass)

- Every target builds (`vite build`, `astro build`, `next build` + start probe).
- Desktop 1440×900 at the band anchors (8 stops): scrollHeight ±1 %, identical
  visible section ids, fonts, 0 console/page errors/404s.
- Mobile 390×844 smoke: no horizontal overflow, same anchors/visible sections,
  0 errors.
- Reduced motion: head class applied, fixed stage disabled, no overflow, page
  readable; the synthesized `motion.initial.css` reduced-motion block and any
  generated timeline guards stay in the built output.
- Authored proof: zero references to the dropped site scripts in source and
  build trees; only the kept vendor libs; `SiteScripts` before `MotionRoot`.
- Motion parity: `verify_build { buildUrl, referenceUrl, motionFidelity: true }`
  (retained flat in v2) compares aligned trigger ranges, trajectory, timing/
  easing, pin/snap, interactions and filmstrip/visual/text/scene evidence and
  returns ranked redacted deltas without changing the legacy verdict. It
  performs real Playwright hover/focus/click input on both pages, advertises
  `readOnlyHint:false`, and has no `publicOnly` option — use it only on URLs you
  are authorized to inspect; 120 s default, 600 s max; failures and deadlines
  are `inconclusive`. Add `fidelity:true` for DOM/visual block + viewport-top
  pixel evidence (viewport-top only). Treat `inconclusive` as unverified.

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| Page inert after authoring | authored code started before libs | wait for globals / keep `SiteScripts` first |
| Two GSAP runtimes / odd easing | npm import + vendor global | use the kept global only |
| Hand-offs changed | master scrub split into per-section triggers | one page-level journey, sections slice it |
| Manifest "measured" but wrong | hand rows edited in place | regenerate, or mark authored rows explicitly |
| Motion fine, page broken on mobile | desktop-only authoring | run the 390 smoke every iteration |
| Observed trigger stays inert | census-only row or <2 observed keyframes | author it from the manifest; generated timelines need ≥2 observed keyframes |
| Inner-scroller section does not scrub | captured `scrollRoot` missing/invalid at runtime | generator falls back to window scroll via guarded lookup — check selector/structure |
