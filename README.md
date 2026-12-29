<div align="center">

<img src="PREVIEW.png" alt="JahanNama — the interactive globe in a single HTML file" width="100%">

English | [فارسی](README.FA.md)

**The world in a single HTML file — 242 countries, 4,572 provinces & states, Iran's 31 provinces, and a night side that follows the real sun.**

JahanNama packs an entire interactive atlas into one ~1.4 MB HTML document: every country's borders, plus its population and economy where recorded, the first-level divisions of all 242 countries and territories, every Iranian province with its census history, a live day/night terminator computed from the sun's actual position, and a fully bilingual English ⇄ فارسی interface that flips direction, numerals and search on demand. Open it once — from disk, from a USB stick, from a phone — and it runs forever with no server, no build step, and not a single network request.

**V6 · 242 countries · 4,572 divisions · ≈1.4 MB**

[![offline 100%](https://img.shields.io/badge/offline-100%25-0b7d72)](#privacy)
[![one HTML file](https://img.shields.io/badge/file-one%20HTML-2dd4bf)](#run-it)
[![242 countries](https://img.shields.io/badge/countries-242-8a6320)](#features)
[![no telemetry](https://img.shields.io/badge/telemetry-none-0b7d72)](#privacy)
[![zero dependencies](https://img.shields.io/badge/dependencies-0-2ea44f)](#how-it-works)
[![Persian and English](https://img.shields.io/badge/i18n-fa%20%C2%B7%20en-d4a72c)](#features)
[![Apache 2.0 license](https://img.shields.io/badge/license-Apache--2.0-blue)](#license)

**▶ [Open the globe online](https://polaris-void.github.io/JahanNama/)** · **⬇ [Download JahanNama.html (V6)](https://github.com/Polaris-Void/JahanNama/releases/download/V6/JahanNama.html)** · [Features](#features) · [Run it](#run-it)

</div>

---

"JahanNama" = جهان (world) + نما (view). The classical Persian name for a world atlas — a book that *shows the world*. This one is a web page that does the same job: it shows you the world, anywhere, with nothing underneath it but itself.


## Dark & light

Both themes, side by side — your choice, remembered.

<p align="center"><img src="PREVIEW-THEMES.png" alt="JahanNama — day and night" width="100%"></p>

## Why a globe in a single file?

An interactive globe usually drags a small ecosystem behind it: a tile server, a mapping library, an internet connection — and the day any of those dies, your map dies with it. JahanNama takes the opposite bet: one file, checked into git, that renders the planet itself.

<table width="100%">
<thead><tr><th align="left">Approach</th><th align="left">Works offline</th><th align="left">Needs a server</th><th align="left">Self-contained</th><th align="left">Two languages</th></tr></thead>
<tbody>
<tr><td align="left">Google Earth / web maps</td><td align="left">✗</td><td align="left">✓</td><td align="left">✗</td><td align="left">varies</td></tr>
<tr><td align="left">Leaflet / MapLibre app</td><td align="left">✗</td><td align="left">✓ (tiles)</td><td align="left">✗</td><td align="left">your code</td></tr>
<tr><td align="left">A static map image</td><td align="left">✓</td><td align="left">✗</td><td align="left">✓</td><td align="left">✗ (and dead)</td></tr>
<tr><td align="left"><strong>JahanNama</strong></td><td align="left"><strong>✓ forever</strong></td><td align="left"><strong>✗</strong></td><td align="left"><strong>✓ one file</strong></td><td align="left"><strong>✓ built-in</strong></td></tr>
</tbody></table>

The result survives link rot, airplane Wi-Fi, air-gapped machines and the year 2040 equally well: `index.html` *is* the atlas.

## What makes it different

- **The night side is real physics.** The terminator is drawn from the sun's actual position — declination derived from the day of the year, hour angle from your clock — so the shadow you see is the shadow that exists right now. A round dial beside the zoom controls drags time ±12 hours to watch sunrise sweep across continents; the little auto button above it hands the shadow back to the real clock — drag to travel, click auto to return. The layer itself is off by default, one switch away in settings.
- **Persian and English are first-class, not translations.** The app opens in English by default — one keystroke flips the entire interface: direction (RTL ⇄ LTR), numerals, labels on the globe, dates, and the search index. Your choice is remembered for the next visit. The search itself is bilingual: type `ألمانيا`, `آلمان`, `Germany` or `GER` and you land on the same country. Persian text is normalized (Arabic ي/ك, ZWNJ, spacing) before matching, so a query typed with any keyboard works.
- **Every country has its divisions; Iran is a citizen, not an afterthought.** All 242 countries and territories carry their first-level divisions — 4,572 provinces, states and districts in total — drawn on the globe when you zoom in. Iran's 31 provinces go further: capitals, area, county counts, two census figures, highlights and a bilingual description; each opens its own card, and clicking a province inside Iran drills into its province map with real boundaries.
- **The renderer is hand-rolled, not a library.** An orthographic projection on a plain 2D canvas: 242 countries in 446 boundary pieces (11,893 world vertices) with adaptive level-of-detail, drag with inertia, wheel/pinch zoom, double-click to fly in, and a device-pixel-ratio-aware backing store. No WebGL, no mapping framework.
- **Cards that know the place.** A country card carries a generic flag icon with its ISO code badge (not a national flag), its capital (marked on the globe), region, population, area, GDP, currency, dialling code, web domain, native name — and, where recorded, the capital's live local time and time zone. A few fields are absent from the sources — 4 capitals, 5 populations and 26 GDP figures — and those cards say so (“not recorded” / “no permanent population”) instead of inventing a value. Province and division cards carry their own population and capital, where recorded.
- **Search that forgives.** Cross-language queries, ISO codes, capitals, historical names and aliases all rank their country first. Empty, blank and lone-ZWNJ queries are handled as empty, and unknown text says so instead of guessing.

## Features

- 242 countries & territories with borders and area, plus capitals, population and GDP (World Bank, mostly 2025 — each card shows its data year) where recorded — missing fields show as “not recorded”; click any country for its card
- 4,572 first-level divisions (states/provinces/districts) across all 242 countries, outlined when zoomed in
- Iran's 31 provinces: capitals, area, county counts, 2016-census & 2026-estimate populations, highlights, bilingual descriptions
- Live day/night terminator from the real sun position (off by default, one switch in settings) + ±12h time-travel dial with an auto button that follows the real clock
- Population-density choropleth layer with its own legend; settings switches for labels, graticule, equator and auto-rotation
- Generic flag icon with ISO code badge on country cards, capital markers on the globe; live local time and time zone where recorded
- Bilingual instant search: cross-language, normalized Persian, aliases, ISO codes, capitals
- Full English ⇄ فارسی switch (English by default, choice remembered): direction, numerals, globe labels, dates
- Drag/inertia, wheel & pinch zoom, double-click fly-in, fullscreen
- Keyboard: `/` search · `h` world view · `r` spin · `l` language · `s` settings · `d` random country · `f` fullscreen · `+`/`-` zoom · arrows rotate · `Esc` step back
- Session state in the URL (`#lang=fa&c=IRN&p=4`) — shareable deep links
- Vazirmatn typeface embedded as WOFF2 — no font downloads
- Splash screen, settings and about dialogs, country & province info cards

## Run it

Three ways, in order of simplicity:

1. **Just open it.** Download [`JahanNama.html` from the V6 release](https://github.com/Polaris-Void/JahanNama/releases/download/V6/JahanNama.html) (or `index.html` from this repo) and double-click — that's the whole atlas.
2. **Open it online.** [polaris-void.github.io/JahanNama](https://polaris-void.github.io/JahanNama/) — the same single file, served by GitHub Pages.
3. **Serve it locally.**
   ```bash
   git clone https://github.com/Polaris-Void/JahanNama.git
   cd JahanNama
   python3 -m http.server 8000
   # → http://localhost:8000
   ```

There is no install, no build, no dependencies — the file is the application. It also runs from `file://` directly, on a phone, or off a USB stick.

## Usage

<table width="100%">
<thead><tr><th align="left">Input</th><th align="left">Action</th></tr></thead>
<tbody>
<tr><td align="left">Drag</td><td align="left">Spin the globe (with inertia)</td></tr>
<tr><td align="left">Wheel / pinch</td><td align="left">Zoom in and out</td></tr>
<tr><td align="left">Double-click</td><td align="left">Fly toward that point</td></tr>
<tr><td align="left">Click a country</td><td align="left">Open its card; inside Iran, click again for the province card</td></tr>
<tr><td align="left">Type in the search box</td><td align="left">Cross-language suggestions — Enter flies there</td></tr>
<tr><td align="left">The round dial</td><td align="left">Drag to move the day/night shadow ±12 hours from now</td></tr>
<tr><td align="left">Auto (above the dial)</td><td align="left">Hand the shadow back to the real clock</td></tr>
<tr><td align="left">Fullscreen (top of the menu)</td><td align="left">The whole screen for the globe</td></tr>
</tbody></table>

## How it works

The globe is an orthographic projection drawn on a single `<canvas>`: each country's pieces are projected, clipped to the visible hemisphere, and stroked/filled in z-order with adaptive simplification at world view. The night shadow is a great-circle-arc polygon computed from the sun vector — the subsolar point darkens nothing, the antipode darkens fully, and a thin amber twilight ring rides the terminator. Everything renders through one `requestAnimationFrame` loop with dirty-flag skipping, so an idle tab costs nothing. Preferences and language persist in `localStorage`; view state lives in the URL hash so a link restores exactly what you saw.

## Project structure

```
JahanNama/
├── index.html    ← the whole atlas (~1.4 MB — data, fonts and code embedded, runs offline)
├── README.md     ← this file (English)
├── README.FA.md  ← its Persian twin
├── PREVIEW.png   ← hero image — the globe in English
├── PREVIEW.FA.png ← hero image — the globe in Persian
├── PREVIEW-THEMES.png    ← dark / light themes — English
├── PREVIEW-THEMES.FA.png ← dark / light themes — Persian
├── LICENSE       ← Apache License 2.0
└── SECURITY.md   ← security policy & legal disclaimer
```

## Data & sources

Data last updated December 2026 / Azar 1405, as stated in the app's About dialog.

- **Country & division borders:** Natural Earth (1:10m and 1:50m)
- **Country population & economy:** World Bank (mostly 2025; a few countries carry an older or newer year, shown on each card)
- **Division populations:** Wikidata
- **Areas, official and alternative names:** the [mledoze/countries](https://github.com/mledoze/countries) data set
- **Iran provinces:** Statistical Centre of Iran (2016 census / 2026 estimate)

## Privacy

There is nothing to say because nothing leaves the file: a Content-Security-Policy of `default-src 'none'` (with `connect-src 'none'`, `frame-src 'none'`, `object-src 'none'`, `base-uri 'none'` and `form-action 'none'`) is baked into the document's `<head>`, so the browser itself refuses on JahanNama's behalf. No analytics, no telemetry, no fonts fetched, no phone-home of any kind. The only things stored are your language (`jn.lang.v2`) and display settings (`jn.cfg3`) in `localStorage`, on your device.

*(The badges at the top of this README are images served by shields.io when you read it on GitHub; the globe itself loads nothing.)*

## Requirements

- Any modern browser with JavaScript — desktop or mobile. No internet, no keyboard required; everything works by touch.
- Nothing else. If the file opens, the atlas works.

## FAQ

**Does it really work with no internet?**
Yes — the CSP blocks every outbound request by design, and it still works. The map, the fonts, the data and the code are all in the one file.

**Why 242 countries? I learned there were ~195.**
195 is the count of UN member states; the other ~47 are territories and dependencies people actually search for — Greenland, Puerto Rico, Aruba, Hong Kong — each with its own card and divisions.

**Where do the population numbers come from?**
Country-level population and GDP are World Bank figures where recorded — mostly 2025, with a few countries on an older or newer year that each card states (a few territories have none, and their cards say “not recorded”); Iranian provinces carry the 2016 census alongside the 2026 estimate.

**Can I use it in my own project?**
Yes — Apache-2.0. The file is self-contained by design; embed it, fork it, strip it for parts.

**Why is the whole file 1.4 MB?**
Mostly the embedded Vazirmatn typeface, the world and province boundary geometry, and the 4,572 division outlines. It stays one file so it never has anything to fetch.

## Acknowledgements

- **[Vazirmatn](https://github.com/rastikerdar/vazirmatn)** by Saber Rastikerdar — the single voice of JahanNama, Persian and Latin alike.
- **Natural Earth**, whose public-domain coastlines draw the planet here.

## License

JahanNama is released under the [Apache License 2.0](LICENSE). The [security policy](SECURITY.md) supplements its warranty and liability terms. The data sets listed above carry their own terms (Natural Earth: public domain; World Bank: CC BY-4.0; mledoze/countries: ODbL).
