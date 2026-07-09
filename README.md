# Pepsi — The Moment It Opens

A cinematic, scroll-driven landing page for Pepsi built around a frame-by-frame video sequence: scroll down and the can opens in real time, scroll up and it reverses — no video player, no autoplay, just pure scroll-to-frame animation on canvas.

**Live demo:** open `index.html` in a browser, or serve the folder with any static file server.

```bash
python -m http.server 8080
# then visit http://localhost:8080
```

No build step, no dependencies, no framework — a single self-contained HTML file plus its image assets.

---

## Features

### 🎬 Scroll-driven frame animation
120 frames extracted from source footage, rendered on an HTML5 canvas and scrubbed in sync with scroll position. A custom **dwell-easing engine** slows the scroll down at key story beats and speeds back up in between, so the experience feels directed rather than mechanical — the same technique behind high-end product-reveal pages, built here from scratch in vanilla JS.

### 🥤 3D-style product carousel
A "TOONHUB"-inspired carousel showcasing the full lineup — Pepsi, Pepsi Zero Sugar, and Diet Pepsi — with a center-can focus effect: the active product scales up and sharpens while its neighbors blur and recede to the sides. Smooth 650ms crossfades on position, scale, blur, and opacity, driven by a simple role-rotation system (center / left / right) rather than a heavy carousel library.

### 🧭 Glass-morphism navigation
A floating, blurred-glass nav bar with a 3D flip-on-hover interaction — each link's icon and label rotate away to reveal a second face on hover — plus a soft ambient glow that intensifies around the active item. The nav automatically fades out while the video section is off-screen and fades back in when you scroll back to it, keeping chrome out of the way during the rest of the story.

### 🖼️ Photography gallery ("Caught Mid-Fizz")
A dense, asymmetric photo grid (two "tall" feature cells among five standard cells) showcasing product photography — first fizz, full lift, mid-pour, uncapped, the crest, blue bead, and clean close. The entire grid is height-locked to fit within a single viewport on both desktop and mobile, so it never spills into extra scrolling, regardless of source image aspect ratios.

### 🎨 Cinematic detailing
- Custom cursor (dot + trailing ring) that reacts to hoverable elements
- Film-grain overlay and vignette for a filmic, non-flat look
- Ambient floating-particle canvas for subtle atmosphere
- Section-aware color tinting that shifts as you scroll through different story beats
- Letter-by-letter hero title reveal and animated stat counters

### ⚡ Performance-first build
- Every visual asset is WebP, resized and compressed specifically for its use case (hero frames, carousel cans, gallery photos) — no oversized source images shipped to the browser
- Frames load progressively: a handful of critical frames load first so the animation is interactive almost immediately, with the rest streaming in behind the scenes
- `prefers-reduced-motion` is respected throughout — animations, particles, and letter-splits are disabled for users who've asked for reduced motion
- No external JS frameworks or libraries — everything (scroll engine, carousel, nav, gallery, cursor, particles) is hand-written vanilla JavaScript and CSS

### 📱 Fully responsive
Distinct, hand-tuned layouts for mobile and desktop rather than a single layout squeezed to fit — including a separate lower-resolution frame set for mobile scroll animation, a collapsed icon-only nav on small screens, and a re-flowed gallery grid.

---

## Tech stack

- **HTML5 Canvas** for the scroll-scrubbed frame animation
- **Vanilla JavaScript** (no frameworks) for all interactivity — scroll engine, carousel, navigation, gallery reveals, cursor, particles
- **CSS custom properties** for a consistent design system across every section
- **WebP** for all imagery, optimized per use case

## Project structure

```
pepsi/
├── index.html              # the entire site — markup, styles, and scripts
├── frames/
│   ├── desktop/             # 120 WebP frames for desktop scroll animation
│   ├── mobile/              # 120 WebP frames, lower-res, for mobile
│   └── manifest.json        # frame metadata
├── can-pepsi.webp           # product carousel — Pepsi
├── can-zero.webp            # product carousel — Pepsi Zero Sugar
├── can-diet.webp            # product carousel — Diet Pepsi
└── gal-*.webp               # gallery photography (7 images)
```
