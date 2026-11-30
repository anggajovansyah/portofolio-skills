# Vertical, Horizontal & Multi-Axis Scroll Choreography Cookbook

Color-agnostic, zero-dependency 60fps Vanilla CSS & JS recipes for **diverse vertical and horizontal scrolling mechanics**. Always plug these into the **Unified LERP Scroll Engine** (`references/svg-motion-cookbook.md`) so every calculation uses `smoothScroll` and cached `layout` metrics (zero layout thrashing).

> **Important Sticky Rule:** Never put `overflow: hidden` on an ancestor of a `position: sticky` element—always use `overflow-x: clip` instead, or sticky pinning will silently break!

---

## PART 1 — HORIZONTAL & MULTI-AXIS SCROLLING PATTERNS

### H1 + H2. Vertical-to-Horizontal Pinned Gallery Track (With Velocity Skew & Center Focus)

Turns vertical scroll into a silky horizontal exhibition glide, complete with an SVG progress path, subtle momentum skew (`skewX`), and center-card focal lift. Degrades cleanly to native horizontal `scroll-snap` on mobile!

```html
<section class="h-track-chapter section-wrap" id="h-gallery">
  <div class="h-track-sticky" id="h-sticky">
    <div class="container h-track-head">
      <h2>Keahlian &amp; Proses</h2>
      <div class="h-track-meter" aria-hidden="true">
        <div class="h-track-meter-fill" id="h-meter-fill"></div>
      </div>
    </div>

    <div class="h-track-viewport">
      <!-- Optional continuous SVG connecting line behind cards -->
      <div class="h-track-rail" id="h-rail">
        <article class="h-card">...</article>
        <article class="h-card">...</article>
        <article class="h-card">...</article>
        <article class="h-card">...</article>
        <article class="h-card">...</article>
      </div>
    </div>
  </div>
</section>
```

```css
.h-track-chapter { position: relative; height: 300vh; }
.h-track-sticky {
  position: sticky; top: 0; height: 100svh;
  display: flex; flex-direction: column; justify-content: center; gap: 2rem;
  overflow: hidden;
}
.h-track-viewport { width: 100%; overflow: visible; padding-inline: var(--gutter); }
.h-track-rail {
  display: flex; align-items: stretch; gap: clamp(1.25rem, 2.5vw, 2rem);
  width: max-content; padding-right: clamp(2rem, 8vw, 6rem);
  will-change: transform;
}
.h-card {
  width: clamp(300px, 34vw, 440px); flex-shrink: 0;
  background: var(--surface); border: 1px solid var(--hairline);
  border-radius: var(--radius-lg); padding: 2rem;
  transition: border-color 300ms ease, box-shadow 300ms ease;
  will-change: transform;
}
.h-track-meter { width: 160px; height: 3px; background: var(--hairline); border-radius: 99px; overflow: hidden; }
.h-track-meter-fill { width: 100%; height: 100%; background: var(--accent-1); transform-origin: left; transform: scaleX(0); }

@media (max-width: 767px) {
  .h-track-chapter { height: auto; padding-block: var(--section-pad); }
  .h-track-sticky { position: static; height: auto; }
  .h-track-viewport { overflow-x: auto; scroll-snap-type: x mandatory; -webkit-overflow-scrolling: touch; padding-bottom: 1rem; }
  .h-card { width: 82vw; scroll-snap-align: start; }
}
```

```js
// In measureLayout():
layout.hTrack = getBox(hTrackChapter);
layout.hMaxShift = hRail && hSticky ? Math.max(0, hRail.scrollWidth - hSticky.clientWidth + 64) : 0;

// Inside renderFrame() using smoothScroll & damped velocity = clamp(targetScroll - smoothScroll, -60, 60):
if (layout.vw >= 768 && layout.hTrack && layout.hMaxShift > 0) {
  const topInView = layout.hTrack.top - smoothScroll;
  const scrollable = Math.max(1, layout.hTrack.height - vh);
  const p = clamp01(-topInView / scrollable);
  const shiftX = -p * layout.hMaxShift;
  const skew = Math.max(-3.5, Math.min(3.5, (targetScroll - smoothScroll) * -0.055));

  hRail.style.transform = `translate3d(${shiftX.toFixed(2)}px, 0, 0) skewX(${skew.toFixed(2)}deg)`;
  if (hMeterFill) hMeterFill.style.transform = `scaleX(${Math.max(0.06, p).toFixed(4)})`;

  // Optional: subtle focal scale on whichever card is closest to viewport center
  const count = hCards.length;
  hCards.forEach((card, i) => {
    const cardP = count > 1 ? i / (count - 1) : 0.5;
    const dist = Math.abs(p - cardP);
    const lift = Math.max(0, 1 - dist * 2.4);
    card.style.transform = `translate3d(0, ${(-lift * 10).toFixed(1)}px, 0) scale(${(0.96 + lift * 0.05).toFixed(4)})`;
    card.style.opacity = (0.55 + lift * 0.45).toFixed(3);
  });
}
```

---

### H3. Dual Opposing Kinetic Horizontal Ribbons (Scroll-Scrubbed)

Two stacked horizontal bands glide in opposite directions directly proportional to vertical scroll—ideal for Manifesto interludes, skill keywords, or visual dividers.

```css
.dual-ribbons { overflow: hidden; padding-block: clamp(2.5rem, 6vh, 4.5rem); display: flex; flex-direction: column; gap: 1rem; }
.ribbon-row { display: flex; align-items: center; gap: 2rem; width: max-content; will-change: transform; }
.ribbon-word { font-size: clamp(2rem, 5.5vw, 4.5rem); font-weight: 700; letter-spacing: -0.03em; white-space: nowrap; }
.ribbon-word.is-outline { color: transparent; -webkit-text-stroke: 1.4px var(--ink); opacity: 0.35; }
```

```js
// Inside renderFrame() using cached layout.ribbons
const p = clamp01((vh - (layout.ribbons.top - smoothScroll)) / (vh + layout.ribbons.height));
ribbonTop.style.transform = `translate3d(${(-p * 22).toFixed(2)}%, 0, 0)`;
ribbonBot.style.transform = `translate3d(${((p - 1) * 22).toFixed(2)}%, 0, 0)`;
```

---

### H4. Pinned Horizontal Timeline with Floating SVG Ruler & Needle

Vertical scroll sweeps a calibrated horizontal SVG ruler (`tick marks`) while milestone cards alternate above and below the axis.

```js
// Inside renderFrame() for pinned horizontal timeline (height: 280vh)
const p = clamp01(-(layout.hTimeline.top - smoothScroll) / Math.max(1, layout.hTimeline.height - vh));
timelineStrip.style.transform = `translate3d(${(-p * layout.hTimelineMaxShift).toFixed(2)}px, 0, 0)`;
// SVG needle rides from x=40 to x=960 across a 1000-wide ruler viewBox
if (rulerNeedle) rulerNeedle.setAttribute("transform", `translate(${(40 + p * 920).toFixed(1)}, 0)`);
```

---

### H5. Split-Curtain Horizontal Headline Parting (Hero Exit)

```js
// Inside renderFrame() as user scrolls out of Hero (heroP in [0, 1])
heroLineLeft.style.transform = `translate3d(${(-heroP * 14).toFixed(2)}vw, 0, 0)`;
heroLineRight.style.transform = `translate3d(${(heroP * 14).toFixed(2)}vw, 0, 0)`;
heroCenterArt.style.transform = `scale(${(0.88 + heroP * 0.18).toFixed(4)})`;
heroCenterArt.style.opacity = clamp01(1 - Math.max(0, heroP - 0.65) * 3).toFixed(3);
```

---

### H6. Diagonal / Zig-Zag Scroll Choreography

Cards glide diagonally along alternating vectors as they pass through the viewport, creating dynamic editorial energy without horizontal overflow (`overflow-x: clip` on parent).

```js
// For each cached card { el, top, height, dir: 1 | -1 }
const centerOffset = (card.top - smoothScroll + card.height * 0.5 - vh * 0.5) / vh;
if (Math.abs(centerOffset) <= 1.5 && layout.vw >= 768) {
  const shiftX = centerOffset * 48 * card.dir;
  const shiftY = centerOffset * -18;
  const tilt = centerOffset * 2.2 * card.dir;
  card.el.style.transform = `translate3d(${shiftX.toFixed(1)}px, ${shiftY.toFixed(1)}px, 0) rotate(${tilt.toFixed(2)}deg)`;
}
```

---

## PART 2 — VERTICAL SCROLLING PATTERNS

### V1. Tactile 3D Sticky Stacking Deck (Mobile-Native!)

Cards stack physically like layered exhibition dossiers; covered cards gently recede in scale and brightness while keeping their top tab visible.

```css
.deck-list { display: flex; flex-direction: column; gap: clamp(1.5rem, 3vh, 2.5rem); padding-bottom: 8vh; }
.deck-card {
  position: sticky;
  top: calc(84px + var(--i, 0) * 22px);
  transform-origin: center top;
  background: var(--surface); border: 1px solid var(--hairline);
  border-radius: var(--radius-lg); padding: clamp(1.5rem, 3vw, 2.5rem);
  box-shadow: 0 -12px 32px -24px rgba(0, 0, 0, 0.22);
  will-change: transform, opacity;
}
```

```js
// Cache natural un-stuck tops: layout.deckTops = deckCards.map(c => c.getBoundingClientRect().top + window.scrollY)
for (let i = 0; i < deckCards.length - 1; i++) {
  const nextTop = layout.deckTops[i + 1] - smoothScroll;
  const stickyTarget = 84 + (i + 1) * 22;
  const overlap = clamp01(1 - (nextTop - stickyTarget) / (vh * 0.52));
  deckCards[i].style.transform = `scale(${(1 - overlap * 0.055).toFixed(4)})`;
  deckCards[i].style.opacity = (1 - overlap * 0.26).toFixed(3);
}
```

---

### V2. Sticky Visual Stage + Vertical Progress Rail + Accent Morphing

Pairs a scrolling editorial column (`55%`) with a sticky visual stage (`45%`) whose preview image swaps via `clip-path` wipe while an active accent variable (`--stage-accent`) morphs per entry and a vertical SVG/CSS progress rail fills proportionally.

```html
<section class="v-stage-section section-wrap" id="karya">
  <div class="container v-stage-grid">
    <div class="v-stage-rail-wrap">
      <div class="v-stage-rail" aria-hidden="true">
        <div class="v-stage-rail-fill" id="v-rail-fill"></div>
      </div>
      <div class="v-stage-entries">
        <article class="v-stage-item is-active" data-stage-idx="0" data-accent="var(--accent-1)">
          <h3>Judul Proyek Pertama</h3>
          <p>Ringkasan tantangan, peran, dan hasil nyata proyek.</p>
        </article>
        <article class="v-stage-item" data-stage-idx="1" data-accent="var(--accent-2)">
          <h3>Judul Proyek Kedua</h3>
          <p>Ringkasan tantangan, peran, dan hasil nyata proyek.</p>
        </article>
      </div>
    </div>

    <div class="v-stage-sticky">
      <div class="v-stage-frame" id="v-stage-frame">
        <figure class="v-stage-slide is-active"><img src="./assets/proyek-1.jpg" alt="Proyek 1"></figure>
        <figure class="v-stage-slide"><img src="./assets/proyek-2.jpg" alt="Proyek 2"></figure>
      </div>
    </div>
  </div>
</section>
```

```css
.v-stage-grid { display: grid; grid-template-columns: 1fr; gap: 2.5rem; align-items: start; }
.v-stage-rail-wrap { position: relative; padding-left: 1.75rem; }
.v-stage-rail { position: absolute; left: 0; top: 0; bottom: 0; width: 2px; background: var(--hairline); }
.v-stage-rail-fill { width: 100%; height: 100%; background: var(--stage-accent, var(--accent-1)); transform-origin: top; transform: scaleY(0); transition: background-color 420ms ease; }
.v-stage-entries { display: flex; flex-direction: column; gap: clamp(4rem, 12vh, 9rem); padding-block: 4vh; }
.v-stage-item { opacity: 0.42; transition: opacity 360ms ease, transform 360ms ease; }
.v-stage-item.is-active { opacity: 1; transform: translate3d(6px, 0, 0); }
.v-stage-sticky { position: sticky; top: 14vh; }
.v-stage-frame { position: relative; aspect-ratio: 4 / 3; border-radius: var(--radius-lg); overflow: hidden; border: 1px solid var(--hairline); background: var(--surface); }
.v-stage-slide { position: absolute; inset: 0; margin: 0; clip-path: inset(100% 0 0 0); opacity: 0; transition: clip-path 640ms cubic-bezier(0.22, 1, 0.36, 1), opacity 420ms ease; }
.v-stage-slide.is-active { clip-path: inset(0 0 0 0); opacity: 1; z-index: 2; }
.v-stage-slide img { width: 100%; height: 100%; object-fit: cover; }

@media (min-width: 900px) {
  .v-stage-grid { grid-template-columns: 1.15fr 0.85fr; gap: clamp(2.5rem, 5vw, 5rem); }
}
@media (max-width: 899px), (max-height: 610px) {
  .v-stage-sticky { position: static; order: -1; }
  .v-stage-entries { gap: 2rem; }
  .v-stage-item { opacity: 1; }
}
```

```js
// Inside renderFrame(): drive vertical rail fill using cached layout.vStage
if (layout.vStage && vRailFill) {
  const p = clamp01((vh * 0.5 - (layout.vStage.top - smoothScroll)) / Math.max(1, layout.vStage.height));
  vRailFill.style.transform = `scaleY(${p.toFixed(4)})`;
}
// Swap active slide via IntersectionObserver (rootMargin: "-42% 0px -42% 0px")
const stageObserver = new IntersectionObserver((entries) => {
  entries.forEach((entry) => {
    if (!entry.isIntersecting) return;
    const idx = Number(entry.target.dataset.stageIdx);
    stageItems.forEach((el, i) => el.classList.toggle("is-active", i === idx));
    stageSlides.forEach((el, i) => el.classList.toggle("is-active", i === idx));
    const accent = entry.target.dataset.accent;
    if (accent && vStageSection) vStageSection.style.setProperty("--stage-accent", accent);
  });
}, { rootMargin: "-42% 0px -42% 0px" });
stageItems.forEach((item) => stageObserver.observe(item));
```

---

### V3. Counter-Scroll Asymmetric Masonry + Internal Image Counter-Pan

Two columns move vertically at opposite speeds while inner photos gently pan inside their frames.

```css
.masonry-grid { display: grid; grid-template-columns: 1fr; gap: 2rem; }
@media (min-width: 768px) {
  .masonry-grid { grid-template-columns: 1fr 1fr; gap: clamp(2rem, 4vw, 3.5rem); align-items: start; }
  .masonry-col-right { margin-top: 5rem; }
}
.masonry-media { overflow: hidden; border-radius: var(--radius-lg); aspect-ratio: 4 / 3; }
.masonry-media img { width: 100%; height: 100%; object-fit: cover; transform: scale(1.14); will-change: transform; }
```

```js
// Inside renderFrame()
if (layout.vw >= 768 && layout.masonry) {
  const off = (layout.masonry.top - smoothScroll + layout.masonry.height * 0.5 - vh * 0.5) / vh;
  if (Math.abs(off) <= 1.6) {
    colLeft.style.transform = `translate3d(0, ${(off * -38).toFixed(1)}px, 0)`;
    colRight.style.transform = `translate3d(0, ${(off * 38).toFixed(1)}px, 0)`;
  }
}
// Internal image counter-pan for each cached photo box
masonryPhotos.forEach((pItem) => {
  const off = (pItem.top - smoothScroll + pItem.height * 0.5 - vh * 0.5) / vh;
  if (Math.abs(off) <= 1.4) {
    pItem.img.style.transform = `scale(1.14) translate3d(0, ${(off * -22).toFixed(1)}px, 0)`;
  }
});
```

---

### V4. Split-Screen Opposing Vertical Scroll Columns

Left column glides downward while right column moves upward inside a pinned split stage—visually locking paired items together at each beat.

```css
.oppose-chapter { position: relative; height: 280vh; }
.oppose-sticky { position: sticky; top: 0; height: 100svh; display: grid; grid-template-columns: 1fr 1fr; overflow: hidden; }
.oppose-col { display: flex; flex-direction: column; will-change: transform; }
.oppose-slide { height: 100svh; flex-shrink: 0; display: flex; align-items: center; justify-content: center; padding: 3rem; }
```

```js
// For N slides (e.g. N=4): left moves 0 -> -(N-1)*100svh, right starts at -(N-1)*100svh -> 0!
const p = clamp01(-(layout.oppose.top - smoothScroll) / Math.max(1, layout.oppose.height - vh));
const maxTravel = (slideCount - 1) * vh;
colLeft.style.transform = `translate3d(0, ${(-p * maxTravel).toFixed(1)}px, 0)`;
colRight.style.transform = `translate3d(0, ${(-(1 - p) * maxTravel).toFixed(1)}px, 0)`;
```

---

### V5. Vertical Timeline River with Winding SVG Path Tracer

A continuous serpentine SVG spine runs down the center of alternating left/right milestones. Scroll draws the vector path (`stroke-dashoffset`) and slides a glowing tracer node that lights up each milestone marker as it passes.

```html
<section class="river-section section-wrap" id="perjalanan">
  <div class="container river-wrap" id="river-wrap">
    <svg class="river-svg" viewBox="0 0 120 900" preserveAspectRatio="none" aria-hidden="true">
      <path d="M60,0 C105,150 15,300 60,450 C105,600 15,750 60,900" stroke="var(--hairline)" stroke-width="2" fill="none"/>
      <path id="river-trace" d="M60,0 C105,150 15,300 60,450 C105,600 15,750 60,900" stroke="var(--accent-1)" stroke-width="3" fill="none" stroke-linecap="round"/>
      <circle id="river-node" cx="60" cy="0" r="6" fill="var(--accent-1)"/>
    </svg>

    <div class="river-list">
      <article class="river-item is-left" data-threshold="0.15">...</article>
      <article class="river-item is-right" data-threshold="0.50">...</article>
      <article class="river-item is-left" data-threshold="0.85">...</article>
    </div>
  </div>
</section>
```

```css
.river-wrap { position: relative; padding-block: 2rem; }
.river-svg {
  position: absolute; left: 50%; top: 0; transform: translateX(-50%);
  width: 120px; height: 100%; pointer-events: none; z-index: 0;
}
.river-list { position: relative; z-index: 1; display: flex; flex-direction: column; gap: clamp(2.5rem, 6vh, 4.5rem); }
.river-item {
  width: min(42%, 440px); padding: 1.5rem;
  background: var(--surface); border: 1px solid var(--hairline); border-radius: var(--radius-lg);
  opacity: 0.45; transform: translate3d(0, 18px, 0);
  transition: opacity 420ms ease, transform 520ms cubic-bezier(0.22, 1, 0.36, 1), border-color 320ms ease;
}
.river-item.is-left { align-self: flex-start; }
.river-item.is-right { align-self: flex-end; }
.river-item.is-lit { opacity: 1; transform: translate3d(0, 0, 0); border-color: var(--accent-1); }

@media (max-width: 767px) {
  .river-svg { left: 16px; width: 44px; transform: none; }
  .river-item, .river-item.is-left, .river-item.is-right { align-self: stretch; width: auto; margin-left: 3.25rem; }
}
```

```js
// Init once: cache riverPathLen = riverTrace.getTotalLength()
// Inside renderFrame() using cached layout.riverWrap
if (layout.riverWrap && riverTrace && riverPathLen > 0) {
  const drawP = clamp01((vh * 0.65 - (layout.riverWrap.top - smoothScroll)) / Math.max(1, layout.riverWrap.height));
  riverTrace.style.strokeDashoffset = `${(riverPathLen * (1 - drawP)).toFixed(1)}`;
  if (riverNode) {
    const pt = riverTrace.getPointAtLength(riverPathLen * drawP);
    riverNode.setAttribute("cx", pt.x.toFixed(1));
    riverNode.setAttribute("cy", pt.y.toFixed(1));
  }
  riverItems.forEach((item) => {
    const t = Number(item.dataset.threshold || 0.2);
    item.classList.toggle("is-lit", drawP >= t);
  });
}
```

---

### V6. Curtain Unveil / Layered Sheet Lift

One section pins cleanly underneath (`z-index: 1`) while the next contrasting section (`z-index: 2`, solid background + subtle top shadow) rises over it like a heavy sheet of paper.

```css
.sheet-underlay { position: sticky; top: 0; min-height: 100svh; z-index: 1; }
.sheet-overlay {
  position: relative; z-index: 2;
  background: var(--bg);
  border-top-left-radius: 32px; border-top-right-radius: 32px;
  box-shadow: 0 -24px 60px -24px rgba(0, 0, 0, 0.22);
}
```

```js
// Optional subtle recede on the underlay as the overlay rises over it
const coverP = clamp01((vh - (layout.overlay.top - smoothScroll)) / vh);
underlayInner.style.transform = `scale(${(1 - coverP * 0.05).toFixed(4)}) translate3d(0, ${(-coverP * 24).toFixed(1)}px, 0)`;
underlayInner.style.opacity = (1 - coverP * 0.45).toFixed(3);
```

---

### V7. Vertical Depth Tunnel / Aperture Mask Zoom-Through

```js
// Pinned 160vh stage: scrub p from 0 (framed pill/arch window) -> 1 (full viewport)
const p = clamp01(-(layout.aperture.top - smoothScroll) / Math.max(1, layout.aperture.height - vh));
const iy = ((1 - p) * 16).toFixed(2);
const ix = ((1 - p) * 20).toFixed(2);
const rad = ((1 - p) * 140).toFixed(1);
apertureFrame.style.clipPath = `inset(${iy}% ${ix}% round ${rad}px)`;
apertureMedia.style.transform = `scale(${(1.14 - p * 0.14).toFixed(4)})`;
```

---

### V8. Vertical Accordion Filmstrip Unfurl

```css
.film-row { border-top: 1px solid var(--hairline); padding-block: 1.5rem; cursor: pointer; }
.film-media-wrap { display: grid; grid-template-rows: 0fr; transition: grid-template-rows 620ms var(--ease); }
.film-row.is-active .film-media-wrap { grid-template-rows: 1fr; }
.film-media-inner { overflow: hidden; }
.film-media-inner img {
  width: 100%; aspect-ratio: 16 / 9; object-fit: cover; border-radius: var(--radius-md); margin-top: 1.25rem;
  clip-path: inset(12% 0 0 0 round var(--radius-md)); transform: scale(1.06);
  transition: clip-path 720ms var(--ease), transform 820ms var(--ease);
}
.film-row.is-active .film-media-inner img { clip-path: inset(0 0 0 0 round var(--radius-md)); transform: scale(1); }
```
Trigger `.is-active` via `IntersectionObserver` (`rootMargin: "-38% 0px -38% 0px"`) AND allow click/keyboard toggle for effortless exploration.
