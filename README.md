# ⚡ NEXUS — Cyberpunk Animated Landing Page

> A dark, futuristic animated landing page with particle effects, glitch animations, terminal typewriter, and neon aesthetics. Pure HTML/CSS/JS — zero dependencies.

![Cyberpunk](https://img.shields.io/badge/aesthetic-cyberpunk-00f5ff?style=for-the-badge)
![HTML](https://img.shields.io/badge/HTML5-pure-ff006e?style=for-the-badge)
![CSS](https://img.shields.io/badge/CSS3-animated-00f5ff?style=for-the-badge)
![JS](https://img.shields.io/badge/JavaScript-vanilla-ffe600?style=for-the-badge)

---

## ✨ Features

- **Particle network** — 120 animated particles with connecting lines on canvas
- **Glitch effect** — CSS clip-path glitch animation on the hero title
- **Custom cursor** — Neon cursor with magnetic ring that reacts to hover
- **Terminal typewriter** — Scroll-triggered terminal with line-by-line reveal
- **Animated stat counters** — Numbers count up with easing on scroll
- **Scroll reveal** — All sections animate in on scroll with IntersectionObserver
- **Moving grid background** — Infinite scrolling grid overlay
- **Scanline effect** — CRT scanline CSS overlay
- **Showcase cards** — Animated hex grids, data streams, orb pulses
- **Fully responsive** — Mobile-friendly layout
- **Zero dependencies** — Pure HTML, CSS, JavaScript

---

## 🚀 Live Demo

Just open `index.html` in any browser — no build step, no install needed.

Or deploy instantly:
- **GitHub Pages** → push and enable Pages on the repo
- **Netlify** → drag the folder into netlify.com/drop
- **Vercel** → `vercel deploy`

---

## 📁 Structure

```
nexus/
└── index.html    # Everything in one file
```

---

## 🎨 Colour Palette

| Name | Hex |
|------|-----|
| Cyan (primary) | `#00f5ff` |
| Pink (accent) | `#ff006e` |
| Yellow (highlight) | `#ffe600` |
| Background | `#020408` |

---

## 🛠 Customisation

All colours are CSS variables at the top of the `<style>` block:

```css
:root {
  --cyan: #00f5ff;
  --pink: #ff006e;
  --yellow: #ffe600;
  --bg: #020408;
}
```

Change the brand name by replacing `NX//SYS` and `NEXUS` throughout the file.

---

## 📄 License

MIT — use it for anything.
