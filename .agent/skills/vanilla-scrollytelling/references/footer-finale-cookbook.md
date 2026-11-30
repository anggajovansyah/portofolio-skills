# Footer & Contact Finale Architecture Cookbook (8 Distinct Concepts)

Never default to one footer layout across workshop projects! Pick **ONE** of the 8 color-agnostic architectures below that best completes the participant's Visual World Metaphor, then customize its inline SVG artwork and palette tokens.

> **Universal Bottom-Completion Formula:** Always drive footer scroll animations using:
> `const entryP = clamp01((vh - (layout.footer.top - smoothScroll)) / Math.max(260, vh * 0.85));`
> `const endP = clamp01(1 - Math.max(0, layout.docScrollable - smoothScroll) / Math.max(260, vh * 0.6));`
> `const finaleP = Math.max(entryP, endP);`
> This guarantees every closing animation reaches `100%` cleanly even on tall monitors.

---

## F1. Theater Curtain Unveil Footer (Sticky Underlay)

`<main>` sits on `z-index: 2` with a solid canvas background and lifts cleanly upward like a stage curtain, revealing a full-height footer pinned underneath (`position: sticky; bottom: 0; z-index: 1`). Zero dark-portal clichés—works beautifully in light, warm, or dark palettes!

```css
.page-curtain-main {
  position: relative; z-index: 2;
  background: var(--bg);
  box-shadow: 0 28px 64px -24px rgba(0, 0, 0, 0.24);
  border-bottom-left-radius: 32px; border-bottom-right-radius: 32px;
}
.curtain-footer {
  position: sticky; bottom: 0; z-index: 1;
  min-height: 78svh; padding-block: clamp(4rem, 10vh, 7rem) 2.5rem;
  background: var(--bg-alt); color: var(--ink);
  display: flex; flex-direction: column; justify-content: space-between;
}
.curtain-footer-inner { will-change: transform, opacity; }
@media (max-height: 640px), (max-width: 767px) {
  .curtain-footer { position: relative; min-height: auto; }
}
```

```js
// Inside renderFrame(): gently settle the revealed footer into sharp focus as curtain lifts
if (curtainFooterInner && layout.vw >= 768) {
  const revealP = clamp01(1 - Math.max(0, layout.docScrollable - smoothScroll) / Math.max(300, vh * 0.78));
  curtainFooterInner.style.transform = `translate3d(0, ${((1 - revealP) * 36).toFixed(1)}px, 0) scale(${(0.95 + revealP * 0.05).toFixed(4)})`;
  curtainFooterInner.style.opacity = (0.35 + revealP * 0.65).toFixed(3);
}
```

---

## F2. Tactile 3D Calling Card + Scroll-Rotating SVG Seal Colophon

An editorial print-inspired finale featuring an interactive **3D tilt calling card** (tilts softly toward the pointer with a subtle sheen) alongside a crisp contact index and a bespoke inline SVG stamp/seal that rotates gently with scroll.

```css
.calling-card-stage { perspective: 1100px; }
.calling-card {
  position: relative; padding: clamp(1.75rem, 3.5vw, 2.75rem);
  border-radius: var(--radius-lg); background: var(--surface);
  border: 1px solid var(--hairline);
  box-shadow: 0 28px 60px -30px rgba(0, 0, 0, 0.2);
  transform-style: preserve-3d; will-change: transform;
  transition: transform 220ms cubic-bezier(0.22, 1, 0.36, 1);
}
.calling-card-seal { position: absolute; top: 1.5rem; right: 1.5rem; width: 74px; height: 74px; will-change: transform; }
```

```js
// Pointer 3D tilt (desktop) + scroll-linked SVG seal rotation
if (callingCard && !reducedMotion) {
  callingCard.addEventListener("pointermove", (e) => {
    const r = callingCard.getBoundingClientRect();
    const rx = ((e.clientY - r.top) / r.height - 0.5) * -10;
    const ry = ((e.clientX - r.left) / r.width - 0.5) * 12;
    callingCard.style.transform = `rotateX(${rx.toFixed(2)}deg) rotateY(${ry.toFixed(2)}deg)`;
  });
  callingCard.addEventListener("pointerleave", () => { callingCard.style.transform = "rotateX(0deg) rotateY(0deg)"; });
}
// Inside renderFrame(): rotate SVG circular stamp/seal smoothly with finaleP
if (callingCardSeal) callingCardSeal.style.transform = `rotate(${(finaleP * 135).toFixed(1)}deg)`;
```

---

## F3. Swiss Architectural Title-Block + Edge-to-Edge SVG Scale-Fit Name

Ultra-clean light or warm drafting-grid footer inspired by architectural blueprints & Swiss posters. Uses an **inline `<svg>` fluid `<text>` wordmark** so ANY name length scales edge-to-edge with **zero clipping** and **zero marquee required**!

```html
<footer class="titleblock-footer" id="kontak">
  <div class="container">
    <div class="tb-grid">
      <div class="tb-cell tb-lead">
        <h2>Mari berdiskusi tentang proyek berikutnya.</h2>
        <button type="button" class="tb-copy-btn" data-email="...">Salin Email ↗</button>
      </div>
      <div class="tb-cell tb-links">
        <!-- Crisp hairline-divided contact rows with sliding inline SVG arrows -->
      </div>
    </div>

    <!-- Edge-to-Edge Responsive SVG Wordmark (Never Clips Any Name Length!) -->
    <div class="tb-wordmark-wrap" id="tb-wordmark-wrap">
      <svg class="tb-wordmark-svg" viewBox="0 0 1200 150" role="img" aria-label="NAMA LENGKAP">
        <text x="600" y="122" text-anchor="middle" textLength="1180" lengthAdjust="spacingAndGlyphs"
              font-family="var(--font-display)" font-size="132" font-weight="700" fill="currentColor">
          NAMA LENGKAP
        </text>
      </svg>
    </div>
  </div>
</footer>
```

```css
.titleblock-footer { background: var(--bg); color: var(--ink); border-top: 1px solid var(--hairline); padding-block: clamp(4rem, 9vh, 7rem) 2rem; }
.tb-grid { display: grid; grid-template-columns: 1fr; border: 1px solid var(--hairline); }
@media (min-width: 820px) { .tb-grid { grid-template-columns: 1.1fr 0.9fr; } }
.tb-cell { padding: clamp(1.5rem, 3.5vw, 2.75rem); border-bottom: 1px solid var(--hairline); }
@media (min-width: 820px) { .tb-cell:first-child { border-right: 1px solid var(--hairline); border-bottom: none; } .tb-cell:last-child { border-bottom: none; } }
.tb-wordmark-wrap { overflow: hidden; margin-top: 2rem; }
.tb-wordmark-svg { display: block; width: 100%; height: auto; will-change: transform, opacity; }
```

```js
// Inside renderFrame(): crisp vertical rise & reveal of the architectural title-block wordmark
if (tbWordmarkSvg) {
  const ease = 1 - Math.pow(1 - finaleP, 3);
  tbWordmarkSvg.style.transform = `translate3d(0, ${((1 - ease) * 42).toFixed(1)}%, 0)`;
  tbWordmarkSvg.style.opacity = (0.15 + ease * 0.85).toFixed(3);
}
```

---

## F4. Giant Kinetic CTA + Scroll-Drawn SVG Signature Underline + Orbital Dock

A bold, minimalist centerpiece invitation where a hand-crafted SVG ribbon/underline draws itself directly under the key verb as you reach the bottom, accompanied by floating orbital social pills.

```html
<h2 class="kinetic-cta-title">
  Mari bangun
  <span class="cta-underlined">
    karya berdampak.
    <svg class="cta-underline-svg" viewBox="0 0 360 22" fill="none" preserveAspectRatio="none" aria-hidden="true">
      <path id="cta-sig-path" d="M4 16 Q 120 4, 210 14 T 356 8" stroke="var(--accent-1)" stroke-width="4" stroke-linecap="round"/>
    </svg>
  </span>
</h2>
```

```css
.cta-underlined { position: relative; display: inline-block; }
.cta-underline-svg { position: absolute; left: 0; right: 0; bottom: -6px; width: 100%; height: 18px; overflow: visible; }
.orbital-dock { display: flex; flex-wrap: wrap; justify-content: center; gap: 0.75rem; margin-top: 2.5rem; }
.orbital-pill {
  padding: 0.75rem 1.35rem; border-radius: 999px; border: 1px solid var(--hairline);
  background: var(--surface); font-weight: 600; will-change: transform;
  transition: border-color 240ms ease, background-color 240ms ease, color 240ms ease;
}
.orbital-pill:hover { background: var(--accent-1); border-color: var(--accent-1); color: var(--bg); }
```

```js
// Draw SVG underline from 0 -> 100% with finaleP + gentle vertical stagger on orbital pills
if (ctaSigPath && ctaSigLen > 0) {
  ctaSigPath.style.strokeDashoffset = `${(ctaSigLen * (1 - finaleP)).toFixed(1)}`;
}
orbitalPills.forEach((pill, i) => {
  const pillP = clamp01((finaleP - i * 0.08) / 0.45);
  const e = 1 - Math.pow(1 - pillP, 3);
  pill.style.transform = `translate3d(0, ${((1 - e) * 28).toFixed(1)}px, 0)`;
  pill.style.opacity = e.toFixed(3);
});
```

---

## F5. Horizontal Closing Credits Reel (Scroll-Scrubbed Horizontal Finale)

Transforms the bottom of the site into a smooth horizontal closing strip of interactive contact cards while the oversized name counter-glides horizontally underneath.

```css
.credits-footer-wrap { position: relative; height: 185vh; background: var(--bg-alt); }
.credits-sticky {
  position: sticky; top: 0; height: 100svh;
  display: flex; flex-direction: column; justify-content: space-between;
  padding-block: clamp(5rem, 11vh, 7.5rem) 2rem; overflow: hidden;
}
.credits-strip { display: flex; gap: 1.25rem; width: max-content; padding-inline: var(--gutter); will-change: transform; }
.credit-card {
  width: clamp(260px, 28vw, 340px); flex-shrink: 0; padding: 1.75rem;
  border-radius: var(--radius-lg); background: var(--surface); border: 1px solid var(--hairline);
}
@media (max-width: 767px) {
  .credits-footer-wrap { height: auto; }
  .credits-sticky { position: static; height: auto; gap: 2rem; }
  .credits-strip { overflow-x: auto; width: 100%; scroll-snap-type: x mandatory; }
  .credit-card { width: 78vw; scroll-snap-align: start; }
}
```

```js
// In measureLayout(): layout.creditsMaxShift = Math.max(0, creditsStrip.scrollWidth - layout.vw + 64);
if (layout.vw >= 768 && layout.creditsFooter) {
  const p = clamp01(-(layout.creditsFooter.top - smoothScroll) / Math.max(1, layout.creditsFooter.height - vh));
  creditsStrip.style.transform = `translate3d(${(-p * layout.creditsMaxShift).toFixed(1)}px, 0, 0)`;
  if (creditsNameGlide) creditsNameGlide.style.transform = `translate3d(${((p - 0.5) * 120).toFixed(1)}px, 0, 0)`;
}
```

---

## F6. Rising Multi-Layer SVG Horizon / Topographic Wave Finale

2–3 layered inline SVG topographic hills or ocean contours rise smoothly at staggered parallax speeds as the reader enters the footer, framing contact links organically.

```html
<footer class="horizon-footer" id="kontak">
  <div class="horizon-waves" aria-hidden="true">
    <svg class="wave-layer" id="wave-back" viewBox="0 0 1440 220" preserveAspectRatio="none">
      <path d="M0,140 C360,40 720,200 1080,90 C1260,35 1380,70 1440,95 L1440,220 L0,220 Z" fill="var(--accent-2)" opacity="0.16"/>
    </svg>
    <svg class="wave-layer" id="wave-front" viewBox="0 0 1440 220" preserveAspectRatio="none">
      <path d="M0,165 C420,90 880,210 1440,115 L1440,220 L0,220 Z" fill="var(--bg-alt)"/>
    </svg>
  </div>
  <div class="horizon-body">
    <!-- Contact content + responsive name lockup -->
  </div>
</footer>
```

```js
// Inside renderFrame(): layered horizon layers glide upward at distinct parallax velocities
if (waveBack && waveFront) {
  waveBack.style.transform = `translate3d(0, ${((1 - finaleP) * 48).toFixed(1)}px, 0)`;
  waveFront.style.transform = `translate3d(0, ${((1 - finaleP) * 20).toFixed(1)}px, 0)`;
}
```

---

## F7. Themed Interactive Pass / Postcard Sheet (With Ink-Stamp Copy Animation)

Frames the contact section as an editorial "Postcard / Backstage Pass / Spec Sheet" featuring SVG perforated ticket notches, clean channel rows, and an animated SVG stamp ("TERKIRIM / TERSALIN") that slams crisply onto the card when the user clicks "Salin Email".

```css
.postcard-sheet {
  position: relative; max-width: 920px; margin-inline: auto;
  padding: clamp(2rem, 4.5vw, 3.5rem);
  background: var(--surface); border: 1.5px solid var(--hairline); border-radius: var(--radius-lg);
}
.stamp-badge {
  position: absolute; top: 1.5rem; right: 1.5rem; pointer-events: none;
  opacity: 0; transform: scale(1.65) rotate(-14deg);
  transition: transform 340ms cubic-bezier(0.22, 1, 0.36, 1), opacity 240ms ease;
}
.stamp-badge.is-stamped { opacity: 1; transform: scale(1) rotate(-8deg); }
```

---

## F8. Expanding Aperture Portal + Motif Reunion + Infinite Marquee

Rounded high-contrast portal card expands to full bleed (`scale 0.92 → 1`, `radius 44px → 0`), Hero SVG pieces fly back into a unified emblem, contact cards unfold in 3D (`rotateX`) with split-flap text-roll, and the full name glides across a seamless horizontal marquee.

```css
.portal-finale { transform-origin: center top; border-top-left-radius: 44px; border-top-right-radius: 44px; will-change: transform, border-radius; }
.wordmark-marquee {
  position: relative; width: 100vw; left: 50%; transform: translateX(-50%);
  overflow: hidden; user-select: none;
  mask-image: linear-gradient(90deg, transparent 0%, #000 7%, #000 93%, transparent 100%);
  -webkit-mask-image: linear-gradient(90deg, transparent 0%, #000 7%, #000 93%, transparent 100%);
}
.wordmark-track { display: flex; align-items: center; width: max-content; animation: wm-loop 24s linear infinite; }
.wordmark-marquee:hover .wordmark-track { animation-play-state: paused; }
@keyframes wm-loop { from { transform: translate3d(0,0,0); } to { transform: translate3d(-50%,0,0); } }
```

---

## Modular Finale Add-Ons (Mix Into Any of F1–F8!)

- **Magnetic Primary CTA (`pointermove`):** Pulls button `0.24x / 0.32y` toward cursor and springs back to `0` on `pointerleave`.
- **Palette-Aware Vector Confetti Burst:** On click-to-copy email, spawns 12 crisp geometric particles colored from the site's own CSS palette variables (`getComputedStyle(document.documentElement).getPropertyValue(...)`).
- **Kinetic Split-Flap Text-Roll:** Hovering a contact row slides the address upward (`-115%`) and reveals a concise action prompt (`0%`) inside an `overflow: hidden; height: 1.45em` slot.
- **Cursor-Tracked Ambient Spotlight:** Updates `--mx` and `--my` on `pointermove` to steer a subtle radial glow behind interactive cards.
