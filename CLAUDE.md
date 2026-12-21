# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Hunter's portfolio: a static Astro 5 site served at `https://hunterandmarykate.org/hunter/` from the home k3s cluster. This repo is public on GitHub, history included, so anything committed is published.

## Commands

```sh
npm ci
npm run dev      # http://localhost:4321/hunter/
npm run build    # dist/
```

There are no tests or linter; `npm run build` is the check (it does not type-check the `<script>` blocks).

Release and deploy (Docker Hub image `myersc6535/hunter-portfolio`, built for linux/amd64):

```sh
make release TAG=x.y.z   # build, push, and set the tag in helm/hunter/values.yaml
git commit -am "Release x.y.z" && git push
make deploy              # helmfile sync -l name=hunter-portfolio, run from ../homelab
```

The image tag is the release version (patch bump for content changes); the chart version in `helm/hunter/Chart.yaml` stays as is unless the chart changes. Pushing to GitHub deploys nothing.

## How it fits together

- **Base path.** Everything lives under `/hunter/` (`astro.config.mjs`: `base: '/hunter'`, `trailingSlash: 'always'`, static output). Build internal links from `import.meta.env.BASE_URL` (see `src/components/Nav.astro`) and end them with `/`. The Dockerfile copies `dist/` to `/usr/share/nginx/html/hunter`, and `nginx.conf` serves that prefix itself; the Traefik ingress (`helm/hunter/templates/ingress.yaml`) routes `/hunter` without rewriting, so the Astro base, the image path and nginx must change together.
- **Pages.** `src/pages/*.astro` with the shared `src/layouts/Layout.astro` (title, description, nav) and `src/styles/global.css` (dark theme; colors are CSS variables in `:root`, use them rather than new hex values). Project cards are data arrays at the top of `personal-projects.astro` and `professional-projects.astro`; a project with its own page lives under `src/pages/personal-projects/` or `src/pages/professional-projects/` and is linked from its card's `note`.
- **RandoSense page** (`personal-projects/randosense.astro`). It embeds the public roughness map (`/randosense/`) and model page (`/randosense/model.html`). Those are not in this repo: they are published by the randoSense pipeline and served on the same host by its `randosense-map` chart. The iframes are same-origin (the findings preview sizes itself from its content), so they stay blank under `npm run dev`. Write about the project only at the level of the public map: never name the roads or neighborhood around home, or anything the public map withholds.
- **`helm/cloudflare-ddns/`** is a separate chart, a CronJob that keeps the domain's A record pointed at the home IP. Its Cloudflare token and zone ID are set at install time; never commit them.

## Repo rules

- Commit as `Hunter Myers <39090768+SlightlyBuggy@users.noreply.github.com>` (set in this repo's git config); never the global work identity.
- `.claude/settings.local.json` is tracked but machine-local: do not commit changes to it.
