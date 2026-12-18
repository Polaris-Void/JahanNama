# 🌍 JahanNama · جهان‌نما — Interactive Offline World Globe

> A single-file interactive Earth globe that works **100% offline** — 177 countries & territories, Iran's **31 provinces** with up-to-date data, a live day/night terminator, and a fully bilingual **English / فارسی** interface. The Vazirmatn typeface and all geometry & statistics are embedded inside the file itself.

**[فارسی — این README را به فارسی بخوانید](README.fa.md)**

## ✨ Features

- 🌐 **The whole world, offline** — all 177 countries & territories (Natural Earth 110m) rendered as a crisp stylized political globe with a custom Canvas engine.
- 🇮🇷 **Iran's 31 provinces** — selecting Iran draws every provincial border and opens a deep-dive panel per province: capital, population (**2016 census + 2026 official estimates**), area, counties, establishment year, density, national ranks, a short description and highlights.
- 🗣 **Instant language switch** — English ⇄ فارسی with full RTL/LTR mirroring, localized digits (`۱۲۳` / `123`), localized number formatting and a bilingual search index.
- 🌗 **Live day & night** — the solar terminator is computed from the real system clock (sun declination + equation of time) and drawn as an ellipse; a time-travel slider shifts it by ±12 hours.
- 🔍 **Bilingual search** — find any country or Iranian province by its Persian or English name, with Persian character normalization (`ي→ی`, `ك→ک`, diacritics stripped…).
- 🖱 **Rich interactions** — drag to rotate with inertia, scroll/pinch to zoom, double-click zoom, hover tooltips, clickable provinces, and keyboard shortcuts.
- ⚡ **Truly offline & zero-dependency** — no CDN, no fetched fonts, no fetched data: one self-contained HTML file of ≈ 500 KB.
- 🌌 **Polished dark UI** — glassmorphism panels, gold/cyan palette, twinkling star field, atmosphere glow, and province labels that appear on zoom.

## 🚀 Quick Start

1. Download **`index.html`** — that single file *is* the whole app.
2. Open it in any modern browser (double-click it).

No installation, no build step, no server, no internet connection — it just works.

## 🧭 Using the App

| Action | How |
|---|---|
| Rotate the globe | drag (release with motion for inertia) |
| Zoom | scroll wheel, pinch, `+`/`−` keys, or the ⵣ buttons |
| Select a country | click it on the globe, or search |
| Explore Iran's provinces | select Iran → click any province (on the globe or in the list) |
| Switch language | the **فارسی / EN** pill, or press `L` |
| Settings | the ⚙ button, or press `S` |
| Go back / home | `Esc` / `H` |
| Focus search | press `/` |

## 🇮🇷 Iran Data (the deep-dive)

Each of the 31 provinces carries: **capital** (fa/en), **population** (1395/2016 census and the latest 1405/2026 official estimates), **area**, **county count**, **establishment year** (Solar Hijri + Gregorian), **density**, **population & area ranks**, and a **short bilingual description with three highlights**. Iran's country card itself is upgraded with the latest 2026 national estimate (87,134,000).

## 🛠 How It Works

- A **custom Canvas 2D orthographic globe engine** — zero libraries: projection, horizon clipping, hit-testing (inverse projection + point-in-polygon), inertia, tweened fly-to animations.
- **Day/night shading** from the subsolar point: sun declination + equation of time → terminator ellipse, rendered as a limb-arc + ellipse-arc region.
- **Embedded data** — country polygons & stats (Natural Earth 110m), Iran province borders (OpenStreetMap via geoBoundaries, simplified with Douglas–Peucker), Iran statistics (Statistical Center of Iran).
- **Vazirmatn variable font** (Arabic + Latin subsets) base64-embedded through `@font-face` — so every glyph in the app, Persian or English, renders with Vazirmatn, even offline.
- One `requestAnimationFrame` loop with a dirty-flag: the canvas only repaints when something changed.

## 📊 Data Vintages (labeled inside the app)

| Data | Source & vintage |
|---|---|
| Country borders | Natural Earth 110m |
| Country population | Natural Earth, 2019 (Iran overridden with SCI 2026 estimate) |
| Country GDP | Natural Earth, 2018 (millions USD) |
| Country area | computed from spherical geometry (≈) |
| Iran province borders | OpenStreetMap via geoBoundaries (ADM1), simplified |
| Iran province population | Statistical Center of Iran — 2016 census & 2026 estimates |
| Iran province area / counties / capitals / establishment | official provincial figures |

## ❓ FAQ

- **Does it really work with no internet?** Yes — geometry, statistics and fonts are embedded; nothing is ever fetched.
- **Why a stylized political globe instead of a satellite texture?** A texture needs online imagery and per-pixel sphere mapping; the stylized vector globe keeps the file small, borders crisp at any zoom, and everything offline — while the live terminator keeps it alive.
- **Which browsers are supported?** Any modern browser (Chrome/Edge/Firefox/Safari, desktop & mobile). Storage of your preferences uses `localStorage` when available, guarded and optional.

## 📁 Files

| File | Purpose |
|---|---|
| `index.html` | the entire app — single file, ~500 KB |
| `README.md` | this file (English) |
| `README.fa.md` | the Persian README |

---
*جهان‌نما (JahanNama) means “showing the world” — also the name of a classic Persian geography text.*
