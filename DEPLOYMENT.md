# Railway deployment (OsonTrack static site)

This project is a static site that lives under `src/`. The simplest way to deploy
it on Railway is using the included `Dockerfile`, which serves the site through
Nginx.

## Option A — GitHub integration (recommended)

1. Push this repository to GitHub (any branch you want to deploy).
2. Open Railway and create a **New Project**.
3. Choose **Deploy from GitHub repo** and select this repository.
4. Railway will detect the `Dockerfile` automatically — no Build/Start commands
   are required.
5. Click **Deploy**.

## Option B — Railway CLI (manual)

1. Install the Railway CLI and log in:
   ```bash
   npm i -g @railway/cli
   railway login
   ```
2. Initialize and deploy from this repo root:
   ```bash
   railway init
   railway up
   ```

## Notes

- The `Dockerfile` uses `nginx:alpine` and copies `src/` into the Nginx web root.
- If you later add a build step (e.g., bundler), update the Dockerfile to copy
  the build output instead.
