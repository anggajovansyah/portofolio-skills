# Section & Component Anatomy Cookbook (100% Vanilla HTML/CSS/SVG/JS)

Color-agnostic, zero-framework component blueprints built strictly with **HTML5, Vanilla CSS custom properties, Inline SVG, and Vanilla JS**. Never default to generic 3-card SaaS grids or Tailwind utilities—pick distinct component shapes across sections so every participant's portfolio has unmistakable visual craft.

> **Token Contract:** Every snippet uses `--bg`, `--bg-alt`, `--surface`, `--ink`, `--ink-muted`, `--hairline`, `--accent-1`, `--accent-2`, `--radius-sm`, `--radius-md`, `--radius-lg`, `--font-display`, `--font-body`.

---

## PART 1 — FIVE NAVIGATION & ADAPTIVE HEADER ARCHITECTURES (`N1–N5`)

Always implement an accessible mobile drawer (`aria-expanded`, `Escape` close, and auto-close on anchor click) plus adaptive light/dark readability if crossing contrasting bands.

### N1. Minimal Split Masthead (Classic Editorial)
Brand lockup on left, crisp nav links + `Unduh CV` action on right, thin bottom hairline that fades in after scroll `> 24px`.
```css
.site-header { position: fixed; inset: 0 0 auto 0; z-index: 40; padding: 1rem var(--gutter); transition: background-color 280ms ease, border-color 280ms ease, color 280ms ease; border-bottom: 1px solid transparent; }
.site-header.is-scrolled { background: color-mix(in srgb, var(--bg) 92%, transparent); border-bottom-color: var(--hairline); }
.site-header.is-over-dark { color: var(--bg); }
.site-header.is-over-dark.is-scrolled { background: color-mix(in srgb, var(--ink) 92%, transparent); }
```

### N2. Floating Adaptive Pill Dock (Compact Top or Bottom Rail)
Centered rounded bar (`max-width: fit-content`, solid `--surface` + `1px solid var(--hairline)` — **never** translucent glassmorphism slop) with a subtle active-section indicator.
```css
.nav-pill-dock {
  position: fixed; top: 1rem; left: 50%; transform: translateX(-50%); z-index: 40;
  display: flex; align-items: center; gap: 0.35rem; padding: 0.35rem 0.5rem;
  background: var(--surface); border: 1px solid var(--hairline); border-radius: 999px;
  box-shadow: 0 10px 28px -18px rgba(0, 0, 0, 0.25);
}
.nav-pill-dock a { padding: 0.45rem 0.9rem; border-radius: 999px; font-size: 0.875rem; font-weight: 500; text-decoration: none; color: var(--ink); }
.nav-pill-dock a.is-active { background: var(--ink); color: var(--bg); }
```

### N3. Editorial Corner Index + Fullscreen Overlay Drawer
Keeps the viewport 95% clear: only the owner's monogram/name on top-left and a crisp `"Menu +"` button on top-right that opens a full-bleed typographic navigation sheet with staggered link reveals.
```html
<header class="corner-nav">
  <a href="#hero" class="corner-brand">Nama Singkat</a>
  <button type="button" class="corner-toggle" id="menu-toggle" aria-expanded="false" aria-controls="nav-drawer">Menu</button>
</header>
<nav class="nav-overlay-drawer" id="nav-drawer" hidden>
  <ol class="drawer-links">
    <li><a href="#tentang">Tentang</a></li>
    <li><a href="#keahlian">Keahlian</a></li>
    <li><a href="#karya">Karya</a></li>
    <li><a href="#kontak">Kontak</a></li>
  </ol>
</nav>
```

### N4. Progress-Integrated Architectural Header
Combines a Swiss drafting-grid header (`1px` hairline cells for Name, Role/Location, and Nav) with a continuous 2px reading progress meter along its bottom edge driven by `pageP` in the LERP engine.

### N5. Vertical Side-Rail Index (Desktop) + Compact Mobile Bar
Fixed vertical chapter indicator (`left: 1.25rem; top: 50%; transform: translateY(-50%)`) showing clean typographic labels that expand on hover/active state on wide viewports (`>= 1100px`), collapsing into a clean horizontal top bar on tablet/mobile.

### Standard Accessible Mobile Drawer Toggle (Required Pattern)
```js
const toggleBtn = document.getElementById("menu-toggle");
const drawer = document.getElementById("nav-drawer");
function setMenu(open) {
  if (!toggleBtn || !drawer) return;
  toggleBtn.setAttribute("aria-expanded", String(open));
  drawer.hidden = !open;
  drawer.classList.toggle("is-open", open);
  document.body.style.overflow = open ? "hidden" : "";
}
if (toggleBtn && drawer) {
  toggleBtn.addEventListener("click", () => setMenu(toggleBtn.getAttribute("aria-expanded") !== "true"));
  drawer.querySelectorAll("a").forEach((a) => a.addEventListener("click", () => setMenu(false)));
  document.addEventListener("keydown", (e) => { if (e.key === "Escape" && !drawer.hidden) { setMenu(false); toggleBtn.focus(); } });
}
```

---

## PART 2 — FIVE PORTRAIT & MEDIA FRAMING STYLES (`M1–M5`)

Always set `object-fit: cover; object-position: top;` on human portraits so heads/eyes are never cropped!

| ID | Frame Style | CSS / SVG Signature | Best Metaphor |
|---|---|---|---|
| **M1** | **Architectural Arch / Pill Cutout** | `border-radius: 999px 999px var(--radius-md) var(--radius-md)` paired with concentric hairline SVG tick arc above the crown. | Editorial, Architecture, Brand |
| **M2** | **Camera Viewfinder Brackets** | Crisp rectangular image flanked by 4 corner SVG `L`-brackets that pull 6px inward on hover/scroll + subtle focal reticle crosshair. | Photography, Film, Media, Events |
| **M3** | **Offset Zine / Paper Collage** | Portrait card tilted `-1.8deg` resting over a dashed/accent offset backdrop plate + rotating circular SVG seal on one corner. | Design, Creative, Writer, Art |
| **M4** | **Masked Parallax Window** | `clip-path: inset(10% 0 10% 0 round var(--radius-lg))` opens to `inset(0)` on scroll while `<img>` counter-pans (`scale(1.12)`). | Storytelling, Cinema, Tech |
| **M5** | **Blueprint Frame + Coordinate Specs** | Hairline bounding box with corner `+` SVG crosshairs and caption bar (`object-position: top`) styled like an engineering plate. | Engineering, Data, Research |

---

## PART 3 — SIX PROJECT SHOWCASE & CARD ANATOMIES (`P1–P6`)

Avoid identical 3-column boxed feature grids (`K1` slop). Choose 1–2 distinct showcase shapes below:

### P1. Editorial Index Rows + Floating Preview Thumbnail
Clean horizontal hairline rows (`Role · Year · Title · Outcome · SVG Arrow`). Hovering or focusing a row smoothly reveals a framed preview thumbnail beside the row (or glides a shared floating preview card).
```css
.index-row {
  display: grid; grid-template-columns: 1fr auto; gap: 1rem; align-items: center;
  padding-block: 1.5rem; border-top: 1px solid var(--hairline);
  transition: padding-inline-start 260ms ease, border-color 260ms ease;
}
.index-row:last-child { border-bottom: 1px solid var(--hairline); }
.index-row:hover, .index-row:focus-within { padding-inline-start: 0.75rem; border-top-color: var(--accent-1); }
```

### P2. Asymmetric Bento Showcase (Dominant Feature + Compact Companions)
A CSS Grid with one dominant `2×2` lead project paired with varied `2×1` and `1×1` companion cards—never uniform equal-sized boxes.
```css
.bento-showcase { display: grid; grid-template-columns: 1fr; gap: 1.25rem; }
@media (min-width: 860px) {
  .bento-showcase { grid-template-columns: repeat(4, 1fr); grid-auto-rows: minmax(210px, auto); }
  .bento-lead { grid-column: span 2; grid-row: span 2; }
  .bento-wide { grid-column: span 2; }
}
```

### P3. Tabbed Dossier / Archive Folder Cards
Each project card features a chamfered/notched top folder tab (`clip-path: polygon(...)` or protruding label tab) + crisp internal rule lines separating **Tantangan**, **Pendekatan**, and **Hasil**.

### P4. Contact Sheet / Annotated Polaroid Filmstrip
Horizontal or staggered cards styled like darkroom contact-sheet frames with crisp `1px` borders, subtle sprocket/frame marks via inline SVG, and handwritten/mono margin annotations.

### P5. Accessible Case-Study Slide-Over / Native `<dialog>` Modal
Lets a scrollytelling page stay ultra-clean while letting visitors click any project card (`"Baca Studi Kasus ↗"`) to inspect full project notes, deliverables, and larger media without leaving the page.
```html
<dialog class="case-modal" id="case-modal" aria-labelledby="case-modal-title">
  <div class="case-modal-inner">
    <button type="button" class="case-modal-close" id="case-modal-close" aria-label="Tutup detail proyek">Tutup ✕</button>
    <h3 id="case-modal-title"></h3>
    <p id="case-modal-meta"></p>
    <img id="case-modal-img" src="" alt="">
    <p id="case-modal-body"></p>
  </div>
</dialog>
```
```js
const modal = document.getElementById("case-modal");
document.querySelectorAll("[data-case-trigger]").forEach((btn) => {
  btn.addEventListener("click", () => {
    document.getElementById("case-modal-title").textContent = btn.dataset.title || "";
    document.getElementById("case-modal-meta").textContent = btn.dataset.meta || "";
    document.getElementById("case-modal-body").textContent = btn.dataset.body || "";
    const img = document.getElementById("case-modal-img");
    if (btn.dataset.img) { img.src = btn.dataset.img; img.alt = btn.dataset.title || ""; img.hidden = false; }
    else { img.hidden = true; }
    modal.showModal();
  });
});
document.getElementById("case-modal-close")?.addEventListener("click", () => modal.close());
modal?.addEventListener("click", (e) => { if (e.target === modal) modal.close(); });
```

### P6. Interactive Category Filter + Smooth Crossfade
Category filter pills (`aria-pressed="true/false"`) let visitors filter projects or experiences cleanly in Vanilla JS without page jumps.
```js
filterBtns.forEach((btn) => {
  btn.addEventListener("click", () => {
    const cat = btn.dataset.filter;
    filterBtns.forEach((b) => b.setAttribute("aria-pressed", String(b === btn)));
    projectCards.forEach((card) => {
      const show = cat === "all" || card.dataset.category === cat;
      card.hidden = !show;
      if (show) card.animate([{ opacity: 0, transform: "translateY(8px)" }, { opacity: 1, transform: "none" }], { duration: 240, easing: "ease-out" });
    });
    measureLayout(); // Always re-measure cached scroll heights after filtering!
  });
});
```

---

## PART 4 — SIX COMPLETE CAPABILITIES & SVG DIAGRAM STAGES (`C1–C6`)

Each capability entry MUST pair its label with **1 crisp narrative sentence** explaining *what it builds or solves* (never raw tag clouds). Pair these layouts with the SVG math in `references/svg-motion-cookbook.md`.

### C1. Pinned Assembling Isometric Product Stack
Split layout (`240vh` height, `sticky` stage): Left side holds an inline SVG isometric stack (`4–5` `<g class="iso-slab">` diamond layers that drop down sequentially and compress at `p > 0.84`); right side highlights the matching narrative card for the active slab.

### C2. Horizontal Pipeline Track + Scroll-Drawn SVG Workflow (`H1`)
Combines `scroll-choreography-cookbook.md` pattern `H1` with a continuous `<svg>` spline drawn behind the horizontal cards (`stroke-dashoffset`) linking Stage 1 → Stage 2 → Stage 3 → Stage 4.

### C3. Sticky Stacking Capabilities Dossier (`V1`)
Stacks `3–5` full-width cards (`position: sticky; top: calc(88px + var(--i) * 20px)`), each housing a bespoke inline SVG mini-diagram on the right and crisp skill narrative on the left.

### C4. Blueprint-to-Solid Wireframe Grid Sweep
2-column asymmetric matrix where cards begin as dashed architectural blueprints (`border-style: dashed`, stroke-only SVG icons) and crystallize sequentially into solid filled cards as the vertical scroll wave passes them.
```css
.bp-tile {
  border: 1.5px dashed var(--hairline); background: transparent; border-radius: var(--radius-md); padding: 1.75rem;
  transition: border-style 280ms ease, background-color 360ms ease, border-color 360ms ease;
}
.bp-tile.is-solid { border-style: solid; border-color: var(--accent-1); background: var(--surface); }
```

### C5. Interactive Orbital / Constellation Radar
Pinned `220vh` stage: Left side shows an interactive SVG wheel with `N` orbiting capability nodes rotating smoothly around a center emblem (while node labels counter-rotate to stay horizontal); right side displays the spotlighted skill card—also clickable for direct jump!

### C6. Kinetic SVG Harmonic Bars / Equalizer Index
Clean interactive rows where each skill row contains a custom horizontal SVG waveform / segmented precision bar that draws outward (`scaleX` or `stroke-dashoffset`) when entering viewport center and expands slightly on hover/focus.
```html
<div class="harmonic-row">
  <div class="harmonic-info">
    <h3>Nama Keahlian</h3>
    <p>Satu kalimat konkret tentang masalah apa yang diselesaikan dengan keahlian ini.</p>
  </div>
  <svg class="harmonic-svg" viewBox="0 0 240 32" aria-hidden="true">
    <path class="harmonic-wave" d="M4,16 Q28,4 52,16 T100,16 T148,16 T196,16 T236,16" fill="none" stroke="var(--accent-1)" stroke-width="2.5" stroke-linecap="round"/>
  </svg>
</div>
```

---

## Reduced Motion Baseline
```css
@media (prefers-reduced-motion: reduce) {
  .index-row, .bp-tile, .corner-toggle, .nav-pill-dock a { transition: none !important; }
}
```
