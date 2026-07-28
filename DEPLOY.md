# Deploy Guide — Static Site on Render

This project is a **plain static HTML/CSS/JS site**. There is no build step, no Node.js, no npm — just files served by nginx inside a small Docker image.

You can be live in **under 5 minutes**.

---

## Option A: Deploy via Render Dashboard (easiest, no CLI needed)

1. Push this repository to GitHub/GitLab (Render deploys from a git repo).
2. Go to https://dashboard.render.com → **New** → **Blueprint**.
3. Select your repository. Render will auto-detect `render.yaml` and configure everything.
4. Click **Apply** — Render builds the Docker image and deploys it.
5. Your site will be live at `https://static-site-xxxx.onrender.com`.

That's it — no environment variables are required for the site to function.

---

## Option B: Deploy via Render CLI (3 commands)

```bash
# 1. Install the Render CLI (if not already installed)
brew install render

# 2. Log in to your Render account
render login

# 3. Deploy using the blueprint in this repo
render blueprint launch
```

---

## Option C: Test locally with Docker before deploying

```bash
# 1. Build the production image
docker build -t static-site:local .

# 2. Run it locally on port 8080
docker run -p 8080:8080 static-site:local

# 3. Visit the site
open http://localhost:8080
```

Or with Docker Compose:

```bash
docker compose up --build
```

Check health manually:

```bash
curl http://localhost:8080/healthz
# expected output: ok
```

---

## Enabling Auto-Deploy from GitHub Actions (optional)

1. In Render, go to your service → **Settings** → **Deploy Hook** → copy the URL.
2. In your GitHub repo, go to **Settings → Secrets and variables → Actions**.
3. Add a new secret named `RENDER_DEPLOY_HOOK_URL` with the copied value.
4. Every push to `main` will now automatically build, scan, and trigger a Render deploy via `.github/workflows/deploy.yml`.

---

## Troubleshooting

- **Build fails on Render**: check the build logs — it should only run `docker build`, no npm/node commands should ever appear.
- **Health check failing**: confirm `/healthz` returns `ok` — test with `curl http://localhost:8080/healthz` locally first.
- **404 on a page**: ensure the `.html` file exists at the repo root and was copied in the `Dockerfile`.