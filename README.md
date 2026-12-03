# Atelier Papier

An editorial paper motion-graphics catalog with 100 presets, built with Gemini Canvas and refined with cinematic choreography.

## Features
- Layered paper hero with overlapping fold, title, foil and wax beats.
- Search, 10 category filters, replay, tempo, inspector pause and slow motion.
- Ivory, Obsidian/Gold, Blueprint, Kraft/Crimson and Noir/Signal Red stock choices.
- Inspector exports the actual specimen geometry and animation CSS; the GSAP tab controls those same CSS animations. Portable snippets use system fonts.
- Keyboard controls, focus-trapped inspector, restored focus and prefers-reduced-motion support.
- Offscreen/background pause and transform/opacity-focused choreography.

## Run offline
Open `index.html` directly. All styles, GSAP 3.12.5 and Latin-subset font files are embedded. Tailwind 3.4.17 utilities are precompiled; no runtime compiler, CDN, API, external font or image request is needed. A Content Security Policy blocks external runtime loads and connections.

## GitHub Pages
Deploy from `main`, `/ (root)`. `.nojekyll` enables direct static serving.

## Bundled notices
GSAP and Tailwind notices are retained in the source. Cormorant Garamond, JetBrains Mono and Plus Jakarta Sans are embedded as Latin-subset WOFF2 files. Their copyright and SIL Open Font License texts are retained in the `bundled-font-licenses` text block inside `index.html`.
