# Mantap — Astro Portfolio

Static, zero-JS SEO-first portfolio built with **Astro** and deployed to **Cloudflare Pages**.

## Development

```bash
npm install
npm run dev
npm run build
npm run preview
```

## SEO & Static Output

- Zero client-side JavaScript by default; pure static HTML rendered at build time.
- Canonical URLs, Open Graph, Twitter Cards, and JSON-LD (`WebSite` + `Person`) in `src/layouts/BaseLayout.astro`.
- Automatic XML sitemap via `@astrojs/sitemap` (`dist/sitemap-index.xml`), `public/robots.txt`, and `src/pages/404.astro` (`dist/404.html`).
- Set `SITE_URL` if deploying to a custom domain (defaults to `CF_PAGES_URL` or `https://site-seo.pages.dev`).

## Cloudflare Pages Deployment

- **Framework preset**: `Astro`
- **Build command**: `npm run build`
- **Build output directory**: `dist`

Or deploy via Wrangler:

```bash
npm run preview:cf
npm run deploy:cf
```
