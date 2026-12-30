---
name: jeff-skill-angular-netlify
description: Scaffold Netlify deployment for an Angular SPA project. Generates netlify.toml, a Makefile deploy target, and a GitHub Actions workflow. Use when asked to "deploy to Netlify", "set up Netlify for Angular", or "add Netlify CI/CD".
---

# Netlify Deployment for an Angular SPA

## Step 1 — Discover from the codebase

Before asking the user anything, read these files and extract the values below.

| What                     | Where to find it                                                                                                   |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------ |
| Angular app directory    | Find `angular.json`                                                                                                |
| `dist/` output path      | `angular.json` → `projects.<name>.architect.build.options.outputPath`                                              |
| Node version             | `.nvmrc` at repo root, or `package.json` `engines.node`                                                            |
| `package-lock.json` path | Relative to repo root, alongside `package.json`                                                                    |
| Existing `Makefile`      | Check if one exists in the Angular app directory; note which targets are already defined (`lint`, `test`, `build`) |
| CI `working-directory`   | Same directory that contains `angular.json`                                                                        |

---

## Step 2 — Ask the user (only what can't be discovered)

1. **Static sub-pages:** Does this app serve any static files outside the Angular SPA (e.g. a `/demo` page at `public/demo/index.html`)? If yes, what URL paths?
2. **GitHub environment name:** What is the GitHub Actions environment that holds deployment secrets? _(default: `prod`)_
3. **CI workflow file name:** What should the workflow file be called? _(default: `deploy-web`)_
4. **Concurrency group name:** What should the CI concurrency group be named? _(default: same as workflow file name)_

---

## Step 3 — Generate these files

### `netlify.toml`

Place in the Angular app directory (same level as `angular.json`).

```toml
# SPA catch-all: all Angular routes serve index.html (status 200 = rewrite, not redirect)
[[redirects]]
  from = "/*"
  to = "/index.html"
  status = 200

# index.html: browser must always revalidate; Netlify CDN holds it durably
[[headers]]
  for = "/index.html"
  [headers.values]
    Cache-Control = "no-cache"
    Netlify-CDN-Cache-Control = "public, max-age=31536000, durable"

# Hashed JS assets: immutable on the browser (filename changes every build)
[[headers]]
  for = "/*.js"
  [headers.values]
    Cache-Control = "public, max-age=31536000, immutable"
    Netlify-CDN-Cache-Control = "public, max-age=31536000, durable"

# Hashed CSS assets: same immutable strategy
[[headers]]
  for = "/*.css"
  [headers.values]
    Cache-Control = "public, max-age=31536000, immutable"
    Netlify-CDN-Cache-Control = "public, max-age=31536000, durable"
```

**Caching strategy explained:**

- `index.html` uses a split strategy: `no-cache` forces the browser to revalidate on every load, while `Netlify-CDN-Cache-Control: durable` lets Netlify's CDN cache it long-term and serve it globally at edge speed. When you deploy, Netlify invalidates its own CDN cache automatically.
- JS/CSS files are content-hashed by Angular's build pipeline, so their filenames change on every build. `immutable` tells browsers they never need to revalidate; `durable` keeps them cached at the CDN edge indefinitely.

---

### `Makefile` — `deploy` target

Add to the existing `Makefile` in the Angular app directory, or create one if absent. Fill in `<app-name>` from the `outputPath` discovered in Step 1.

```makefile
.PHONY: all build test lint deploy

all: lint test build

lint:
	npm run prettier:check

test:
	npx ng test --watch=false

build:
	npm run build:prod

# netlify-cli is NOT added as a devDependency — npx downloads it at deploy time.
# --no-build: `make build` above already built the app. Without it,
# netlify-cli (v21+) runs the build a second time before uploading.
# Update --dir to match angular.json outputPath (typically dist/<app-name>/browser).
deploy: build
	npx netlify-cli deploy --prod --no-build --dir=dist/<app-name>/browser
```

> If `lint`, `test`, or `build` targets already exist in the Makefile, only add the `deploy` target and update the `.PHONY` line.

`build:prod` is a `package.json` script: `"build:prod": "ng build --configuration production"`.

---

### `.github/workflows/deploy-web.yml`

Fill in `<app-directory>` and `<lockfile-path>` from Step 1. Add any additional environment secrets your app needs (e.g. API URLs, feature flags) alongside `NETLIFY_AUTH_TOKEN` and `NETLIFY_SITE_ID` in the Deploy step. Name new ones per `jeff-skill-env-vars`; keep the names of existing ones.

Replace each `<commit-sha>` as `jeff-skill-github-actions` describes.

```yaml
name: deploy-web

on:
  push:
    branches: [main]
    paths:
      - <app-directory>/** # scope to this Angular app so other stacks in the repo (e.g. a golang/ service) don't trigger a deploy
      - .github/workflows/deploy-web.yml
  workflow_dispatch: # also triggerable ad-hoc from the GitHub Actions UI

concurrency:
  group: deploy-web
  cancel-in-progress: false # never cancel an in-flight deploy

permissions:
  contents: read

jobs:
  deploy:
    name: Angular — lint, test & deploy to Netlify
    runs-on: ubuntu-latest
    environment: prod # GitHub environment gate; secrets live here
    defaults:
      run:
        working-directory: <app-directory>
    steps:
      - uses: actions/checkout@<commit-sha> # <tag>

      - uses: actions/setup-node@<commit-sha> # <tag>
        with:
          node-version-file: .nvmrc # repo root
          cache: npm
          cache-dependency-path: <lockfile-path>

      - name: Install dependencies
        run: npm ci

      - name: Lint
        run: make lint

      - name: Test
        run: make test

      - name: Deploy
        run: make deploy
        env:
          NETLIFY_AUTH_TOKEN: ${{ secrets.NETLIFY_AUTH_TOKEN }}
          NETLIFY_SITE_ID: ${{ secrets.NETLIFY_SITE_ID }}
          # Add any additional secrets the app needs at build/deploy time:
          # APP_API_URL: ${{ secrets.APP_API_URL }}
```

**Triggers:** Deploys automatically on every merge to `main` that touches `<app-directory>/**` (or the workflow file itself), and can also be triggered ad-hoc from the GitHub Actions UI or via `gh workflow run deploy-web`. If `<app-directory>` is the repo root (not a monorepo), drop the `paths:` filter — every change is relevant.

**Why `cancel-in-progress: false`?**
An in-flight deploy to Netlify should never be interrupted mid-upload. A new deploy queues behind the current one.

---

## Optional parts

| Read                                                     | When                                                                         |
| -------------------------------------------------------- | ---------------------------------------------------------------------------- |
| [references/posthog-csp.md](references/posthog-csp.md)   | The app uses PostHog, or needs a Content-Security-Policy with inline scripts |
| [references/static-pages.md](references/static-pages.md) | The app serves static pages outside the SPA (Step 2, question 1)             |

## Step 4 — Post-generation checklist

Remind the user to complete these manual steps before the first deploy:

- [ ] **Create the Netlify site** — go to app.netlify.com, add a new site (import from Git or create manually)
- [ ] **Set the publish directory** in Netlify site settings to match the `--dir` value in the Makefile (e.g. `dist/<app-name>/browser`)
- [ ] **Add `NETLIFY_AUTH_TOKEN`** to the GitHub `<github-environment>` environment secrets — generate at: Netlify → User Settings → Applications → Personal access tokens
- [ ] **Add `NETLIFY_SITE_ID`** to the same GitHub environment secrets — find it at: Netlify → Site Settings → General → Site details → Site ID
- [ ] **Trigger the workflow** from the GitHub Actions UI to confirm end-to-end deployment works
