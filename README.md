# Worthy Capital — Landing Page

Single-page, mobile-first marketing site for Worthy Capital. Plain HTML/CSS/JS, no build step — open `index.html` directly or serve the folder with any static host.

## Structure
- `index.html` — all page sections
- `css/styles.css` — mobile-first styles, dark charcoal / blue-violet brand system
- `js/main.js` — mobile nav toggle, FAQ accordion, footer year
- `assets/logo.svg` — placeholder wordmark (W mark + "worthy | CAPITAL"), swap for the real logo file when available

## Still needed before launch

**Copy** (marked `[PLACEHOLDER - REPLACE]` inline in `index.html`):
- The Worthy Session full sales copy (section 4) — currently lorem-style filler
- Full 4-bullet feature copy for each of the three tier cards (section 5)
- Worthy University "what's included" bullets (section 7)
- Scarcity line under the Worthy Session price

**Links** — every CTA points to a placeholder anchor/URL that needs swapping for real booking/checkout links:
- `#book-placeholder` — Worthy Session booking tool
- `#tier-start-placeholder`, `#tier-scale-placeholder`, `#tier-win-placeholder` — Stripe/Stan Store links per tier
- `#university-placeholder` — Worthy University signup
- `#instagram-placeholder`, `#tiktok-placeholder`, `#facebook-placeholder` — social links

**Brand assets**:
- Real logo file (PNG/SVG) to replace `assets/logo.svg`
- Confirm exact brand hex if `#6C63FF` isn't precise

**Legal**: the CROA-style disclosure in the footer CTA section is a reasonable draft but should be reviewed by an attorney before launch, not treated as final legal copy.

## Notes
- All placeholder copy blocks have a subtle dashed outline in the browser so they're easy to spot visually — remove the corresponding CSS selector block in `styles.css` (search for "placeholder text visual flag") once real copy is in.
- SEO meta tags (title/description/keywords) are in `<head>` targeting "credit repair Dallas," "business credit funding," "become funding ready."
