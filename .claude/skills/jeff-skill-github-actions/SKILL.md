---
name: jeff-skill-github-actions
description: Rules and skeleton for every GitHub Actions workflow — per-project file names, path scoping, the Dependabot guard, least privilege, and actions pinned to a commit SHA. Use when creating, changing or reviewing any workflow in `.github/workflows/`.
---

# GitHub Actions

Start from this skeleton and add the stack's own steps, which are in the stack skill's CI reference.

```yaml
name: <project>-ci

on:
  push:
    branches: [main]
    paths:
      - '<project-dir>/**'
      - '.github/workflows/<project>-ci.yml'
  pull_request:
    branches: [main]
    paths:
      - '<project-dir>/**'
      - '.github/workflows/<project>-ci.yml'

permissions:
  contents: read

jobs:
  test:
    if: github.actor != 'dependabot[bot]' && github.event.pull_request.user.login != 'dependabot[bot]'
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: <project-dir>
    steps:
      - uses: actions/checkout@<commit-sha> # <tag>
        with:
          persist-credentials: false
      # the stack's steps
```

- **Name the file after the project** (`web-ci.yml`, `api-ci.yml`), never `ci.yml`, so projects in one repo don't overwrite each other.
- **Scope `paths:`** to the project directory plus the workflow file. If the project is the repo root, drop `paths:` and `defaults:`.
- **`working-directory` applies to `run:` steps only.** Paths given to `uses:` steps, such as cache paths, are relative to the repo root.
- **Dependabot guard on every job** a Dependabot PR or push can trigger, so those runs don't use Actions minutes. Push-only workflows need just `github.actor != 'dependabot[bot]'`. Combine with an existing condition as `(existing) && guard`. Tell the user about any such job on larger or self-hosted runners.
- **Least privilege:** `contents: read` unless a job needs more, and `persist-credentials: false` unless a later step pushes.
- **Pin every action to a full commit SHA** with its tag as a comment; tags can be moved to other code. Dependabot keeps both current.
- **No third-party uploads** of code, coverage or test output.
- `npm ci` in workflows, never `npm install`.

## Versions

The action version you remember is usually old. Use the newest tag, never below these majors: `checkout` v7, `setup-node` v7, `setup-go` v7, `setup-uv` v10, `golangci-lint-action` v10, `configure-aws-credentials` v6.

Newest tag, then the commit it points to:

```bash
git ls-remote --tags --refs https://github.com/<owner>/<repo> | sed 's#.*/##' | sort -V | tail -1
git ls-remote https://github.com/<owner>/<repo> 'refs/tags/<tag>^{}' refs/tags/<tag> | tail -1 | cut -f1
```
