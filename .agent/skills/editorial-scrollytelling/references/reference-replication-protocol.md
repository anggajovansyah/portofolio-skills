# Reference Replication & Adaptation Protocol (Image & Website URL)

When a workshop participant provides a **reference image/screenshot** (attached in chat or saved locally) or a **reference website URL (`https://...`)**, follow this protocol to reverse-engineer its **scrollytelling flow, pacing, and visual grammar** into a **100% original Vanilla HTML/CSS/SVG/JS portfolio** owned unmistakably by the participant.

---

## 1. Inspecting a Reference Website URL (`https://...`)

Static HTTP fetches (`curl` or plain HTML scraping) miss scroll-pinned choreography, sticky stages, horizontal tracks, and computed visual rhythm. Always inspect live URLs visually and dynamically:

1. **Delegate Live Inspection to the `browser` Subagent:**
   Invoke the `browser` subagent with a focused observation checklist—do NOT ask it to scrape or copy source HTML/CSS/JS libraries:
   - **Step-by-step scroll audit:** Inspect the page at `0%` (Hero), `20%–35%` (Intro/Manifesto), `50%–75%` (Showcase/Capabilities), and `85%–100%` (Footer Finale).
   - **Motion choreography notes:** Observe what happens as you scroll—what pins (`sticky`), what moves horizontally or diagonally, where backgrounds invert light↔dark, how photos reveal (`clip-path`, scale, parallax), and how SVG lines or typography animate.
   - **Visual surface grammar:** Note palette polarity, accent usage, font style contrast (editorial serif vs geometric sans vs mono), border/radius sharpness, whitespace density, and header/footer structure.
2. **Blocked / Anti-Bot / Login Fallback (STRICT SAFETY):**
   - Never bypass a CAPTCHA, Cloudflare/anti-bot check, or login wall.
   - If the `browser` subagent reports the URL is blocked, unreachable, or gated, **stop and report the block clearly to the user**, then ask them to upload **2–4 screenshots** (Hero, mid-scroll/showcase, footer) plus a 1-sentence description of what moves when they scroll.

---

## 2. Inspecting a Reference Image / Screenshot

When the user attaches screenshots or references a local image file (inspect via `read_file`):
1. **Extract Structural DNA:** Grid proportions, asymmetric splits, typography weight/size contrast, color temperature, card/border anatomy, and whitespace cadence.
2. **Infer Implied Motion:** Translate visual cues into concrete scrollytelling patterns (e.g., overlapping rounded sheets → `V6` Curtain Lift; wide horizontal row extending off-edge → `H1/H2` Pinned Track; rotated paper cards → `M3` Collage + `MI-3` Tilt; wireframe grids → `C4` Blueprint Sweep).
3. **Confirm Ambiguous Motion:** If a static screenshot leaves the desired motion open-ended, propose the matching directional choreography inside the Concept Brief before coding.

---

## 3. Reverse-Engineering Worksheet (Reference → Vanilla Scrollytelling)

Before writing any code, translate every observed beat of the reference into our zero-dependency Vanilla mechanics (`vanilla-scrollytelling/references/`):

| Portfolio Beat | What to Observe in Reference | Map to Vanilla Blueprint |
|---|---|---|
| **Header & Nav** | Top bar, floating pill, corner drawer, or side rail | `N1–N5` (`section-components-cookbook.md`) |
| **Hero Opening & Exit** | Fullscreen arch, split curtain, scatter motifs, or dial | `A1–A6` (`hero-manifesto-cookbook.md`) + `M1–M5` |
| **Manifesto / Bio Scrub** | Word highlight, rack-focus blur, liquid fill, or dual ribbons | `B1–B6` (`hero-manifesto-cookbook.md`) |
| **Capabilities / Process** | Isometric stack, horizontal track, blueprint grid, or radar | `C1–C6` (`section-components-cookbook.md`) |
| **Showcase / Timeline** | Sticky stage, counter-masonry, opposing split, river, or bento | `V1–V8`, `H1–H6` + `P1–P6` |
| **Footer Finale** | Curtain unveil, 3D card, title block, wave, or portal marquee | `F1–F8` (`footer-finale-cookbook.md`) + `MI-1..10` |

### Library-to-Vanilla Translation Rules
- **Zero External Libraries:** Even if the reference site uses GSAP ScrollTrigger, Lenis, Framer Motion, Tailwind CSS, or Three.js, **re-implement the motion natively** using our **Unified LERP Scroll Engine** (`svg-motion-cookbook.md`), CSS transforms/`clip-path`, and inline SVGs.
- **3D / WebGL Approximation:** If a reference features heavy 3D/WebGL visuals, preserve the depth feeling using multi-plane CSS `translate3d` parallax, perspective card tilt (`MI-3`), or layered isometric inline SVGs (`C1`).

---

## 4. Replicate Flow, NEVER Copy Identity (Anti-Plagiarism Guardrail)

| Keep & Adapt (Reference DNA) | Strictly Replace (100% Original to Participant) |
|---|---|
| Scroll pacing & directional shifts (vertical ↔ horizontal) | Name, bio, experience, and project copy → **strictly from `data-diri.txt` & `cv.pdf`** |
| Layout proportions, tonal chapter contrast & spacing rhythm | All photography → **strictly local files in `./assets/`** |
| Component anatomy, typography scale ratio & interaction feel | Illustrations & icons → **freshly authored inline SVGs** matching the participant's Visual World Metaphor |
| Overall visual mood (refined for **WCAG >= 4.5:1 / 3:1** contrast) | Zero copied foreign brand names, logos, placeholder text, or external image URLs |

---

## 5. Non-Coder Prompt Templates (With Image or Website Reference)

Share these templates with workshop participants who bring a visual reference:

- **With a Website Link:**
  > *"Tolong cek link website referensi ini: `[URL]`, lalu baca `data-diri.txt`, `cv.pdf`, dan isi folder `assets/`. Saya ingin alur scrollytelling, ritme animasi scroll, dan rasa tata letaknya mengikuti referensi web tersebut—tetapi seluruh teks, warna yang cocok dengan kepribadian saya, foto dari `assets/`, dan ilustrasi SVG-nya wajib 100% milik saya. Buatkan Concept Brief singkat dulu sebelum menulis kode."*

- **With Reference Screenshots:**
  > *"Ini gambar referensi gaya desain dan tata letak yang saya suka [lampirkan gambar]. Tolong padukan gaya visual dan alur ceritanya dengan isi `data-diri.txt`, `cv.pdf`, dan foto di `assets/`. Jelaskan Concept Brief singkatnya dulu (tanpa istilah teknis) sebelum membuat folder `my-portofolio/`."*
