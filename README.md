# sampleone1

A single-file startup landing page demo.

## Contents

| File | Purpose |
|---|---|
| `index.html` | Self-contained startup landing page (HTML + CSS + JS, no dependencies) |
| `README.md` | This file |
| `.github/workflows/pages.yml` | GitHub Actions workflow that publishes the site to GitHub Pages |

## Deploying to GitHub Pages (automatic)

`.github/workflows/pages.yml` deploys the site on every push to `main` (and can be
run manually from the Actions tab via `workflow_dispatch`).

It also **creates and enables Pages for you**: the `actions/configure-pages@v5`
step runs with `enablement: true`, which calls the Pages API to create the site
if it does not exist yet and sets the build type to `workflow`. No manual
Settings → Pages click is needed.

Workflow steps:

1. `actions/checkout@v4`
2. `actions/configure-pages@v5` with `enablement: true` — creates/enables Pages
3. Stage only the site file into `_site/` (plus `.nojekyll`)
4. `actions/upload-pages-artifact@v3` with `path: _site`
5. `actions/deploy-pages@v4` (id: `deployment`)
6. Write the live URL to the run summary

Once the run finishes, the published URL appears in the run summary and in the
`github-pages` environment:

```
https://kartheekbvs.github.io/sampleone1/
```

### If auto-enable fails

`configure-pages` needs write access to Pages. If the runner reports a
permissions error, enable it once by hand and re-run the workflow:

1. Repo → **Settings → Pages**
2. **Source** → *GitHub Actions*
3. Actions tab → **Deploy to GitHub Pages** → **Re-run all jobs**


## Run / preview

Open `index.html` directly in a browser, or serve the folder statically:

```sh
python3 -m http.server 8000
```

The page is a single file with no external requests, so it works from any static
origin at the root route (`/`).

## What's on the page

- Sticky blur header with anchor navigation.
- Hero with gradient headline, CTAs and a CSS-only dashboard mock (stats + bar chart).
- Features: three cards (landing pages, analytics, payments).
- Pricing: Free / Growth / Scale, middle plan highlighted.
- Signup form with inline JS email validation and a status message.
- Footer with an auto-updating copyright year.
- Responsive: single column below 880px.
