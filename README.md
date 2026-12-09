# emanuelg.dev

Source for [emanuelg.dev](https://emanuelg.dev), a minimal personal landing page.

## What it is

A single static HTML page with inline CSS and inline SVG icons. There is no build step, package manager or runtime dependency. The page is served as static assets by a Cloudflare Worker on `emanuelg.dev` and `www.emanuelg.dev`.

## What it does

- Shows a dark, centred page with icon links to GitHub and LinkedIn.
- Deploys automatically to Cloudflare on every push to `main`.

## Tech stack

- HTML, inline CSS and inline SVG (`index.html`)
- Cloudflare Workers static assets, configured in `wrangler.jsonc` (files excluded from upload are listed in `.assetsignore`)
- GitHub Actions for deployment (`.github/workflows/deploy.yml`), which runs `npx wrangler@4 deploy` on Node 22

## Getting started

Serve the repository root with any static HTTP server, for example:

```sh
python3 -m http.server 8080
```

Then open <http://localhost:8080/>.

### Deployment

Pushing to `main` (or running the workflow manually) deploys the site with Wrangler. The workflow needs two repository secrets: `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID`.

To deploy by hand from a machine logged in to Cloudflare:

```sh
npx wrangler@4 deploy
```

## Project timeline

- Started: 2023-08-24
- Last updated: 2026-12-04
