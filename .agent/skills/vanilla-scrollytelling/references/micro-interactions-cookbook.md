# Tactile Micro-Interactions & Kinetic Details Cookbook (`MI-1` to `MI-10`)

Modular Vanilla CSS + JS + Inline SVG micro-interactions you can mix selectively into any Hero, Card, Showcase, or Footer. **Never stack all 10 on one page**—pick 2–4 details that amplify the participant's Visual World Metaphor while respecting `prefers-reduced-motion` and pointer capability (`@media (hover: hover)`).

---

## MI-1. Magnetic Primary CTA
Gently pulls the primary button toward the cursor (`0.24x` / `0.32y`) on desktop hover and springs cleanly back to origin on leave.
```js
if (!reducedMotion && window.matchMedia("(hover: hover)").matches) {
  document.querySelectorAll("[data-magnetic]").forEach((btn) => {
    btn.addEventListener("pointermove", (e) => {
      const r = btn.getBoundingClientRect();
      const dx = (e.clientX - (r.left + r.width / 2)) * 0.24;
      const dy = (e.clientY - (r.top + r.height / 2)) * 0.32;
      btn.style.transform = `translate3d(${dx.toFixed(1)}px, ${dy.toFixed(1)}px, 0)`;
    });
    btn.addEventListener("pointerleave", () => { btn.style.transform = "translate3d(0, 0, 0)"; });
  });
}
```

## MI-2. Cursor-Tracked Ambient Card Spotlight
Updates `--mx` and `--my` CSS variables on pointer move to illuminate card surfaces with a subtle radial tint using `--accent-1`.
```css
.spotlight-card { position: relative; overflow: hidden; }
.spotlight-card::before {
  content: ""; position: absolute; inset: 0; pointer-events: none; opacity: 0; transition: opacity 240ms ease;
  background: radial-gradient(320px circle at var(--mx, 50%) var(--my, 50%), color-mix(in srgb, var(--accent-1) 14%, transparent), transparent 70%);
}
.spotlight-card:hover::before { opacity: 1; }
```
```js
document.querySelectorAll(".spotlight-card").forEach((card) => {
  card.addEventListener("pointermove", (e) => {
    const r = card.getBoundingClientRect();
    card.style.setProperty("--mx", `${(e.clientX - r.left).toFixed(1)}px`);
    card.style.setProperty("--my", `${(e.clientY - r.top).toFixed(1)}px`);
  });
});
```

## MI-3. Tactile 3D Perspective Card Tilt
Tilts physical artifacts (calling cards, polaroids, dossier covers) gently along `rotateX` / `rotateY` inside a `perspective: 1000px` wrapper.
```js
if (!reducedMotion && window.matchMedia("(hover: hover)").matches) {
  document.querySelectorAll("[data-tilt]").forEach((card) => {
    card.addEventListener("pointermove", (e) => {
      const r = card.getBoundingClientRect();
      const rx = ((e.clientY - r.top) / r.height - 0.5) * -9;
      const ry = ((e.clientX - r.left) / r.width - 0.5) * 11;
      card.style.transform = `perspective(1000px) rotateX(${rx.toFixed(2)}deg) rotateY(${ry.toFixed(2)}deg)`;
    });
    card.addEventListener("pointerleave", () => { card.style.transform = "perspective(1000px) rotateX(0deg) rotateY(0deg)"; });
  });
}
```

## MI-4. Kinetic Split-Flap Text-Roll Link
Slides the default label upward (`-115%`) and rolls a secondary action label into view inside a fixed-height `overflow: hidden` window on hover/focus.
```html
<a href="mailto:nama@domain.com" class="flap-link">
  <span class="flap-slot">
    <span class="flap-front">nama@domain.com</span>
    <span class="flap-back" aria-hidden="true">Kirim Email ↗</span>
  </span>
</a>
```
```css
.flap-slot { display: inline-grid; height: 1.4em; overflow: hidden; line-height: 1.4em; }
.flap-front, .flap-back { grid-area: 1 / 1; transition: transform 320ms cubic-bezier(0.22, 1, 0.36, 1); }
.flap-back { transform: translateY(115%); color: var(--accent-1); }
.flap-link:hover .flap-front, .flap-link:focus-visible .flap-front { transform: translateY(-115%); }
.flap-link:hover .flap-back, .flap-link:focus-visible .flap-back { transform: translateY(0); }
```

## MI-5. Ink-Stamp Copy Email + Accessible Live Feedback
Copies email address cleanly with `navigator.clipboard.writeText`, triggers a crisp stamp/badge animation, and announces status via `aria-live="polite"`.
```js
document.querySelectorAll("[data-copy-email]").forEach((btn) => {
  btn.addEventListener("click", async () => {
    const email = btn.dataset.copyEmail;
    try { await navigator.clipboard.writeText(email); } catch {}
    btn.classList.add("is-copied");
    const status = document.getElementById("copy-status");
    if (status) status.textContent = "Alamat email tersalin!";
    setTimeout(() => btn.classList.remove("is-copied"), 2200);
  });
});
```

## MI-6. Palette-Aware Geometric SVG Confetti Burst
Reads the active CSS variables (`--accent-1`, `--accent-2`, `--ink`) dynamically via `getComputedStyle` so confetti matches any participant's custom color palette.
```js
function firePaletteBurst(originEl) {
  if (reducedMotion || !originEl) return;
  const styles = getComputedStyle(document.documentElement);
  const colors = [
    styles.getPropertyValue("--accent-1").trim() || "#0f766e",
    styles.getPropertyValue("--accent-2").trim() || "#d97706",
    styles.getPropertyValue("--ink").trim() || "#111827"
  ];
  const r = originEl.getBoundingClientRect();
  const cx = r.left + r.width / 2, cy = r.top + r.height / 2;
  for (let i = 0; i < 12; i++) {
    const dot = document.createElement("span");
    const angle = (Math.PI * 2 * i) / 12 + (Math.random() - 0.5) * 0.3;
    const dist = 42 + Math.random() * 48;
    dot.style.cssText = `position:fixed;left:${cx}px;top:${cy}px;width:7px;height:7px;border-radius:${i % 2 ? "50%" : "2px"};background:${colors[i % colors.length]};pointer-events:none;z-index:99;`;
    document.body.appendChild(dot);
    dot.animate([
      { transform: "translate(-50%,-50%) scale(1)", opacity: 1 },
      { transform: `translate(calc(-50% + ${(Math.cos(angle) * dist).toFixed(1)}px), calc(-50% + ${(Math.sin(angle) * dist).toFixed(1)}px)) scale(0.3)`, opacity: 0 }
    ], { duration: 640, easing: "cubic-bezier(0.22, 1, 0.36, 1)", fill: "forwards" }).onfinish = () => dot.remove();
  }
}
```

## MI-7. Scroll Progress Indicators (3 Distinct Variants)
Pick ONE subtle progress gauge matching the layout:
1. **Linear Top Hairline:** `transform: scaleX(${pageP})` on a `2px` bar fixed at top edge.
2. **Radial SVG Dial Ring:** `stroke-dashoffset = circ * (1 - pageP)` on a small `38×38` corner ring (doubles as a smooth "Ke Atas ↑" button).
3. **Chapter Reading Pill:** Displays current section title via `IntersectionObserver` alongside a compact SVG tick gauge.

## MI-8. Scroll-Triggered Stat Counter (Real Data Only!)
Animates verified numbers strictly sourced from `data-diri.txt` or `cv.pdf` (never invent metrics!). Always use `font-variant-numeric: tabular-nums;` so digits never jitter horizontally.
```js
const countObserver = new IntersectionObserver((entries) => {
  entries.forEach((entry) => {
    if (!entry.isIntersecting || entry.target.dataset.counted) return;
    entry.target.dataset.counted = "1";
    const target = Number(entry.target.dataset.countTo || 0);
    const suffix = entry.target.dataset.suffix || "";
    if (reducedMotion) { entry.target.textContent = target + suffix; return; }
    const start = performance.now(), dur = 900;
    const step = (now) => {
      const t = Math.min(1, (now - start) / dur);
      const eased = 1 - Math.pow(1 - t, 3);
      entry.target.textContent = Math.round(target * eased) + suffix;
      if (t < 1) requestAnimationFrame(step);
    };
    requestAnimationFrame(step);
  });
}, { threshold: 0.5 });
document.querySelectorAll("[data-count-to]").forEach((el) => countObserver.observe(el));
```

## MI-9. Clip-Path Image Wipe Reveal (On-Enter)
Crisp non-cliché entrance for photographs using `clip-path` + gentle image settle (`scale 1.08 -> 1`), avoiding generic fade-up slop.
```css
.wipe-media { overflow: hidden; border-radius: var(--radius-md); }
.wipe-media img {
  width: 100%; height: 100%; object-fit: cover;
  clip-path: inset(14% 0 0 0); transform: scale(1.08); opacity: 0;
  transition: clip-path 780ms cubic-bezier(0.22, 1, 0.36, 1), transform 900ms cubic-bezier(0.22, 1, 0.36, 1), opacity 500ms ease;
}
.wipe-media.is-visible img { clip-path: inset(0 0 0 0); transform: scale(1); opacity: 1; }
@media (prefers-reduced-motion: reduce) { .wipe-media img { clip-path: none; transform: none; opacity: 1; transition: none; } }
```

## MI-10. Interactive Before/After or Wireframe-to-Final Scrub Slider
Accessible range-driven comparison frame (ideal for Designers, Architects, Photographers, or Engineers comparing raw sketch/wireframe vs final artifact).
```html
<div class="compare-stage" id="compare-stage">
  <img src="./assets/proyek-final.jpg" alt="Hasil akhir proyek" class="compare-after">
  <div class="compare-before-wrap" id="compare-before-wrap">
    <img src="./assets/proyek-awal.jpg" alt="Tahap awal / wireframe proyek">
  </div>
  <div class="compare-divider" id="compare-divider" aria-hidden="true"></div>
  <input type="range" min="5" max="95" value="50" class="compare-range" id="compare-range" aria-label="Geser perbandingan sebelum dan sesudah">
</div>
```
```css
.compare-stage { position: relative; aspect-ratio: 16 / 10; border-radius: var(--radius-lg); overflow: hidden; border: 1px solid var(--hairline); }
.compare-after, .compare-before-wrap img { width: 100%; height: 100%; object-fit: cover; display: block; }
.compare-before-wrap { position: absolute; inset: 0; clip-path: inset(0 50% 0 0); pointer-events: none; }
.compare-divider { position: absolute; top: 0; bottom: 0; left: 50%; width: 2px; background: var(--accent-1); pointer-events: none; }
.compare-range { position: absolute; inset: 0; width: 100%; height: 100%; opacity: 0; cursor: ew-resize; margin: 0; }
```
```js
compareRange?.addEventListener("input", () => {
  const v = compareRange.value;
  compareBeforeWrap.style.clipPath = `inset(0 ${100 - v}% 0 0)`;
  compareDivider.style.left = `${v}%`;
});
```
