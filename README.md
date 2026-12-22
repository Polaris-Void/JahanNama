<div align="center">

<img src="preview.png" alt="JahanNama — the interactive globe in a single HTML file" width="100%">

**The world in a single HTML file — 242 countries, Iran's 31 provinces, and a night side that follows the real sun.**

JahanNama packs an entire interactive atlas into one ~1.4 MB HTML document: every country's borders, population and economy, every Iranian province with its census history, a live day/night terminator computed from the sun's actual position, and a fully bilingual English ⇄ فارسی interface that flips direction, numerals and search on demand. Open it once — from disk, from a USB stick, from a phone — and it runs forever with no server, no build step, and not a single network request.

[![offline](https://img.shields.io/badge/offline-100%25-0b7d72)](#privacy)
[![file](https://img.shields.io/badge/file-one%20HTML-2dd4bf)](#run-it)
[![countries](https://img.shields.io/badge/countries-242-8a6320)](#features)
[![dependencies](https://img.shields.io/badge/dependencies-0-2ea44f)](#how-it-works)
[![license](https://img.shields.io/badge/license-Apache--2.0-blue)](#license)

English | [فارسی](README.FA.md)

</div>

---

"JahanNama" = جهان (world) + نما (view). The classical Persian name for a world atlas — a book that *shows the world*. This one is a web page that does the same job: it shows you the world, anywhere, with nothing underneath it but itself.

## Why a globe in a single file?

An interactive globe usually drags a small ecosystem behind it: a tile server, a mapping library, an internet connection — and the day any of those dies, your map dies with it. JahanNama takes the opposite bet: one file, checked into git, that renders the planet itself.

| Approach | Works offline | Needs a server | Self-contained | Two languages |
| :-- | :-- | :-- | :-- | :-- |
| Google Earth / web maps | ✗ | ✓ | ✗ | varies |
| Leaflet / MapLibre app | ✗ | ✓ (tiles) | ✗ | your code |
| A static map image | ✓ | ✗ | ✓ | ✗ (and dead) |
| **JahanNama** | **✓ forever** | **✗** | **✓ one file** | **✓ built-in** |

The result survives link rot, airplane Wi-Fi, air-gapped machines and the year 2040 equally well: `index.html` *is* the atlas.

## What makes it different

- **The night side is real physics.** The terminator is drawn from the sun's actual position — declination derived from the day of the year, hour angle from your clock — so the shadow you see is the shadow that exists right now. A round dial beside the zoom controls drags time ±12 hours to watch sunrise sweep across continents; the little auto button above it hands the shadow back to the real clock — drag to travel, click auto to return. The layer itself is off by default, one switch away in settings.
- **Persian and English are first-class, not translations.** The app opens in English by default — one keystroke flips the entire interface: direction (RTL ⇄ LTR), numerals, labels on the globe, dates, and the search index. Your choice is remembered for the next visit. The search itself is bilingual: type `ألمانيا`, `آلمان`, `Germany` or `GER` and you land on the same country. Persian text is normalized (Arabic ي/ك, ZWNJ, spacing) before matching, so a query typed with any keyboard works.
- **Iran is a citizen, not an afterthought.** All 31 provinces carry their capitals, area, county counts, two census figures and a bilingual description; each opens its own card, and clicking a province inside Iran drills into its province map with real boundaries. 77 countries carry their admin-1 divisions (states, provinces, counties) drawn on the globe when you zoom in.
- **The renderer is hand-rolled, not a library.** An orthographic projection on a plain 2D canvas: 242 countries in 447 boundary pieces (12,870 vertices) with adaptive level-of-detail, drag with inertia, wheel/pinch zoom, double-click to fly in, and a device-pixel-ratio-aware backing store. No WebGL, no mapping framework — the whole planet is ~270 KB of geometry.
- **Search that forgives.** A 66-query test battery covers cross-language queries, ISO codes, capitals, historical names and typos — every one ranks its country first. Empty, blank and lone-ZWNJ queries are handled as empty, and unknown text says so instead of guessing.

## Features

- 242 countries & territories with borders, capitals, area, population and GDP (World Bank 2025) — click any country for its card
- Iran's 31 provinces: capitals, area, county counts, 2016-census & 2026-estimate populations, bilingual descriptions
- Admin-1 outlines (states/provinces) for 77 countries when zoomed in
- Live day/night terminator from the real sun position (off by default, one switch in settings) + ±12h time-travel dial with an auto button that follows the real clock
- Population-density choropleth layer with its own legend
- Bilingual instant search: cross-language, normalized Persian, aliases, ISO codes, capitals
- Full English ⇄ فارسی switch (English by default, choice remembered): direction, numerals, globe labels, dates
- Drag/inertia, wheel & pinch zoom, double-click fly-in, fullscreen
- Keyboard: `/` search · `h` world view · `r` spin · `l` language · `s` settings · `d` random country · `f` fullscreen · `+`/`-` zoom · arrows rotate · `Esc` step back
- Session state in the URL (`#lang=fa&c=IRN&p=4`) — shareable deep links
- Vazirmatn typeface embedded as WOFF2 — no font downloads
- Splash screen, settings and about dialogs, country & province info cards

## Run it

```bash
# option 1 — just open it
open index.html            # macOS
xdg-open index.html        # Linux

# option 2 — any static server you already have
python3 -m http.server 8000   # → http://localhost:8000
```

There is no install, no build, no dependencies — the file is the application. It also runs from `file://` directly, on a phone, or off a USB stick.

## Usage

| Input | Action |
| :-- | :-- |
| Drag | Spin the globe (with inertia) |
| Wheel / pinch | Zoom in and out |
| Double-click | Fly toward that point |
| Click a country | Open its card; inside Iran, click again for the province card |
| Type in the search box | Cross-language suggestions — Enter flies there |
| The round dial | Drag to move the day/night shadow ±12 hours from now |
| Auto (above the dial) | Hand the shadow back to the real clock |
| Fullscreen (top of the menu) | The whole screen for the globe |

## How it works

The globe is an orthographic projection drawn on a single `<canvas>`: each country's pieces are projected, clipped to the visible hemisphere, and stroked/filled in z-order with adaptive simplification at world view. The night shadow is a great-circle-arc polygon computed from the sun vector — the subsolar point darkens nothing, the antipode darkens fully, and a thin amber twilight ring rides the terminator. Everything renders through one `requestAnimationFrame` loop with dirty-flag skipping, so an idle tab costs nothing. Preferences and language persist in `localStorage`; view state lives in the URL hash so a link restores exactly what you saw.

## Data & sources

- **Country & division borders:** Natural Earth (1:10m and 1:50m)
- **Country population & economy:** World Bank, 2025 data
- **Division populations:** Wikidata
- **Areas, official and alternative names:** the [mledoze/countries](https://github.com/mledoze/countries) data set
- **Iran provinces:** Statistical Centre of Iran (2016 census / 2026 estimate)

## Privacy

There is nothing to say because nothing leaves the file: a Content-Security-Policy of `default-src 'none'` — no network, no frames, no objects, no connections — is baked into the document's `<head>`, so the browser itself refuses on JahanNama's behalf. No analytics, no telemetry, no fonts fetched, no phone-home of any kind.

## FAQ

**Does it really work with no internet?**
Yes — the CSP blocks every outbound request by design, and it still works. The map, the fonts, the data and the code are all in the one file.

**Why 242 countries? I learned there were ~195.**
195 is the count of UN member states; the other ~47 are territories and dependencies people actually search for — Greenland, Puerto Rico, Aruba, Hong Kong — each with its own card.

**Where do the population numbers come from?**
Country-level population and GDP are World Bank 2025 figures; Iranian provinces carry the 2016 census alongside the 2026 estimate.

**Can I use it in my own project?**
Yes — Apache-2.0. The file is self-contained by design; embed it, fork it, strip it for parts.

**Why is the whole file 1.4 MB?**
Mostly the embedded Vazirmatn typeface, the 12,870 world boundary vertices, and the admin-1 outlines of 77 countries. It stays one file so it never has anything to fetch.

## License

Apache-2.0 — see [LICENSE](LICENSE). The data sets listed above carry their own terms (Natural Earth: public domain; World Bank: CC BY-4.0; mledoze/countries: ODbL).
