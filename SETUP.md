# My Signature Scent: setup

## Run locally

No build step and no configuration. Serve the folder so the service worker and IndexedDB behave as on the phone:

```bash
python3 -m http.server 8000
```

Open http://localhost:8000. OCR and fonts need the internet the first time; weather always needs it.

## Install on iPhone

Open the live URL in Safari → Share → **Add to Home Screen**.

## Tests

There are **no automated tests** in this repo. Verification on 2026-12-03 was a smoke check only: `index.html` loaded in headless Chromium with network blocked, five tabs rendered (Home, Collection, Wishlist, Spending, Me) and no JavaScript errors.

When you change behaviour, add tests (the owner's other apps use `node --test` with Playwright; see `sajad96s/Financial-freedom` `tests/helpers.mjs` for the pattern).

## Deploy

Merge to `main` (owner approval required); GitHub Pages serves it (per README; unverified). When you change cached files, bump `CACHE` in `sw.js` (currently `ss-v1`) so phones pick up the new version.

## Backups

Data lives only on the phone. Use **Me → Export** before reinstalling or switching phones.
