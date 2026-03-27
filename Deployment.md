# Deployment

The site is fully static — all HTML is pre-built and committed. No server-side rendering needed.

---

## Cloudflare Pages (primary)

Auto-deploys on every push to `main`. No build step configured — Pages serves the committed HTML files directly.

**Setup:**
1. Connect your GitHub repo to Cloudflare Pages
2. Set build command to *(empty)*
3. Set output directory to `/` (repo root)

Every `git push` triggers a deploy automatically.

---

## GitHub Actions (auto-rebuild)

Runs every hour to fetch new check-ins and rebuild the site.

**Required secrets** (set in repo Settings → Secrets):

| Secret | Purpose |
|--------|---------|
| `FOURSQUARE_TOKEN` | Foursquare API token |
| `DATA_REPO_PAT` | Personal access token for the private data repo |
| `NETLIFY_SITE_ID` | Netlify site ID (optional) |
| `NETLIFY_AUTH_TOKEN` | Netlify auth token (optional) |

**Workflow steps:**
1. Check out the private data repo (`foursquare-data`) via `DATA_REPO_PAT`
2. Run `fetch_checkins.py` — exits with `CHANGED=true/false`
3. If changed: run `build.py`, commit updated HTML, push to `main`
4. Cloudflare Pages auto-deploys the new commit

---

## Cloudflare Worker (near-instant updates)

A worker in `workers/checkin-poller/` polls Foursquare every minute. On a new check-in it triggers a `workflow_dispatch` on the GitHub Actions workflow — giving ~4–5 minute end-to-end latency.

**Worker secrets** (set via `wrangler secret put`):

| Secret | Purpose |
|--------|---------|
| `FOURSQUARE_TOKEN` | Foursquare API token |
| `GITHUB_TOKEN` | GitHub token with `workflow` scope |

```bash
cd workers/checkin-poller
wrangler deploy
wrangler secret put FOURSQUARE_TOKEN
wrangler secret put GITHUB_TOKEN
```

---

## Netlify (optional, manual)

Manual deploys only — free tier limit applies. `netlify.toml` has an empty build command.

```bash
netlify deploy --prod --dir .
```

---

## Local Preview

```bash
python -m http.server 8000
# open http://localhost:8000
```

---

## Private Data Repo

`data/checkins.csv` and `data/tips.json` are not committed to the public repo. They live in a separate private repository and are checked out during CI via `DATA_REPO_PAT`. Locally, keep both files in the `data/` directory (gitignored).
