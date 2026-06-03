# evancole.be

Source for [evancole.be](https://evancole.be) — a small, static landing page built with [Eleventy (11ty)](https://www.11ty.dev) and deployed to GitHub Pages via GitHub Actions.

## What this repo is

- **Static HTML** — no client-side framework
- **No-JS baseline** — no JavaScript shipped by default; future JS is opt-in and progressive-enhancement only
- **System fonts** — no web fonts; platform sans + monospace
- **Dark / light** — CSS-only via `prefers-color-scheme`
- **Accessible by default** — semantic HTML, skip-link, WCAG 2.2 AA color contrast, `prefers-reduced-motion` honored, sane `@media print` stylesheet
- **Mobile-first responsive** — breakpoints at 768px (tablet) and 1024px (desktop)
- **Privacy-respecting** — no Google Analytics, no third-party trackers in the default scaffold
- **Lightweight** — initial page weight target: ≤50KB combined HTML + CSS (verify with `du -sh _site/index.html _site/assets/css/style.css`)

## Build

```sh
npm install
npm run build      # → outputs to _site/
npm run serve      # local dev server, watches for changes
```

Local dev serves at `http://localhost:8080`. Repo is ESM (`package.json` sets `"type": "module"`) — any `.js` file under `src/_data/` or `.eleventy.js` itself must use `export default`.

## Deploy

Pushes to `main` trigger [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml), which builds with Eleventy and deploys `_site/` to GitHub Pages. The `CNAME` file at `_site/CNAME` tells GitHub Pages to serve at `evancole.be`.

Before the first deploy:

1. Push the repo to GitHub
2. Repository → Settings → Pages → **Source: GitHub Actions**
3. DNS for `evancole.be` must point at GitHub Pages

## Source layout

Top-level pages live at the root (`/work/`, not `/en/work/`) — if i18n is added later, it should namespace by language as a migration, not a current prefix.

```text
src/
  _data/site.js              site-wide title / description / URL / lang / author
  _includes/
    layouts/
      base.njk               <html> shell — head meta (title, description, author, og:*, canonical, stylesheet), skip-link, analytics TODO
      page.njk               extends base — adds header / nav / <main> / footer
    partials/
      header.njk             logo + title
      nav.njk                primary nav (hand-rolled — add a top-level page in BOTH this file and a new src/*.md; i18n migration would need to prefix these literals too)
      footer.njk             🇧🇪 🇺🇸 closing flag
  assets/
    css/style.css            single stylesheet (design tokens + responsive + dark + reduced-motion + print)
    img/thing.svg            site logo
  CNAME                      "evancole.be" — passthrough to _site/CNAME
  index.md                   home
  work.md                    /work/
  research.md                /research/
  vision.md                  /vision/
  huh.md                     /huh/
  404.md                     /404.html — uses base.njk directly (no nav/footer); sets eleventyExcludeFromCollections: true
```

Front-matter shape: `title`, `description`, `layout`, `permalink`. `<head>` meta (og:type, og:title, og:description, canonical, stylesheet link) is composed in `base.njk` from front matter + `_data/site.js`. No favicon is shipped by default — when one is picked, drop a `favicon.svg` (or `.ico`) into `src/` and add a passthrough in `.eleventy.js` + a `<link rel="icon">` to `base.njk`.

## Refining the look

All design tokens — colors, font stacks, spacing scale (`--space-*`), type scale (`--text-*`), and content measure (`--measure`) — live as CSS custom properties at the top of `src/assets/css/style.css`. Light values are on `:root`; dark overrides are in the `@media (prefers-color-scheme: dark)` block immediately below.

## Analytics

The default scaffold has no analytics. A clearly-marked TODO comment in `src/_includes/layouts/base.njk` marks where a privacy-respecting tracker (e.g. [GoatCounter](https://www.goatcounter.com), [Plausible](https://plausible.io)) would be wired in.

## License

MIT — see [LICENSE](./LICENSE).

🇧🇪 🇺🇸
