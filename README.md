<div align="center">

# Progress Bar

**A razor-sharp, zero-dependency animated progress bar built with a single HTML `<div>`, CSS custom properties, and 6 lines of JavaScript.**

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Netlify-006699?style=for-the-badge)](https://fm-progress-bar.netlify.app/)
[![Dependencies](https://img.shields.io/badge/Frontend%20Deps-Zero-111111?style=for-the-badge)](#why-this-progress-bar)
[![CSS Variables](https://img.shields.io/badge/Driven%20By-CSS%20Variables-006699?style=for-the-badge)](#how-it-works)
[![Node.js](https://img.shields.io/badge/Server-Express%20Ready-111111?style=for-the-badge)](#quick-start)

<br />

![Progress Bar Hero Preview](./src/assets/images/progress_bar_hero_1798436440657.jpg)

*Clean `#111` capsule track, `#069` deep-ocean fill, Raleway typography, and smooth real-time progression — powered by one element.*

</div>

---

## Why This Progress Bar?

Most UI progress bars ship inside heavy component libraries or rely on nested `<div>` wrappers just to align a label inside an inner fill bar. **Progress Bar** strips all of that away:

- **Single-Element Markup** — Drop in a single `<div class="progress-bar">` with zero wrapper bloat.
- **CSS Custom Property Driven** — Update `--width` from `0` to `100` anywhere in CSS or JavaScript; `calc(var(--width, 0) * 1%)` handles the scaling natively.
- **Bulletproof Bounds & Overflow Protection** — `min-width: 2rem` keeps the pill clean at `0%`, while `max-width: calc(100% - 1em)` guarantees the inner fill never breaks out of its outer capsule at `100%`.
- **Declarative Labels via `data-label`** — Change `"Loading..."` to `"Uploading..."`, `"Syncing..."`, or `"Complete!"` right in HTML using `content: attr(data-label)`.
- **Microscopic Footprint** — Pure HTML, CSS, and 6 lines of vanilla JavaScript with zero frontend build tools required.

---

## Screenshots & Visual Walkthrough

### Progression States (`0%` to `100%`)

From initial render to full completion, CSS bounds keep the inner pill crisp and perfectly inset inside the `#111` capsule track.

![Progress Bar Progression States](./docs/screenshots/progress-states.svg)

### How It Works Under the Hood

One HTML element, a `::before` pseudo-element reading `attr(data-label)` and `var(--width)`, and a lightweight `setInterval` loop in `script.js`:

![Progress Bar Architecture Diagram](./docs/screenshots/architecture-flow.svg)

---

## Quick Start

### 1. Run with the built-in Express server

```bash
npm install
npm run dev
```

Open **[http://localhost:3000](http://localhost:3000)** in your browser to watch the live progress bar animate smoothly.

### 2. Or drop it straight into any static project

No build step required — open `index.html` directly or copy the 3 core files (`styles.css`, `background_styles.css`, `script.js`) into your project.

---

## Drop-In Usage & Customization

### HTML

```html
<div class="progress-bar" style="--width: 0" data-label="Loading..."></div>
```

### Drive Progress Programmatically

Update `--width` and `data-label` dynamically from any async task, upload, or fetch stream:

```javascript
const progressBar = document.querySelector('.progress-bar');

function setProgress(percent, label = 'Loading...') {
  progressBar.style.setProperty('--width', percent);
  progressBar.dataset.label = label;
}

// Example:
setProgress(65, 'Syncing files...');
setProgress(100, 'Done!');
```

### Theme Tokens at a Glance

| Element | Token / Property | Default Value |
| :--- | :--- | :--- |
| Canvas Background | `html { background-color }` | `#DFDFDF` |
| Track Capsule | `.progress-bar { background-color }` | `#111` (`500px × 3em`) |
| Progress Fill | `.progress-bar::before { background-color }` | `#069` |
| Typography | `* { font-family }` | `Raleway` |
| Tick Rate | `setInterval` in `script.js` | `+0.1` every `5ms` |

---

## Project Structure

```text
progress_bar/
├── index.html                 # Single-element progress bar markup
├── styles.css                 # Capsule track, ::before fill & clamp rules
├── background_styles.css      # Raleway font & centered #DFDFDF stage
├── script.js                  # 6-line smooth --width animation loop
├── server.js                  # Express static server (0.0.0.0:3000)
├── package.json               # Scripts & Express dependency
└── docs/
    └── screenshots/           # Visual state & architecture diagrams
```

---

<div align="center">

**Built for speed, clarity, and effortless reuse.**  
[View Live Demo](https://fm-progress-bar.netlify.app/)

</div>
