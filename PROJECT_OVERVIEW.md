# My Signature Scent: project overview

## What the app is

My Signature Scent is a private, iPhone-first perfume picker (a PWA added to the Home Screen). It keeps the owner's perfume collection and wishlist, and suggests what to wear for a moment using the weather, the setting and how noticeable the owner wants to be.

- Live URL (from `README.md`): https://sajad96s.github.io/signature-scent/ (*hosting settings could not be checked from the AI session*).
- Whole app in one file, `index.html` (~1,370 lines), plus `sw.js` (offline cache), `manifest.webmanifest` and icons.
- All data stays on the phone (IndexedDB). No accounts, no cloud sync.

## Features (from `README.md`, the commit message and the code)

Five tabs: **Home, Collection, Wishlist, Spending, Me**.

- **Add perfumes from 1–3 screenshots.** Text is read on the phone with Tesseract.js; a ~450-note dictionary builds each perfume's scent profile. Thumbnails can be adjusted (drag and zoom).
- **Picks for a moment** ("Tell us about your moment"): occasion and setting, live weather from Open-Meteo (with place search), and how loud the scent should be. Each pick comes with spray counts, where to spray and layering combinations.
- **Wear log and next-day ratings** ("How was … yesterday?") feed back into future picks.
- **Wishlist** with a gap and similarity check against the collection; moving a wishlist item into the collection.
- **Spending tracker.**
- **Collection balance** view.
- **Me:** Export a backup file (share sheet where supported), Import (replaces matching items, deletes nothing else), erase everything (double confirm). Asks the browser for persistent storage.
- **Works offline** after first load (service worker), except weather.

## Requirements (as far as the repo shows)

- iPhone-first, private, data on the device only.
- Backups through Export/Import in Me.

## Vision

**Unverified.** The repo has only the first full build (2026-12-01) and a short README; there is no written roadmap or design spec. Ask the owner what they want next.
