# My Signature Scent: known issues

No bug reports are recorded in the repo, and no open pull requests exist (2026-12-03). The app loads without JavaScript errors in a smoke check.

## Risks and limitations

- **No automated tests.** Changes can break features without anyone noticing.
- **Data lives only on one phone.** Deleting the Home Screen app or clearing Safari data can erase it. Export backups regularly. The app asks for persistent storage, but iOS may still evict it.
- **Service worker cache `ss-v1`** must be bumped when cached files change, or phones may keep an old version until a later launch (stale-while-revalidate).
- **OCR is heuristic;** screenshot import may misread names or notes.
- **Weather needs a network** and depends on the free Open-Meteo API.
- The code references Tesseract on both cdnjs (5.1.1) and jsDelivr. **Unverified** which one is used at run time; check before changing OCR.

## Cannot be verified from the repo

- GitHub Pages settings and whether the live URL serves the latest `main`.
