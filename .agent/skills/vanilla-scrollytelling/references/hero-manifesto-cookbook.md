# Hero & Manifesto Choreography Cookbook (A1–A6 & B1–B6)

Color-agnostic, zero-dependency HTML5 + Vanilla CSS + Inline SVG + Vanilla JS blueprints for **6 distinct Hero openings (`A1–A6`)** and **6 distinct Manifesto typographic scrubs (`B1–B6`)**. Always connect scroll math to the **Unified LERP Scroll Engine** (`references/svg-motion-cookbook.md`).

> **Rule of Variety:** Never reuse the same Hero + Manifesto pairing across participants. Match the opening choreography to the participant's Visual World Metaphor.

---

## PART 1 — SIX HERO & OPENING CHOREOGRAPHIES (`A1–A6`)

### A1. Radial SVG Scatter & Recede

Modular geometric SVG motifs anchor around the Hero headline and scatter radially outward along custom `--sx` / `--sy` vectors as the reader scrolls away, while the title gently recedes.

```html
<section class="hero-scatter section-wrap" id="hero">
  <div class="hero-scatter-stage" id="hero-scatter-stage">
    <svg class="hero-motifs" viewBox="0 0 1200 720" aria-hidden="true">
      <g class="scatter-piece" data-sx="-140" data-sy="-90" data-sr="-24">
        <circle cx="190" cy="180" r="54" fill="none" stroke="var(--accent-1)" stroke-width="2"/>
      </g>
      <g class="scatter-piece" data-sx="160" data-sy="-110" data-sr="28">
        <polygon points="980,140 1050,230 920,245" fill="var(--accent-2)" opacity="0.22"/>
      </g>
      <g class="scatter-piece" data-sx="-110" data-sy="120" data-sr="18">
        <rect x="160" y="510" width="84" height="84" rx="18" fill="none" stroke="var(--ink)" stroke-width="1.5" opacity="0.35"/>
      </g>
      <g class="scatter-piece" data-sx="150" data-sy="110" data-sr="-22">
        <path d="M940,520 Q1010,460 1070,540" stroke="var(--accent-1)" stroke-width="4" fill="none" stroke-linecap="round"/>
      </g>
    </svg>

    <div class="container hero-scatter-inner" id="hero-scatter-inner">
      <p class="hero-kicker">Peran Utama · Bidang</p>
      <h1 class="hero-display">Pernyataan Pembuka yang Singkat dan Tajam.</h1>
      <p class="hero-lead">Satu kalimat ringkas yang merangkum nilai dan keahlian utama.</p>
      <div class="hero-actions">
        <a href="#karya" class="btn-primary">Lihat Karya</a>
        <a href="./cv.pdf" download class="btn-ghost">Unduh CV</a>
      </div>
    </div>
  </div>
</section>
```

```css
.hero-scatter { position: relative; min-height: 100svh; display: grid; place-items: center; overflow: clip; padding-block: 6rem 4rem; }
.hero-scatter-stage { position: relative; width: 100%; display: grid; place-items: center; }
.hero-motifs { position: absolute; inset: 0; width: 100%; height: 100%; pointer-events: none; }
.scatter-piece { transform-box: fill-box; transform-origin: center; will-change: transform, opacity; }
.hero-scatter-inner { position: relative; z-index: 2; max-width: 780px; text-align: center; will-change: transform, opacity; }
.hero-display { font-family: var(--font-display); font-size: clamp(2.5rem, 6.4vw, 5.25rem); line-height: 1.03; letter-spacing: -0.03em; margin-block: 0.75rem 1.25rem; }
.hero-actions { display: flex; flex-wrap: wrap; justify-content: center; gap: 0.85rem; margin-top: 2rem; }
```

```js
// Inside renderFrame(): p in [0, 1] as user scrolls out of Hero
if (layout.hero) {
  const p = clamp01(smoothScroll / Math.max(1, layout.hero.height * 0.75));
  const ease = easeOutCubic(p);
  scatterPieces.forEach((el) => {
    const sx = Number(el.dataset.sx || 0) * ease;
    const sy = Number(el.dataset.sy || 0) * ease;
    const sr = Number(el.dataset.sr || 0) * ease;
    el.style.transform = `translate3d(${sx.toFixed(1)}px, ${sy.toFixed(1)}px, 0) rotate(${sr.toFixed(1)}deg)`;
    el.style.opacity = clamp01(1 - p * 0.9).toFixed(3);
  });
  if (heroScatterInner) {
    heroScatterInner.style.transform = `translate3d(0, ${(p * -32).toFixed(1)}px, 0) scale(${(1 - p * 0.08).toFixed(4)})`;
    heroScatterInner.style.opacity = clamp01(1 - p * 1.1).toFixed(3);
  }
}
```

---

### A2. Split-Curtain Horizontal Parting

Two giant display lines split in opposite horizontal directions (`-14vw` left, `+14vw` right) on scroll, physically opening a stage curtain to unveil the portrait or interactive SVG centerpiece behind them.

```html
<section class="hero-part section-wrap" id="hero">
  <div class="hero-part-sticky">
    <div class="hero-part-media" id="hero-part-media">
      <img src="./assets/foto-profil.jpg" alt="Potret pemilik portofolio">
    </div>
    <div class="hero-part-lines" aria-hidden="false">
      <h1 class="part-line part-left" id="part-left">BARIS PERTAMA</h1>
      <p class="part-line part-right" id="part-right">NAMA / PERAN</p>
    </div>
  </div>
</section>
```

```css
.hero-part { position: relative; height: 185vh; }
.hero-part-sticky { position: sticky; top: 0; height: 100svh; display: grid; place-items: center; overflow: hidden; }
.hero-part-media {
  width: min(380px, 76vw); aspect-ratio: 3 / 4; border-radius: var(--radius-lg); overflow: hidden;
  transform: scale(0.84); opacity: 0.45; will-change: transform, opacity;
}
.hero-part-media img { width: 100%; height: 100%; object-fit: cover; object-position: top; }
.hero-part-lines { position: relative; z-index: 2; grid-area: 1 / 1; text-align: center; pointer-events: none; }
.part-line {
  font-family: var(--font-display); font-size: clamp(2.8rem, 8.5vw, 7.5rem);
  line-height: 0.95; letter-spacing: -0.04em; margin: 0; will-change: transform, opacity;
}
@media (max-height: 610px) { .hero-part { height: auto; } .hero-part-sticky { position: static; height: auto; padding-block: 5rem; } }
```

```js
// Inside renderFrame() using cached layout.heroPart
if (layout.heroPart) {
  const p = clamp01(-(layout.heroPart.top - smoothScroll) / Math.max(1, layout.heroPart.height - vh));
  partLeft.style.transform = `translate3d(${(-p * 18).toFixed(2)}vw, 0, 0)`;
  partRight.style.transform = `translate3d(${(p * 18).toFixed(2)}vw, 0, 0)`;
  partLeft.style.opacity = clamp01(1 - Math.max(0, p - 0.55) * 2.2).toFixed(3);
  partRight.style.opacity = clamp01(1 - Math.max(0, p - 0.55) * 2.2).toFixed(3);
  heroPartMedia.style.transform = `scale(${(0.84 + p * 0.2).toFixed(4)})`;
  heroPartMedia.style.opacity = clamp01(0.45 + p * 0.55).toFixed(3);
}
```

---

### A3. Aperture Mask Zoom-Through

The Hero pins at `165vh` while a framed central portal (`inset(18% 24% round 160px)` — arch, lens, or viewfinder pill) expands edge-to-edge into a full-bleed stage (`inset(0% 0% round 0px)`).

```css
.hero-aperture { position: relative; height: 165vh; }
.hero-aperture-sticky { position: sticky; top: 0; height: 100svh; display: grid; place-items: center; overflow: hidden; }
.aperture-mask {
  position: relative; width: 100%; height: 100%;
  clip-path: inset(18% 24% round 160px); will-change: clip-path;
}
.aperture-mask img { width: 100%; height: 100%; object-fit: cover; object-position: top; transform: scale(1.16); will-change: transform; }
.aperture-caption { position: absolute; inset: 0; display: grid; place-items: end start; padding: clamp(2rem, 6vw, 5rem); z-index: 2; }
@media (max-width: 767px) { .aperture-mask { clip-path: inset(12% 10% round 64px); } }
@media (max-height: 610px) { .hero-aperture { height: auto; } .hero-aperture-sticky { position: static; height: 85svh; } .aperture-mask { clip-path: none; } }
```

```js
if (layout.heroAperture && layout.vw >= 768) {
  const p = clamp01(-(layout.heroAperture.top - smoothScroll) / Math.max(1, layout.heroAperture.height - vh));
  const iy = ((1 - p) * 18).toFixed(2);
  const ix = ((1 - p) * 24).toFixed(2);
  const rad = ((1 - p) * 160).toFixed(1);
  apertureMask.style.clipPath = `inset(${iy}% ${ix}% round ${rad}px)`;
  apertureImg.style.transform = `scale(${(1.16 - p * 0.16).toFixed(4)})`;
}
```

---

### A4. Typographic Counter-Scroll Planes (3 Depth Layers)

Giant outlined background watermark drifts sideways, crisp foreground headline glides vertically, and inline SVG accent instruments drift faster on a third plane.

```html
<section class="hero-planes section-wrap" id="hero">
  <div class="hero-watermark" id="plane-back" aria-hidden="true">KARYA · KREASI · STRATEGI</div>
  <div class="container hero-planes-grid">
    <div class="plane-front" id="plane-front">
      <h1 class="hero-display">Judul Kuat &amp; Berkarakter.</h1>
      <p class="hero-lead">Narasi pembuka dua baris yang langsung menjelaskan fokus keahlian.</p>
    </div>
    <div class="plane-art" id="plane-art">
      <!-- Bespoke portrait or domain SVG artifact -->
    </div>
  </div>
</section>
```

```css
.hero-planes { position: relative; min-height: 92svh; display: grid; align-items: center; overflow: clip; padding-block: 7rem 4rem; }
.hero-watermark {
  position: absolute; top: 18%; left: -5%; white-space: nowrap; pointer-events: none; user-select: none;
  font-family: var(--font-display); font-size: clamp(4.5rem, 14vw, 13rem);
  color: transparent; -webkit-text-stroke: 1.5px var(--hairline); will-change: transform;
}
.hero-planes-grid { position: relative; z-index: 2; display: grid; gap: 3rem; align-items: center; }
@media (min-width: 860px) { .hero-planes-grid { grid-template-columns: 1.2fr 0.8fr; } }
```

```js
if (layout.heroPlanes) {
  const p = clamp01(smoothScroll / Math.max(1, layout.heroPlanes.height));
  planeBack.style.transform = `translate3d(${(-p * 120).toFixed(1)}px, ${(p * 28).toFixed(1)}px, 0)`;
  planeFront.style.transform = `translate3d(0, ${(-p * 34).toFixed(1)}px, 0)`;
  planeArt.style.transform = `translate3d(0, ${(p * 42).toFixed(1)}px, 0)`;
}
```

---

### A5. Rotating Precision Instrument / Camera Shutter Iris

Concentric inline SVG rings (compass dial, camera aperture blades, or calibrated protractor ticks) rotate in opposing directions as the reader begins scrolling, framing the owner's portrait or monogram in the center.

```html
<section class="hero-dial section-wrap" id="hero">
  <div class="container hero-dial-grid">
    <div class="hero-dial-copy">
      <h1 class="hero-display">Presisi dalam Setiap Detail.</h1>
      <p class="hero-lead">Pengantar ringkas sesuai profesi di data-diri.txt.</p>
    </div>
    <div class="hero-dial-stage">
      <svg class="dial-svg" viewBox="0 0 360 360" aria-hidden="true">
        <circle cx="180" cy="180" r="164" fill="none" stroke="var(--hairline)" stroke-dasharray="4 8" stroke-width="1.5"/>
        <g id="dial-outer">
          <circle cx="180" cy="180" r="144" fill="none" stroke="var(--accent-1)" stroke-width="2" stroke-dasharray="60 28 14 28"/>
          <line x1="180" y1="22" x2="180" y2="42" stroke="var(--accent-1)" stroke-width="2.5"/>
        </g>
        <g id="dial-inner">
          <circle cx="180" cy="180" r="116" fill="none" stroke="var(--ink)" stroke-opacity="0.35" stroke-width="1.5" stroke-dasharray="24 18"/>
        </g>
      </svg>
      <div class="dial-core-photo">
        <img src="./assets/foto-profil.jpg" alt="Potret pemilik portofolio">
      </div>
    </div>
  </div>
</section>
```

```css
.hero-dial { min-height: 92svh; display: grid; align-items: center; padding-block: 6.5rem 4rem; }
.hero-dial-grid { display: grid; gap: 3rem; align-items: center; }
@media (min-width: 860px) { .hero-dial-grid { grid-template-columns: 1.1fr 0.9fr; } }
.hero-dial-stage { position: relative; width: min(360px, 82vw); aspect-ratio: 1; margin-inline: auto; display: grid; place-items: center; }
.dial-svg { position: absolute; inset: 0; width: 100%; height: 100%; pointer-events: none; }
.dial-core-photo { width: 58%; aspect-ratio: 1; border-radius: 50%; overflow: hidden; border: 2px solid var(--surface); }
.dial-core-photo img { width: 100%; height: 100%; object-fit: cover; object-position: top; }
```

```js
if (layout.heroDial) {
  const p = clamp01(smoothScroll / Math.max(1, layout.heroDial.height));
  dialOuter.setAttribute("transform", `rotate(${(p * 120).toFixed(1)} 180 180)`);
  dialInner.setAttribute("transform", `rotate(${(-p * 85).toFixed(1)} 180 180)`);
}
```

---

### A6. Kinetic Masked Cascade + Curtain Sheet Lift (`V6`)

The Hero pins quietly beneath (`z-index: 1`) with staggered masked line entrances (`clip-path: inset(0 0 100% 0) -> 0`) while the next contrasting chapter (`z-index: 2`) rises over it like a heavy sheet of editorial paper.

```css
.hero-curtain-underlay {
  position: sticky; top: 0; min-height: 100svh; z-index: 1;
  display: grid; align-items: center; padding-block: 5rem;
}
.hero-curtain-sheet {
  position: relative; z-index: 2; background: var(--bg-alt);
  border-top-left-radius: 32px; border-top-right-radius: 32px;
  box-shadow: 0 -24px 60px -24px rgba(0, 0, 0, 0.2);
}
.cascade-line { display: block; clip-path: inset(0 0 100% 0); transform: translate3d(0, 18px, 0); animation: lineUnveil 780ms cubic-bezier(0.22, 1, 0.36, 1) forwards; }
.cascade-line:nth-child(2) { animation-delay: 120ms; }
@keyframes lineUnveil { to { clip-path: inset(0 0 0 0); transform: translate3d(0, 0, 0); } }
@media (max-height: 610px) { .hero-curtain-underlay { position: static; min-height: auto; } }
```

---

## PART 2 — SIX MANIFESTO & TYPOGRAPHIC SCRUBS (`B1–B6`)

### B1. Word-by-Word Scrub + Reversible Highlight + Keyword-Synced SVGs

Every word illuminates from `0.15 -> 1.0` opacity sequentially across scroll while marked keyword spans trigger matching inline SVG icons or accent underlines.

```html
<section class="manifesto-scrub section-wrap" id="manifesto">
  <div class="manifesto-sticky">
    <div class="container manifesto-box">
      <p class="manifesto-copy" id="manifesto-copy" data-scrub-text>
        Saya percaya desain yang baik memadukan ketajaman analisis dengan empati visual sehingga setiap karya terasa hidup dan bermakna.
      </p>
      <div class="manifesto-chips" aria-hidden="true">
        <span class="m-chip" data-at="0.28">Analisis</span>
        <span class="m-chip" data-at="0.55">Empati Visual</span>
        <span class="m-chip" data-at="0.82">Bermakna</span>
      </div>
    </div>
  </div>
</section>
```

```css
.manifesto-scrub { position: relative; height: 210vh; }
.manifesto-sticky { position: sticky; top: 0; height: 100svh; display: grid; place-items: center; }
.manifesto-copy { font-family: var(--font-display); font-size: clamp(1.75rem, 4.2vw, 3.35rem); line-height: 1.24; max-width: 24ch; }
.scrub-word { display: inline-block; opacity: 0.14; transition: color 240ms ease; will-change: opacity, transform; }
.m-chip { display: inline-flex; padding: 0.4rem 0.9rem; border-radius: 999px; border: 1px solid var(--hairline); opacity: 0.32; transition: all 280ms ease; }
.m-chip.is-lit { opacity: 1; background: var(--accent-1); color: var(--bg); border-color: var(--accent-1); }
@media (max-height: 610px), (max-width: 767px) { .manifesto-scrub { height: auto; padding-block: 4rem; } .manifesto-sticky { position: static; height: auto; } .scrub-word { opacity: 1 !important; } }
```

```js
// Init once: wrap words cleanly in <span class="scrub-word">word</span> preserving spaces
// Inside renderFrame() with p in [0, 1]:
const total = scrubWords.length;
for (let i = 0; i < total; i++) {
  const local = clamp01((p - i / total) * total * 1.15);
  scrubWords[i].style.opacity = (0.14 + local * 0.86).toFixed(3);
  scrubWords[i].style.transform = `translate3d(0, ${((1 - local) * 8).toFixed(1)}px, 0)`;
}
mChips.forEach((chip) => chip.classList.toggle("is-lit", p >= Number(chip.dataset.at || 0.5)));
```

---

### B2. Cinema Rack-Focus Blur-to-Sharp

Three to four concise manifesto lines step sequentially from soft optical blur into razor-sharp focus (`filter: blur(8px) -> blur(0px)`) as each line enters the focal sweet spot.

```js
// For each cached rackLine with ratio r in [0, 1] relative to viewport center:
rackLines.forEach((line, i) => {
  const center = (i + 0.5) / rackLines.length;
  const dist = Math.abs(p - center);
  const sharp = clamp01(1 - dist * 2.6);
  const blurPx = ((1 - sharp) * 6.5).toFixed(2);
  line.style.filter = `blur(${blurPx}px)`;
  line.style.opacity = (0.28 + sharp * 0.72).toFixed(3);
  line.style.transform = `scale(${(0.96 + sharp * 0.04).toFixed(4)})`;
});
```

---

### B3. Hollow-to-Solid Liquid Text Fill

Stacked display lines render as outlined stroke typography and fill cleanly left-to-right with solid ink via an overlaid `clip-path: inset(0 X% 0 0)` layer—zero layout shifts and 100% reversible.

```html
<div class="liquid-line" data-text="BERPIKIR SISTEMATIS.">
  <span class="liquid-ghost" aria-hidden="true">BERPIKIR SISTEMATIS.</span>
  <span class="liquid-fill">BERPIKIR SISTEMATIS.</span>
</div>
```

```css
.liquid-line { position: relative; font-family: var(--font-display); font-size: clamp(2.1rem, 5.5vw, 4.75rem); line-height: 1.08; }
.liquid-ghost { color: transparent; -webkit-text-stroke: 1.3px var(--ink-muted); }
.liquid-fill { position: absolute; inset: 0; color: var(--ink); clip-path: inset(0 100% 0 0); will-change: clip-path; }
```

```js
// Inside renderFrame() per line i with staggered progress lineP in [0, 1]:
const lineP = clamp01((p - i * 0.25) / 0.45);
liquidFills[i].style.clipPath = `inset(0 ${((1 - lineP) * 100).toFixed(1)}% 0 0)`;
```

---

### B4. Opposing Kinetic Dual Marquee (`H3` Frame)

Frames a centered thesis paragraph between two opposing scroll-scrubbed typographic ribbons (`scroll-choreography-cookbook.md` pattern `H3`). Ideal when a participant has crisp multi-disciplinary keywords.

---

### B5. Expanding Pull-Quote Brackets + Scroll-Drawn SVG Underline

Four inline SVG corner viewfinder brackets widen outward as the manifesto enters center view while a custom SVG ribbon draws beneath the core phrase.

```html
<blockquote class="bracket-quote" id="bracket-quote">
  <svg class="qb-corner qb-tl" viewBox="0 0 28 28" aria-hidden="true"><path d="M26 2H2V26" fill="none" stroke="var(--accent-1)" stroke-width="2.5"/></svg>
  <svg class="qb-corner qb-br" viewBox="0 0 28 28" aria-hidden="true"><path d="M2 26H26V2" fill="none" stroke="var(--accent-1)" stroke-width="2.5"/></svg>
  <p>Merancang pengalaman digital yang terasa <span class="qb-em">manusiawi<svg viewBox="0 0 220 14" aria-hidden="true"><path id="qb-underline" d="M2 10 Q110 2 218 9" fill="none" stroke="var(--accent-1)" stroke-width="3" stroke-linecap="round"/></svg></span> sejak guliran pertama.</p>
</blockquote>
```

```js
// Inside renderFrame() with entry progress p in [0, 1]:
const spread = ((1 - p) * 18).toFixed(1);
qbTL.style.transform = `translate3d(${spread}px, ${spread}px, 0)`;
qbBR.style.transform = `translate3d(-${spread}px, -${spread}px, 0)`;
if (qbUnderlineLen > 0) qbUnderline.style.strokeDashoffset = `${(qbUnderlineLen * (1 - p)).toFixed(1)}`;
```

---

### B6. Masked Line-Swap Narrative (Pinned Statement Switcher)

Pins a `220vh` chapter and smoothly cross-wipes 3 concise manifesto statements in place via vertical `clip-path` reveals (`inset(100% 0 0 0) -> inset(0)`), keeping the screen uncluttered while delivering a rich 3-beat story.

```js
// Divide p in [0, 1] across N statements (e.g. N=3)
const n = swapSlides.length;
const activeFloat = p * (n - 1);
const activeIdx = Math.round(activeFloat);
swapSlides.forEach((slide, i) => {
  const isNow = i === activeIdx;
  slide.classList.toggle("is-active", isNow);
});
swapDots.forEach((dot, i) => dot.classList.toggle("is-active", i === activeIdx));
```

---

## Reduced Motion Fallback (Mandatory for A1–A6 & B1–B6)

```css
@media (prefers-reduced-motion: reduce) {
  .hero-part, .hero-aperture, .manifesto-scrub { height: auto !important; }
  .hero-part-sticky, .hero-aperture-sticky, .hero-curtain-underlay, .manifesto-sticky { position: static !important; height: auto !important; }
  .aperture-mask, .liquid-fill, .cascade-line { clip-path: none !important; animation: none !important; opacity: 1 !important; transform: none !important; }
  .scrub-word, .m-chip, .rack-line { opacity: 1 !important; filter: none !important; transform: none !important; }
}
```
