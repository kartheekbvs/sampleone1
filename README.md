# sampleone1

A single-file startup landing page demo, with a ready-to-activate GitHub Pages
deploy workflow.

## Contents

| File | Purpose |
|---|---|
| `index.html` | Self-contained startup landing page (HTML + CSS + JS, no dependencies) |
| `pages.workflow.yml` | The Pages deploy workflow, ready to move to `.github/workflows/pages.yml` |
| `README.md` | This file |

## Run / preview

Open `index.html` directly in a browser, or serve the folder statically:

```sh
python3 -m http.server 8000
```

The page is a single file with no external requests, so it works from any static
origin at the root route (`/`). All links are in-page anchors, so it also works
unchanged when served from a subpath such as GitHub Pages.

## What's on the page

- Sticky blur header with anchor navigation.
- Hero with gradient headline, CTAs and a CSS-only dashboard mock (stats + bar chart).
- Features: three cards (landing pages, analytics, payments).
- Pricing: Free / Growth / Scale, middle plan highlighted.
- Signup form with inline JS email validation and a status message.
- Footer with an auto-updating copyright year.
- Responsive: single column below 880px.

---

## Deploying to GitHub Pages (automatic)

The workflow is committed as **`pages.workflow.yml`** in the repo root, because
this connection's token cannot push into `.github/workflows/` yet (see
[GitHub rejects the workflow push](#github-rejects-the-workflow-push-with-http-404)).
Move it to `.github/workflows/pages.yml` to activate it. It deploys the site on
every push to `main`, and can also be run on demand from the Actions tab via
`workflow_dispatch`.

It **creates and enables Pages for you**: `actions/configure-pages@v5` runs with
`enablement: true`, which calls the Pages API to create the site if it does not
exist yet and sets the build type to `workflow`. No manual Settings → Pages click
is needed.

```yaml
name: Deploy to GitHub Pages

on:
  push:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: "pages"
  cancel-in-progress: false

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      # Creates the Pages site if it does not exist yet and sets the build type
      # to "workflow", so no manual Settings -> Pages step is required.
      - name: Configure Pages
        uses: actions/configure-pages@v5
        with:
          enablement: true

      # Publish only the site file; skips README/tooling files.
      - name: Stage site files
        run: |
          mkdir -p _site
          cp index.html _site/index.html
          touch _site/.nojekyll

      - name: Upload artifact
        uses: actions/upload-pages-artifact@v3
        with:
          path: _site

      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v4

      - name: Summary
        run: |
          echo "### Deployment" >> "$GITHUB_STEP_SUMMARY"
          echo "Site URL: ${{ steps.deployment.outputs.page_url }}" >> "$GITHUB_STEP_SUMMARY"
```

Once the run finishes, the published URL appears in the run summary and in the
`github-pages` environment:

```
https://kartheekbvs.github.io/sampleone1/
```

### How to add the workflow file

Move `pages.workflow.yml` into place, using either method:

- **Web UI (no token scope needed):** repo → **Add file → Create new file** → name
  it `.github/workflows/pages.yml` → paste the YAML above → **Commit**.
- **Command line (needs the `workflow` scope):**
  `git mv pages.workflow.yml .github/workflows/pages.yml`

### GitHub rejects the workflow push with HTTP 404

Adding files under `.github/workflows/` requires a GitHub token with the
**`workflow`** scope. Without it, GitHub returns `HTTP 404: Not Found`, which is
why the workflow is kept at the repo root as `pages.workflow.yml`. Fix it by
re-authorizing the token with the scope enabled (classic PAT: tick the
`workflow` box; fine-grained PAT: **Workflows → Read and write**), then push
again. Files outside `.github/workflows/` are unaffected.

### If auto-enable fails

`configure-pages` needs write access to Pages. If the runner reports a
permissions error, enable it once by hand and re-run the workflow:

1. Repo → **Settings → Pages**
2. **Source** → *GitHub Actions*
3. Actions tab → **Deploy to GitHub Pages** → **Re-run all jobs**
