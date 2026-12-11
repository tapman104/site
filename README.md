# tapman.io (`tapman104.github.io`)

Static, zero-JS SEO-first personal homepage and project hub built with **Astro** for GitHub Pages (`https://tapman104.github.io/`).

## Repository Structure

- **`tapman104.github.io`** (`https://tapman104.github.io/`) — Personal homepage and central landing page for all projects.
- **`pcx-player`** (`https://tapman104.github.io/pcx-player/`) — Separate project repository for the PCX Player website (source code kept intact in `tapman104/pcx-player`).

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
- Defaults to `https://tapman104.github.io` (override with `SITE_URL` if using a custom domain).

## GitHub Pages Deployment

The workflow at `.github/workflows/deploy.yml` builds and deploys `./dist` to GitHub Pages on push to `main`/`master`.

To publish:
1. Create or push this repository as `tapman104/tapman104.github.io`.
2. In **Settings → Pages** for `tapman104/tapman104.github.io`, set **Source** to **GitHub Actions**.
3. In **Settings → Pages** for `tapman104/pcx-player`, enable GitHub Pages so `https://tapman104.github.io/pcx-player/` is served from that repository.
