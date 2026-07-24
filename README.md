# TOSbot — Brochure / Sales Site

A fully static marketing site for **TOSbot**: the app that watches your social posts,
checks them against platform Terms of Service, and pings your phone before a risky
post becomes a strike, shadowban, or suspension.

## Structure

```
site/
├── index.html      # Main landing page (hero, problem, how it works, features,
│                   #   screenshot walkthrough, pricing, social proof, FAQ, CTA)
├── pricing.html    # Standalone pricing page + pricing FAQ
├── privacy.html    # Privacy policy (plain-language placeholder)
├── css/style.css   # All styles (mobile-first, no framework)
├── js/main.js      # Vanilla JS: mobile nav toggle + UI-only signup success state
└── assets/favicon.svg
```

No build step. No dependencies beyond Google Fonts (Inter), which degrades
gracefully to system fonts if offline.

The phone "screenshots" (lock-screen notification + in-app detail screen) are pure
HTML/CSS mockups — edit them directly in the HTML.

## Open locally

Just open `index.html` in any browser:

```bash
xdg-open index.html        # Linux
open index.html            # macOS
```

Or serve it (nicer for testing navigation):

```bash
python3 -m http.server 8080
# → http://localhost:8080
```

## Publish to GitHub Pages

1. Create a repo (e.g. `tosbot-site`) and push the contents of this `site/`
   directory to the repo **root** (so `index.html` is at the top level):

   ```bash
   cd site
   git init
   git add .
   git commit -m "TOSbot brochure site"
   git branch -M main
   git remote add origin git@github.com:<you>/tosbot-site.git
   git push -u origin main
   ```

2. On GitHub: **Settings → Pages → Source: Deploy from a branch →
   Branch: `main` / `(root)` → Save**.

3. Site goes live at `https://<you>.github.io/tosbot-site/` within a minute or two.

All asset paths are relative, so it works at any base path (user site, project
site, or a custom domain).

## Notes

- The trial signup form is **UI-only** — it shows a success state without hitting
  a backend. Wire it to your email/CRM provider when ready.
- Payment is not wired; pricing cards link to the signup CTA.
- Testimonials are labeled as beta-tester placeholders — replace with real quotes
  before launch.
