# Drify — Website

Public marketing + legal site for the Drify ADHD companion app. Plain static HTML/CSS,
no build step. Hosted on GitHub Pages.

## Pages
- `index.html` — landing
- `privacy.html` — Privacy Policy (keep in sync with the app repo's `docs/privacy-policy.md`)
- `terms.html` — Terms of Service

## Local preview
Open `index.html` in a browser, or run a static server:
```
npx serve .
```

## Deploy (GitHub Pages)
Settings → Pages → Build and deployment → Source: **Deploy from a branch** → `main` / `/ (root)`.
Live at: https://ceydakurt.github.io/Drify-web/

The app links to `privacy.html` for the store-required privacy policy URL.

> Note: this is intentionally a **separate, public** repo. The app repo stays private
> because it contains build config with a soft app key.
