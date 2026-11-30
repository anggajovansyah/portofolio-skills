---
name: editorial-scrollytelling
description: "Concept-first art direction, narrative pacing, bespoke palette/typography derivation, footer design diversity, and custom inline SVG craft for original Vanilla HTML/CSS/JS scrollytelling portfolios."
---

# Editorial Scrollytelling Craft (Concept-First Creative Direction)

Design principle: **Every person is a different world—build the world before you write the CSS.**
A scrollytelling portfolio must never feel like a recycled layout with swapped text. Its palette, typography, directional scroll rhythm, inline SVG craft, and closing footer architecture should grow organically out of the owner's field, voice, projects, and `Gaya Visual` in `data-diri.txt`.

---

## 1. Step 0 — Concept Genesis (MANDATORY BEFORE DESIGNING)

Complete this 5-part creative derivation from `data-diri.txt` before writing CSS:

1. **Extract the Persona Core:** Identify the participant's field, craft, and temperament (e.g., *Software/Product Engineer*, *Event Organizer*, *Visual Designer*, *Business/Finance Analyst*, *Researcher*, *Architect*, *Educator*, *Content Creator*).
2. **Invent a Specific "Visual World Metaphor":** Choose ONE unifying visual metaphor that shapes the SVG art, section transitions, and footer:
   - *Editorial / Media / Photography / Communication:* Contact sheets, camera viewfinder brackets, shutter iris wipes, film-strip horizontal reels, magazine pull-quotes.
   - *Events / Management / Leadership:* Stage spotlight beams, backstage cue timelines, kinetic ticket stubs, sweeping theater curtains, rhythm rings.
   - *Engineering / Architecture / Product:* Drafting compasses, isometric cross-sections, architectural title blocks, caliper measurement ticks, blueprint-to-solid assemblies.
   - *Data / Finance / Research / Science:* Topographic contour lines, microscope rack-focus rings, constellation node graphs, calibrated precision scales, flowing signal waves.
   - *Arts / Design / Creative Craft:* Organic ink/paper curves, tactile calling cards, layered zine cutouts, 3D paper folds, bold poster grids.
3. **Select a Macro-Layout Architecture** (vary structure across projects!):
   - **A. Tonal-Contrast Exhibition:** Alternates light and contrasting chapters joined by morphing SVG seams or curtain reveals.
   - **B. Swiss Editorial Poster:** Asymmetric typographic grid, crisp hairlines, architectural title blocks, and precision index rails.
   - **C. Widescreen Storyboard & Horizontal Gallery:** Cinema-framed focal media paired with vertical-to-horizontal pinned gallery tracks.
   - **D. Tactile Zine / Layered Archive:** 3D sticky stacking dossier cards, layered portrait collages, and editorial serif tension.
   - **E. Blueprint-to-Artifact Journey:** Subtle drafting grids and wireframe SVG schematics that crystallize into rich, solid visual showcases as the user scrolls.
4. **Plan Directional Scroll Contrast:** Decide where the reader travels **vertically** (curtain unveils, stacking decks, counter-scroll columns, pinned focus) and where scroll pivots **horizontally or diagonally** (vertical-to-horizontal track, opposing kinetic ribbons, horizontal closing reel, diagonal slide) so the journey stays fresh from top to bottom.
5. **Select a Distinct Footer Architecture** (pick 1 of the 8 completely different closing architectures below — do NOT repeat the same dark portal every time!).

---

## 1B. Using User-Provided Image or Website URL References

Participants may provide **reference screenshots/images** or a **reference website URL (`https://...`)** to guide the scrollytelling flow and visual mood. When a reference is supplied, **read `references/reference-replication-protocol.md`** before designing:
- **Website URL:** Inspect live scroll behavior across Hero, Mid-page, Showcase, and Footer via the `browser` subagent (never bypass CAPTCHAs or auth gates; ask for screenshots if blocked).
- **Image / Screenshot:** Extract grid rhythm, tonal contrast, typography hierarchy, and implied motion cues.
- **Translate, Never Copy:** Map the observed flow onto our **100% Vanilla HTML/CSS/SVG/JS** cookbooks (`A1–A6`, `B1–B6`, `V1–V8`, `H1–H7`, `C1–C6`, `N1–N5`, `M1–M5`, `P1–P6`, `F1–F8`), while strictly replacing 100% of copy, photos (`./assets/`), inline SVGs, and identity from `data-diri.txt` and `cv.pdf`.

---

## 2. Dynamic Color System Derivation (Zero Hardcoded Default!)

Never copy the same hex palette from project to project. Synthesize a **custom palette** matched to the participant's `Gaya Visual` and Visual World Metaphor:

| Token Role | How to Derive It |
| :--- | :--- |
| **`--bg` (Primary Canvas)** | Derive from `Gaya Visual`: Crisp Alabaster/Paper (light), Warm Sand/Cream/Linen (warm), Deep Ink/Obsidian/Pine-Black (dark), or Soft Stone/Mist (neutral). |
| **`--bg-alt` (Contrast Surface)** | Either a subtle tonal step (`4%–8%` shift) for clean architectural framing, OR a dramatic light/dark chapter inversion where the story pivots. |
| **`--ink` & `--ink-muted`** | Harmonize ink temperature with canvas (warm espresso/charcoal on cream, cool slate on alabaster, soft ivory on obsidian). Always verify **WCAG >= 4.5:1** body and **>= 3:1** large/UI contrast. |
| **`--accent-1` (Signature Hue)** | Pick a distinctive domain hue (*Signal Vermilion*, *Deep Cobalt*, *Forest Pine*, *Burnt Terracotta*, *Precision Teal*, *Warm Ochre*, *Crimson Ink*, *Cerulean*, *Olive Gold*, or *Acid Lime on dark*). Avoid generic purple-indigo SaaS gradients. |
| **`--accent-2..n` (Supporting Hues)** | Optional 1–3 harmonious companion hues (analogous, split-complementary, or graphic triad) for bespoke SVG illustrations, interactive layers, and per-project accent morphing. |

---

## 2B. Component Surface Language & Anti-Sameness Matrix

Never give two participants the same card shapes, corner radii, or navigation layout. Pair the participant's Visual World Metaphor with **ONE Surface Archetype** (then load its matching blueprints from `vanilla-scrollytelling/references/`):

| Surface Archetype | Radius & Border Style | Nav Pick | Portrait Frame | Card / Showcase Pick | Motion Temperament |
|---|---|---|---|---|---|
| **Swiss Hairline Grid** | Sharp `0–4px` radius, `1px` crisp grid lines, zero drop shadows | `N4` Grid Header or `N1` | `M5` Blueprint Plate | `P1` Index Rows + `V2` Stage | Crisp mechanical snap, horizontal ruler (`H4`) |
| **Warm Editorial Print** | Soft `10–16px` radius, hairline borders, subtle paper depth | `N1` Split Masthead | `M1` Architectural Arch | `P2` Asymmetric Bento + `V8` Filmstrip | Liquid typography (`B3`), curtain lift (`V6`) |
| **Darkroom Cinema** | Clean `6–12px` widescreen frames, deep ink contrast, matte seams | `N3` Corner Drawer | `M2` Viewfinder Brackets | `P4` Contact Sheet + `H1/H2` Track | Aperture zoom (`A3`), rack-focus (`B2`) |
| **Tactile Zine & Paper** | Mixed pill + offset cutouts, slight organic tilt, SVG stamps | `N2` Pill Dock | `M3` Zine Collage | `P3` Dossier Tabs + `V1` Stacking Deck | Radial scatter (`A1`), 3D tilt (`MI-3`) |
| **Blueprint Drafting** | Dashed wireframe transitions to solid `8px` surfaces | `N5` Side-Rail Index | `M4` Masked Window | `C4` Blueprint Sweep + `P5` Case Modal | SVG path tracer (`V5`), diagonal glide (`H6`) |
| **Organic Field Notes** | Pill chips (`999px`), flowing contours, airy padding | `N2` Pill Dock or `N3` | `M1` or `M4` | `V3` Counter-Masonry + `P6` Filter | Topographic wave (`F6`), word scrub (`B1`) |

---

## 3. Expressive Typography Pairings (Choose Freshly!)

Never default blindly to one font pairing. Select a Google Fonts combination (with clean system fallbacks) that voices the owner's personality:

| Aesthetic Mood | Display / Heading Font | Reading / UI Font | Accent / Secondary Voice |
| :--- | :--- | :--- | :--- |
| **Modern Editorial** | `Fraunces` or `Instrument Serif` | `Plus Jakarta Sans` or `DM Sans` | Italic Display Serif |
| **Swiss Architectural** | `Space Grotesk` or `Syne` | `Manrope` or `Work Sans` | `JetBrains Mono` (specs/tags) |
| **Warm Literary Zine** | `Cormorant Garamond` or `Playfair Display` | `Outfit` or `Nunito Sans` | Italic Serif pull-quotes |
| **Crisp Studio Tech** | `Bricolage Grotesque` or `Sora` | `DM Sans` or `Plus Jakarta Sans` | `Newsreader` (italic contrast) |
| **Bold Poster Kinetic** | `Unbounded` or `Archivo` | `Figtree` or `Manrope` | Outlined Stroke Display |
| **Humanist & Organic** | `Lora` or `Newsreader` | `Be Vietnam Pro` or `Public Sans` | Soft Italic Serif |

---

## 4. Inline SVG-First Craft Philosophy

Inline SVGs are the primary visual medium for zero-dependency scrollytelling (**zero emojis, zero generic blobs**). Weave one original SVG motif family throughout the site:
- **Hero Centerpiece:** Bespoke interactive SVG tied to the Visual World Metaphor (compass/dial, camera viewfinder & aperture, geometric sculpture, topographic map, stage spotlight rays, or typographic monogram) that reacts dynamically to scroll.
- **Capabilities / Skills Diagram:** Visual SVG stage that explains *how* the participant works (isometric stack, orbital radar, horizontal pipeline with scroll-drawn path, blueprint schematic, or interactive SVG wave/matrix).
- **Section Transitions & Spatial Depth:** Morphing Bezier curves, diagonal geometric seams, expanding aperture windows, scroll-drawn paths (`stroke-dashoffset`), and subtle multi-plane parallax vectors (`pointer-events: none`).
- **Footer Signature Visual:** Match the footer's SVG craft to the chosen Footer Architecture (a rotating wax/ink seal stamp, an architectural title block grid, rising topographic horizon contours, a scroll-drawn handwritten/vector underline, a viewfinder lock-on frame, OR a hero-shape reunion emblem).

---

## 5. Eight Distinct Footer & Finale Art Directions (Vary Widely!)

The footer is the last emotional impression—**never default to the same dark portal + marquee on every website**. Pick the closing direction that fits the participant's Visual World Metaphor (technical code for all 8 lives in `vanilla-scrollytelling/references/footer-finale-cookbook.md`):

1. **Theater Curtain Unveil (Sticky Underlay):** `<main>` lifts away cleanly at the end of scroll, physically uncovering a full-height footer pinned underneath—creates a jaw-dropping architectural reveal without dark-portal clichés.
2. **Tactile 3D Calling Card & Editorial Colophon:** Light, warm, or dark print-inspired finale featuring an interactive 3D-tilt physical calling card (with custom SVG stamp/seal rotating on scroll) paired with a crisp typographic contact index.
3. **Swiss Architectural Title-Block Grid:** Clean hairline drafting grid (inspired by architectural drawings & Swiss posters) with structured metadata cells, animated SVG directional arrows, and a **scroll-scaling fluid display name** that fits cleanly edge-to-edge without clipping.
4. **Giant Kinetic CTA + Scroll-Drawn Signature & Orbital Dock:** Oversized centered statement (*"Mari wujudkan sesuatu."*) underscored by a real-time scroll-drawn SVG underline/ribbon, surrounded by radial/orbital social pills and tactile copy-email feedback.
5. **Horizontal Closing Credits Reel:** Smoothly pivots from vertical scroll into a horizontal gliding exhibition strip of contact cards, availability note, and kinetic display name.
6. **Rising SVG Horizon / Topographic Wave Finale:** Layered inline SVG hills, waves, or topographic contour lines rise organically at the bottom of the page while contact nodes emerge along the horizon.
7. **Backstage Pass / Spec-Sheet Postcard:** A playful, themed interactive "Pass / Postcard" framed in the owner's metaphor (event pass, camera contact sheet, researcher colophon) with a click-to-copy ink-stamp animation.
8. **Expanding Aperture Portal + Shape Reunion + Infinite Marquee:** Rounded high-contrast portal expanding to full bleed with returning Hero SVGs and a seamless horizontal marquee—great for bold studio/tech personas, used as **one choice among eight**.

---

## 6. Strict Editorial Hygiene & Anti-Cliché Rules

- **No blinking "live / online" indicator dots** anywhere on the page.
- **No repetitive numbered chapter eyebrows** (`01 · Intro`, `03 · ...`, `05 · Bab Selanjutnya`) stamped on every section unless explicitly requested.
- **No clipped oversized footer names:** Ensure display names remain 100% legible and unclipped on every viewport—using a seamless horizontal marquee, responsive `clamp()` fit, fluid SVG `<text viewBox>` scale-to-width, or intentional multi-line editorial typography.
- **Narrative Micro-Copy for Skills:** Always pair each skill with **1 crisp sentence** explaining *what it builds or solves*, never just raw tool tags.
- **Clean Semantic Markup:** No decorative divider `<li>` inside `<ol>`/`<ul>`; uncropped local portraits (`object-fit: cover; object-position: top`); full `@media (prefers-reduced-motion: reduce)` fallback.
