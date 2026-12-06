<br>
<br>
<br>
<br>
<p align="center">
  <img src="./assets/icon.png" alt="YiTetris Logo" width="96" height="96" onerror="this.style.display='none'"/>
</p>
<h1 align="center">YiTetris</h1>
<h3 align="center">Just another Tetris, simple yet faithful.</h3>

<p align="center">A clean, lightweight, and privacy-first Tetris, crafted with Material You and modern web engineering.</p>
<p align="center">Made with ❤️ by <a href="https://github.com/lingyicute">lingyicute</a>.</p>
<br>
<p align="center">
  [🇺🇸 English] •
  <a href="README.zh-CN.md">🇨🇳 简体中文</a> •
  <a href="https://github.com/lingyicute/YiTetris">🌐 Source Code</a> •
  <a href="https://github.com/lingyicute/YiTetris/issues">🐛 Report Bug</a>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-AGPL--3.0-orange.svg" alt="License: AGPL-3.0"></a>
  <a href="index.html"><img src="https://img.shields.io/badge/Single%20File-139%20KB-blue" alt="Single File 139 KB"></a>
  <a href="https://github.com/lingyicute/YiTetris"><img src="https://img.shields.io/badge/Dependencies-Zero-brightgreen" alt="Zero Dependencies"></a>
  <a href="https://github.com/lingyicute/YiTetris"><img src="https://img.shields.io/badge/Ads%20%26%20Trackers-Zero-brightgreen" alt="No Ads No Tracking"></a>
  <a href="https://github.com/lingyicute/YiTetris"><img src="https://img.shields.io/github/stars/lingyicute/YiTetris?style=flat&color=yellow" alt="GitHub Stars"></a>
</p>
<br>

## 📖 Overview

Most browser Tetris clones get the pieces right and everything else wrong: rotation snaps through walls, the randomiser hands you four S-pieces in a row, and there is no hold, no ghost, no lock delay — so the game fights you instead of testing you.

**YiTetris** gets the details right. It has **SRS rotation with full wall-kick tables**, a **7-bag randomiser**, a **3-piece next queue**, **hold**, a **ghost piece**, **lock delay with reset limits** and **DAS-style auto-shift**. Scoring rewards line clears, back-to-back Tetrises and combos. It all fits in **one self-contained HTML file**, with canvas rendering, Material You theming and a touch pad included.

<br>

## ✨ Features

- **🧱 A Real Tetris Engine**
  - **SRS rotation** with complete wall-kick tables for `I` and `J L S T Z` — spins near walls and floors behave the way experienced players expect.
  - **7-bag randomiser** for fair, drought-free piece sequences, shown in a **3-piece next queue**.
  - **Hold slot** with the standard once-per-piece rule, plus a **ghost piece** marking the landing position.
  - **Lock delay with a reset limit**, so last-moment slides and spins are rewarded but not exploitable.
  - **DAS / auto-shift** with charged repeat, and separate soft-drop handling for precise stacking.
  - **Danger band** shading near the top of the board, and pause / resume (`P`) without losing state.

- **🏆 Scoring You Can Optimise**
  - Singles, doubles, triples and Tetrises pay **100 / 300 / 500 / 800 × level**.
  - **Back-to-back Tetris** multipliers, **combo bonuses** (+50 × combo × level), and points for **soft (+1/cell)** and **hard (+2/cell)** drops.
  - Levels rise every **10 cleared lines**, and the pieces fall faster with every level.

- **🎚️ Four Difficulty Tiers**
  - **简单 Easy** starts at level 1, **中等 Medium** at 4, **困难 Hard** at 7, **专家 Expert** at 10 — the same engine at four very different speeds.
  - **Best score and best line count** are kept per difficulty, with a "new record" callout when you beat your best.

- **🕹️ Playable on Every Device**
  - **Desktop**: arrow keys plus `Z` (rotate CCW), `Space` (hard drop), `C` (hold), `P` (pause), `R` (restart).
  - **Mobile**: a built-in directional pad — left, soft drop, right, rotate, hard drop, hold — plus **swipe gestures** on the board.

- **🎨 Material You & Polished Design**
  - **Dynamic theming**: eight accents, and the **piece colours follow the accent hue**, so the whole board retints when you switch palettes.
  - Day / Night mode that follows your system setting, `prefers-reduced-motion` support, and toast notifications for level-ups, records and state changes.
  - A compact **14×14 square board** that fits any screen, from phones to desktop monitors.

- **🔒 100% Privacy, Offline & Ad-Free**
  - **Zero network requests** — no analytics, no CDN, no backend.
  - Best scores and preferences live in your browser's `localStorage`; one menu item wipes the records.
  - Licensed under **AGPL-3.0**.

- **♿ Built to Be Usable**
  - Labelled controls, an `aria-live` toast region, and an in-game help panel listing every key.

<br>

## 🛠️ Why YiTetris? (Under the Hood)

### 1. Faithful Mechanics, Not an Approximation
Rotation uses SRS kick tables rather than a naive "try four offsets" loop, the piece sequence is a true 7-bag, and locking is governed by a lock delay with a bounded number of resets. These are the details that separate a Tetris you play for five minutes from one you play for an hour, and they are all implemented in plain JavaScript with no engine, no framework and no WASM.

### 2. Canvas Rendering with Themed Primitives
The board is drawn on a `<canvas>` with rounded-rectangle cells, and every colour — board background, empty cell, ghost outline, danger band — is pulled from the current Material palette. Switching accents rebuilds the piece colours too, so the stack always matches the interface around it.

### 3. Self-Contained by Design
The page uses a single inline SVG sprite for every icon and an inline data-URI SVG for the favicon, so there is nothing to request. The "Nebulove" typeface is subset to just the glyphs the page needs and embedded directly into the HTML.

<br>

## 🚀 Play It Now

There is nothing to install — the game *is* one HTML file.

### Option 1 — Just open it
Download `index.html` (or clone the repository) and double-click the file. It works straight from disk, offline.

### Option 2 — Serve it locally
```bash
git clone https://github.com/lingyicute/YiTetris.git
cd YiTetris
python3 -m http.server 8000     # then open http://localhost:8000
```

### Option 3 — Publish it anywhere
Drop `index.html` on GitHub Pages, Cloudflare Pages, Netlify or any static host — a single file is the entire deployment.

<br>

## 🔨 Building from Source

There is no build step: `index.html` is the source *and* the artifact.

1. **Clone the repository**:
   ```bash
   git clone https://github.com/lingyicute/YiTetris.git
   cd YiTetris
   ```

2. **Edit and reload** — the script is split by banner comments (icons and layout, colour system, shapes and SRS kicks, game state and loop, input, rendering, dialogs). The `SIZE` constant changes the board dimensions, and `DIFFS` defines the four starting-level tiers.

3. **Refresh the embedded font (optional)** — after changing UI copy, re-subset the inlined typeface so new glyphs are included:
   ```bash
   pip install fonttools brotli
   python3 scripts/subset_font.py
   ```

<br>

## 🧪 Regression Tests

The game itself has **no runtime dependencies and no build step**. Node.js and Playwright are development-only tools, used to test real browser input, canvas and DOM behavior:

```bash
npm ci
npx playwright install --with-deps chromium
npm test                  # browser tests
npm run test:font         # font-subsetting tests (Python standard library only)
```

The browser suite covers game rules, keyboard and pointer input, pause and line-clear transitions, corrupted storage data, offline `file://` startup, responsive layouts and seeded action sequences.

Chromium is the default. CI runs the same suite on Chromium, Firefox and WebKit; you can do the same locally:

```bash
npx playwright install --with-deps chromium firefox webkit
npm test
YT_BROWSER=firefox npm test
YT_BROWSER=webkit npm test
```

<br>

## 🤗 Contributing

Contributions are always welcome!
- **Bug Reports & Feature Requests**: submit an issue on the [GitHub Issue Tracker](https://github.com/lingyicute/YiTetris/issues).
- **Pull Requests**: keep the single-file, zero-dependency philosophy intact and match the existing code style.
- **Translations**: the interface is currently Simplified Chinese — an i18n layer plus translated string tables would be very welcome.

<br>

## 📄 License

```text
Copyright (C) 2026 lingyicute <li@92li.uk>

This program is free software: you can redistribute it and/or modify
it under the terms of the GNU Affero General Public License as published by
the Free Software Foundation, either version 3 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the
GNU Affero General Public License for more details.

You should have received a copy of the GNU Affero General Public License
along with this program. If not, see <https://www.gnu.org/licenses/>.
```
