# ClipKeep Website

The production marketing site for **ClipKeep** — "Everything you copy, kept." —
live at [clipkeep.starterdev.com](https://clipkeep.starterdev.com).

## What this is

A plain static site: a single `index.html` (HTML/CSS/JS, no build step, no
framework) plus an `assets/` folder. Fonts (Sora, JetBrains Mono) are
self-hosted under `assets/fonts/`; there are no external requests.

## Design

This is the production build of the **"Midnight"** website mockup
(dark, cinematic — near-black background, glowing teal accents, floating clip
cards, a live auto-typing search demo, count-up stats, and the ClipKeep panel
showcase with its four-theme switcher: Warm Tint / Midnight / Ember / Lagoon).

- Midnight was chosen by Femi on **Dec 9, 2026** from two mockups built that day.
- The runner-up **"Lagoon"** variant (light, editorial) is parked — a switch to
  Lagoon is possible in ~6–7 months (~Jun–Jul 2027). Its mockup lives in the
  Muse Space `clipkeep-website-mockup-a-lagoon`; Midnight's mockup is
  `clipkeep-website-mockup-b-midnight`.

Brand assets (Layered K lockup, plain-K favicon) come from
`~/workspace/clipkeep-logo-assets/`; on dark backgrounds the **reversed**
lockup (all-white wordmark) is the correct form and is what the header uses.

## Hosting & deployment

- **Host:** Vercel, connected to this GitHub repo — pushes to `main` deploy
  automatically (same pattern as the ClipKeep Backend Console site).
- **Domain:** `clipkeep.starterdev.com`. The `starterdev.com` DNS zone is
  managed on **Cloudflare**; the `clipkeep` record points at Vercel.
- To preview locally: `python3 -m http.server` in this folder, then open
  http://localhost:8000.

## Links the page points to

- Download for Mac → https://github.com/femisowems/clipkeep/releases/latest (v2.25.1)
- GitHub → https://github.com/femisowems/clipkeep
- Privacy → https://clipkeep.starterdev.com/privacy (on-site page, `privacy.html`; the old GitHub Pages URL redirects here)

Built by Femi Sowemimo · StarterDev
