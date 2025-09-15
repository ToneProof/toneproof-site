# ToneProof Astro + Decap CMS (Cloudflare Pages)

A minimal Astro site managed with Decap CMS (browser-based editor). Deploy to Cloudflare Pages.

## Quick Start
1. `npm install`
2. `npm run dev` (local preview)
3. Push to GitHub and connect the repo to Cloudflare Pages
4. Visit `/admin` to open the CMS

## Decap CMS Auth (GitHub backend)
Decap CMS needs an OAuth proxy to authorize with GitHub. You have two options:

### Option A: Official Decap OAuth provider (Node)
- Repo: https://github.com/decaporg/decap-cms-oauth-client
- Host on Render/Heroku/Vercel/Fly/Cloudflare Workers.
- Set `base_url` (in `public/admin/config.yml`) to your OAuth app domain.
- Create a GitHub OAuth App:
  - Homepage URL: your site (e.g., https://toneproof.ai)
  - Authorization callback URL: https://YOUR-OAUTH-DOMAIN/callback

### Option B: Cloudflare Worker (lightweight OAuth proxy)
- Create a Worker with a Decap GitHub OAuth bridge.
- Set env vars: GITHUB_CLIENT_ID, GITHUB_CLIENT_SECRET, REDIRECT_URI.
- Use the Worker URL as `base_url`, and `/auth` as `auth_endpoint` in config.yml.

## Editing Content
- CMS writes to `src/pages/*.md`.
- Images upload to `public/uploads/`.
- Astro builds Markdown to HTML pages.

## Build & Deploy
- Build: `npm run build` → static files in `dist/`.
- Cloudflare Pages: Framework preset "Astro" (auto-detected), build `npm run build`, output `dist`.

## Customize
- Edit `src/templates/Base.astro` for layout.
- Add more pages in `src/pages/` and update `public/admin/config.yml`.
