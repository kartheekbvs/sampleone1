# sampleone1

A single-file startup landing page demo.

## Contents

| File | Purpose |
|---|---|
| `index.html` | Self-contained startup landing page (HTML + CSS + JS, no dependencies) |
| `README.md` | This file |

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
