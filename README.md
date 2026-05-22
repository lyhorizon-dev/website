# LyHorizon Website

Corporate website for [LyHorizon](https://lyhorizon.com), a health technology company.

Built with [Hexo](https://hexo.io/) and a custom `lyhorizon` theme. All content is in English.

## Pages

- **Home** — company overview and featured product
- **About** — mission and values
- **Products** — Lullbeat and future offerings
- **Contact** — general and privacy inquiries
- **Privacy Policy** — website and app privacy practices
- **Terms of Use** — terms and conditions for our products

Legal URLs follow this pattern for each app:

```
/privacy/{app-slug}/
/terms/{app-slug}/
```

Example: `/privacy/lullbeat/`, `/terms/lullbeat/`

To add a new app, create:

```
source/privacy/your-app/index.md
source/terms/your-app/index.md
```

Then link the new app from `source/privacy/index.md`, `source/terms/index.md`, and the product page.

## Development

```bash
npm install
npm run dev
```

Open [http://localhost:4000](http://localhost:4000).

## Build

```bash
npm run build
```

Static files are generated in `public/`.

## Configuration

- Site settings: `_config.yml`
- Theme settings: `themes/lyhorizon/_config.yml`
- Page content: `source/`

Update `url` in `_config.yml` when deploying to production.

## Deploy (GitHub Pages)

Pushes to `main` run `.github/workflows/pages.yml` (build Hexo → deploy `public/`).

1. Repo **Settings → Pages → Build and deployment**: set **Source** to **GitHub Actions**
2. **Custom domain**: `lyhorizon.com` (CNAME file included in build output)
3. Aliyun DNS: 4× A records for `@` → GitHub Pages IPs; optional CNAME `www` → `lyhorizon-dev.github.io`
