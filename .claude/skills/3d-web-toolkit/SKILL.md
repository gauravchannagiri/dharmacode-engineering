---
name: 3d-web-toolkit
description: When and how to use Three.js, React Three Fiber with drei, Spline, GSAP with ScrollTrigger, Lenis, Motion, postprocessing, OGL, and copy-in components from 21st.dev, Aceternity UI and Magic UI in this repository. Use when adding 3D, scroll-driven animation, smooth scrolling, shader backgrounds or a hero effect, when choosing an animation library, or when checking that such an effect is fast and accessible.
---

# 3D web toolkit

Award-level 3D sites win on one strong idea, done well and fast. This skill says which library
fits which job, how to wire each one in this repository, and the checks every effect must pass.
Pair it with `frontend-design` (the look) and `webapp-testing` (Playwright checks), which sit
beside it in `.claude/skills/`.

## In this repository

This repository has no website: it is TypeScript modules with tests. None of the libraries are
installed here, and they should not be added. The skill is kept here so the same guidance is
available in every repository; apply it in the site repositories (dharmacode, kookakrew-site,
krewbots-site-v2, roseville-rose-site, articles).

## Pick the smallest tool that does the job

| You want | Use | Why not something bigger |
| --- | --- | --- |
| Fade, slide, stagger, hover, layout or exit animation | **Motion** (`motion`, `motion/react` in React) | Smallest; no timeline needed |
| A timeline, pinned section or scrubbed scroll story | **GSAP + ScrollTrigger** | Best scroll control; Motion's `scroll()` is fine for one simple progress value |
| Smooth, weighted scrolling | **Lenis** (one instance for the whole page) | Never combine with GSAP ScrollSmoother or CSS `scroll-behavior: smooth` |
| A full-screen shader background (gradient, noise, blob) with no 3D models | **OGL** | About a tenth of Three.js; one Triangle + one fragment shader |
| Real 3D: models, lights, camera moves | **Three.js** (plain pages) or **React Three Fiber + drei** (React) | |
| Bloom, film grain, depth of field, chromatic aberration on a Three.js scene | **postprocessing** (`@react-three/postprocessing` in React) | Each pass costs a full-screen draw: use one or two |
| A 3D scene a designer builds visually | **Spline** | Heavy runtime (about 1 MB+) and loads the scene from Spline's servers; export a video or image if it doesn't need to be interactive |
| A ready-made hero, background, marquee, bento grid or text effect | Copy in from **21st.dev, Aceternity UI or Magic UI**, then restyle to this site's tokens | Never ship one unedited: it will look like everyone else's |

## Rules every effect follows

1. **One idea per page.** One hero moment, then quiet sections. Stacked effects read as a template.
2. **Reduced motion is a real design, not an afterthought.** Under `prefers-reduced-motion: reduce`
   show a still frame or poster image, skip Lenis, and jump scroll stories to their end state.
3. **Never in the first load.** Import 3D, shaders, Spline and GSAP lazily (dynamic `import()`, or
   `React.lazy`), start them when the section nears the viewport (IntersectionObserver), and show
   the still image until the first frame renders.
4. **Fallback without WebGL.** If `canvas.getContext('webgl2') || canvas.getContext('webgl')` fails,
   keep the still image. The page must read fine with no canvas at all.
5. **Cap the cost.** `renderer.setPixelRatio(Math.min(devicePixelRatio, 2))` (1.5 on phones); stop the
   render loop when the canvas is off screen or the tab is hidden; R3F: `frameloop="demand"` when
   nothing moves on its own.
6. **Clean up.** Dispose geometries, materials, textures and render targets; `ScrollTrigger.kill()`
   and `lenis.destroy()` on unmount or route change.
7. **Text stays text.** Headlines and copy live in HTML over the canvas, never drawn inside WebGL,
   so search engines, screen readers and translation still work.
8. **Budget.** Mobile Lighthouse performance 90+, no layout shift from the canvas (reserve its box
   with CSS `aspect-ratio` or a fixed height), models as compressed `.glb` under about 2 MB.

## Recipes

### Motion
```js
// React
import { motion } from "motion/react";
<motion.h1 initial={{ opacity: 0, y: 24 }} whileInView={{ opacity: 1, y: 0 }} viewport={{ once: true }} />
// Plain page (vendor/motion/motion.js loaded with defer)
const { animate, inView, scroll } = window.Motion;
inView(".reveal", (el) => { animate(el, { opacity: [0, 1], y: [24, 0] }, { duration: 0.6 }); });
```

### GSAP + ScrollTrigger
```js
const { gsap } = await import("gsap");              // plain page: window.gsap
const { ScrollTrigger } = await import("gsap/ScrollTrigger");
gsap.registerPlugin(ScrollTrigger);
const mm = gsap.matchMedia();
mm.add("(prefers-reduced-motion: no-preference)", () => {
  gsap.timeline({ scrollTrigger: { trigger: ".story", start: "top top", end: "+=150%", scrub: true, pin: true } })
    .from(".story h2", { y: 80, opacity: 0 })
    .to(".story .scene", { scale: 1.2 });
});           // mm.revert() on unmount undoes everything it made
```
In React use `useGSAP` from `@gsap/react` where it is installed: it scopes and cleans up for you.

### Lenis (with GSAP)
```js
if (!matchMedia("(prefers-reduced-motion: reduce)").matches) {
  const lenis = new Lenis({ autoRaf: false });        // import Lenis from "lenis"; plain page: window.Lenis
  lenis.on("scroll", ScrollTrigger.update);
  gsap.ticker.add((t) => lenis.raf(t * 1000));
  gsap.ticker.lagSmoothing(0);
}
```
Also load `lenis/dist/lenis.css` (plain pages: `vendor/lenis/lenis.css`). Without GSAP use `new Lenis({ autoRaf: true })`.

### OGL shader background
```js
import { Renderer, Program, Mesh, Triangle } from "ogl";
const renderer = new Renderer({ dpr: Math.min(devicePixelRatio, 2), alpha: true });
el.appendChild(renderer.gl.canvas);
const program = new Program(renderer.gl, {
  vertex: `attribute vec2 position; void main(){ gl_Position = vec4(position, 0., 1.); }`,
  fragment: `precision highp float; uniform float uTime; uniform vec2 uRes;
    void main(){ vec2 p = gl_FragCoord.xy / uRes; gl_FragColor = vec4(0.5 + 0.5*cos(uTime + p.xyx + vec3(0,2,4)), 1.); }`,
  uniforms: { uTime: { value: 0 }, uRes: { value: [el.clientWidth, el.clientHeight] } },
});
const mesh = new Mesh(renderer.gl, { geometry: new Triangle(renderer.gl), program });
```
Resize with `renderer.setSize(w, h)` and update `uRes`; drive `uTime` from `requestAnimationFrame`
only while visible.

### Three.js (plain page)
```js
import * as THREE from "three";
import { GLTFLoader } from "three/addons/loaders/GLTFLoader.js";
const renderer = new THREE.WebGLRenderer({ antialias: true, alpha: true, powerPreference: "high-performance" });
renderer.setPixelRatio(Math.min(devicePixelRatio, 2));
```

### React Three Fiber + drei
```jsx
import { Canvas } from "@react-three/fiber";
import { Environment, Float, useGLTF } from "@react-three/drei";
import { EffectComposer, Bloom } from "@react-three/postprocessing";
<Canvas dpr={[1, 2]} camera={{ position: [0, 0, 5], fov: 40 }} frameloop="demand">
  <Float><Model /></Float>
  <Environment preset="city" />
  <EffectComposer><Bloom intensity={0.6} luminanceThreshold={0.8} /></EffectComposer>
</Canvas>
```
Put the whole `<Canvas>` in its own file and load it with `React.lazy`. On a prerendered (SSR)
site, render it only after mount so the server HTML holds the still image, not a canvas.
Note: `@react-three/fiber` 9 and `drei` 10 need React 19; on React 18 stay on fiber 8, drei 9,
`@react-three/postprocessing` 2.

### Spline
```jsx
import Spline from "@splinetool/react-spline";   // React; lazy-load it
<Spline scene="https://prod.spline.design/<id>/scene.splinecode" onLoad={(app) => {}} />
```
Plain pages: the `<spline-viewer>` web component from `@splinetool/viewer`. Both fetch the scene,
and the viewer its wasm, from Spline's servers, so the site's Content Security Policy must allow
those hosts. The Spline runtime is not open source; don't copy it into the repository.

## Copy-in components (21st.dev, Aceternity UI, Magic UI)

They are source code you paste into the project, not packages. They assume React, Tailwind CSS
and a `cn()` helper (shadcn/ui setup). Run these on your own computer, not in CI:

- **Magic UI:** `npx shadcn@latest add @magicui/<name>` (for example `@magicui/marquee`).
- **Aceternity UI:** `npx shadcn@latest add @aceternity/<name>` after adding
  `"registries": { "@aceternity": "https://ui.aceternity.com/registry/{name}.json" }` to
  `components.json`, or `npx shadcn@latest add https://ui.aceternity.com/registry/<name>.json`.
- **21st.dev:** copy the install command from the component's own page (it is a quoted registry
  URL for `npx shadcn@latest add`); some components need a 21st.dev account.

After adding: read every file it wrote, delete what you don't use, swap its colours and fonts for
this site's tokens, add the reduced-motion branch, and check the new npm packages it pulled in.
On a site without React or Tailwind, treat the component as a reference and rebuild it by hand
with the vendored libraries.

## Checking the build

Use the `webapp-testing` skill (Playwright) against the production build served locally, not the
dev server. For each page with an effect:

- no console errors or failed requests;
- screenshots at 390x844 (phone) and 1440x900 (desktop), with and without
  `reducedMotion: "reduce"` in the browser context;
- the canvas appears, and the still image shows when WebGL is off
  (launch Chromium with `--disable-webgl --disable-3d-apis`);
- scroll the page end to end: nothing jumps, pinned sections release, no horizontal scrollbar;
- mobile Lighthouse performance 90+ before it ships.
