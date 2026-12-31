# Auvane — Designer Hearing Aids

A full-screen, scroll-driven 3D product page for **Auvane**, a fictional designer hearing aid brand. Built as a single self-contained `index.html` file using **Three.js 0.170.0** and custom GLSL shaders—with **no images, no videos, and no external 3D model files**.

**Live Demo:** [krishnakausikbarik.github.io/auvane](https://krishnakausikbarik.github.io/auvane/)

---

## Features

- **100% Procedural 3D Geometry:** The pearl ceramic charging case, hinged lid, two hearing aids, morphed silicone wires, lathe-turned ear buds, glowing core, copper disc stack, and gold sound chip are all generated in code using Three.js and `BufferGeometryUtils`.
- **Single-Scroll Choreography:** One critically damped spring value drives the entire story across five rest points (`0`, `0.30`, `0.56`, `0.82`, `1.0`) using Fritsch-Carlson monotone cubic splines.
  1. **0.00:** Charging case rises and opens, revealing the pair resting inside.
  2. **0.30:** Both aids lift out, spin around each other, and face one another.
  3. **0.56:** Aid A tilts forward to highlight its three interactive touch controls while Aid B softens behind.
  4. **0.82:** Aid A opens along a seam to reveal its animated marble core, disc stack, and gold chip.
  5. **1.00:** The pair settles upright inside an almost-closed ring of light with a **Start Again** reset sequence.
- **Custom GLSL Shaders:** Full-screen atmospheric espresso background, animated sound ripples, twinkling dust particles, drifting bokeh, sweeping copper light lines, clockwise scroll-progress arc, and subtle film grain.
- **Interactive Controls:**
  - Clickable touch hotspots (**Volume**, **Room Mode**, **Phone Link**) with leader lines locked to the 3D model.
  - Real-time **Web Audio API** ambient synthesizer chord affected by the Volume and Room Mode controls.
  - Slide-down **Menu** pill, **Specs** panel, and **Ask Auvane** typewriter Q&A panel.
- **Responsive & Accessible:** Dedicated choreography and label layouts for both desktop and portrait screens, keyboard navigation, visible focus rings, and `prefers-reduced-motion` support.

---

## Tech Stack

- **3D Engine:** [Three.js 0.170.0](https://threejs.org/) (`three.module.js`, `mergeGeometries`, `mergeVertices` via CDN import map)
- **Typography:** [Manrope](https://fonts.google.com/specimen/Manrope) & [Azeret Mono](https://fonts.google.com/specimen/Azeret+Mono) (Google Fonts)
- **Audio:** Native Web Audio API
- **Styling:** Vanilla CSS with responsive design units (`u`)

---

## Local Setup

Because the page uses ES module imports, serve the folder with any local static server:

```bash
git clone https://github.com/KrishnaKausikBarik/auvane.git
cd auvane
npx serve .
```

Or open `index.html` using the **Live Server** extension in VS Code.

---

## License

This project is open source and available under the [MIT License](LICENSE).