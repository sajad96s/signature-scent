# My Signature Scent: architecture

## Stack

- One static `index.html`: HTML, `<style>`, `<script>`; vanilla modern JavaScript (template-literal rendering, `data-act` click actions dispatched through an `ACT` object). No framework, no build step.
- **Storage:** IndexedDB database `signature-scent` (version 1) with stores `perfumes` (keyPath `id`), `wears` (keyPath `id`), `kv` (keyPath `k`, settings such as `lastExport`). In-memory mirror `S = {perfumes, wears, kv}`. Photos are stored with the perfumes.
- **OCR:** Tesseract.js 5.1.1 (cdnjs, with a jsDelivr reference also in the code), loaded when importing screenshots.
- **Weather:** Open-Meteo forecast API and geocoding API (no key needed). Always live; never cached.
- **Fonts:** Google Fonts (Cormorant Garamond, Inter).
- **Offline:** `sw.js`, cache `ss-v1`: core files pre-cached; same-origin requests stale-while-revalidate; CDN requests (fonts, Tesseract) cache-first; Open-Meteo bypassed.
- **Hosting:** GitHub Pages (per README; unverified).

## Folder structure

```
index.html            the whole app
sw.js                 offline cache
manifest.webmanifest  PWA manifest (standalone, portrait, black theme)
icon-180.png, icon-192.png, icon-512.png   icons
README.md             short description (written by the owner + first build)
```

## Code areas in `index.html`

Storage (`DB` object: `open`, `tx`, `all`, `put`, `del`, `clear`), note dictionary and profile building (`profCache`), picks for a moment, OCR import, view functions per tab returning HTML strings, bottom `sheet(...)` dialogs, `toast(...)`, backup export/import/wipe actions (`ACT.export`, `ACT.import`, `ACT.wipe`).

## Technical decisions to preserve

- Data stays on the device; no account or server.
- Single file, no build step.
- Weather is network-only so it is never stale.
- Import merges by id and never deletes.

## Unverified

- Exact scoring algorithm details for picks were not reviewed line by line; read the pick code before changing recommendations.
