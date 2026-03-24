# Cat Energy (Legacy HTML Academy Project)

This repository contains the original implementation of the **Cat Energy** project built during the HTML Academy course.

The project is preserved in its initial state as a reference point for further architectural improvements and modernization.

---

## Purpose

This version exists as a **baseline** for comparison with a redesigned and re-architected implementation.

It represents:
- a traditional static frontend setup
- a Gulp-based build pipeline
- a component-less, template-driven structure

The goal is to demonstrate the transition from a classic layout-based project to a modern frontend architecture.

---

## Tech Stack

- HTML5
- SCSS (compiled via Gulp)
- Vanilla JavaScript
- Gulp (build system)
- PostCSS + Autoprefixer
- BrowserSync (dev server)

---

## Key Characteristics

- Layout-driven architecture (no components)
- SCSS organized by blocks (BEM-style)
- Static HTML pages (no routing or state management)
- Asset pipeline via Gulp


---
## Project Structure


source/
├── sass/
│ ├── blocks/ # BEM-style SCSS blocks
│ ├── global.scss # global styles
│ ├── variables.scss # variables
│ ├── mixins.scss # mixins
│ └── style.scss # entry point
│
├── js/
│ ├── menu-toggle.js
│ ├── toggle.js
│
├── img/
│ ├── catalog/
│ ├── promo/
│ ├── models/
│ ├── advantages/
│ ├── footer/
│ ├── bonus/
│ ├── sprite-icons/
│ └── svg/
│
├── fonts/
├── index.html
├── catalog.html
└── form.html


---

## Getting Started

### Install dependencies

```bash
npm install
```
### Run development server
``` bash
npm start
```

### Build
``` bash
npm run build
```
Outputs optimized files into the build/ directory.

##  Notes
- This project uses a legacy setup based on Gulp and node-sass (updated to Dart Sass for compatibility).
- No component architecture or state management is implemented.
- Styling follows a flat structure without design tokens or system-level abstraction.

### Why it matters

This project is intentionally kept unchanged to:

- highlight limitations of traditional approaches
- serve as a comparison point for a modern Angular implementation
- demonstrate architectural evolution and decision-making
