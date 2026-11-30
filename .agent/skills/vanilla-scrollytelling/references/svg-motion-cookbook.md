# Vanilla SVG & Scrollytelling Motion Cookbook (Engine & Vector Math)

Core 60fps LERP Scroll Engine + color-agnostic inline SVG animation patterns. Always pair with `references/scroll-choreography-cookbook.md` (vertical/horizontal scroll patterns) and `references/footer-finale-cookbook.md` (8 footer architectures).

---

## 1. Unified LERP Scroll Engine (Zero Layout Thrashing + Velocity)

```js
(function () {
  const reducedMotion = window.matchMedia("(prefers-reduced-motion: reduce)").matches;
  const clamp01 = (v) => Math.min(1, Math.max(0, v));
  const easeOutCubic = (t) => 1 - Math.pow(1 - t, 3);
  const easeOutQuart = (t) => 1 - Math.pow(1 - t, 4);

  const layout = { vh: window.innerHeight, vw: window.innerWidth, docScrollable: 1 };

  function getBox(el) {
    if (!el) return null;
    const r = el.getBoundingClientRect();
    return { top: r.top + window.scrollY, height: r.height };
  }

  function measureLayout() {
    layout.vh = window.innerHeight;
    layout.vw = window.innerWidth;
    layout.docScrollable = Math.max(1, document.documentElement.scrollHeight - layout.vh);
    // Cache EVERY section box, parallax parent, horizontal maxShift, and bridge here.
    // NEVER call getBoundingClientRect() or scrollWidth inside renderFrame().
  }

  let targetScroll = window.scrollY || window.pageYOffset;
  let smoothScroll = targetScroll;
  let rafId = null;

  function renderFrame() {
    const diff = targetScroll - smoothScroll;
    smoothScroll += reducedMotion ? diff : diff * 0.095;
    const velocity = Math.max(-80, Math.min(80, diff)); // Use for subtle skew/tilt momentum

    const vh = layout.vh;
    const pageP = clamp01(smoothScroll / layout.docScrollable);
    // Drive progress bar, adaptive dark/light header, vertical/horizontal stages, SVG math, and footer finale.

    if (Math.abs(diff) > 0.35) {
      rafId = requestAnimationFrame(renderFrame);
    } else {
      smoothScroll = targetScroll;
      rafId = null; // 0% idle CPU when settled
    }
  }

  function onScroll() {
    targetScroll = window.scrollY || window.pageYOffset;
    if (!rafId) rafId = requestAnimationFrame(renderFrame);
  }

  window.addEventListener("scroll", onScroll, { passive: true });
  window.addEventListener("resize", () => { measureLayout(); onScroll(); }, { passive: true });
  window.addEventListener("load", () => { measureLayout(); renderFrame(); });
  if (document.fonts && document.fonts.ready) {
    document.fonts.ready.then(() => { measureLayout(); renderFrame(); });
  }
  measureLayout();
  renderFrame();
})();
```

---

## 2. SVG Path Drawing & Point-on-Path Energy Node

Works for vertical timeline rivers, horizontal workflow pipes, signal threads, topographic routes, or kinetic signature underlines.

```js
let pathLen = 0;
if (tracePath && typeof tracePath.getTotalLength === "function") {
  pathLen = tracePath.getTotalLength();
  tracePath.style.strokeDasharray = `${pathLen}`;
  tracePath.style.strokeDashoffset = `${pathLen}`;
}

// Inside renderFrame() with drawP in [0, 1]
if (pathLen > 0) {
  tracePath.style.strokeDashoffset = `${(pathLen * (1 - drawP)).toFixed(1)}`;
  if (traceNode && typeof tracePath.getPointAtLength === "function") {
    const pt = tracePath.getPointAtLength(pathLen * drawP);
    traceNode.setAttribute("cx", pt.x.toFixed(1));
    traceNode.setAttribute("cy", pt.y.toFixed(1));
    traceNode.style.opacity = drawP > 0.02 ? "1" : "0";
  }
}
```

---

## 3. Morphing SVG Section Transitions (Curved & Diagonal Seams)

### A. Elastic Quadratic Bezier Bridge
```js
const topInView = b.top - smoothScroll;
if (topInView <= vh + 80 && topInView >= -b.height - 80) {
  const p = clamp01(1 - topInView / vh);
  const ctrlY = b.dir === "up" ? (-40 + p * 82).toFixed(1) : (98 - p * 84).toFixed(1);
  const edgeY = b.dir === "up" ? 45 : 10;
  b.path.setAttribute("d", `M0,90 L0,${edgeY} Q720,${ctrlY} 1440,${edgeY} L1440,90 Z`);
}
```

### B. Diagonal Architectural Seam Wipe
```js
// Flattens an angled seam into a horizontal horizon as it crosses viewport
const p = clamp01(1 - (b.top - smoothScroll) / vh);
const leftY = (78 * (1 - p)).toFixed(1);
const rightY = (12 + 66 * p).toFixed(1);
b.poly.setAttribute("points", `0,${leftY} 1440,${rightY} 1440,90 0,90`);
```

---

## 4. Domain-Adaptive Hero & Feature SVG Math

### A. Rotating Precision Dial / Camera Shutter Iris
```js
// Bind concentric SVG rings to opposing scroll rotations
outerDial.setAttribute("transform", `rotate(${(p * 110).toFixed(1)} 160 160)`);
innerDial.setAttribute("transform", `rotate(${(-p * 75).toFixed(1)} 160 160)`);
```

### B. Expanding Topographic / Concentric Contour Rings
```js
contourRings.forEach((ring, i) => {
  const s = 0.84 + p * (0.22 + i * 0.06);
  ring.style.transform = `scale(${s.toFixed(4)})`;
  ring.style.opacity = (0.15 + (1 - Math.abs(p - 0.5) * 1.4) * 0.55).toFixed(3);
});
```

### C. Interactive Orbital / Constellation Radar (Capabilities Stage)
```js
// Rotate N orbiting capability nodes around center (cx, cy) while keeping node labels upright
const count = orbitalNodes.length;
const angleDeg = -seqP * (360 * ((count - 1) / count));
orbitalWheel.setAttribute("transform", `rotate(${angleDeg.toFixed(2)} 200 200)`);
orbitalNodeLabels.forEach((lbl) => {
  const x = lbl.dataset.x, y = lbl.dataset.y;
  lbl.setAttribute("transform", `rotate(${(-angleDeg).toFixed(2)} ${x} ${y})`);
});
```

### D. Two-Phase Pinned Isometric Assembly Stack (Optional Capabilities Stage)
```js
// Phase 1 (0..0.84): drop 5 isometric slabs sequentially; Phase 2 (0.84..1.0): compress into one unified block
const assembleP = clamp01(stackP / 0.84);
const compressEase = easeOutCubic(clamp01((stackP - 0.84) / 0.16));
const gapY = 52 - compressEase * 22;
const baseY = 326 - compressEase * 36;
for (let i = 0; i < stackSlabs.length; i++) {
  const installP = i === 0 ? clamp01(0.55 + assembleP * 2.5) : clamp01((assembleP - (i - 0.25) / 5) / 0.22);
  const easeIn = easeOutCubic(installP);
  const yPos = (baseY - i * gapY) + (1 - easeIn) * -52;
  const sc = 0.91 + easeIn * 0.09 + (i === activeIdx && compressEase < 0.55 ? 0.025 : 0);
  stackSlabs[i].setAttribute("transform", `translate(158, ${yPos.toFixed(2)}) scale(${sc.toFixed(4)})`);
  stackSlabs[i].style.opacity = (i === 0 ? 1 : 0.16 + easeIn * 0.84).toFixed(3);
}
```

### E. Blueprint-to-Solid Wireframe Icon Sweep
```js
// Per-tile wave progress tileP in [0, 1]
tileEl.style.setProperty("--fill-p", tileP.toFixed(3));
if (iconStrokePath && iconLen) {
  iconStrokePath.style.strokeDashoffset = `${(iconLen * (1 - tileP)).toFixed(1)}`;
}
```

---

## 5. Multi-Plane Depth Parallax & Reversible Typographic Scrubs

```js
// Multi-plane SVG parallax (culled outside ±1.8vh for performance)
for (const item of layout.depthItems) {
  const centerOffset = (item.top - smoothScroll + item.height * 0.5 - vh * 0.5) / vh;
  if (Math.abs(centerOffset) > 1.8) continue;
  item.el.style.transform = `translate3d(0, ${(centerOffset * item.depth).toFixed(2)}px, 0)`;
}

// Two-way reversible word scrub + reversible highlight sweep
const total = scrubWords.length;
for (let i = 0; i < total; i++) {
  const local = clamp01((ratio - i / total) * total * 1.15);
  scrubWords[i].style.opacity = (0.14 + local * 0.86).toFixed(3);
  scrubWords[i].style.transform = `translate3d(0, ${((1 - local) * 10).toFixed(2)}px, 0)`;
}
if (scrubHighlight) {
  const hlP = clamp01((ratio - 0.62) / 0.32);
  scrubHighlight.style.backgroundSize = `${(hlP * 100).toFixed(1)}% 42%`;
}
```
