<div align="center">

**English** · [Русский](README.ru.md)

<br>

<h1>ЧИСТЫЙ РЕЙС</h1>

### Landing page for a 24/7 truck wash and tire service in Mytishchi

Static site · HTML + CSS + vanilla JS · no build step

[![HTML5](https://img.shields.io/badge/HTML5-semantic-E34F26?style=flat-square&logo=html5&logoColor=white)](index.html)
[![CSS3](https://img.shields.io/badge/CSS3-custom_properties-1572B6?style=flat-square&logo=css3&logoColor=white)](styles.css)
[![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)
[![Pages](https://img.shields.io/badge/Live-GitHub_Pages-222222?style=flat-square&logo=github&logoColor=white)](https://shakke66.github.io/chisty-reis/)

[**Live demo**](https://shakke66.github.io/chisty-reis/) · [**Quick start**](#quick-start) · [**Issues**](https://github.com/shakke66/chisty-reis/issues)

</div>

<br>

## Why this site

- **Industrial design system, not a template** — caution-yellow on midnight steel (the Caterpillar visual language), flat surfaces with zero box-shadows, hierarchy built from full-bleed color acts: dark photo → yellow statement → white content.
- **Signage typography** — Oswald 300 uppercase for display (the vocabulary of road signs), Inter for body, tabular numerals in every price table.
- **Signature element** — hazard-striped yellow statement bands with giant ghosted type ("FROM A GAZELLE TO A ROAD TRAIN").
- **Price board, not accordions-in-accordions** — six equipment categories as native `<details>` elements with clean price tables: works without JavaScript, keyboard-accessible out of the box.
- **Conversion-first** — the phone number is the hero CTA, a floating call button on mobile, and a dedicated B2B section for fleet contracts.
- **Quality floor** — responsive down to 360 px, visible keyboard focus, `prefers-reduced-motion` respected, content never hidden when JS is off (reveal animation is gated behind an `html.js` class).
- **Zero dependencies** — one HTML file, one stylesheet, ~70 lines of JS. Nothing to install, nothing to break.

> [!NOTE]
> All user-facing text is in Russian — the site serves a local business in Mytishchi, Moscow region.

## Screenshots

<div align="center">
<img src="assets/shot-desktop.png" alt="Desktop hero: truck wash landing" width="720">
</div>

<div align="center">
<sub>Desktop hero — real render of the live page</sub>
</div>

<br>

<div align="center">
<img src="assets/shot-mobile.png" alt="Mobile hero" width="300">
</div>

<div align="center">
<sub>Mobile layout, 390 px viewport</sub>
</div>

## Quick start

Any static server works; no build step required.

```bash
git clone https://github.com/shakke66/chisty-reis.git
cd chisty-reis
python -m http.server 8080
# open http://127.0.0.1:8080
```

## Community and support

- [Issues](https://github.com/shakke66/chisty-reis/issues) — bug reports and suggestions

---

<div align="center">
<sub>MIT licensed. Built by <a href="https://github.com/shakke66">shakke66</a>.</sub>
</div>
