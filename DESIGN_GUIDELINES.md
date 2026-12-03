# My Signature Scent: design guidelines

Taken from the current `index.html`. Keep this look unless the owner asks for a change.

## Branding

- Name: **My Signature Scent** (Home Screen: "Signature"). Tagline: "Find the perfect fragrance for your moment."
- Luxury feel: black background with gold.
- Icons: `icon-180.png`, `icon-192.png`, `icon-512.png`; an inline `LOGO` on the home hero.

## Colours (`:root`)

| Token | Value | Use |
|---|---|---|
| `--bg` / `--bg2` | `#000` / `#0a0907` | background |
| `--card` / `--card2` | `#100e0b` / `#16130e` | cards |
| `--line` / `--line2` | gold at 26% / 50% | borders |
| `--gold` / `--gold-hi` / `--gold-lo` | `#d6b262` / `#f4dc98` / `#a47c36` | accent |
| `--grad` | gold vertical gradient `#f7df9c → #dcb466 → #b48536` | primary buttons, highlights |
| `--text` / `--muted` / `--dim` | `#f4eee2` / `#a59c8a` / `#6f685c` | text |
| `--warn` | `#e8916b` | warnings |

`color-scheme: dark`. Corner radius `--r: 18px`.

## Type

- Headings: `--serif` "Cormorant Garamond" (500–700, italic available).
- Body: `--sans` Inter, then the Apple system stack. Base 16px, line-height 1.4.

## Layout and components

- Single column, max width 520px, safe-area padding, bottom tab bar (Home, Collection, Wishlist, Spending, Me) with thin line SVG icons (`svg.i`, stroke 1.6).
- Top bar with back button and title on inner screens; bottom sheets for dialogs; toasts for confirmations.
- Line icons, rounded cards with thin gold borders.

## Notes

- Some messages use emoji ("Nice! 🎉", "Imported … ✓"). Keep or change only with the owner.
