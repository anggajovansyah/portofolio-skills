---
name: vanilla-scrollytelling
description: "Comprehensive zero-dependency technical engine and 40+ mechanic animation arsenal for building wildly creative, 60fps Vanilla HTML/CSS/JS/SVG scrollytelling websites. Features modular cookbooks for Vertical & Horizontal Scrolling, SVG Motion Math, and 8 Distinct Footer Architectures."
---

# Vanilla Scrollytelling Engine & Expanded Animation Arsenal

Engineer studio-grade, expressive scrollytelling websites using **100% Vanilla HTML5, CSS3, Inline SVG, and JavaScript**—zero external libraries, zero build tools, butter-smooth 60fps performance.

### Companion Reference Cookbooks (Load as Needed!)
1. **`references/scroll-choreography-cookbook.md`** — Copy-ready Vanilla CSS/JS recipes for **Vertical (`V1–V8`)**, **Horizontal (`H1–H6`)**, **Multi-Axis / Diagonal**, and **Scroll-Velocity Momentum** mechanics.
2. **`references/hero-manifesto-cookbook.md`** — Complete HTML/CSS/SVG/JS recipes for **6 Hero Openings (`A1–A6`)** and **6 Manifesto Typographic Scrubs (`B1–B6`)**.
3. **`references/section-components-cookbook.md`** — 100% Vanilla CSS/HTML/SVG component variations for **Headers/Nav (`N1–N5`)**, **Media Frames (`M1–M5`)**, **Showcase & Card Anatomies (`P1–P6`)**, and **Capabilities Diagrams (`C1–C6`)**.
4. **`references/micro-interactions-cookbook.md`** — 10 modular tactile pointer & scroll details (`MI-1` to `MI-10`): Magnetic CTA, Spotlight, 3D Tilt, Split-Flap Roll, Ink Stamp, Palette Confetti, Progress Gauges, Counters, Clip Wipes, and Comparison Scrub.
5. **`references/svg-motion-cookbook.md`** — Unified LERP Scroll Engine, SVG path drawing + point-on-path tracer, morphing Bezier curves, isometric/orbital/blueprint/dial SVG math.
6. **`references/footer-finale-cookbook.md`** — Complete HTML/CSS/JS templates for **8 completely different Footer & Contact Finale architectures (`F1–F8`)**.

---

## 1. Core Engineering Foundation: Unified LERP Scroll Engine

Every scrollytelling site MUST run on one unified, zero-thrash scroll conductor:

1. **Zero Layout Thrashing (`measureLayout()`):** Cache every section `top`, `height`, track `scrollWidth`, `vh`, `vw`, and `docScrollable` ONLY on init, `resize`, `load`, and `document.fonts.ready`. **Never call `getBoundingClientRect()` or `offsetHeight` inside `renderFrame()`.**
2. **LERP-Damped Physics + Scroll Velocity (`velocity`) + Auto-Sleep:**
   - Capture raw `targetScroll = window.scrollY` in `{ passive: true }` scroll listener.
   - Interpolate `smoothScroll += (targetScroll - smoothScroll) * 0.095` in a single `requestAnimationFrame` loop.
   - Compute damped `scrollVelocity = clamp(targetScroll - smoothScroll, -80, 80)` — optional kinetic fuel for subtle horizontal card skew, SVG ribbon tilt, or wave amplitude!
   - Auto-sleep when settled (`Math.abs(diff) <= 0.35`) so idle CPU usage drops to `0%`.
3. **100% Two-Way Reversible Scrubbing:** Compute every scroll-linked transform deterministically from normalized progress `p = clamp01(...)` so scrolling backward rewinds every effect cleanly.
4. **Bottom-of-Page Completion Guarantee:** For closing/footer animations, compute `finaleP = Math.max(entryP, endP)` where `endP = clamp01(1 - (docScrollable - smoothScroll) / endWindow)` so tall 4K/ultrawide screens always reach `100%` completion.
5. **GPU-Composited Properties Only:** Animate `transform` (`translate3d`, `scale`, `rotate`, `rotateX`, `skewX`), `opacity`, `clip-path`, SVG attributes (`transform`, `stroke-dashoffset`, `d`, `cx`/`cy`), and CSS custom properties.
6. **Responsive, Mobile & A11y Safety:** Never hijack wheel/trackpad scrolling. Provide clean mobile touch fallbacks (`scroll-snap` or vertical stack) for pinned horizontal tracks, `@media (max-height: 610px)` static safety for pinned `100svh` stages, and complete `@media (prefers-reduced-motion: reduce)` overrides.
7. **Separated Self-Contained Output (`my-portofolio/`):** Write semantic HTML (`my-portofolio/index.html`), Vanilla CSS (`my-portofolio/styles.css`), and classic deferred JS (`my-portofolio/script.js` via `<script defer src="./script.js"></script>`, never `type="module"` so `file://` works offline), copying used `./assets/` and `./cv.pdf` into `my-portofolio/`.

---

## 2. Directional Scrolling Arsenal: Vertical, Horizontal & Multi-Axis

**Workshop Golden Rule:** Combine **vertical scroll choreography** with **at least one horizontal or multi-axis scroll moment** per website, and **never repeat the same mechanic on consecutive beats**.

### A. Vertical Scrolling Mechanics (8 Distinct Patterns)

| ID | Mechanic | Visual Behavior | Best For |
|---|---|---|---|
| **V1** | **Tactile 3D Sticky Stacking Deck** | Cards pin sequentially (`position: sticky` with staggered `top`); as each new card rises, covered cards recede (`scale: 1 → 0.93`, soft dim) leaving colored header tabs visible like archive folders. | Capabilities, Process Steps, Case Studies |
| **V2** | **Sticky Visual Stage + Vertical Progress Rail** | Sticky media frame (`45%`) swaps visuals with `clip-path` wipe & morphs `--stage-accent` per item while a vertical rail (`scaleY`) fills continuously alongside scrollable entries (`55%`). | Karya & Prestasi, Case Study Proof |
| **V3** | **Counter-Scroll Asymmetric Masonry** | Two offset columns glide vertically in opposite directions (`-36px` vs `+36px`) while photos inside each card counter-pan smoothly (`scale(1.12)` + `translateY`). | Visual Projects, Gallery, Photography |
| **V4** | **Split-Screen Opposing Scroll Columns** | Left column pins or scrolls upward while right column travels downward (opposite vertical polarity), meeting in visual alignment at each paired project/story beat. | Before/After, Problem/Solution, Dual Bio |
| **V5** | **Vertical Timeline River with SVG Path Tracer** | A winding vertical SVG spine snakes between alternating left/right milestones; scroll draws the path (`stroke-dashoffset`) with a glowing dot lighting up each node as it passes. | Career Journey, Education, Achievements |
| **V6** | **Curtain Unveil / Layered Sheet Lift** | Full-bleed section (`z-index: 2`) lifts smoothly upward off a pinned underlying section (`position: sticky; top: 0; z-index: 1`), creating a crisp physical page-turn effect. | Hero → Manifesto, Section Transitions, Footer |
| **V7** | **Vertical Depth Tunnel / Aperture Zoom-Through** | Pinned frame expands continuously from a centered pill/arch/circle `clip-path` (`inset(18% 22% round 120px)`) to full bleed (`inset(0% 0% round 0px)`) while inner imagery settles (`scale 1.15 → 1`). | Hero Exit, Feature Project Reveal |
| **V8** | **Expanding Vertical Accordion Filmstrip** | Clean typographic rows expand their widescreen photo smoothly (`grid-template-rows: 0fr → 1fr` + `clip-path` wipe) when entering the center viewport focus zone or on click. | Dense Achievement Lists, Editorial Archives |

### B. Horizontal & Multi-Axis Scrolling Mechanics (7 Distinct Patterns)

| ID | Mechanic | Visual Behavior | Best For |
|---|---|---|---|
| **H1** | **Vertical-to-Horizontal Pinned Gallery Track** | Vertical scroll locks the viewport (`260–340vh`) and translates a wide row of rich cards smoothly right-to-left while a synchronized SVG progress line draws behind them. | Keahlian, Karya Showcase, Exhibition |
| **H2** | **Horizontal Track + Velocity Momentum Skew** | Enhances H1 with subtle kinetic `skewX(clamp(velocity * -0.08, -4deg, 4deg))` and dynamic center-card focal lift (`scale 0.94 → 1.03`) as cards glide past viewport center. | Creative Portfolios, Visual Designers |
| **H3** | **Dual Opposing Kinetic Horizontal Ribbons** | Two stacked horizontal tracks (typography, keywords, or compact visual tiles) glide in opposite directions (`left` vs `right`) directly scrubbed by vertical scroll progress. | Manifesto Interlude, Skills Strip, Divider |
| **H4** | **Pinned Horizontal Timeline with Floating SVG Milestones** | Vertical scroll glides a panoramic horizontal timeline ruler complete with SVG tick marks, moving indicator needle, and alternating above/below milestone cards. | Prestasi, Pengalaman, Roadmap |
| **H5** | **Split-Curtain Horizontal Headline Parting** | Two giant display text lines slide apart horizontally (`-14vw` left, `+14vw` right) on scroll, physically parting to reveal an interactive SVG sculpture or portrait behind them. | Hero Opening / Exit |
| **H6** | **Diagonal / Zig-Zag Scroll Choreography** | Cards or SVG panels glide diagonally along a `45°` or alternating zig-zag vector (`translate3d(x, y, 0)`) as the user scrolls vertically, breaking rigid rectangular grids. | Creative Tech, Architecture, Art |
| **H7** | **Horizontal Closing Credits / Contact Reel** | At page end, vertical scroll glides a horizontal strip of interactive contact cards, availability note, and oversized kinetic display name smoothly into rest alignment. | Footer / Contact Finale |

---

## 3. Hero, Manifesto & Capabilities Mechanics

### C. Hero & Opening Choreographies (Pick 1)
- **A1. Radial SVG Scatter & Recede:** Modular hero SVG shapes disperse radially on scroll while headline scales down softly.
- **A2. Split-Curtain Horizontal Parting (H5):** Giant display lines part horizontally to unveil centerpiece visual.
- **A3. Aperture Mask Zoom-Through (V7):** Framed arch/pill/viewfinder expands seamlessly into full viewport.
- **A4. Typographic Counter-Scroll Planes:** Outlined watermark + headline + SVG instruments drift on 3 independent depth planes.
- **A5. Rotating Precision Instrument / Shutter Iris:** Custom SVG compass, drafting dial, or camera iris rotates/opens proportionally on scroll.
- **A6. Kinetic Masked Cascade + Curtain Lift (V6):** Hero pins quietly while the next contrasting chapter rises over it like a heavy editorial sheet.

### D. Manifesto & Typographic Scrubs (Pick 1)
- **B1. Word-by-Word Scrub + Reversible Highlight + Keyword-Synced SVGs:** Pinned chapter illuminates each word sequentially while matching SVG accents & chips light up.
- **B2. Cinema Rack-Focus Blur-to-Sharp:** 3–4 manifesto lines transition smoothly from soft lens blur into razor-sharp focus one line at a time.
- **B3. Hollow-to-Solid Liquid Text Fill:** Outlined display text fills solid left-to-right per line via `clip-path: inset(0 X% 0 0)`.
- **B4. Opposing Kinetic Dual Marquee (H3):** Two opposing scroll-scrubbed typographic ribbons framing a crisp central thesis.
- **B5. Expanding Pull-Quote Brackets + Scroll-Drawn Underline:** SVG corner brackets expand outward while an expressive SVG path draws beneath the key phrase.
- **B6. Masked Line-Swap Narrative:** Pinned viewport cross-wipes 3 concise manifesto statements in place via vertical `clip-path` masks as an SVG emblem morphs beside them.

### E. Capabilities & SVG Diagram Stages (Pick 1)
- **C1. Assembling Isometric Product Stack:** 4–5 isometric SVG slabs drop sequentially into place then compress into one unified system block.
- **C2. Vertical-to-Horizontal Pipeline Track (H1):** Horizontal pinned cards connected by a scroll-drawn SVG workflow line.
- **C3. Tactile 3D Sticky Stacking Dossier (V1):** Layered archive cards with subtle scale recession and bespoke SVG corner diagrams.
- **C4. Blueprint-to-Solid Wireframe Sweep:** Dashed architectural tiles & stroke-only SVG icons crystallize into solid color cards as a scroll wave sweeps down.
- **C5. Interactive Orbital / Constellation Radar:** Central SVG hub rotates on scroll, locking each orbiting capability node into the spotlight while drawing connector lines to the active description card.
- **C6. Kinetic SVG Harmonic Bars / Equalizer Index:** Horizontal interactive rows with scroll-drawn SVG wave/bar geometry that expands when entering center view or hovering.

---

## 4. Eight Distinct Footer & Contact Finale Architectures (Pick 1!)

**NEVER treat one footer pattern as default.** Choose the architecture in `references/footer-finale-cookbook.md` that best completes the participant's Visual World Metaphor:

| ID | Footer Architecture | Signature Motion & Visual Feel | Ideal Metaphor |
|---|---|---|---|
| **F1** | **Theater Curtain Unveil Footer** | `<main>` lifts away (`z-index: 2`) to uncover a sticky/underlay footer waiting beneath (`position: sticky; bottom: 0; z-index: 1`) with subtle parallax settle (`translateY` + `scale`). | Exhibition, Events, Cinema, Editorial |
| **F2** | **Tactile 3D Calling Card + Ink Stamp Colophon** | Interactive 3D perspective tilt card (`rotateX`/`rotateY` following pointer) paired with a scroll-rotating SVG seal/stamp and clean contact links. | Designer, Consultant, Writer, Creative |
| **F3** | **Swiss Architectural Title-Block + SVG Fluid Fit Name** | Crisp drafting-grid footer (works great in light or warm paper!) with structured metadata boxes, hover-sliding SVG arrows, and an edge-to-edge **SVG `<text viewBox>` scale-fit wordmark** (100% unclipped on any screen!). | Architect, Engineer, Analyst, Swiss Grid |
| **F4** | **Giant Kinetic CTA + Scroll-Drawn Signature + Orbital Dock** | Monumental centered invitation underscored by a real-time scroll-drawn SVG ribbon, flanked by orbital contact pills and tactile copy-email toast. | Researcher, Speaker, Educator, Founder |
| **F5** | **Horizontal Closing Credits Reel (H7)** | Vertical scroll glides a horizontal track of contact channel cards + giant counter-gliding display name into place. | Filmmaker, Photographer, Storyteller |
| **F6** | **Rising Multi-Layer SVG Horizon / Topographic Wave** | 2–3 layered inline SVG topographic waves rise at opposing parallax speeds at page bottom, revealing contact links perched along the horizon. | Environmental, Data, Travel, Organic |
| **F7** | **Themed Interactive Pass / Postcard Sheet** | Framed "Backstage Pass / Spec Sheet / Contact Sheet" card with custom SVG perforations, one-click copy-email stamp animation, and responsive multi-line name lockup. | Event Organizer, Media, Brand Strategist |
| **F8** | **Expanding Aperture Portal + Shape Reunion + Infinite Marquee** | Rounded high-contrast card expands to full bleed (`scale 0.92 → 1`), Hero SVGs reunite, split-flap cards unfold, and name runs in an infinite horizontal marquee. | Product Builder, Tech Studio |

*(Tactile micro-interactions in `references/micro-interactions-cookbook.md` can be mixed selectively into any section or footer!)*

---

## 4B. Component & Micro-Interaction Matrix (Zero Repeat Across Participants!)

Beyond scroll physics, vary **component shapes** per participant using `references/section-components-cookbook.md` and `references/micro-interactions-cookbook.md`:
- **Navigation (`N1–N5`):** `N1` Minimal Split Masthead | `N2` Floating Solid Pill Dock | `N3` Editorial Corner Index + Fullscreen Drawer | `N4` Progress-Integrated Grid Header | `N5` Vertical Side-Rail Index.
- **Portrait & Media Frames (`M1–M5`):** `M1` Architectural Arch Cutout | `M2` Camera Viewfinder Brackets | `M3` Offset Zine Paper Collage | `M4` Masked Parallax Window | `M5` Blueprint Coordinate Plate.
- **Project Showcase & Cards (`P1–P6`):** `P1` Editorial Index Rows + Hover Preview | `P2` Asymmetric Bento (`2×2` lead) | `P3` Tabbed Dossier Folder Cards | `P4` Contact Sheet / Polaroid Strip | `P5` Accessible `<dialog>` Case-Study Modal | `P6` Interactive Category Filter Tabs.
- **Micro-Interactions (`MI-1` to `MI-10` — pick 2–4):** Magnetic CTA (`MI-1`), Cursor Spotlight (`MI-2`), 3D Card Tilt (`MI-3`), Split-Flap Roll (`MI-4`), Ink-Stamp Copy (`MI-5`), Palette Confetti (`MI-6`), Scroll Progress Gauge (`MI-7`), Verified Stat Counter (`MI-8`), Clip-Path Wipe (`MI-9`), Before/After Scrub (`MI-10`).

---

## 5. Pre-Ship Technical QA Checklist

1. **Zero Layout Thrashing:** Zero `getBoundingClientRect()` / `offsetHeight` / `scrollWidth` reads inside `renderFrame()`.
2. **Horizontal Scroll Overflow Safety:** Never allow horizontal page scrollbar (`overflow-x: clip` on `.section-wrap` and `body`, while keeping `position: sticky` ancestors free of `overflow: hidden`).
3. **SVG ViewBox Safe Bounds:** Verify all SVG text callouts and max scatter/hover transforms stay clean without unwanted clipping.
4. **True Two-Way Reversibility:** Fast flick down and slow scroll up restore exact prior states on every vertical & horizontal scrub.
5. **Bottom Completion on Tall Screens:** Verify the chosen Footer Architecture finishes `100%` cleanly at `maxScroll` on `1440×1200` viewports.
6. **Responsive & Mobile Parity:** Verify `390px`, `768px`, `1024px`, `1440px`, horizontal track touch-snap fallback on mobile, `@media (max-height: 610px)` sticky safety, and full `@media (prefers-reduced-motion: reduce)` overrides.
7. **Zero Clichés & Clean Assets:** Exact `./assets/` filenames, valid semantic lists, zero console errors, zero blinking live dots, zero unwanted numbered chapter eyebrows, unclipped footer name.
