# Rexicon product site

This repository is the public website for Rexicon. GitHub Pages publishes `index.html`.

The intended address is https://rexicon.definitivetranslation.com.

Until the custom-domain change is merged, the live site is still at https://trevorwrobleski.github.io/rexicon_dev.github.io/.

## Files

- `index.html` — the current homepage
- `assets/rexicon-logo-x4.png` — logo and favicon
- `CNAME` — tells GitHub Pages to serve the site at `rexicon.definitivetranslation.com`

## Custom domain

Do these steps in order. Merging the custom-domain change before DNS is ready can take the site offline.

1. In Squarespace DNS for `definitivetranslation.com`, add a CNAME record with host `rexicon` pointing to `trevorwrobleski.github.io`. Leave the MX and TXT email records alone.
2. Wait until `rexicon.definitivetranslation.com` resolves to GitHub Pages.
3. Merge the custom-domain pull request.
4. In this repository, open **Settings → Pages**, confirm the custom domain, and tick **Enforce HTTPS**.
