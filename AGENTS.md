# AGENTS.md

## Cursor Cloud specific instructions

This repo is a **static HTML site** (the "AutomateAI" marketing landing page). There is
no package manager, build step, backend, or database.

- Files: `index.html` (main landing page + lead form) and `thankyou.html` (form redirect target).
- There is nothing to install. Do not add a package manager or build tooling.
- Run locally by serving the repo root with any static file server, e.g.
  `python3 -m http.server 8000`, then open `http://localhost:8000/index.html`.
  Opening via `file://` can break the lead form's `fetch` POST, so prefer a local server.
- Lint/test/build: none are defined. "Testing" means loading the page in a browser and
  exercising the client-side JS (FAQ accordion, lead form).
- External integrations are third-party and cannot run locally:
  - Lead form POSTs to FormSubmit (`formsubmit.co`) — a real submission requires the
    FormSubmit endpoint to be email-activated, so submissions may fail from a fresh env.
  - Pricing buttons link to external Stripe Payment Links (`buy.stripe.com`).
- Deployment is GitHub Pages via `.github/workflows/pages.yml` (uploads repo root, no build).
