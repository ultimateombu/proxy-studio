# Proxy Studio

A browser-based Magic: The Gathering proxy card editor and PDF exporter.

## Features

- **Library** — import card images, save to IndexedDB, export/import as JSON backup
- **Card Editor** — replace card artwork, remove set symbols, add text regions, brightness/contrast controls
- **Bleed Tool** — add bleed edges (extend or mirror) and export cards as PNG or ZIP
- **PDF Exporter** — arrange up to 9 cards in a 3×3 grid, export print-ready PDF at 600 DPI with optional bleed edges and cut guides

## Usage

### GitHub Pages (recommended)

Visit the live URL — no install required, runs entirely in your browser.

### Local use

1. Download `proxy_studio.html` and `sw.js` — keep both files in the **same folder**
2. Open `proxy_studio.html` in Chrome, Edge, or Firefox
3. On first open (with internet), CDN resources are cached automatically
4. After that, works fully **offline**

> **Note:** Both `proxy_studio.html` and `sw.js` must be in the same directory for offline mode to work. The service worker cannot run from a `file://` URL in some browsers — if offline mode doesn't work, use a local server: `npx serve .` or Python's `python -m http.server`.

## Data & Privacy

- All processing is done **client-side** — no data is ever sent to any server
- Card images are stored in **IndexedDB** (local browser storage, no size limit)
- Text templates are stored in **localStorage**
- Use **Export Library** to back up your cards as a portable JSON file

## Dependencies (loaded from CDN, cached for offline use)

- [JSZip 3.10.1](https://stuk.github.io/jszip/) — ZIP export
- [jsPDF 2.5.1](https://github.com/parallax/jsPDF) — PDF generation
- [Cinzel](https://fonts.google.com/specimen/Cinzel) — Google Fonts (text tool default font)

## License

MIT
