Deploying to Cloudflare Pages with Wrangler

Quick start
- Ensure Wrangler is installed: `npm i -g wrangler` (or `bun add -g wrangler` / `pnpm add -g wrangler`).
- Log in to Cloudflare: `wrangler login` and select your account when prompted.
- From this repo root, run:
  - Preview locally: `npm run preview`
  - Deploy: `npm run deploy`

What these do
- `npm run preview` uses `wrangler pages dev public` to serve the `public/` directory as a Pages project for local testing.
- `npm run deploy` uses `wrangler pages deploy public` to upload the `public/` directory as your Pages build output. If a project doesn’t exist yet, Wrangler will prompt you to create one and select your Cloudflare account.

Notes
- This project is a single-file static site located at `public/index.html` and does not require a build step.
- For CI/CD later, you can use `cloudflare/pages-action@v1` or connect the repo in the Cloudflare dashboard.
